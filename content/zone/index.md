---
title: "Zonas"
description: "Áreas con función, forma, principios y fenómenos propios."
tags:
  - onlyworlds
  - zone
aliases:
  - Zone
---

# Zonas

> [!info] Categoría oficial de OnlyWorlds
> Slug: `zone` · Nombre oficial: **Zone** · 10 campos · 5 enlaces salientes.

Áreas con función, forma, principios y fenómenos propios.

**Supertipos sugeridos:** `Line`, `Polygon`

## Campos

### Alcance · `Scope`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `role` | texto | The operational function or intent of the zone | — |
| `shape` | texto | How the zone's markers are joined: polygon (a closed area: the last marker joins the first) or line (an open path, drawn in marker order). Lowercase. Empty, absent, or any other value means the shape is not stated, and a reader draws a polygon | — |
| `start_date` | entero | Date when the zone becomes extant or relevant, in the world's time unit (World time_basic_unit) | — |
| `end_date` | entero | Date when the zone ceases to be meaningful or enforced, in the world's time unit (World time_basic_unit) | — |
| `phenomena` | enlaces múltiples | Phenomena that affect, define, or occur within the zone | [[phenomenon/index\|Fenómenos]] |
| `linked_zones` | enlaces múltiples | Other zones that are associated with the zone | [[zone/index\|Zonas]] |

### Mundo · `World`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `context` | texto | Historical and key knowledge about the zone | — |
| `populations` | enlaces múltiples | Distinct collective groups or communities residing within the zone | [[collective/index\|Colectivos]] |
| `titles` | enlaces múltiples | Titles assigned to represent, manage, or protect the zone | [[title/index\|Títulos]] |
| `principles` | enlaces múltiples | Influential mechanics acted within, upon, or by the zone | [[construct/index\|Constructos]] |

## Plantilla base

[[zone/plantilla|Abrir la plantilla de Zonas]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[phenomenon/index|Fenómenos]] · [[zone/index|Zonas]] · [[collective/index|Colectivos]] · [[title/index|Títulos]] · [[construct/index|Constructos]]





<!-- fichas:start -->
## Fichas de esta categoría

- [[zone/frontera-de-las-bestias-colosales|Frontera de las bestias colosales]] — Zona más peligrosa del Páramo del Olvido, habitada por bestias colosales. Allí se encuentra la hondonada de basalto negro.

<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
