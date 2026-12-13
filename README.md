# Mi Wiki

Wiki local construida con [Quartz 5](https://quartz.jzhao.xyz/) y el
[esquema oficial de OnlyWorlds](https://onlyworlds.com). Organiza el contenido
en las **22 categorías** canónicas de OnlyWorlds, cada una con su página de
referencia y una plantilla base.

## Estructura

```
content/
├── index.md              # portada e índice conectado
├── onlyworlds/
│   └── index.md          # las 22 categorías en una tabla
├── ability/
│   ├── index.md          # campos oficiales del tipo
│   └── plantilla.md      # plantilla base
├── character/
│   ├── index.md
│   └── plantilla.md
...                       # una carpeta por categoría (22 en total)
```

Cada carpeta usa el slug canónico de OnlyWorlds (`character`, `location`,
`object`…) y contiene:

- `index.md`: qué representa la categoría, sus campos agrupados y enlaces a
  las categorías con las que se conecta.
- `plantilla.md`: plantilla de frontmatter con todos los campos del tipo.

## Desarrollo

Requiere Node.js 22.22 o superior.

```bash
npm install
npx quartz build --serve   # http://localhost:8080
```

## Publicación

El sitio se publica en GitHub Pages mediante
`.github/workflows/deploy.yml` en cada push a `main`:

<https://ivanraziel03.github.io/mi-wiki/>

## Créditos

- [Quartz](https://github.com/jackyzha0/quartz) — MIT.
- [OnlyWorlds](https://onlyworlds.com) — esquema de elementos y datos.
