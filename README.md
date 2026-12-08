# servidores-web

Lab de estudo de servidores web — parte da trilha DevOps.
A ideia: os mesmos cenários clássicos implementados em cada servidor,
lado a lado, pra comparar filosofia e sintaxe.

## Estrutura

| Pasta | Servidor | O que tem |
|---|---|---|
| [`nginx/`](nginx/) | nginx | config base WP + 8 cenários numerados + lab docker de load balancer (porta 8080) |
| [`apache/`](apache/) | Apache httpd | espelho dos mesmos cenários + colinha de tradução nginx↔Apache + lab docker (porta 8081) |

## Cenários cobertos (mesma numeração nas duas pastas)

0. **Base** — WordPress + PHP-FPM, gzip, hardening básico
1. **Reverse proxy** — servidor na frente de um app (headers `X-Forwarded-*`, WebSocket)
2. **SSL/TLS** — HTTPS na mão: redirect 80→443, TLS 1.2/1.3, HSTS
3. **Load balancer** — pool de backends, métodos de balanceamento, health check
4. **Virtual hosts** — vários sites na mesma porta + catch-all seguro
5. **Cache** — cache de respostas do backend, servir stale em erro
6. **Rate limiting** — proteção de login/brute force (e onde cada servidor fica devendo)
7. **Redirects e rewrites** — 301 vs 302, www→apex, rewrites internos
8. **Atrás de CDN** — IP real do visitante com Cloudflare na frente

## Como estudar

1. Ler o arquivo numerado no nginx, depois o equivalente no Apache.
2. Rodar os labs docker de load balancer (um em cada porta, convivem):

```bash
cd nginx  && docker compose up -d   # localhost:8080
cd apache && docker compose up -d   # localhost:8081
for i in $(seq 1 6); do curl -s localhost:8080 | grep Hostname; done
```

3. Validar toda config antes de aplicar: `nginx -t` / `apachectl configtest`.

## Próximos servidores (backlog)

- [ ] Caddy (HTTPS automático, Caddyfile)
- [ ] HAProxy (balanceamento L4/L7 dedicado)
- [ ] Traefik (service discovery em Docker/K8s)
