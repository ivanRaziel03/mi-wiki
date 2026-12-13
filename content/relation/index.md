---
title: "Relaciones"
description: "Vínculos entre elementos, con intensidad, historia y fechas de inicio y fin."
tags:
  - onlyworlds
  - relation
aliases:
  - Relation
---

# Relaciones

> [!info] Categoría oficial de OnlyWorlds
> Slug: `relation` · Nombre oficial: **Relation** · 22 campos · 18 enlaces salientes.

Vínculos entre elementos, con intensidad, historia y fechas de inicio y fin.

**Supertipos sugeridos:** `Adverserial`, `Beneficial`, `Commercial`, `Informational`, `Institutional`, `International`, `Personal`, `Transactional`

## Campos

### Naturaleza · `Nature`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `background` | texto | History and origin of the relation | — |
| `start_date` | entero | Date when the relation began, in the world's time unit (World time_basic_unit) | — |
| `end_date` | entero | Date when the relation ended if any, in the world's time unit (World time_basic_unit) | — |
| `intensity` | entero | Significance of the relation, on a relative scale of 0 to 100 | — |
| `actor` | enlace único | Primary character defining the relation | [[character/index\|Personajes]] |
| `events` | enlaces múltiples | Events where the relation is involved or relevant | [[event/index\|Eventos]] |

### Elementos implicados · `Involves`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `characters` | enlaces múltiples | Characters relevant to the relation | [[character/index\|Personajes]] |
| `objects` | enlaces múltiples | Objects relevant to the relation | [[object/index\|Objetos]] |
| `locations` | enlaces múltiples | Locations relevant to the relation | [[location/index\|Lugares]] |
| `species` | enlaces múltiples | Species relevant to the relation | [[species/index\|Especies]] |
| `creatures` | enlaces múltiples | Creatures relevant to the relation | [[creature/index\|Criaturas]] |
| `institutions` | enlaces múltiples | Institutions relevant to the relation | [[institution/index\|Instituciones]] |
| `traits` | enlaces múltiples | Traits relevant to the relation | [[trait/index\|Rasgos]] |
| `collectives` | enlaces múltiples | Collectives relevant to the relation | [[collective/index\|Colectivos]] |
| `zones` | enlaces múltiples | Zones relevant to the relation | [[zone/index\|Zonas]] |
| `abilities` | enlaces múltiples | Abilities relevant to the relation | [[ability/index\|Habilidades]] |
| `phenomena` | enlaces múltiples | Phenomena relevant to the relation | [[phenomenon/index\|Fenómenos]] |
| `languages` | enlaces múltiples | Languages relevant to the relation | [[language/index\|Lenguas]] |
| `families` | enlaces múltiples | Families relevant to the relation | [[family/index\|Familias]] |
| `titles` | enlaces múltiples | Titles relevant to the relation | [[title/index\|Títulos]] |
| `constructs` | enlaces múltiples | Concepts, contracts, or principles relevant to the relation | [[construct/index\|Constructos]] |
| `narratives` | enlaces múltiples | Narratives relevant to the relation | [[narrative/index\|Narrativas]] |

## Plantilla base

[[relation/plantilla|Abrir la plantilla de Relaciones]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[character/index|Personajes]] · [[event/index|Eventos]] · [[object/index|Objetos]] · [[location/index|Lugares]] · [[species/index|Especies]] · [[creature/index|Criaturas]] · [[institution/index|Instituciones]] · [[trait/index|Rasgos]] · [[collective/index|Colectivos]] · [[zone/index|Zonas]] · [[ability/index|Habilidades]] · [[phenomenon/index|Fenómenos]] · [[language/index|Lenguas]] · [[family/index|Familias]] · [[title/index|Títulos]] · [[construct/index|Constructos]] · [[narrative/index|Narrativas]]

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
