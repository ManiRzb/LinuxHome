# BIND caching-only DNS (RHEL / Rocky / AlmaLinux)

Set up **`192.168.56.50`** as a shared recursive DNS resolver for the LAN.
It resolves public names directly and caches answers for other clients.

![BIND checks its cache for example.org. With an empty cache it follows referrals from the root to .org to the authoritative server, then returns the address to the client.](topology.svg)

## Follow a lookup for example.org

The client requests an **A record** (IPv4 address). BIND checks its cache first.
With an empty cache, the lookup follows the three numbered steps in the diagram.

1. **Root server** — BIND uses root hints from `named.ca` to find a root
   server and learn which servers handle `.org`.
2. **.org server** — BIND asks a server for the top-level domain and gets
   the names of the authoritative servers for `example.org`.
3. **Authoritative server** — BIND obtains the A record, caches it and
   returns it to the client with its time to live (TTL) in seconds.

On a **cache hit**, BIND replies locally with the remaining TTL. Once the
record expires, BIND needs a fresh answer. Cached referrals may let it skip
the first two steps.

## Review the [configuration](named.conf)

| Setting | What to check |
|---|---|
| `listen-on` | Assign `192.168.56.50` to the server or replace it with its LAN IP. Keep `127.0.0.1` for local tests. IPv6 listeners are disabled. |
| `allow-query` | Limit access to localhost and trusted clients. The example uses `192.168.56.0/24`. Match the firewall rule to your subnet. |
| `recursion yes` | BIND resolves queries for permitted clients. Allow outbound UDP and TCP port 53 to public DNS servers. |
| `zone "."` and `type hint` | Load `/var/named/named.ca` to start resolution. No upstream forwarder is configured. |
| `dnssec-validation no` | The lab disables validation. For production, enable `dnssec-validation auto;` and verify DNSSEC on the target distribution. |

For private company zones, see the [conditional forwarding guide](../authoritative/README.md).

## Set up the server

Run from `bind-dns/caching-only/` on a new DNS server. These commands
replace `/etc/named.conf` after saving a backup.

```bash
sudo dnf install -y bind bind-utils
sudo named-checkconf ./named.conf
```

If validation succeeds, back up the original config and start BIND.

```bash
sudo cp -an /etc/named.conf /etc/named.conf.bak
sudo install -Z -o root -g named -m 0640 named.conf /etc/named.conf
sudo systemctl enable named
sudo systemctl restart named
sudo systemctl is-active named
```

Expect `active`. If startup fails, check `sudo journalctl -u named -n 20`.

If firewalld manages the LAN in its default zone, allow DNS from the LAN.

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.56.0/24" service name="dns" accept'
sudo firewall-cmd --reload
```

## See a cache miss and a cache hit

On an isolated lab server, remove just `example.org` from the cache.
The first query uses `+norecurse` so BIND cannot fetch the missing answer.

```bash
sudo rndc flushname example.org
dig @127.0.0.1 example.org A +norecurse +noall +comments +answer
dig @127.0.0.1 example.org A +noall +comments +answer
sleep 2
dig @127.0.0.1 example.org A +norecurse +noall +comments +answer
```

| Query | Expected result |
|---|---|
| First, after flushing | No A record in the answer section unless another client has already repopulated the cache. |
| Second, with recursion | `NOERROR`, the `ra` flag (recursion available) and one or more A records. |
| Third, without recursion | The cached addresses with about two seconds less on the TTL in column two. |

The `ra` flag reports server capability. The A record returned with
`+norecurse` is the evidence that this resolver has a cached answer.

## Test from a LAN client

```bash
nslookup example.org 192.168.56.50     # UDP by default
dig @192.168.56.50 example.org A +tcp  # Force TCP
```

Both should return an IP address. Set the client's DNS server to
`192.168.56.50` to use it by default.

If local lookups work but the LAN query times out, check `listen-on` and
the active firewall zone. For `REFUSED`, check the client's source IP against
`allow-query`. For `SERVFAIL`, review `sudo journalctl -u named -n 40` and
check outbound DNS connectivity.
