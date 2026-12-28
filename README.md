# Landing pages HTML

Páginas estáticas en HTML puro (sin Node/Vite). Cada marca vive en su carpeta para publicarse por separado.

**Repo:** https://github.com/Racing-Cargo/html-landings

## Páginas

| Carpeta | Marca |
| --- | --- |
| `rc-supplies/` | RC Supplies — empaque y tarimas de madera |
| `mdf/` | MDF Soluciones Medio Ambientales — reciclaje |

Cada carpeta trae su `index.html`, `favicon.png` y `assets/`.

## Amplify

El `amplify.jsonc` de la raíz evita `npm install` y publica la carpeta raíz de cada app. En cada app de Amplify:

| App | Root directory |
| --- | --- |
| MDF | `mdf` |
| RC Supplies | `rc-supplies` |

## Cómo verlas

Abre el `index.html` de la carpeta en el navegador, o desde esta raíz:

```bash
python3 -m http.server 4317 --bind 127.0.0.1
```

- RC Supplies: `http://127.0.0.1:4317/rc-supplies/`
- MDF: `http://127.0.0.1:4317/mdf/`
