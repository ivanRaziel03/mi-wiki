---
title: "Objetos"
description: "Cosas materiales: armas, reliquias, herramientas, artefactos y sus efectos."
tags:
  - onlyworlds
  - object
aliases:
  - Object
---

# Objetos

> [!info] Categoría oficial de OnlyWorlds
> Slug: `object` · Nombre oficial: **Object** · 14 campos · 9 enlaces salientes.

Cosas materiales: armas, reliquias, herramientas, artefactos y sus efectos.

**Supertipos sugeridos:** `Component`, `Construction`, `Information`, `Item`, `Machine`, `Resource`, `System`, `Tool`, `Vehicle`

## Campos

### Forma · `Form`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `aesthetics` | texto | Appearance, design, or visual presentation of the object | — |
| `weight` | entero | Approximate or exact mass of the object, in the world's mass unit (World mass_unit) | — |
| `amount` | entero | The number of identical units in this object entry | — |
| `parent_object` | enlace único | Larger object that this one is part of or contained within | [[object/index\|Objetos]] |
| `materials` | enlaces múltiples | The physical matter that constitutes the object | [[construct/index\|Constructos]] |
| `technology` | enlaces múltiples | Mechanisms relating to the object's design or operation | [[construct/index\|Constructos]] |

### Función · `Function`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `utility` | texto | Intended purpose or primary use of the object | — |
| `effects` | enlaces múltiples | Phenomena potentially triggered or emitted on object use | [[phenomenon/index\|Fenómenos]] |
| `abilities` | enlaces múltiples | Abilities that the object grants or enables | [[ability/index\|Habilidades]] |
| `consumes` | enlaces múltiples | What might be used or depleted on object use | [[construct/index\|Constructos]] |

### Mundo · `World`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `origins` | texto | Background or history of the object | — |
| `location` | enlace único | Physical place where the object is currently located or stored | [[location/index\|Lugares]] |
| `language` | enlace único | Required to read, understand, or activate the object | [[language/index\|Lenguas]] |
| `affinities` | enlaces múltiples | Traits that resonate with or enhance the object's use, function, or effects | [[trait/index\|Rasgos]] |

## Plantilla base

[[object/plantilla|Abrir la plantilla de Objetos]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[object/index|Objetos]] · [[construct/index|Constructos]] · [[phenomenon/index|Fenómenos]] · [[ability/index|Habilidades]] · [[location/index|Lugares]] · [[language/index|Lenguas]] · [[trait/index|Rasgos]]

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
