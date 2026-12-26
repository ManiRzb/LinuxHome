# Web servers

A web server accepts HTTP requests and returns responses. It can read a
static file from disk, pass a request to an application, or redirect the
browser to another URL. **Virtual hosting** lets one server handle several
websites on the same IP address.

## Choose a web server lab

Both labs serve the same hostnames on RHEL 9 compatible hosts. Point both
names to the address of the server you want to test.

| Guide | Package and service | Lab address | Virtual host configuration |
|---|---|---|---|
| [Nginx](nginx/README.md) | `nginx` | `192.168.56.200:80` | `server` blocks under `/etc/nginx/conf.d/` |
| [Apache HTTP Server](apache/README.md) | `httpd` | `192.168.56.201:80` | One `<VirtualHost>` per file under `/etc/httpd/conf.d/` |

| Open in the lab | What you should see | Nginx page | Apache page |
|---|---|---|---|
| [www.example.local](http://www.example.local/) | A walkthrough of how the browser reaches the page | [Main site](nginx/www-example/index.html) | [Main site](apache/www-example/index.html) |
| [dl.example.local](http://dl.example.local/) | A downloadable diagram of the HTTP request flow | [Download site](nginx/dl-example/index.html) | [Download site](apache/dl-example/index.html) |

![The browser resolves a hostname to 192.168.56.200 and requests a page. Nginx uses the HTTP Host header to choose the www or dl site.](nginx/dl-example/request-flow.svg)

## Follow a request

1. **Find the address.** The client resolves the hostname using DNS or a
   local hosts file. The [BIND lab](../bind-dns/authoritative/README.md)
   maps both names to the Nginx address. For Apache, use the temporary
   hosts entry in the [Apache guide](apache/README.md#2-test-the-virtual-hosts).
2. **Connect.** The browser opens a connection to the server. HTTP normally
   uses TCP port 80. HTTPS typically uses port 443 and protects traffic with TLS.
3. **Select the website.** For HTTP/1.1, the browser sends a request such
   as `GET / HTTP/1.1` with `Host: dl.example.local`. The server uses the
   hostname to select the site and the path to find the resource.
4. **Read the response.** The status code tells the browser what happened.
   Headers describe the content. The body carries the HTML, image or file.

## Try it without DNS

Set `web_ip` to the lab address from the table. Both requests use the same path.

```bash
web_ip=192.168.56.201  # Apache. Use 192.168.56.200 for Nginx.
curl -I --resolve "dl.example.local:80:$web_ip" http://dl.example.local/request-flow.svg
curl -I --resolve "www.example.local:80:$web_ip" http://www.example.local/request-flow.svg
```

Expect **200 OK** on `dl` and **404 Not Found** on `www`. The file exists
only in the download site's document root.
