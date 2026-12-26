# Deploy internal DNS with BIND on RHEL 9

Set up **NS1 and NS2 as authoritative servers** for the company's private names
and reverse lookups. Give clients the addresses of **recursive resolvers**.
Each resolver forwards only the configured private zones to NS1 or NS2, caches
the answers and resolves public names separately.

[Preparation](#before-deployment) · [NS1](#1-ns1-primary-authoritative-server) ·
[NS2](#2-ns2-secondary-authoritative-server) · [Forwarder](#3-conditional-forwarder) ·
[Client tests](#4-client-tests) · [Operations](#operations-and-recovery)

| Order | Host and configuration | Example IPv4 | Responsibility |
|---|---|---|---|
| 1 | [NS1 · primary](ns1/named.conf) | `192.168.56.60` | Hosts the editable forward and reverse zone files |
| 2 | [NS2 · secondary](ns2/named.conf) | `192.168.56.70` | Pulls both zones from NS1 and answers authoritatively |
| 3 | [Conditional forwarder](forwarder/named.conf) | `192.168.56.80` | Accepts client queries and chooses the destination by zone |

![Example with one resolver. Clients query .80, which contacts .60 or .70 for private zones. NS1 notifies NS2 and NS2 requests the transfer.](topology.svg)

**Example lookup.** A laptop asks `.80` for `www.example.local`. On a cache
miss, `.80` asks either `.60` or `.70` and returns `192.168.56.200`. NS2
answers from its local copy. It can answer even while NS1 is offline.

## Before deployment

The commands target **new, non-chrooted RHEL 9 hosts** running the packaged
`named` service. They replace `/etc/named.conf`. For an existing DNS service,
first back up the active configuration, keys and zones securely, reconcile
existing zones and ACLs, and test the change on a staging host.

### Replace the example values

| Decision | Production action |
|---|---|
| Private namespace | Use a subdomain of a domain your organization controls. This guide uses `corp.example.com` as an illustration. Reserve `.local` for multicast DNS. Check existing DNS delegations and directory services for conflicts. |
| Forward zone | Replace `example.local` in all three configs, record targets, SOA fields, filenames and tests. Keep each `file` directive consistent with the deployed filename. |
| Reverse zone | For `192.168.56.0/24`, reverse the first three octets to get `56.168.192.in-addr.arpa`. Update all zone declarations, PTRs, filenames and validation exceptions together. Coordinate other prefix sizes with the reverse-zone owner. |
| Addresses and access | Replace all listener, peer and client addresses. Use the actual source IPs the servers see across routing or NAT. Update A and PTR records, ACLs and firewalls together. |
| Availability | Place NS1 and NS2 in separate failure domains. The diagram shows one resolver, a single point of failure. Deploy a second resolver on a different host, change its `listen-on`, and add its IP to both authoritative `allow-query` lists and firewall rules. Test both before publishing them via DHCP or VPN. |

All commands below use the repository's example names and addresses. Adapt
them alongside the files. Run relative paths from `bind-dns/authoritative/`.
Deploy only the files needed for each role.

### Prepare each host

Assign its static IP, confirm time synchronization for TSIG and DNSSEC, and
install the current supported BIND packages. Keep SELinux enforcing.

```bash
sudo dnf install -y bind bind-utils
named -v
ip -br address
timedatectl status
sudo cp -an /etc/named.conf /etc/named.conf.bak
```

Allow the following connections and their replies. Restrict inbound traffic
by source. DNS needs TCP as well as UDP, including for large replies.

| Source | Destination | Destination port and purpose |
|---|---|---|
| Approved client networks | Each resolver | UDP/TCP 53 for client queries |
| Each resolver | NS1 and NS2 | UDP/TCP 53 for both private zones |
| NS2 | NS1 | UDP/TCP 53 for SOA checks and TCP 53 for zone transfers |
| NS1 | NS2 | UDP/TCP 53 for NOTIFY |
| Each resolver | Internet DNS servers | UDP/TCP 53 for iterative resolution using root hints |

<details>
<summary>Firewalld example for one allowed source</summary>

On the destination host, identify the zone attached to the receiving
interface. This example lets the resolver query NS1. Repeat for each allowed
source on the corresponding destination. Review existing broad rules too.
A narrow rule cannot override another rule that already allows everyone.

```bash
sudo firewall-cmd --get-active-zones
zone=internal                  # Replace with the receiving interface's zone
src=192.168.56.80              # One allowed IP or client CIDR
rule="rule family=\"ipv4\" source address=\"$src\" service name=\"dns\" accept"
sudo firewall-cmd --zone="$zone" --add-rich-rule="$rule"
sudo firewall-cmd --permanent --zone="$zone" --add-rich-rule="$rule"
sudo firewall-cmd --zone="$zone" --list-all
```

</details>

### Read the shared parts of named.conf

A top-level `options` block sets defaults for the server. A `zone` block
describes one DNS namespace and can override supported defaults. An
`include` reads another file at that point in the configuration.

| Setting | Meaning in these files |
|---|---|
| `directory "/var/named"` | Base directory for relative paths. For example, `file "db.example.local"` loads `/var/named/db.example.local`. |
| `listen-on port 53` | Binds DNS to loopback and that host's service IP. A listening address selects a local interface. `allow-query` selects permitted clients. |
| `listen-on-v6 { none; }` | Disables incoming IPv6 DNS. For dual-stack service, also plan IPv6 listeners, ACLs, firewall rules and AAAA/PTR records. |
| `allow-transfer { none; }` | Denies outgoing zone transfers by default. Only NS1 overrides this for the two private zones. |
| `pid-file` | Stores the process ID under `/run/named/` for service management. |
| `session-keyfile` | Path for BIND's local dynamic-update session key. These static zones have no dynamic update policy. The transfer key is separate. |
| `include "/etc/crypto-policies/back-ends/bind.config"` | Applies RHEL's system crypto policy. Keep the distribution-managed file and validate against the target host's policy. |
| `include "/etc/named.rfc1912.zones"` | Loads RHEL's standard local zones, including localhost and loopback reverse records. |

### Prepare the shared TSIG key · NS1 and NS2 only

Both servers include `/etc/named/transfer.key`. TSIG authenticates DNS
messages and detects modification. Zone contents remain visible on the
wire. Use a protected network or an approved encrypted transport if needed.

1. On NS1, generate one secret outside the repository. Keep the name
   `dnskey` consistent with the key references on both servers.
2. Deliver that same file to the NS2 administrator's home directory using
   your secret manager or verified SSH. The example assumes the same SSH
   login and a new destination file on NS2.

```bash
(umask 077; set -C; tsig-keygen -a hmac-sha512 dnskey > ~/transfer.key) &&
scp -p ~/transfer.key 192.168.56.70:transfer.key
```

On **both authoritative servers**, install the key before validating
`named.conf`. Remove temporary copies according to your secret-handling policy
after confirming the protected copy is recoverable.

```bash
sudo install -D -Z -o root -g named -m 0640 ~/transfer.key /etc/named/transfer.key
sudo -u named test -r /etc/named/transfer.key
```

The [sample key file](transfer.key.example) illustrates the `key` name,
`algorithm` (HMAC-SHA512) and Base64-encoded `secret`. The name `dnskey` here
is a TSIG identifier, unrelated to a DNSSEC DNSKEY record. **The sample
secret is public.** Only in an isolated lab may you substitute
`transfer.key.example` for `~/transfer.key` in the install command.

## 1. NS1 primary authoritative server

Run this section on **NS1 (`192.168.56.60`)**.

### How NS1 serves and distributes the zones

| [NS1 directive](ns1/named.conf) | Effect |
|---|---|
| `recursion no` and `dnssec-validation no` | Both authoritative servers answer from their own zones. They do not perform recursive lookups. DNSSEC validation checks recursive answers. Signing authoritative zones is a separate operation. |
| `allow-query` | Accepts localhost, the listed resolver IP or a query authenticated with `dnskey`. These entries are alternatives. Restrict the transfer peer by source at the firewall as well. |
| `zone`, `type primary`, `file` | Load each zone from its local source file. The zone name supplies the default origin for relative record names. |
| Zone-level `allow-transfer { key "dnskey"; }` | Allows a peer that proves possession of this key to request zone contents. Never distribute it to clients or resolvers. |
| `notify explicit` and `also-notify` | After loading an updated zone, send signed NOTIFY to the explicitly listed NS2 address. NS2 then checks the serial and requests changes. |

### How to read the zone files

The [forward zone](ns1/zones/db.example.local) maps names to IPv4 addresses.
The [reverse zone](ns1/zones/db.56.168.192.in-addr.arpa) maps IPv4 addresses
back to names. BIND does not automatically create one from the other.

| Field or record | How to interpret the sample |
|---|---|
| `$TTL 3H` | Default positive record lifetime of 10,800 seconds. Lower it ahead of planned changes and wait out the previous TTL. |
| `@`, `IN`, trailing dot | `@` means the zone apex. `IN` means Internet class. `www` is relative to the zone. `ns1.example.local.` ends in a dot and is already fully qualified. |
| `SOA` | Start of Authority. The first name is the primary server. The second encodes the responsible mailbox, e.g. `master.example.local.` means `master@example.local`. The reverse zone uses `admin`. Use monitored addresses. |
| Serial `2` | Independent version number per zone. Increase it on every published change, including a rollback. |
| Refresh `1D`, retry `1H`, expire `1W` | NS2 periodically checks for a newer serial, retries failed checks and stops serving a zone after a week without a successful refresh. NOTIFY normally triggers an earlier check. |
| SOA minimum `3H` | Negative caching uses the smaller of this value and the SOA TTL. A previously missing name can stay missing in cache after you add it. |
| `NS` | Both zone apexes list NS1 and NS2 as authoritative. The forward zone supplies their A records. |
| `A` | `@` and `ns1` point to `.60`. `ns2`, `forwarder` and `ftp` point to `.70`, `.80` and `.90`. `hello`, `www` and `dl` share `.200`. |
| `PTR` | Owner `200` expands to `200.56.168.192.in-addr.arpa.`. Its target is `hello.example.local.`, which resolves back to `192.168.56.200`. |

### Install and verify NS1

Check both files before copying them. The primary files should be readable
by the `named` group and writable only by root. The `-Z` option applies the
default SELinux context for the destination.

```bash
named-checkzone example.local ns1/zones/db.example.local &&
named-checkzone 56.168.192.in-addr.arpa ns1/zones/db.56.168.192.in-addr.arpa &&
sudo install -Z -o root -g named -m 0640 \
  ns1/zones/db.example.local ns1/zones/db.56.168.192.in-addr.arpa /var/named/
```

After both zones report `OK`, validate the complete configuration.
`named-checkconf -z` checks syntax and attempts to load primary zones.
It cannot prove that remote transfers or firewall rules work.

```bash
sudo named-checkconf -z ns1/named.conf &&
sudo install -Z -o root -g named -m 0640 ns1/named.conf /etc/named.conf &&
sudo systemctl enable named && sudo systemctl restart named &&
sudo systemctl is-active named
```

Expect `active`, the `aa` flag (authoritative answer), `192.168.56.200` and
the PTR target `hello.example.local.`.

```bash
dig @127.0.0.1 www.example.local A +norecurse +noall +comments +answer
dig @127.0.0.1 -x 192.168.56.200 +norecurse +short
```

## 2. NS2 secondary authoritative server

Run this section on **NS2 (`192.168.56.70`)** after NS1 passes its local checks.

**Do not copy the primary zone files.** NS2 requests a full transfer
(AXFR) at first load. Later it can request an incremental transfer (IXFR).
NS1 can send a full copy if the required change history is unavailable.

| [NS2 directive](ns2/named.conf) | Effect |
|---|---|
| `allow-query` | Serves localhost and the listed resolver addresses. A secondary gives authoritative answers just like a primary. |
| `type secondary` | Maintains a local copy of each zone using the SOA timers and notifications from NS1. |
| `primaries { 192.168.56.60 key "dnskey"; }` | Selects NS1 as the source and uses the shared TSIG key for the conversation. |
| `file "slaves/db.…"` | Stores transferred data under `/var/named/slaves/` so it survives restarts. BIND may use binary format. Edit only the source on NS1. |
| `notify no` and `allow-transfer { none; }` | NS2 receives updates but sends no downstream notifications and permits no further zone transfers. |

Verify the installed key and the package-provided writable directory, then start NS2.

```bash
sudo -u named test -r /etc/named/transfer.key &&
sudo -u named test -w /var/named/slaves &&
sudo named-checkconf -z ns2/named.conf &&
sudo install -Z -o root -g named -m 0640 ns2/named.conf /etc/named.conf &&
sudo systemctl enable named && sudo systemctl restart named &&
sudo systemctl is-active named
```

Check the SOA on **both NS1 and NS2** locally. Compare each zone with its
counterpart. The first number after the two names is the serial, initially
`2` in both examples. An active service alone does not confirm replication.

```bash
dig @127.0.0.1 example.local SOA +norecurse +short
dig @127.0.0.1 56.168.192.in-addr.arpa SOA +norecurse +short
```

## 3. Conditional forwarder

Start on **`192.168.56.80`** and repeat on the second resolver with its own IP. No zone
files or transfer keys belong on the resolver.

| [Forwarder directive](forwarder/named.conf) | Effect |
|---|---|
| `acl "LAN"` | Names the permitted sources. The example includes loopback and `192.168.1.0/24`, `192.168.56.0/24`, `192.168.57.0/24`. Remove unused networks. |
| `recursion yes`, `allow-query`, `allow-recursion` | Accepts queries and resolves names for LAN clients. With no separate `allow-query-cache`, BIND uses the recursion ACL for cache access. Keep recursion private. |
| `dnssec-validation auto` | Validates signed public DNS data using BIND's root trust anchor. `managed-keys-directory` stores state under `/var/named/dynamic/`, which must be writable by `named`. |
| `validate-except` | Skips DNSSEC validation for both private zones and their descendants. Review whether each exception is necessary. For signed internal DNS, configure the appropriate chain of trust and remove the exception after validation tests. |
| `zone "."`, `type hint`, `file "named.ca"` | Supplies initial root server addresses for iterative resolution of public names. If corporate policy requires upstream resolvers, configure approved global forwarders and matching egress rules instead. |
| `type forward` | Directs queries matching the zone and its descendants to the listed servers. The most specific matching zone wins. |
| `forwarders` | NS1 and NS2 can both answer. BIND can choose either based on responsiveness. List order does not guarantee a preferred server. |
| `forward only` | On a cache miss, ask only those servers for this zone. If neither can answer, expect failure instead of fallback to public recursion. |

The [forwarder configuration](forwarder/named.conf) contains this rule for
the forward zone and an equivalent rule for `56.168.192.in-addr.arpa`.
Without the reverse rule, private PTR lookups would miss these servers.

```conf
zone "example.local" {
    type forward;
    forward only;
    forwarders { 192.168.56.60; 192.168.56.70; };
};
```

Before starting the resolver, test the path **from this host** to both
authoritative servers. Look for `aa` and matching answers. An unsigned
transfer must fail even though a normal query is allowed.

```bash
dig @192.168.56.60 www.example.local A +norecurse +noall +comments +answer
dig @192.168.56.70 www.example.local A +norecurse +noall +comments +answer
dig @192.168.56.60 example.local AXFR  # Expected result is Transfer failed
```

Install the resolver configuration after checking its service IP and ACLs.

```bash
sudo -u named test -w /var/named/dynamic &&
sudo named-checkconf -z forwarder/named.conf &&
sudo install -Z -o root -g named -m 0640 forwarder/named.conf /etc/named.conf &&
sudo systemctl enable named && sudo systemctl restart named &&
sudo systemctl is-active named
```

## 4. Client tests

Run from an allowed client with `bind-utils`. Repeat for each resolver.
Explicit server addresses bypass local resolver selection, including
multicast DNS handling of the lab's `.local` suffix.

```bash
nslookup www.example.local 192.168.56.80
dig @192.168.56.80 -x 192.168.56.200 +short
dig @192.168.56.80 example.org A +dnssec
dig @192.168.56.80 www.example.local A +noall +comments +answer
sleep 2
dig @192.168.56.80 www.example.local A +tcp +norecurse +noall +answer
```

| Check | Expected result |
|---|---|
| Private A and PTR | `192.168.56.200` and `hello.example.local.`. The resolver normally returns `ra` (recursion available) without `aa`. |
| Public DNS | A reachable signed public name returns `NOERROR` and `ad` when validated. `+dnssec` requests DNSSEC data. Seeing an RRSIG alone does not prove validation. |
| Cache and TCP | The final query requests no recursion. Expect the same IP with a lower TTL in column two. |
| Access controls | From an authorized test host outside the client ACL, confirm recursion is refused or blocked. Ordinary LAN clients should also be unable to query NS1 or NS2 directly. |
| Availability | In staging, isolate each authority in turn. Query an existing, uncached name through each resolver. Then test client failover between resolvers. Restore each host before the next test. |

Publish the resolver addresses through DHCP, VPN or host configuration only
after these checks pass. On a pilot Linux client, run
`getent ahostsv4 www.example.local` with the **production name** to verify
the normal application lookup path.

## Operations and recovery

**Change a record.** Edit the relevant source files on NS1. If an address
changes, check the PTR too. Increment each affected serial. Repeat the
zone validation and file installation block in step 1, then reload on NS1.
For a new zone, add a primary definition, a secondary definition and a
forwarding rule on every resolver. Review validation exceptions separately.

```bash
sudo rndc reload
sudo rndc zonestatus example.local
sudo rndc zonestatus 56.168.192.in-addr.arpa
```

Repeat the SOA checks on NS2 and then the client tests. If necessary, run
`sudo rndc flushname www.example.local` on each resolver. A PTR has its own
cache entry, such as `200.56.168.192.in-addr.arpa`. Other clients may retain
cached answers until their TTLs expire.

**Rollback.** Restore the last known good records with a serial **higher
than the latest published value**. Recheck, install, reload and verify
both servers. For a configuration rollback, restore the matching includes
and keys from the protected backup, validate with `sudo named-checkconf -z`
and reload one host at a time. Never restore a compromised key.

**Rotate TSIG keys.** Give the replacement key a new name. During planned
rotation, load both key definitions on both servers and allow the new key
in NS1's query and transfer rules. Switch NS2's `primaries` and NS1's
`also-notify` references to the new key. Validate and reload each change.
Verify signed NOTIFY and transfer logs for both zones under the new name
before removing the old key and its permissions.

**Monitor.** Probe both record types through each resolver and compare SOA
serials on both authorities. Alert on persistent divergence, transfer errors,
rising SERVFAIL rates and failed refreshes well before expiration. Keep
versioned zone files, protected key backups and a tested recovery procedure.

| Symptom | First checks |
|---|---|
| Service fails to start | `sudo named-checkconf -z`, `sudo journalctl -u named -n 50`, listener IPs, file permissions and SELinux labels with `ls -lZ`. |
| NS2 has no zone or an old serial | Compare SOAs. Check TCP 53, TSIG name and secret, time sync, NOTIFY reachability and write access to `slaves/`. After repair, `sudo rndc retransfer example.local` on NS2 requests a fresh transfer. |
| Resolver gets REFUSED or times out | Query each authority from the resolver. Check the actual source address against `allow-query`, routing, firewalls and UDP/TCP listeners. |
| Only public lookups fail | Check root hints, outbound UDP/TCP 53, time and DNSSEC logs before changing validation policy. |

For version-specific details, consult the installed `man named.conf`,
[Red Hat's RHEL 9 networking infrastructure guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_networking_infrastructure_services/)
and the [ISC BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/).
