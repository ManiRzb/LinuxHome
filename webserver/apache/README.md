# Apache httpd · Two virtual hosts on one IP

Apache HTTP Server, packaged as `httpd` on RHEL, serves static files and
can proxy requests to applications. This lab uses name-based virtual
hosts to serve two static sites from one Apache instance. Apache's
Multi-Processing Module (MPM) manages the processes and threads that
handle connections. Modules such as `mod_dir` and `mod_authz_core` handle
directory indexes and authorization.

![DNS resolves both names to the same IP. Apache matches the HTTP Host header and serves files from the corresponding root.](dl-example/request-flow.svg)

1. The browser resolves `www.example.local` or `dl.example.local` to `192.168.56.201`.
2. It connects on TCP port 80 and sends a request such as `GET /` with the hostname in the HTTP `Host` header.
3. Apache matches the hostname to a virtual host and serves its `index.html`.
   A request for `/request-flow.svg` succeeds on `dl` because that file exists in its document root.

## Read the configuration

Each site has its own file under `/etc/httpd/conf.d/`.

| Site | Configuration | Document root |
|---|---|---|
| `www.example.local` | [www-example.conf](www-example.conf) | `/var/www/html/www-example` |
| `dl.example.local` | [dl-example.conf](dl-example.conf) | `/var/www/html/dl-example` |

| Directive | Role |
|---|---|
| `Listen 80` | The packaged `/etc/httpd/conf/httpd.conf` opens port 80. |
| `<VirtualHost 192.168.56.201:80>` | Groups settings for requests arriving at this IP and port. |
| `ServerAdmin support@example.local` | Sets the administrator's contact address for both sites. |
| `ServerName` | Matches the HTTP hostname. For an unmatched name, Apache uses the first virtual host for that IP and port. Check the order with `sudo httpd -S`. |
| `DocumentRoot` | Maps URL paths to files under the site's directory. Both sites inherit access rules and the `index.html` directory index from the packaged configuration. |
| `ErrorLog` | Writes errors to `error_www_example.log` or `error_dl_example.log` under `/var/log/httpd/`. |
| `CustomLog` | Records requests in combined format in `access_www_example.log` or `access_dl_example.log` under `/var/log/httpd/`. |

## 1. Install httpd and the sites

Use a RHEL 9 compatible host with `192.168.56.201` assigned. Run the server
commands from `webserver/apache/`. Check the listener first.

```bash
ip -br address
sudo ss -ltnp 'sport = :80'
sudo dnf install -y httpd
```

Install the static files and virtual host configuration. The packaged
`httpd.conf` includes `conf.d/*.conf`. Restore the SELinux labels on the
files after installation.

```bash
sudo install -d -m 0755 /var/www/html/www-example /var/www/html/dl-example
sudo install -m 0644 www-example/index.html /var/www/html/www-example/
sudo install -m 0644 dl-example/index.html dl-example/request-flow.svg /var/www/html/dl-example/
sudo install -m 0644 www-example.conf dl-example.conf /etc/httpd/conf.d/
sudo restorecon -Rv /var/www/html/www-example /var/www/html/dl-example /etc/httpd/conf.d/{www-example,dl-example}.conf
sudo httpd -t && sudo httpd -S && sudo systemctl enable --now httpd
sudo systemctl is-active httpd
```

Expect `Syntax OK`, both hostnames under `192.168.56.201:80`, and an `active` service.
For changes on a running service, use `sudo httpd -t && sudo systemctl reload httpd`.

If firewalld is active, allow HTTP from the lab subnet. Replace `internal`
with the zone attached to the lab interface.

```bash
sudo firewall-cmd --get-active-zones
zone=internal
rule='rule family="ipv4" source address="192.168.56.0/24" service name="http" accept'
sudo firewall-cmd --zone="$zone" --add-rich-rule="$rule"
sudo firewall-cmd --permanent --zone="$zone" --add-rich-rule="$rule"
```

## 2. Test the virtual hosts

Run these commands from a client on the lab network. `--resolve` supplies
the IP for the test while curl sends the hostname from the URL.

```bash
curl -fsS --resolve www.example.local:80:192.168.56.201 http://www.example.local/ | grep '<title>'
curl -fsS --resolve dl.example.local:80:192.168.56.201 http://dl.example.local/ | grep '<title>'
curl -I --resolve dl.example.local:80:192.168.56.201 http://dl.example.local/request-flow.svg
curl -I --resolve www.example.local:80:192.168.56.201 http://www.example.local/request-flow.svg
```

Expect a different page title for each name, then **200** on `dl` and
**404** on `www` for the SVG.

The BIND lab maps both names to `192.168.56.200`. To test Apache in a browser,
use `sudoedit /etc/hosts` on the client to map both names to `192.168.56.201`.
Replace any existing entry for these names during the test.

```text
192.168.56.201 www.example.local dl.example.local
```

Open [the main site](http://www.example.local/) and follow its link to
[the download site](http://dl.example.local/).

Check the access logs on the server to confirm which virtual host handled each request.

```bash
sudo tail -n 5 /var/log/httpd/access_{www,dl}_example.log
```

## Troubleshooting

| Symptom | Check |
|---|---|
| Service fails to start | Run `sudo httpd -t`, check port 80 with `sudo ss -ltnp 'sport = :80'`, and read `sudo journalctl -u httpd -n 40`. |
| Both names show the same page | Check `sudo httpd -S` for duplicate names or a missing include. Run the `curl --resolve` tests to verify hostname matching. |
| A file returns 403 or 404 | Check its path, directory access and SELinux labels with `ls -lZ`. Read the selected virtual host's error log. |
| Local requests work and LAN clients time out | Verify routing and the firewall rule on the receiving interface. |

This lab uses plain HTTP. For deployment beyond the lab, use a domain you
control and configure HTTPS for each hostname.
