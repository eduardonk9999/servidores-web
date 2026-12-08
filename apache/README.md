# Lab Apache (httpd) — exemplos comentados

Espelho da pasta `../nginx`: mesmos cenários, mesma numeração,
pra estudar os dois servidores lado a lado e comparar.

| Arquivo | Cenário | Conceitos-chave |
|---|---|---|
| `httpd.conf` | Base: WordPress + PHP-FPM | MPM event, `AllowOverride`/.htaccess, `SetHandler proxy:fcgi`, `ServerTokens` |
| `01-reverse-proxy.conf` | Apache na frente de um app | `ProxyPass`, `ProxyPassReverse`, `ProxyPreserveHost`, WebSocket |
| `02-ssl.conf` | HTTPS na mão | `SSLEngine`, redirect 80→443, TLS 1.2/1.3, HSTS |
| `03-load-balancer.conf` | Balanceamento entre N backends | `balancer://`, `BalancerMember`, `lbmethod`, balancer-manager |
| `04-virtual-hosts.conf` | Vários sites na mesma porta | `<VirtualHost>`, catch-all PRIMEIRO, `apachectl -S` |
| `05-cache.conf` | Cache de respostas do backend | `mod_cache_disk`, `CacheStaleOnError`, `CacheLock`, `htcacheclean` |
| `06-rate-limiting.conf` | Limites e proteção | `mod_ratelimit` (banda!), mod_evasive, `RequestReadTimeout`, bloqueios WP |
| `07-redirects-rewrites.conf` | Redirects e rewrites | `Redirect` vs `RewriteRule`, flags `[R,L,NC]`, `RewriteCond` |
| `08-cloudflare-real-ip.conf` | Apache atrás de CDN | `mod_remoteip`, `RemoteIPHeader CF-Connecting-IP`, `%a` vs `%h` no log |

## nginx vs Apache — colinha de tradução

| Conceito | nginx | Apache |
|---|---|---|
| Config por diretório | não tem (tudo central) | `.htaccess` (com `AllowOverride`) |
| Worker model | event loop sempre | MPM: event / worker / prefork |
| Permalink WP | `try_files ... /index.php?$args` | `RewriteCond !-f/!-d` + `RewriteRule` |
| PHP-FPM | `fastcgi_pass php:9000` | `SetHandler "proxy:fcgi://php:9000"` |
| Pool de backends | `upstream {}` | `<Proxy "balancer://...">` |
| Peso do backend | `weight=2` | `loadfactor=2` |
| least_conn | `least_conn;` | `ProxySet lbmethod=bybusyness` |
| Backend reserva | `backup` | `status=+H` (hot standby) |
| Site default | `listen 80 default_server` | primeiro `<VirtualHost>` definido |
| Esconder versão | `server_tokens off` | `ServerTokens Prod` + `ServerSignature Off` |
| req/s por IP | `limit_req_zone` (nativo) | mod_evasive / mod_security (terceiros) |
| IP real atrás de CDN | `set_real_ip_from` + `real_ip_header` | `RemoteIPTrustedProxy` + `RemoteIPHeader` |
| Testar config | `nginx -t` | `apachectl configtest` (ou `httpd -t`) |
| Reload sem queda | `nginx -s reload` | `apachectl graceful` |
| Listar vhosts | — | `apachectl -S` |

## Testando o load balancer de verdade

O `docker-compose.yml` desta pasta sobe o Apache + 3 backends `whoami`
usando o `lb-lab.conf` (porta **8081**, pra conviver com o lab nginx na 8080):

```bash
docker compose up -d
for i in $(seq 1 6); do curl -s localhost:8081 | grep Hostname; done
# hostnames alternando entre os 3 containers
curl localhost:8081/balancer-manager   # painel do pool (só existe no Apache)
docker compose stop app2               # derruba um e observa o pool se virar
docker compose down
```

> Os arquivos `01`–`08` são material de estudo: assumem os
> `LoadModule` comentados no topo de cada um. Em Debian/Ubuntu
> os módulos ligam com `a2enmod proxy proxy_http ssl rewrite ...`
> e os sites com `a2ensite`.
