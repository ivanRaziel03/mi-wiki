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

<!-- fichas:start -->
## Fichas de esta categoría

- [[location/campamento-del-paramo|Campamento del Páramo]] — Asentamiento improvisado de Korvan en el Páramo: choza de madera y basalto, fogata, piedra plana y un asiento vacío frente a la tercera escudilla.
- [[location/cantera-de-praetoria-i|Cantera de Praetoria-I]] — Cantera de basalto a veinte kilómetros de la garganta de Vael. Dren y Vesh prueban allí sus técnicas: catorce cortes y una maza de asedio.
- [[location/coliseo-clandestino-de-kester-vireo|Coliseo clandestino de Kester-Vireo]] — Fosa de combate delimitada por barrotes de hierro, rodeada de gradas y apostadores. Iván vence allí tres combates sin usar las cadenas.
- [[location/cueva-del-cenit|Cueva del Cenit]] — Refugio de piedra en las cumbres volcánicas del Planeta Inmaculado. Es el lecho de Razi, guardado por Muko y los Cazadores Dorados, y el lugar donde ella despierta gritando el nombre de Iván.
- [[location/desfiladero-del-paramo|Desfiladero del Páramo]] — Garganta de basalto que protege el claro del campamento. En sus paredes se entrenan el Estilo Equilibrado y la Palma del Vacío; al sur se alza la torre de observación.
- [[location/desierto-de-sombras|Desierto de Sombras]] — Valle de piedra negra rodeado de muros naturales. De noche la energía Umbra se filtra por las grietas y las sombras parecen moverse solas. Allí se prepara la emboscada a Korvan.
- [[location/fosa-del-claro|Fosa del claro]] — Arena de entrenamiento del claro del Páramo, donde Iván practica combates a ciegas y prueba por primera vez las dos cadenas a la vez.
- [[location/garganta-de-vael|Garganta de Vael]] — Tajo de dos kilómetros en basalto rojo, tan angosto en el centro que un hombre con los brazos abiertos roza ambas paredes. Escenario de la emboscada de cinco mil hombres y de la muerte de Korvan.
- [[location/hondonada-de-basalto-negro|Hondonada de basalto negro]] — Fosa de arena negra en la frontera más peligrosa del Páramo, habitada por bestias colosales. Escenario de la prueba del día 360.
- [[location/kester-vireo|Kester-Vireo]] — Metrópoli flotante de comercio, neón y apuestas. Iván la visita en el noveno mes y pelea en su Coliseo clandestino.
- [[location/los-organos|Los Órganos]] — Explanada de columnas de basalto hexagonal, altas como casas de tres pisos, que zumban cuando el viento las atraviesa. Korvan entrena allí el Puño Primordial y los Ojos.
- [[location/meseta-de-vael-thar|Meseta de Vael-Thar]] — Altura de basalto rojo que domina la garganta de Vael. En su borde se apostan las crestas este y oeste y una nave de transporte apagada.
- [[location/mundo-de-las-tres-lunas|Mundo de las tres lunas]] — Mundo lejano del que procede el segundo eco de la Pluma: tres lunas y árboles que tapan el cielo. Su relación con Iván queda abierta.
- [[location/namar-kor|Namar-Kor]] — Planeta de selvas negras y ríos de luz violeta, con ciudades excavadas en las montañas. La infección de Umbra obliga a la purificación de Nhal-Kor. Es la tierra de la madre de Korvan.
- [[location/nhal-kor|Nhal-Kor]] — Ciudad subterránea de Namar-Kor, con doce a diecinueve mil habitantes. Bajo su centro de control late el núcleo contaminado; la purificación la hunde.
- [[location/ourth-kessa|Ourth Kessa]] — Mundo de las Minas de Sangre. En el túnel nueve murió Karel y Vesh quedó atrapado dos días; Dren lo sacó y le cambió la vida.
- [[location/planeta-inmaculado|Planeta Inmaculado]] — Mundo de tres lunas, selvas negras y árboles de trescientos metros, con vegetación fosforescente y grava volcánica. Razi es su guardiana absoluta.
- [[location/praetoria-i|Praetoria-I]] — Plaza fuerte de los Modeladores y base del general Dren. Tiene una sala de rastreo sin ventanas y una cantera de basalto a veinte kilómetros de la garganta de Vael.
- [[location/paramo-del-olvido|Páramo del Olvido]] — Desierto de ceniza y basalto donde Iván despierta sin memoria y Korvan vive exiliado. Su nombre lo dice todo: borra la memoria de los muertos y los perdidos.
- [[location/sala-blanca|Sala blanca]] — Sala fría y blanca de la visión del tercer hilo, donde una mujer de bata de combate sostiene un frasco de luz violeta y dice «Sostén el latido».
- [[location/templo-de-basalto-del-paramo|Templo de basalto del Páramo]] — Templo semienterrado en la ceniza, con columnas y un altar de piedra vacío. Allí el padre de Korvan le entregó la Pluma cuando tenía la edad de Iván.
- [[location/torre-de-observacion-raziel|Torre de observación Raziel]] — Ruina de una antigua torre de vigilancia de la Orden Raziel, con inscripciones rúnicas. Tenía más de cuatrocientos años cuando Iván la encontró.
- [[location/valle-de-ceniza|Valle de ceniza]] — Paisaje onírico de cielo violeta, montañas de basalto flotantes y un río de luz líquida. Iván lo ve en sueños; su existencia real está Por confirmar.
- [[location/vardel-nhar|Vardel-Nhar]] — Ciudad-mercado pegada a la roca, con puestos de madera sobre plataformas escalonadas y callejones estrechos. En ella viven Orla y Teo; de allí salen los once rehenes de la garganta de Vael.

<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
