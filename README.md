# AgenteCaptacionWeb — Releases Públicas (Bundle Cloudflare Workers)

Distribución pública oficial de **AgenteCaptacionWeb 24/7** (`v1.4.0`), lista para desplegar en tu propia cuenta gratuita de **Cloudflare Workers + D1 + Gemini**.

> **Código fuente privado:** El código fuente original (`.ts`), tests e historial de desarrollo permanecen en un repositorio privado. Este repositorio distribuye únicamente **bundles compilados/minificados**, migraciones SQL de D1 y plantillas limpias sin ningún dato ni credencial del autor.

---

## Descargar última versión (`v1.4.0`)

- Descarga `agente-captacion-web-v1.4.0-cloudflare-bundle.zip` y `SHA256SUMS.txt` desde la sección [**Releases**](https://github.com/juanmartinbouchard-cloud/agente-captacion-web-releases/releases/latest).
- Contenido del paquete:
  - `dist/worker.min.js` — Worker compilado y minificado listo para Cloudflare (`wrangler deploy`).
  - `migrations/*.sql` — Esquema completo y migraciones de Cloudflare D1.
  - `wrangler.example.toml` — Plantilla limpia de configuración (`database_id` y `PUBLIC_BASE_URL` para completar con los de tu cuenta).
  - `.dev.vars.example` — Plantilla de variables y secretos requeridos.
  - `DEPLOY_GUIDE.md` — Guía paso a paso de despliegue a `0 €/mes`.

## Despliegue rápido

```bash
npx wrangler login
npx wrangler d1 create agente_captacion_db
cp wrangler.example.toml wrangler.toml   # Añade tu database_id y tu URL workers.dev
npx wrangler d1 migrations apply agente_captacion_db --remote
npx wrangler secret put ADMIN_PASSWORD
npx wrangler secret put SESSION_SECRET
npx wrangler secret put GEMINI_API_KEY
npx wrangler secret put TELEGRAM_BOT_TOKEN
npx wrangler secret put TELEGRAM_CHAT_ID
npx wrangler deploy
```

- **Portfolio y arquitectura completa:** [https://juanmartinbouchard-cloud.github.io/](https://juanmartinbouchard-cloud.github.io/)
- **Historial de versiones:** [CHANGELOG.md](CHANGELOG.md)
