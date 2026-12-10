# Branding assets

These approved PNGs are included in the offline app cache.

| File | Size | Use |
| --- | --- | --- |
| `logo.png` | 1254 × 1254 px | Transparent full-color master for the home screen and app header |
| `print-logo.png` | 480 × 480 px | Transparent grayscale badge for recipe and cookbook printing |
| `icon-180.png` | 180 × 180 px | Opaque Apple touch icon |
| `icon-192.png` | 192 × 192 px | Opaque manifest icon |
| `icon-512.png` | 512 × 512 px | Opaque large manifest icon |
| `icon-maskable-512.png` | 512 × 512 px | Maskable manifest icon |
| `favicon.ico` | 16, 32, 48, 64 px | Browser tab icon |
| `recipe-placeholder.webp` | 800 × 600 px | Branded fallback for recipes without photos |

The app uses forest green `#263C29`, secondary green `#36583B`, copper
`#B47843`, warm cream `#F8F5EB` and dark brown `#493529`. Branding uses bold Georgia with serif fallbacks. Interface
text uses the system sans-serif stack. The print layout uses white paper
and the dedicated logo.

After replacing any shipped image, bump the service worker cache version in
`sw.js`. See the [branding and content handoff](../docs/CONTENT_HANDOFF.md#branding).
