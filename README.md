# node-vite-spa

Minimal **Vite SPA** (static build).

- `vite build` → static SPA in `dist/`.
- `Procfile`: `web: serve -s dist -l ${PORT:-8080}`.

## Expected on deploy
**Vite SPA → Procfile `serve -s dist` (port 8080) → ✅ static service.** The
Procfile provides the launch process that statically serves the built SPA.
