---
title: "Criaturas"
description: "Seres no racionales o monstruosos, con cuerpo, hábitos, instintos y habilidades propias."
tags:
  - onlyworlds
  - creature
aliases:
  - Creature
---

# Criaturas

> [!info] Categoría oficial de OnlyWorlds
> Slug: `creature` · Nombre oficial: **Creature** · 18 campos · 7 enlaces salientes.

Seres no racionales o monstruosos, con cuerpo, hábitos, instintos y habilidades propias.

**Supertipos sugeridos:** `Alien`, `Animal`, `Monster`, `Entity`

## Campos

### Biología · `Biology`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `appearance` | texto | Visual description of the creature | — |
| `weight` | entero | Approximate or exact weight of the creature, in the world's mass unit (World mass_unit) | — |
| `height` | entero | Approximate height of the creature, in the world's length unit (World length_unit) | — |
| `species` | enlaces múltiples | Species this creature belongs to | [[species/index\|Especies]] |

### Conducta · `Behavior`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `habits` | texto | Typical behaviors, instincts, or recurring actions the creature tends to display | — |
| `demeanor` | texto | The emotional tone or attitude the creature conveys through posture, expression, or aggression | — |
| `traits` | enlaces múltiples | Traits that influence the creature's behavior, capabilities, or appearance | [[trait/index\|Rasgos]] |
| `abilities` | enlaces múltiples | Innate or learned abilities the creature can perform or activate | [[ability/index\|Habilidades]] |
| `languages` | enlaces múltiples | Languages the creature can understand, speak, or otherwise use to communicate | [[language/index\|Lenguas]] |

### Mundo · `World`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `status` | texto | Current situation or classification of the creature | — |
| `birth_date` | entero | The time of the creature's birth, in the world's time unit (World time_basic_unit) | — |
| `location` | enlace único | Specific location where the creature is currently found or most associated with | [[location/index\|Lugares]] |
| `zone` | enlace único | Larger area or region commonly inhabited or currently claimed by the creature | [[zone/index\|Zonas]] |

### TTRPG · `TTRPG`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `challenge_rating` | entero | Difficulty or threat level of the creature in a gameplay context | — |
| `hit_points` | entero | Total health or durability value in combat | — |
| `armor_class` | entero | Defense rating against physical attacks or effects | — |
| `speed` | entero | Typical movement speed, in the world's distance unit (World distance_unit) per round | — |
| `actions` | enlaces múltiples | Combat or tactical abilities the creature can perform or use | [[ability/index\|Habilidades]] |

## Plantilla base

[[creature/plantilla|Abrir la plantilla de Criaturas]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[species/index|Especies]] · [[trait/index|Rasgos]] · [[ability/index|Habilidades]] · [[language/index|Lenguas]] · [[location/index|Lugares]] · [[zone/index|Zonas]]

<!-- fichas:start -->
## Fichas de esta categoría

- [[creature/cazadores-dorados|Cazadores Dorados]] — Pequeños animales blancos y peludos con manchas de oro, llamados «los Demonios». Ronronean y duermen en círculo alrededor de Muko.
- [[creature/criaturas-de-umbra|Criaturas de Umbra]] — Criaturas que crecen dentro de la piedra de Namar-Kor cuando la infección de Umbra se mezcla con las semillas cósmicas de los habitantes. Cazan en los túneles de Nhal-Kor.
- [[creature/muko|Muko]] — Lobo de Cantera colosal, de granito vivo con vetas de cuarzo y oro que conducen calor. Lidera la Manada Rara y duerme a los pies del lecho de Razi.

<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
