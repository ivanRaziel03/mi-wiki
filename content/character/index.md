---
title: "Personajes"
description: "Individuos con identidad, cuerpo, historia, motivaciones y relaciones propias."
tags:
  - onlyworlds
  - character
aliases:
  - Character
---

# Personajes

> [!info] Categoría oficial de OnlyWorlds
> Slug: `character` · Nombre oficial: **Character** · 33 campos · 11 enlaces salientes.

Individuos con identidad, cuerpo, historia, motivaciones y relaciones propias.

**Supertipos sugeridos:** `Animal`, `Antagonist`, `Entity`, `God`, `Historical`, `Human`, `Humanoid`, `NPC`, `Protagonist`, `Unidentified`

## Campos

### Constitución · `Constitution`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `physicality` | texto | The character's visible physical features and body attributes | — |
| `mentality` | texto | The character's mindset, emotional tone, and style of thinking | — |
| `height` | entero | The character's approximate or exact height, in the world's length unit (World length_unit) | — |
| `weight` | entero | The character's approximate or exact weight, in the world's mass unit (World mass_unit) | — |
| `species` | enlaces múltiples | Species the character might belong to | [[species/index\|Especies]] |
| `traits` | enlaces múltiples | Traits for notable behavioral, physical, or systemic characteristics | [[trait/index\|Rasgos]] |
| `abilities` | enlaces múltiples | Abilities the character might perform, control, or invoke | [[ability/index\|Habilidades]] |

### Orígenes · `Origins`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `background` | texto | History, upbringing, or formative experiences of the character | — |
| `motivations` | texto | Core desires, goals, or values that drive the character's choices and behavior | — |
| `birth_date` | entero | Moment of birth, in the world's time unit (World time_basic_unit) | — |
| `birthplace` | enlace único | Location where the character was born | [[location/index\|Lugares]] |
| `languages` | enlaces múltiples | Languages the character can understand, speak, or use for communication | [[language/index\|Lenguas]] |

### Mundo · `World`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `reputation` | texto | Brief summary of the character's current condition, role, or predicament | — |
| `location` | enlace único | The character's present physical location | [[location/index\|Lugares]] |
| `objects` | enlaces múltiples | Key objects owned by or symbolically linked to the character | [[object/index\|Objetos]] |
| `institutions` | enlaces múltiples | Institutions the character is affiliated with | [[institution/index\|Instituciones]] |

### Personalidad · `Personality`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `charisma` | entero | Ability to attract, inspire, and influence others | — |
| `coercion` | entero | Capacity to dominate, intimidate, or apply force to shape outcomes | — |
| `competence` | entero | Skill in planning, understanding, and managing complex systems or situations | — |
| `compassion` | entero | Willingness to empathize with and care for others | — |
| `creativity` | entero | Ability to generate novel ideas, perspectives, or solutions | — |
| `courage` | entero | Readiness to face danger, risk, or adversity | — |

### Social · `Social`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `family` | enlaces múltiples | Families the character belongs to by blood or adoption | [[family/index\|Familias]] |
| `friends` | enlaces múltiples | Characters the character considers close allies or companions | [[character/index\|Personajes]] |
| `rivals` | enlaces múltiples | Characters the character is in active opposition or competition with | [[character/index\|Personajes]] |

### TTRPG · `TTRPG`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `level` | entero | Progression rank of the character in a game system | — |
| `hit_points` | entero | Total health available to the character | — |
| `STR` | entero | Physical force and carrying capacity | — |
| `DEX` | entero | Agility, coordination, and reflexes | — |
| `CON` | entero | Endurance and resistance to strain | — |
| `INT` | entero | Reasoning, memory, and learning | — |
| `WIS` | entero | Intuition, awareness, and judgment | — |
| `CHA` | entero | Persuasiveness and personal magnetism | — |

## Plantilla base

[[character/plantilla|Abrir la plantilla de Personajes]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[species/index|Especies]] · [[trait/index|Rasgos]] · [[ability/index|Habilidades]] · [[location/index|Lugares]] · [[language/index|Lenguas]] · [[object/index|Objetos]] · [[institution/index|Instituciones]] · [[family/index|Familias]] · [[character/index|Personajes]]

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
