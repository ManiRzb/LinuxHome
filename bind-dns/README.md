# BIND DNS · Two deployment guides

Both setups give LAN clients a recursive DNS resolver that caches answers.
Choose the second setup if your organization also manages private DNS records.

| Setup guide | Example servers | DNS address for clients | Best fit |
|---|---|---|---|
| [Caching-only resolver](caching-only/README.md) | 1 resolver | `192.168.56.50` | Resolve public names and share cached answers across the LAN |
| [Authoritative DNS with conditional forwarding](authoritative/README.md) | 2 authoritative servers and 1 resolver | `192.168.56.80` | Manage private names and reverse lookups while retaining public DNS resolution |

These are independent setups. The resolver at `.80` already caches answers.
It does not depend on `.50`.

## 1. Caching-only resolver

![A LAN client queries BIND at 192.168.56.50. It answers from cache or queries the root, .org and example.org servers as needed.](caching-only/topology.svg)

On a **cache miss**, the [resolver](caching-only/named.conf) follows referrals
until it gets the answer. On a **cache hit**, any allowed LAN client can use
that answer for the rest of its time to live (TTL).

Try a lookup, then request the cached answer without recursion.

```bash
dig @192.168.56.50 example.org A +noall +answer
sleep 2
dig @192.168.56.50 example.org A +norecurse +noall +answer
```

The second answer should show a lower TTL in column two.
The [setup guide](caching-only/README.md) covers installation and testing.
Its lab configuration disables DNSSEC validation. Enable it for production.

## 2. Authoritative DNS with conditional forwarding

![Clients use the forwarder at .80. It sends private queries to NS1 or NS2 and resolves public names separately. NS2 copies both zones from NS1.](authoritative/topology.svg)

1. **[NS1 · 192.168.56.60](authoritative/ns1/named.conf)** hosts the editable
   [forward and reverse zone files](authoritative/ns1/zones/).
2. **[NS2 · 192.168.56.70](authoritative/ns2/named.conf)** pulls both zones
   from NS1 using TSIG-authenticated transfers. Either server can answer.
3. **[Forwarder · 192.168.56.80](authoritative/forwarder/named.conf)** sends
   queries for `example.local` and `56.168.192.in-addr.arpa` to NS1 or NS2.
   It resolves public names separately using root hints.

Test both directions from a LAN client.

```bash
nslookup www.example.local 192.168.56.80     # 192.168.56.200
dig @192.168.56.80 -x 192.168.56.200 +short  # hello.example.local.
```

Several names share `.200`. The reverse zone selects `hello.example.local.`
as its PTR target.

**For production**, follow the [deployment checklist](authoritative/README.md#before-deployment).
Use a domain you control, generate a private transfer key and deploy a second
resolver with the same forwarding rules. The caching-only example lacks those
rules, so using it as a backup could send private queries to public DNS.
