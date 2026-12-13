---
title: "Narrativas"
description: "Relatos, mitos, crónicas e historias con las que el mundo se cuenta a sí mismo."
tags:
  - onlyworlds
  - narrative
aliases:
  - Narrative
---

# Narrativas

> [!info] Categoría oficial de OnlyWorlds
> Slug: `narrative` · Nombre oficial: **Narrative** · 28 campos · 23 enlaces salientes.

Relatos, mitos, crónicas e historias con las que el mundo se cuenta a sí mismo.

**Supertipos sugeridos:** `Record`, `Chapter`, `Scene`, `Act`

## Campos

### Contexto · `Context`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `story` | texto | Content of the narrative, as told or remembered | — |
| `consequences` | texto | Outcomes or legacy of the narrative | — |
| `start_date` | entero | Date when the narrative is first told or recorded, in the world's time unit (World time_basic_unit); the span it recounts lives on its events | — |
| `end_date` | entero | Date when the narrative stops being told, in the world's time unit (World time_basic_unit); empty while it is still told | — |
| `order` | entero | Position of this narrative within a parent narrative's sequence | — |
| `parent_narrative` | enlace único | Larger narrative that this narrative takes place in | [[narrative/index\|Narrativas]] |
| `protagonist` | enlace único | Primary character of the narrative | [[character/index\|Personajes]] |
| `antagonist` | enlace único | Opposing character of the narrative | [[character/index\|Personajes]] |
| `narrator` | enlace único | Character credited with telling or recording the narrative | [[character/index\|Personajes]] |
| `conservator` | enlace único | Institution that preserves or curates the narrative | [[institution/index\|Instituciones]] |

### Elementos implicados · `Involves`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `events` | enlaces múltiples | Events relevant to the narrative | [[event/index\|Eventos]] |
| `characters` | enlaces múltiples | Characters relevant to the narrative | [[character/index\|Personajes]] |
| `objects` | enlaces múltiples | Objects relevant to the narrative | [[object/index\|Objetos]] |
| `locations` | enlaces múltiples | Locations relevant to the narrative | [[location/index\|Lugares]] |
| `species` | enlaces múltiples | Species relevant to the narrative | [[species/index\|Especies]] |
| `creatures` | enlaces múltiples | Creatures relevant to the narrative | [[creature/index\|Criaturas]] |
| `institutions` | enlaces múltiples | Institutions relevant to the narrative | [[institution/index\|Instituciones]] |
| `traits` | enlaces múltiples | Traits relevant to the narrative | [[trait/index\|Rasgos]] |
| `collectives` | enlaces múltiples | Groups relevant to the narrative | [[collective/index\|Colectivos]] |
| `zones` | enlaces múltiples | Zones relevant to the narrative | [[zone/index\|Zonas]] |
| `abilities` | enlaces múltiples | Abilities relevant to the narrative | [[ability/index\|Habilidades]] |
| `phenomena` | enlaces múltiples | Phenomena relevant to the narrative | [[phenomenon/index\|Fenómenos]] |
| `languages` | enlaces múltiples | Languages relevant to the narrative | [[language/index\|Lenguas]] |
| `families` | enlaces múltiples | Families relevant to the narrative | [[family/index\|Familias]] |
| `relations` | enlaces múltiples | Relationships relevant to the narrative | [[relation/index\|Relaciones]] |
| `titles` | enlaces múltiples | Titles relevant to the narrative | [[title/index\|Títulos]] |
| `constructs` | enlaces múltiples | Constructs relevant to the narrative | [[construct/index\|Constructos]] |
| `laws` | enlaces múltiples | Laws relevant to the narrative | [[law/index\|Leyes]] |

## Plantilla base

[[narrative/plantilla|Abrir la plantilla de Narrativas]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[narrative/index|Narrativas]] · [[character/index|Personajes]] · [[institution/index|Instituciones]] · [[event/index|Eventos]] · [[object/index|Objetos]] · [[location/index|Lugares]] · [[species/index|Especies]] · [[creature/index|Criaturas]] · [[trait/index|Rasgos]] · [[collective/index|Colectivos]] · [[zone/index|Zonas]] · [[ability/index|Habilidades]] · [[phenomenon/index|Fenómenos]] · [[language/index|Lenguas]] · [[family/index|Familias]] · [[relation/index|Relaciones]] · [[title/index|Títulos]] · [[construct/index|Constructos]] · [[law/index|Leyes]]

<!-- fichas:start -->
## Fichas de esta categoría

- [[narrative/ano-primero|Año Primero]] — Primer libro de la novela Soledad y tormenta: el heredero Raziel. Narra los 366 días de Iván en el Páramo del Olvido, desde su despertar sin memoria hasta su adopción y partida.
- [[narrative/el-arco-de-korvan|El Arco de Korvan]] — Obra independiente de Luces del Destino: el último año de Korvan en el Páramo, la emboscada de la garganta de Vael y la muerte del maestro ante su heredero.
- [[narrative/korvan-y-errant|Korvan y Errant]] — Fragmento de tres capítulos (39–41) sobre la purificación de Namar-Kor: Korvan y Errant, dos guardianes con dos métodos incompatibles de salvación.
- [[narrative/la-tormenta-y-el-que-lleva-cadenas|La tormenta y el que lleva cadenas]] — Profecía contenida en la Pluma de la Síntesis: «Cuando la tormenta despierte, buscará al que lleva cadenas». Su cumplimiento queda fuera de Año Primero.

<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
