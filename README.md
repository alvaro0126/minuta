# Minuta · recorrido de la app

Página estática que muestra el flujo de Minuta, el MVP de iPhone para facturar llamadas
de clientes (abogados y consultores). Son maquetas fieles en HTML/CSS de la app en SwiftUI,
no capturas de pantalla. Diseñada para desplegarse en `montelva.ai/minuta`.

## Estructura

```
.
├── index.html        Recorrido en español (página por defecto)
├── en/index.html     Misma página en inglés
├── _headers          Headers de seguridad y caché (Cloudflare Pages)
├── wrangler.jsonc    Configuración de Cloudflare Pages (project: minuta)
└── README.md
```

El sitio es 100% estático y autocontenido: todo el CSS y los íconos SVG van embebidos en cada
HTML. No requiere build, ni Node, ni servidor.

## Probarlo localmente

```bash
python3 -m http.server 8000
# Español: http://localhost:8000
# Inglés:  http://localhost:8000/en/
```

## Despliegue: Cloudflare Pages (mismo enfoque que `itmasters26`)

Como `montelva.ai` ya está en Cloudflare, esta es la ruta más limpia. Cloudflare Pages sirve
estáticos, conecta a GitHub y redespliega en cada push a `main`.

### Paso 1 · Crear el proyecto en Cloudflare Pages (una sola vez)

1. [Cloudflare Dashboard](https://dash.cloudflare.com) → Workers & Pages → **Create application**
   → **Pages** → **Connect to Git**.
2. Selecciona el repo `minuta`.
3. **Project name:** `minuta`
4. **Production branch:** `main`
5. **Framework preset:** None
6. **Build command:** _vacío_
7. **Build output directory:** `/` (raíz)
8. **Save and Deploy**.

Tras el primer deploy te dan una URL tipo `https://minuta.pages.dev`. Verifica que funcione.

### Paso 2 · Conectar la ruta de montelva.ai

**Opción A · Subdominio (recomendado):** en el proyecto Pages → **Custom domains**
→ **Set up a custom domain** → `minuta.montelva.ai`. Cloudflare crea el CNAME y el TLS solo.

**Opción B · Subpath `/minuta` (requiere Worker):** si quieres la URL final `montelva.ai/minuta`,
crea un Worker que haga proxy a `https://minuta.pages.dev`, igual que en `itmasters26`, y
asígnalo a la ruta `montelva.ai/minuta*` en **Workers Routes**.

## Actualizar el contenido

El contenido vive en `index.html` (español) y `en/index.html` (inglés). Cada push a `main`
redespliega automáticamente. Las páginas se generan desde el repo de la app en
`minuta-ios/docs/flow/`; si cambian allí, se copian aquí y se hace commit.
