---
title: "Títulos"
description: "Cargos y dignidades con autoridad, requisitos, símbolos y portadores."
tags:
  - onlyworlds
  - title
aliases:
  - Title
---

# Títulos

> [!info] Categoría oficial de OnlyWorlds
> Slug: `title` · Nombre oficial: **Title** · 24 campos · 18 enlaces salientes.

Cargos y dignidades con autoridad, requisitos, símbolos y portadores.

**Supertipos sugeridos:** `Administration`, `Ceremonial`, `Diplomatic`, `Foundership`, `Leadership`, `Ownership`

## Campos

### Mandato · `Mandate`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `authority` | texto | Rights or powers granted by the title | — |
| `eligibility` | texto | Conditions or qualifications for receiving or holding the title | — |
| `grant_date` | entero | Date on which the title was created or first granted, in the world's time unit (World time_basic_unit); a holder's own span is a Relation, not this field | — |
| `revoke_date` | entero | Date on which the title ended or was abolished, in the world's time unit (World time_basic_unit); a holder's own span is a Relation, not this field | — |
| `issuer` | enlace único | Institution that formally created or granted the title | [[institution/index\|Instituciones]] |
| `body` | enlace único | Institution in which the title functions or holds relevance | [[institution/index\|Instituciones]] |
| `superior_title` | enlace único | Another title that has authority over this one | [[title/index\|Títulos]] |
| `holders` | enlaces múltiples | Characters who currently hold or represent the title | [[character/index\|Personajes]] |
| `symbols` | enlaces múltiples | Objects that symbolize or authorize the title | [[object/index\|Objetos]] |

### Mundo · `World`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `status` | texto | Current state or general condition of the title | — |
| `history` | texto | Background information on the title's origin, evolution, or significance | — |
| `characters` | enlaces múltiples | Characters otherwise relevant to the title | [[character/index\|Personajes]] |
| `institutions` | enlaces múltiples | Institutions relevant to the title | [[institution/index\|Instituciones]] |
| `families` | enlaces múltiples | Families relevant to the title | [[family/index\|Familias]] |
| `zones` | enlaces múltiples | Zones relevant to the title | [[zone/index\|Zonas]] |
| `locations` | enlaces múltiples | Locations relevant to the title | [[location/index\|Lugares]] |
| `objects` | enlaces múltiples | Objects otherwise relevant to the title | [[object/index\|Objetos]] |
| `constructs` | enlaces múltiples | Constructs relevant to the title | [[construct/index\|Constructos]] |
| `laws` | enlaces múltiples | Laws relevant to the title | [[law/index\|Leyes]] |
| `collectives` | enlaces múltiples | Collectives relevant to the title | [[collective/index\|Colectivos]] |
| `creatures` | enlaces múltiples | Creatures relevant to the title | [[creature/index\|Criaturas]] |
| `phenomena` | enlaces múltiples | Phenomena relevant to the title | [[phenomenon/index\|Fenómenos]] |
| `species` | enlaces múltiples | Species relevant to the title | [[species/index\|Especies]] |
| `languages` | enlaces múltiples | Languages relevant to the title | [[language/index\|Lenguas]] |

## Plantilla base

[[title/plantilla|Abrir la plantilla de Títulos]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[institution/index|Instituciones]] · [[title/index|Títulos]] · [[character/index|Personajes]] · [[object/index|Objetos]] · [[family/index|Familias]] · [[zone/index|Zonas]] · [[location/index|Lugares]] · [[construct/index|Constructos]] · [[law/index|Leyes]] · [[collective/index|Colectivos]] · [[creature/index|Criaturas]] · [[phenomenon/index|Fenómenos]] · [[species/index|Especies]] · [[language/index|Lenguas]]

<!-- fichas:start -->
## Fichas de esta categoría

- [[title/auditor|Auditor]] — Cargo que firma las operaciones de Praetoria-I con una tasa de éxito esperada. No se sabe si es una persona, un cargo o una institución.
- [[title/cuarta-etapa|Cuarta Etapa]] — Nivel o procedencia de guerreros y mercenarios mencionado dos veces por Korvan. El texto no aclara si es un grado, una región o una organización.
- [[title/el-yunque|El Yunque]] — Apodo del comandante Vesh, por sus hombros anchos y su terquedad. No cede terreno ni aunque el terreno ceda.
- [[title/guardiana-absoluta|Guardiana absoluta]] — Cargo de Razi en el Planeta Inmaculado. Carga el peso de un mundo entero y de las seis esencias que unificó en su pecho.
- [[title/heredero-raziel|Heredero Raziel]] — Título que Korvan concede a Iván el día 360: lleva su nombre, su legado y su historia, y hereda la causa de la Orden.

<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
