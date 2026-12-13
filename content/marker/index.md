---
title: "Marcadores"
description: "Puntos de interés situados sobre un mapa mediante coordenadas."
tags:
  - onlyworlds
  - marker
aliases:
  - Marker
---

# Marcadores

> [!info] Categoría oficial de OnlyWorlds
> Slug: `marker` · Nombre oficial: **Marker** · 6 campos · 2 enlaces salientes.

Puntos de interés situados sobre un mapa mediante coordenadas.

**Supertipos sugeridos:** `Road`, `River`, `Terrain`, `Zone`

## Campos

### Detalles · `Details`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `map` | enlace único | Map this marker is placed on | [[map/index\|Mapas]] |
| `zone` | enlace único | Zone that is defined by this marker | [[zone/index\|Zonas]] |
| `x` | entero | x coordinate, from bottom left of the map | — |
| `y` | entero | y coordinate, from bottom left of the map | — |
| `z` | entero | z coordinate, in case of depth | — |
| `order` | entero | Sequence position when markers define a polygon or line (0 = first point); without it, markers keep the order they were made in | — |

## Plantilla base

[[marker/plantilla|Abrir la plantilla de Marcadores]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[map/index|Mapas]] · [[zone/index|Zonas]]

<!-- fichas:start -->
## Fichas de esta categoría


<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
