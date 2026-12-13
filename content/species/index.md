---
title: "Especies"
description: "Linajes biológicos o mágicos con rasgos, adaptaciones y conducta compartidos."
tags:
  - onlyworlds
  - species
aliases:
  - Species
---

# Especies

> [!info] Categoría oficial de OnlyWorlds
> Slug: `species` · Nombre oficial: **Species** · 17 campos · 8 enlaces salientes.

Linajes biológicos o mágicos con rasgos, adaptaciones y conducta compartidos.

**Supertipos sugeridos:** `Class`, `Fauna`, `Flora`, `Genus`, `Order`, `Race`

## Campos

### Biología · `Biology`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `appearance` | texto | Typical physical or form features of the species | — |
| `life_span` | entero | Average or typical life expectancy of an individual, in the world's time unit (World time_basic_unit) | — |
| `weight` | entero | Average or typical adult weight, in the world's mass unit (World mass_unit) | — |
| `nourishment` | enlaces múltiples | Other species consumed as food sources | [[species/index\|Especies]] |
| `reproduction` | enlaces múltiples | Reproductive method(s) of the species | [[construct/index\|Constructos]] |
| `adaptations` | enlaces múltiples | Special physiological or evolutionary abilities | [[ability/index\|Habilidades]] |

### Psicología · `Psychology`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `instincts` | texto | Innate behavioral drives and survival tendencies | — |
| `sociality` | texto | Typical patterns of social behavior | — |
| `temperament` | texto | Overall behavioral disposition | — |
| `communication` | texto | Typical methods and approaches of interaction | — |
| `aggression` | entero | General aggressiveness level, on relative scale of 0 to 100 | — |
| `traits` | enlaces múltiples | Behavioral patterns associated with the species | [[trait/index\|Rasgos]] |

### Mundo · `World`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `role` | texto | The species' ecological or cultural function in the world | — |
| `parent_species` | enlace único | Species that the species is considered a subspecies of | [[species/index\|Especies]] |
| `locations` | enlaces múltiples | Locations associated with the species or its habitat | [[location/index\|Lugares]] |
| `zones` | enlaces múltiples | Zones associated with the species or its habitat | [[zone/index\|Zonas]] |
| `affinities` | enlaces múltiples | Phenomena associated with the species or its behavior | [[phenomenon/index\|Fenómenos]] |

## Plantilla base

[[species/plantilla|Abrir la plantilla de Especies]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[species/index|Especies]] · [[construct/index|Constructos]] · [[ability/index|Habilidades]] · [[trait/index|Rasgos]] · [[location/index|Lugares]] · [[zone/index|Zonas]] · [[phenomenon/index|Fenómenos]]





<!-- fichas:start -->
## Fichas de esta categoría

- [[species/bestia-de-basalto|Bestia de basalto]] — Criatura de tres metros cubierta de placas óseas, con mandíbulas capaces de triturar acero. Habita la hondonada de basalto negro.
- [[species/ciervo-de-las-cenizas|Ciervo de las cenizas]] — Bestia de cuatro cuernos, del tamaño de un perro grande, que se mueve entre las grietas del Páramo. Primera presa mayor de Iván.

<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
