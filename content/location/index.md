---
title: "Lugares"
description: "Regiones, ciudades, edificios y espacios con forma, función, gobierno y economía."
tags:
  - onlyworlds
  - location
aliases:
  - Location
---

# Lugares

> [!info] Categoría oficial de OnlyWorlds
> Slug: `location` · Nombre oficial: **Location** · 32 campos · 23 enlaces salientes.

Regiones, ciudades, edificios y espacios con forma, función, gobierno y economía.

**Supertipos sugeridos:** `Anomalous`, `Biome`, `Building`, `Celestial`, `Commercial`, `Cultural`, `Defensive`, `Generative`, `Geographical`, `Industrial`, `Natural`, `Political`, `Protective`, `Settlement`

## Campos

### Entorno · `Setting`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `form` | texto | Visual and environmental aspects of the location | — |
| `function` | texto | Main use, role, or purpose of the location within the world | — |
| `founding_date` | entero | Date on which the location was founded, established, or designated | — |
| `parent_location` | enlace único | Wider location that this location is part of | [[location/index\|Lugares]] |
| `vehicle` | enlace único | The Object this place is the inside of: a ship, a train, an airship, a walking city, a station that moves. Set it when the place moves with the thing; a place inside another place uses parent_location instead | [[object/index\|Objetos]] |
| `populations` | enlaces múltiples | Distinct collective groups or communities residing within the location | [[collective/index\|Colectivos]] |

### Política · `Politics`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `political_climate` | texto | Political structure, stability, and dynamics of the location | — |
| `primary_power` | enlace único | Institution that has the highest degree of political control over the location | [[institution/index\|Instituciones]] |
| `governing_title` | enlace único | Governing figure assigned by the location's primary power | [[title/index\|Títulos]] |
| `secondary_powers` | enlaces múltiples | Institutions with significant political control | [[institution/index\|Instituciones]] |
| `zone` | enlace único | Zone of interest that is associated with the location | [[zone/index\|Zonas]] |
| `rival` | enlace único | Location with an active, traditional, or historical rivalry with this one | [[location/index\|Lugares]] |
| `partner` | enlace único | Location with active, cooperative, or historical ties to this one | [[location/index\|Lugares]] |

### Mundo · `World`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `customs` | texto | Cultural practices, habits, or festivals | — |
| `founders` | enlaces múltiples | Individual(s) who founded or named the location | [[character/index\|Personajes]] |
| `cults` | enlaces múltiples | Significant religious constructs practiced or recognized at the location | [[construct/index\|Constructos]] |
| `delicacies` | enlaces múltiples | Organisms or other species locally consumed or celebrated as specialty foods | [[species/index\|Especies]] |

### Producción · `Production`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `extraction_methods` | enlaces múltiples | Techniques or strategies used to gather natural resources | [[construct/index\|Constructos]] |
| `extraction_goods` | enlaces múltiples | Products and materials that are gathered or obtained | [[construct/index\|Constructos]] |
| `industry_methods` | enlaces múltiples | Techniques or workflows used to refine or manufacture goods | [[construct/index\|Constructos]] |
| `industry_goods` | enlaces múltiples | Products and materials that are refined or manufactured | [[construct/index\|Constructos]] |

### Comercio · `Commerce`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `infrastructure` | texto | Roads, ports, and other physical systems that enable the movement of goods and people | — |
| `extraction_markets` | enlaces múltiples | Locations that receive extracted goods through trade, interchange, or seizure | [[location/index\|Lugares]] |
| `industry_markets` | enlaces múltiples | Locations that receive industrial goods through trade, interchange, or seizure | [[location/index\|Lugares]] |
| `currencies` | enlaces múltiples | Trade media recognized or circulated at the location | [[construct/index\|Constructos]] |

### Construcción · `Construction`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `architecture` | texto | Look, form, and materials used in the built environment and location design | — |
| `buildings` | enlaces múltiples | Notable structural objects at the location | [[object/index\|Objetos]] |
| `building_methods` | enlaces múltiples | Techniques or systems used to construct structures at the location | [[construct/index\|Constructos]] |

### Defensa · `Defense`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `defensibility` | texto | Qualities of natural, constructed, and implemented defenses at the location | — |
| `elevation` | entero | Height or elevation of the location relative to surrounding terrain, in the world's distance unit (World distance_unit) | — |
| `fighters` | enlaces múltiples | Military units or forces responsible for defending the location | [[construct/index\|Constructos]] |
| `defensive_objects` | enlaces múltiples | Objects or installations for defending the location | [[object/index\|Objetos]] |

## Plantilla base

[[location/plantilla|Abrir la plantilla de Lugares]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[location/index|Lugares]] · [[object/index|Objetos]] · [[collective/index|Colectivos]] · [[institution/index|Instituciones]] · [[title/index|Títulos]] · [[zone/index|Zonas]] · [[character/index|Personajes]] · [[construct/index|Constructos]] · [[species/index|Especies]]

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
