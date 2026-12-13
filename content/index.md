---
title: "Mi Wiki"
description: "Wiki local basada en Quartz y el esquema oficial de OnlyWorlds."
tags:
  - onlyworlds
  - indice
---

# Mi Wiki

Wiki local construida con [Quartz](https://quartz.jzhao.xyz/) y el esquema oficial de [OnlyWorlds](https://onlyworlds.com). Organiza el mundo en sus **22 categorías** canónicas, cada una con su página de referencia y una plantilla base.

> [!info] Esquema oficial
> OnlyWorlds, versión `00.34.01`. Los campos y sus descripciones provienen del esquema público y se verificaron contra el servidor MCP de OnlyWorlds. Cada tipo tiene un `id` UUID, un `name` y un `type`.

## Categorías

| Categoría | Slug | Campos | Enlaces | Plantilla |
| --- | --- | --- | --- | --- |
| [[ability/index\|Habilidades]] | `ability` | 14 | 8 | [[ability/plantilla\|plantilla]] |
| [[collective/index\|Colectivos]] | `collective` | 14 | 8 | [[collective/plantilla\|plantilla]] |
| [[character/index\|Personajes]] | `character` | 33 | 11 | [[character/plantilla\|plantilla]] |
| [[construct/index\|Constructos]] | `construct` | 26 | 20 | [[construct/plantilla\|plantilla]] |
| [[creature/index\|Criaturas]] | `creature` | 18 | 7 | [[creature/plantilla\|plantilla]] |
| [[event/index\|Eventos]] | `event` | 22 | 17 | [[event/plantilla\|plantilla]] |
| [[family/index\|Familias]] | `family` | 12 | 9 | [[family/plantilla\|plantilla]] |
| [[institution/index\|Instituciones]] | `institution` | 10 | 7 | [[institution/plantilla\|plantilla]] |
| [[language/index\|Lenguas]] | `language` | 8 | 3 | [[language/plantilla\|plantilla]] |
| [[law/index\|Leyes]] | `law` | 11 | 8 | [[law/plantilla\|plantilla]] |
| [[location/index\|Lugares]] | `location` | 32 | 23 | [[location/plantilla\|plantilla]] |
| [[map/index\|Mapas]] | `map` | 7 | 2 | [[map/plantilla\|plantilla]] |
| [[marker/index\|Marcadores]] | `marker` | 6 | 2 | [[marker/plantilla\|plantilla]] |
| [[narrative/index\|Narrativas]] | `narrative` | 28 | 23 | [[narrative/plantilla\|plantilla]] |
| [[object/index\|Objetos]] | `object` | 14 | 9 | [[object/plantilla\|plantilla]] |
| [[phenomenon/index\|Fenómenos]] | `phenomenon` | 10 | 6 | [[phenomenon/plantilla\|plantilla]] |
| [[pin/index\|Pines]] | `pin` | 5 | 2 | [[pin/plantilla\|plantilla]] |
| [[relation/index\|Relaciones]] | `relation` | 22 | 18 | [[relation/plantilla\|plantilla]] |
| [[species/index\|Especies]] | `species` | 17 | 8 | [[species/plantilla\|plantilla]] |
| [[title/index\|Títulos]] | `title` | 24 | 18 | [[title/plantilla\|plantilla]] |
| [[trait/index\|Rasgos]] | `trait` | 14 | 2 | [[trait/plantilla\|plantilla]] |
| [[zone/index\|Zonas]] | `zone` | 10 | 5 | [[zone/plantilla\|plantilla]] |

## Cómo trabajar

1. Elige una categoría y abre su **plantilla base**.
2. Copia la plantilla a un archivo nuevo dentro de la carpeta de la categoría.
3. Rellena el frontmatter; los enlaces a otras categorías se escriben como `[[categoria/archivo]]`.
4. Ejecuta `npx quartz build --serve` para previsualizar el sitio.

## Índice rápido

[[ability/index|Habilidades]] · [[collective/index|Colectivos]] · [[character/index|Personajes]] · [[construct/index|Constructos]] · [[creature/index|Criaturas]] · [[event/index|Eventos]] · [[family/index|Familias]] · [[institution/index|Instituciones]] · [[language/index|Lenguas]] · [[law/index|Leyes]] · [[location/index|Lugares]] · [[map/index|Mapas]] · [[marker/index|Marcadores]] · [[narrative/index|Narrativas]] · [[object/index|Objetos]] · [[phenomenon/index|Fenómenos]] · [[pin/index|Pines]] · [[relation/index|Relaciones]] · [[species/index|Especies]] · [[title/index|Títulos]] · [[trait/index|Rasgos]] · [[zone/index|Zonas]]

## Referencia

- [[onlyworlds/index|Esquema OnlyWorlds: las 22 categorías]]
- [Documentación de OnlyWorlds](https://docs.onlyworlds.com)
- [Documentación de Quartz](https://quartz.jzhao.xyz/)
