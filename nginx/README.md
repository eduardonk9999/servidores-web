# Lab nginx — exemplos comentados

Cada arquivo é um cenário clássico, isolado e comentado em PT-BR.
Ordem sugerida de estudo: 00 → 08.

| Arquivo | Cenário | Conceitos-chave |
|---|---|---|
| `nginx.conf` | Base: WordPress + PHP-FPM | `worker_processes`, `try_files`, `fastcgi_pass`, gzip, hardening básico |
| `01-reverse-proxy.conf` | nginx na frente de um app | `proxy_pass`, `X-Forwarded-*`, WebSocket upgrade |
| `02-ssl.conf` | HTTPS na mão | `listen 443 ssl`, redirect 80→443, TLS 1.2/1.3, HSTS |
| `03-load-balancer.conf` | Balanceamento entre N backends | `upstream`, `least_conn`/`ip_hash`, `max_fails`, `backup` |
| `04-virtual-hosts.conf` | Vários sites na mesma porta | `server_name`, `default_server`, `return 444` |
| `05-proxy-cache.conf` | Cache de respostas do backend | `proxy_cache_path`, `proxy_cache_key`, `use_stale`, `X-Cache-Status` |
| `06-rate-limiting.conf` | Limite de requisições por IP | `limit_req_zone`, `burst`/`nodelay`, proteção de `wp-login.php` |
| `07-redirects-rewrites.conf` | Redirects e rewrites | `return` vs `rewrite`, 301 vs 302, www→apex, trailing slash |
| `08-cloudflare-real-ip.conf` | nginx atrás de CDN | `set_real_ip_from`, `real_ip_header CF-Connecting-IP` |

## Testando o load balancer de verdade

O `docker-compose.yml` desta pasta sobe o nginx + 3 backends `whoami`
usando o `lb-lab.conf` (versão rodável do exemplo 03):

```bash
docker compose up -d
for i in $(seq 1 6); do curl -s localhost:8080 | grep Hostname; done
# os hostnames alternam entre os 3 containers
docker compose stop app2   # derruba um e observa o pool se virar
docker compose down
```

## Validando sintaxe de qualquer config

```bash
# testa sem derrubar nada (dentro do container ou na máquina)
nginx -t

# recarrega sem downtime depois de editar
nginx -s reload
```

> Os arquivos `01`–`08` são material de estudo: alguns blocos
> (ex.: `proxy_cache_path`, `limit_req_zone`, `set_real_ip_from`)
> vivem no contexto `http {}` — pra usar de verdade, inclua-os
> via `conf.d/` ou copie pro lugar certo do `nginx.conf`.
