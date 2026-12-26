# Nginx · Serve two websites on one IP address

Nginx (pronounced “engine X”) is a web server and reverse proxy. It can
serve files directly or forward requests to an application. This lab uses
**name-based virtual hosting** to serve two static sites from one Nginx
instance. No application server or database is needed.

[Web server overview](../README.md) · [Install](#1-install-nginx-and-the-sites) ·
[Test](#2-test-both-hostnames) · [Troubleshoot](#troubleshooting)

![The client gets one IP for both names. Nginx receives the request on port 80, checks the Host header and serves the matching index file.](dl-example/request-flow.svg)

## How Nginx works

The **master process** reads configuration and manages worker processes.
**Workers** use an event loop to handle many connections concurrently.
For each HTTP request, a worker selects a server block, matches a location
and produces a response. On a successful reload, new workers start with
the updated configuration while old workers finish existing requests.

| Hostname | Server block | Document root under `/usr/share/nginx/html/` |
|---|---|---|
| `www.example.local` | [www-example.conf](www-example.conf) | [www-example/](www-example/) |
| `dl.example.local` | [dl-example.conf](dl-example.conf) | [dl-example/](dl-example/) |

### Read a server block

Both configurations use the same structure. Only `server_name` and `root` change.

```nginx
server {
    listen 192.168.56.200:80;
    server_name www.example.local;

    root /usr/share/nginx/html/www-example;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

| Directive | What it does |
|---|---|
| `server` | Groups the settings for one virtual host inside the main `http` context. |
| `listen` | Accepts HTTP on the specified local IP and TCP port. Both sites share this listener. |
| `server_name` | Matches the requested hostname among server blocks for this address and port. |
| `root` | Sets the base directory for files. For example, `/request-flow.svg` on `dl` maps to `/usr/share/nginx/html/dl-example/request-flow.svg`. |
| `index` | Looks for `index.html` when the requested path ends in a slash, including `/`. |
| `location /` | Matches paths that start with `/`. These examples apply one rule to the entire site. |
| `try_files $uri $uri/ =404` | Checks for a file, then a directory. If neither exists, returns HTTP 404. |

**Why the hostname matters.** A request to the IP alone may show a
different site. For an unmatched name, Nginx uses the default server for
that address and port, normally the first matching block unless
`default_server` is set. Use the actual hostnames when testing.

## 1. Install Nginx and the sites

Use a fresh RHEL 9, Rocky Linux or AlmaLinux host. Run the server commands
from `webserver/nginx/`. Confirm that `192.168.56.200` belongs to this
host. If your IP differs, update both `listen` lines, DNS records, example
page text and test commands. Check for an existing service on port 80.

```bash
ip -br address
sudo ss -ltnp 'sport = :80'
sudo dnf install -y nginx
grep -n 'conf.d' /etc/nginx/nginx.conf
```

The packaged `nginx.conf` should include `/etc/nginx/conf.d/*.conf` inside
`http`. If you already host websites, review existing listeners and back up
any files with the same names before installing these examples.

### Install the files

Copy both site directories, including the request flow diagram. Keep the
configuration files outside the public document roots. Restore the expected
SELinux labels and leave the content writable only by its owner.

```bash
base=/usr/share/nginx/html
sudo install -d -m 0755 "$base/www-example" "$base/dl-example"
sudo install -m 0644 www-example/index.html "$base/www-example/"
sudo install -m 0644 dl-example/index.html dl-example/request-flow.svg "$base/dl-example/"
sudo install -m 0644 www-example.conf dl-example.conf /etc/nginx/conf.d/
sudo restorecon -Rv "$base/www-example" "$base/dl-example" /etc/nginx/conf.d
```

### Validate and start

```bash
sudo nginx -t && sudo systemctl enable --now nginx
sudo systemctl is-active nginx
```

Expect a successful configuration test and `active`. If Nginx was already
running, apply the new configuration with `sudo nginx -t && sudo systemctl reload nginx`.
Editing a static HTML file only requires reinstalling that file.

### Allow LAN traffic

If firewalld is active, identify the zone attached to the LAN interface.
Replace `internal` and the subnet below as needed. This example allows HTTP
from the lab subnet. Review any existing broader rules separately.

```bash
sudo firewall-cmd --get-active-zones
zone=internal
rule='rule family="ipv4" source address="192.168.56.0/24" service name="http" accept'
sudo firewall-cmd --zone="$zone" --add-rich-rule="$rule"
sudo firewall-cmd --permanent --zone="$zone" --add-rich-rule="$rule"
```

## 2. Test both hostnames

### Test Nginx independently of DNS

From a client on the lab network, use `curl --resolve` to connect directly
to the server while preserving each URL's hostname. Expect two different titles.

```bash
curl -fsS --resolve www.example.local:80:192.168.56.200 http://www.example.local/ | grep '<title>'
curl -fsS --resolve dl.example.local:80:192.168.56.200 http://dl.example.local/ | grep '<title>'
```

| Request | Expected result |
|---|---|
| `www.example.local/` | `Relay · Nginx web lab` |
| `dl.example.local/` | `Relay · Lab downloads` |
| `dl.example.local/request-flow.svg` | HTTP 200 and an SVG diagram |
| `www.example.local/request-flow.svg` | HTTP 404 because this site has no such file |

### Configure name resolution for the browser

If you use the [BIND lab](../../bind-dns/authoritative/README.md), its
[forward zone](../../bind-dns/authoritative/ns1/zones/db.example.local)
already maps both names to the web server. Query the forwarder from the client.

```bash
dig @192.168.56.80 www.example.local A +short
dig @192.168.56.80 dl.example.local A +short
```

Both should return `192.168.56.200`. The client must also use the resolver.
Some systems route `.local` to multicast DNS. If the browser cannot resolve
the lab names, or you have no DNS server, append the following line to the
client's `/etc/hosts` with `sudoedit /etc/hosts`. Keep the existing entries.
Remove the temporary line after testing to use DNS again.

```text
192.168.56.200 www.example.local dl.example.local
```

Check the system resolver, then open [the main site](http://www.example.local/)
and follow **Open downloads** to [the download site](http://dl.example.local/).
The pages link to each other by hostname, so both names must resolve.

```bash
getent ahostsv4 www.example.local
getent ahostsv4 dl.example.local
curl -I http://dl.example.local/request-flow.svg
curl -I http://www.example.local/request-flow.svg
curl -fO http://dl.example.local/request-flow.svg
```

## Troubleshooting

| Symptom | Check |
|---|---|
| Nginx fails to start | Run `sudo nginx -t` and `sudo journalctl -u nginx -n 40`. Verify the IP exists locally and another service has not taken port 80. |
| Both names show the same page | Check `sudo nginx -T` locally for missing includes, duplicate names or an unexpected default server. Confirm the request uses the hostname. |
| Direct curl tests pass but the browser fails | Check client DNS, `/etc/hosts`, multicast DNS and whether the browser is forcing HTTPS. |
| HTTP 403 or 404 | Check the selected root, filename, directory permissions and SELinux labels with `ls -lZ`. Inspect `/var/log/nginx/error.log`. |
| Timeout from another machine | Check the listener, routing, firewall zone and client subnet. Watch `sudo tail -f /var/log/nginx/access.log` while retrying. |

**Production scope.** This is a private HTTP lab. For a company deployment,
use a domain you control, configure HTTPS with certificates covering each
hostname, verify renewal, and define an explicit default server for unknown
hosts. Keep sensitive files outside all served directories. Separate hostnames
alone do not restrict access to downloads.

[Official Nginx request processing guide](https://nginx.org/en/docs/http/request_processing.html)
