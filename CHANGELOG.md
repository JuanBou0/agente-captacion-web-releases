# Historial de versiones — AgenteCaptacionWeb

## v1.4.0 — Cron 8x Diario, Resiliencia Overpass XML y CI/CD
- Cadencia autónoma ampliada a 8 ejecuciones diarias (`07:00–21:00 UTC`) con `MAX_LEADS_PER_RUN = 6`.
- Manejo seguro de respuestas XML/HTML inesperadas en Overpass API y rescate automático con Nominatim y Serper.
- Validado con 74 tests unitarios y compilación TypeScript estricta antes de empaquetar.

## v1.3.0 — Router Dinámico de IA, Cuotas DST y Resiliencia
- Enrutamiento inteligente por tipo de tarea (asistente determinista en cron; Gemini bajo demanda).
- Caché de IA en D1, reservas atómicas, reinicio DST, *timeouts* de `10 s` y fallback a Cloudflare Workers AI.

## v1.2.0 — Expansión Nacional (España) y CRM de Seguimiento
- Catálogo nacional de zonas, soporte multisectorial, botones de contacto en 1 clic y trazabilidad CRM en D1.

## v1.1.0 — Seguridad, Caché y Cumplimiento RGPD / LSSI-CE
- Protección XSS/CSRF/SSRF, CSP con `nonce`, validación estricta con Zod, cachés 45d/30d, purga 90d y lista de supresión RGPD.

## v1.0.0 — Base Autónoma 24/7
- Primera versión serverless a `0 €/mes` sobre Cloudflare Workers, D1, Gemini Free Tier y alertas en Telegram.
