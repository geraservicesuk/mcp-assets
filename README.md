# Gera MCP Server Assets

400×400 PNG logos for the 19 production `@gera-services/mcp-*` MCP servers, used in directory listings (Cline, Smithery, Awesome MCP, etc.).

Each logo file is named exactly `<mcp-package-slug>.png` — e.g. `mcp-gera-clinic.png` for `@gera-services/mcp-gera-clinic`.

## Raw URLs (directly usable in issues/PRs)

```
https://raw.githubusercontent.com/geraservicesuk/mcp-assets/main/logos/<slug>.png
```

Example: https://raw.githubusercontent.com/geraservicesuk/mcp-assets/main/logos/mcp-gera-clinic.png

## Regenerating

Logos are generated programmatically from the monorepo at `marketing/mcp-submissions/generate-logos.js` (Node + Sharp, text-on-gradient SVG → PNG). Run from the monorepo root:

```bash
NODE_PATH=./node_modules node marketing/mcp-submissions/generate-logos.js
```

Then copy `marketing/mcp-submissions/logos/*.png` into this repo's `logos/` and push.

## Licence

MIT — see LICENCE. Gera product wordmarks remain trademarks of Gera Services Ltd.
