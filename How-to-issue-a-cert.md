## Challenge types
First, see [Challenge Types](https://letsencrypt.org/docs/challenge-types/) to understand the difference between methods of domain validation over HTTP, DNS or TLS ALPN.

### 1. Single domain:

#### 1) Webroot mode:
If you already have a web server running, you should use webroot mode. You only need write access to the web root folder.

```sh
acme.sh  --issue  -d example.com  -w /home/wwwroot/example.com
```

#### 2) Standalone mode:

If you don't have a web server, maybe you are on a SMTP or FTP server, the 80 port is free. You can use the standalone mode.
acme.sh has a builtin standalone webserver, it can listen at 80 port to issue the cert.

```sh
acme.sh  --issue  -d example.com  --standalone
```
If you are using a non-standard `80` port behind a reverse proxy or load balancer , you can use `--httpport` to specify your port:

```sh
acme.sh  --issue  -d example.com  --standalone --httpport 88
```

When running acme.sh as a non-root user, binding port 80 (or any port below 1024) is not permitted, and the validation fails with `Connection refused`. Grant socat the capability once:

```sh
sudo setcap 'cap_net_bind_service=+ep' "$(command -v socat)"
```


#### 3) Standalone tls alpn mode:

If you don't have a web server,  maybe you are on a smtp or ftp server, the `443` port is free. you can use standalone tls alpn mode.
acme.sh has a builtin standalone tls webserver, it can listen at 443 port to issue the cert.

```sh
acme.sh  --issue  -d example.com  --alpn
```
If you are using a non-standard `443` port behind a reverse proxy or load balancer , you can use `--tlsport` to specify your port:

```sh
acme.sh  --issue  -d example.com  --alpn --tlsport 8443
```

#### 4) DNS API mode:

Yes, if your nameservice provider has an api, we can use the api to automatically add the txt record for you. your cert will be automatically issued and renewed.

Cloudflare api:
```sh
export CF_Token="sdfsdfsdfljlbjkljlkjsdfoiwje"
export CF_Email="xxxx@sss.com"
acme.sh  --issue  -d example.com  --dns dns_cf
```

How to use dns api: https://github.com/acmesh-official/acme.sh/wiki/dnsapi

#### 5) DNS manual mode:

See: https://github.com/acmesh-official/acme.sh/wiki/DNS-manual-mode

#### 6) DNS alias mode:

See: https://github.com/acmesh-official/acme.sh/wiki/DNS-alias-mode

#### 7) DNS persist mode:

If your DNS provider does **not** offer an API but you can edit your zone once, DNS persist mode lets you publish a single long-lived TXT record and renew automatically forever — no per-renewal DNS edits.

```sh
# Step 1: print the TXT record value
acme.sh --make-dns-persist-value -d example.com

# Step 2: add the printed _validation-persist.example.com TXT record at your DNS provider

# Step 3: issue
acme.sh --issue -d example.com --dns-persist
```

See: https://github.com/acmesh-official/acme.sh/wiki/DNS-persist-mode

#### 8) Apache mode:

If your website is running apache server, acme.sh can use apache server to issue cert. And acme.sh will restore your apache conf after the cert is issued,  don't worry.

```sh
acme.sh  --issue  -d example.com  --apache
```

#### 9) Nginx mode:

If your website is running nginx server, acme.sh can use nginx server to issue cert. And acme.sh will restore your nginx conf after the cert is issued,  don't worry.

```sh
acme.sh  --issue  -d example.com  --nginx
```

Sometimes, Nginx conf file can not be found automatically, you can specify one:

```sh
acme.sh  --issue  -d example.com  --nginx /etc/nginx/nginx.conf
```

You can also specify the website conf:

```sh
acme.sh  --issue  -d example.com  --nginx /etc/nginx/conf.d/example.com.conf
```


### 2. Multiple domains, SAN mode

Issue a single cert including multiple domains.  All the domains use the same validation method:

#### 1) Webroot mode:
You must point `example.com` and `www.example.com` to the same web root folder `/home/wwwroot/example.com`
```sh
acme.sh  --issue  -d example.com  -w /home/wwwroot/example.com   -d www.example.com
```

#### 2) Standalone mode:
```sh
acme.sh  --issue  -d example.com  --standalone  -d www.example.com 
```

#### 3) Dns api mode:
Cloudflare API:
```sh
export CF_Token="sdfsdfsdfljlbjkljlkjsdfoiwje"
export CF_Email="xxxx@example.com"
acme.sh  --issue  -d example.com  --dns dns_cf  -d www.example.com
```

#### 4) Dns manual mode:
```sh
acme.sh  --issue  -d example.com  --dns  -d www.example.com
```

### 3. Multiple domains, SAN mode,  Hybrid mode

Issue a single cert including multiple domains.  Each domain uses a different validation method.


```sh
acme.sh  --issue  \
-d aa.com  -w /home/wwwroot/aa.com \
-d bb.com  --dns dns_cf \
-d cc.com  --apache \
-d dd.com  -w /home/wwwroot/dd.com
```

```sh
acme.sh  --issue  \
-d aa.com  --dns dns_dp \
-d bb.com  --dns dns_cf \
-d cc.com  --dns dns_ns 
```
