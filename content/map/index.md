---
title: "Mapas"
description: "Representaciones cartográficas del mundo, organizadas en capas y jerarquías."
tags:
  - onlyworlds
  - map
aliases:
  - Map
---

# Mapas

> [!info] Categoría oficial de OnlyWorlds
> Slug: `map` · Nombre oficial: **Map** · 7 campos · 2 enlaces salientes.

Representaciones cartográficas del mundo, organizadas en capas y jerarquías.

## Campos

### Detalles · `Details`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `background_color` | texto | Color of the space around the map when zoomed out | — |
| `hierarchy` | entero | Orders the maps that stand side by side (floors, decks, layers): the maps with the same parent_map; without one, the maps of the same location; without either, the maps of the world itself. Lower is deeper or earlier. Nesting is said by parent_map and location, not by this number | — |
| `width` | entero | In pixels | — |
| `height` | entero | In pixels | — |
| `depth` | entero | In pixels | — |
| `parent_map` | enlace único | Map within which this map is contained | [[map/index\|Mapas]] |
| `location` | enlace único | Location element that this map represents | [[location/index\|Lugares]] |

## Plantilla base

[[map/plantilla|Abrir la plantilla de Mapas]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[map/index|Mapas]] · [[location/index|Lugares]]

<!-- fichas:start -->
## Fichas de esta categoría


<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
