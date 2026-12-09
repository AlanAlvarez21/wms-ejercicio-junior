# WMS — Ejercicio técnico

Lee primero [`SEMANA-1.md`](SEMANA-1.md).

## Levantar el proyecto

Requisito: Docker.

```bash
docker compose up
```

Abre http://localhost:3000.

Para correr comandos dentro del contenedor:

```bash
docker compose exec web bin/rails console
docker compose exec web bin/rubocop
```
