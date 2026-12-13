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

<!-- fichas:start -->
## Fichas de esta categoría

- [[relation/dren-y-vesh|Dren y Vesh]] — Lealtad nacida bajo una mina derrumbada: Dren sacó a Vesh del túnel nueve y Vesh lo sigue desde entonces, aunque no comparta la misión ni apruebe los medios.
- [[relation/ivan-y-la-muchacha-del-valle|Iván y la muchacha del valle]] — Vínculo que aparece en los sueños de Iván: una muchacha de cabello dorado, un grito que no llega y un hilo violeta que los une. Su identidad está Por confirmar.
- [[relation/korvan-e-ivan-padre-e-hijo|Korvan e Iván: padre e hijo]] — Relación que pasa de maestro y discípulo a padre e hijo adoptivo. Korvan encuentra a Iván en el Páramo, lo entrena durante 366 días y lo adopta el día 360.
- [[relation/korvan-y-errant|Korvan y Errant]] — Dos guardianes, dos métodos de salvación. Korvan cree que salvar es impedir que alguien muera; Errant cree que salvar es decidir quién merece seguir vivo.

<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
