# Apache httpd · Virtual hosts and HTTP Basic authentication

[Scenario 1 · Serve two sites](#scenario-1--serve-two-sites) ·
[Scenario 2 · Protect one page](#scenario-2--protect-one-page)

## Scenario 1 · Serve two sites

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
sudo dnf install -y httpd httpd-tools
```

Install the public pages and virtual host configuration. The `www` configuration
already includes the authentication rules. Create the password file before
installing `service.html` in scenario 2. The packaged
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

## Scenario 2 · Protect one page

The public home page links to `/service.html`. Apache asks for credentials
only when a client requests that file on `www.example.local`. The download
site stays public.

**Use disposable lab passwords on HTTP.** Basic authentication sends the
username and password in Base64, which provides no encryption. Use HTTPS
before sending real credentials.

### How the browser signs in

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Apache httpd
    participant F as /etc/httpd/db-user
    B->>A: GET /service.html
    A-->>B: 401 Unauthorized + WWW-Authenticate Basic
    Note over B: Prompt for credentials in Restricted Area
    B->>A: GET /service.html + Authorization Basic
    A->>F: Look up username
    F-->>A: Stored password hash for the user
    Note over A: Verify the password against the stored hash
    alt Valid credentials
        A-->>B: 200 OK + service.html
    else Invalid credentials
        A-->>B: 401 Unauthorized + new challenge
    end
```

The first `401` is the normal login challenge. The browser retries with an
`Authorization` header and can reuse those credentials for later requests.
Apache checks each protected request. The browser supplies the prompt.

### Read the authentication rules

This block is inside the `www.example.local` virtual host in
[www-example.conf](www-example.conf).

```apache
    <Files "service.html">
        AuthType Basic
        AuthName "Restricted Area"
        AuthUserFile "/etc/httpd/db-user"
        Require valid-user
    </Files>
```

| Directive | Role |
|---|---|
| `<Files "service.html">` | Applies the enclosed rules to files named `service.html` in this virtual host. |
| `AuthType Basic` | Selects HTTP Basic authentication through `mod_auth_basic`. |
| `AuthName "Restricted Area"` | Names the authentication realm in the challenge. |
| `AuthUserFile` | Points `mod_authn_file` to the password hashes outside the web root. |
| `Require valid-user` | Allows any authenticated account in the file. Both `admin` and `mani` have equal access. |

### Why use Files instead of Directory?

Apache maps the URL `/service.html` to the file
`/var/www/html/www-example/service.html` using `DocumentRoot`.
The directory is `/var/www/html/www-example` and the filename is `service.html`.

- **`<Directory "/var/www/html/www-example">`** selects a filesystem directory
  and its subdirectories. Putting the login rules there would also protect
  the home page and every other file in that tree.
- **`<Files "service.html">`** selects by filename. This lets visitors open
  the home page and follow its link to the protected page. The same rule
  also matches a file named `service.html` in a subdirectory.

What happens with `<Directory "/var/www/html/www-example/service.html">`?
In a local Apache 2.4.72 test, that exact path triggered a login prompt for
`/service.html` and left `/docs/service.html` public. Apache documents
`<Directory>` for directory paths. Use `<Files>` to express a filename
match directly and check whether the same name occurs in subdirectories.

These results came from requests without credentials on `www.example.local`.
The test added two example files under `docs/`.

| Request | `<Files "service.html">` | `<Directory>` with site root | `<Directory>` with full file path |
|---|---|---|---|
| `/` → `index.html` | 200 | 401 | 200 |
| `/service.html` | 401 | 401 | 401 |
| `/docs/guide.html` | 200 | 401 | 200 |
| `/docs/service.html` | 401 | 401 | 200 |

For a whole private folder, use a directory block such as
`<Directory "/var/www/html/www-example/private">` and put the four
authentication directives inside it. That protects everything under
`/private/` while leaving the home page public.

[Apache configuration sections](https://httpd.apache.org/docs/2.4/sections.html)

### Create the accounts and publish the page

Run on the server from `webserver/apache/`. The `httpd-tools` package provides
`htpasswd`. Each command prompts twice for a password. Use `-c` **only when
creating the file**. It overwrites an existing file and removes its accounts.
If the file already exists, omit `-c` for `admin` too.

```bash
sudo htpasswd -c /etc/httpd/db-user admin
sudo htpasswd /etc/httpd/db-user mani
sudo chown root:apache /etc/httpd/db-user
sudo chmod 0640 /etc/httpd/db-user
sudo restorecon -v /etc/httpd/db-user
sudo -u apache test -r /etc/httpd/db-user
```

After the read check succeeds, install the page. If you already deployed
the public sites, reinstall the updated `www` configuration and home page.

```bash
sudo install -m 0644 www-example.conf /etc/httpd/conf.d/
sudo install -m 0644 www-example/index.html www-example/service.html /var/www/html/www-example/
sudo restorecon -v /etc/httpd/conf.d/www-example.conf /var/www/html/www-example/{index,service}.html
sudo httpd -t && sudo systemctl reload httpd
```

### Test the challenge and both accounts

From a client, check the response headers without credentials. Expect
`401 Unauthorized` and `WWW-Authenticate: Basic realm="Restricted Area"`.

```bash
curl -i --resolve www.example.local:80:192.168.56.201 http://www.example.local/service.html
```

Run each command separately. Curl prompts for the password. Expect
`200 OK` and the Restricted Area page for each account. Repeat with an
incorrect password to confirm `401`.

```bash
curl -i --resolve www.example.local:80:192.168.56.201 -u admin http://www.example.local/service.html
curl -i --resolve www.example.local:80:192.168.56.201 -u mani http://www.example.local/service.html
```

With the hosts entry from scenario 1, open the [service page](http://www.example.local/service.html).
To test the prompt again, use a fresh private browser session.

## Troubleshooting

| Symptom | Check |
|---|---|
| Service fails to start | Run `sudo httpd -t`, check port 80 with `sudo ss -ltnp 'sport = :80'`, and read `sudo journalctl -u httpd -n 40`. |
| Both names show the same page | Check `sudo httpd -S` for duplicate names or a missing include. Run the `curl --resolve` tests to verify hostname matching. |
| Login keeps returning 401 | Verify the account with `sudo htpasswd -v /etc/httpd/db-user admin` and check the error log. |
| Login returns 500 | Check `sudo tail -n 20 /var/log/httpd/error_www_example.log` for password file access errors. Check ownership and SELinux labels with `ls -lZ /etc/httpd/db-user`. |
| A file returns 403 or 404 | Check its path, directory access and SELinux labels with `ls -lZ`. Read the selected virtual host's error log. |
| Local requests work and LAN clients time out | Verify routing and the firewall rule on the receiving interface. |

This lab uses plain HTTP. For deployment beyond the lab, use a domain you
control and configure HTTPS for each hostname.
