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

<!-- fichas:start -->
## Fichas de esta categoría

- [[character/dessa|Dessa]] — Panadera de Vardel-Nhar, una de los once rehenes. Presiona la herida de Orla con las manos enharinadas y la mantiene con vida.
- [[character/dren|Dren]] — General de Praetoria-I, veinte años estudiando a Korvan. Diseña la emboscada de la garganta de Vael y muere a manos de Korvan. En Korvan y Errant aparece antes, ejecutando la orden de Erebus con 934 civiles como cebo.
- [[character/erebus|Erebus]] — Dirigente de los Modeladores. Ordena a Dren usar a los civiles de Vardel como cebo para atraer a Korvan y exige que Iván quede vivo. No lleva armadura.
- [[character/errant|Errant]] — Guardián Raziel y compañero de Korvan en la purificación de Namar-Kor. Fabrica cincuenta y dos cuchillas con fragmentos de su propia Raíz y absorbe la energía de los infectados. Su método lo transforma.
- [[character/gladiador-de-las-hachas|Gladiador de las hachas]] — Segundo rival de Iván en el Coliseo. Pelea en dos tiempos con dos hachas cortas y obliga a Iván a bloquear hasta partirle la respiración.
- [[character/gladiadora-de-los-cuchillos|Gladiadora de los cuchillos]] — Tercer rival de Iván en el Coliseo. Baja, rápida, con dos cuchillos y una cicatriz en la barbilla. Iván la inmoviliza y le tiende la mano.
- [[character/hask|Hask]] — Contratista de Praetoria-I. Lleva mil quinientos hombres y once rehenes de Vardel-Nhar al tablado de la garganta de Vael. Mata a Orla y muere en el arrebato de Iván.
- [[character/ivan-raziel|Iván Raziel]] — Protagonista de Año Primero. Despierta en el Páramo del Olvido sin memoria, con dos cadenas de energía primordial incrustadas en las muñecas. Al final del año recibe el nombre y el legado Raziel.
- [[character/karel|Karel]] — Hermano de Vesh. Murió a los catorce años bajo el derrumbe del túnel nueve de Ourth Kessa, mientras Vesh esperaba una orden que no llegó.
- [[character/kimura|Kimura]] — Una de las tres personas que despiertan sin memoria en el mismo instante que Iván y Razi. El prólogo solo la nombra; su historia no se narra en Año Primero.
- [[character/korvan-raziel|Korvan Raziel]] — Veterano exiliado en el Páramo del Olvido, guardián de la Pluma de la Síntesis y maestro de Iván. Su frialdad es una disciplina y también un refugio contra el miedo a perder.
- [[character/maese-brun|Maese Brun]] — Herrero de setenta años de Vardel-Nhar. Es uno de los once rehenes del tablado y corta las cuerdas de los cautivos con las manos temblando de rabia.
- [[character/mercenario-gigante|Mercenario gigante]] — Primer rival de Iván en el Coliseo clandestino de Kester-Vireo. Más de dos metros, implantes metálicos y una maza pesada.
- [[character/muchacha-del-valle|Muchacha del valle]] — Figura de cabello dorado que aparece en los sueños de Iván, con la mano tendida y un grito que no llega. El texto no la nombra.
- [[character/mujer-de-la-sala-blanca|Mujer de la sala blanca]] — Figura de la visión de la Pluma: una mujer de bata de combate sostiene un frasco de luz violeta y dice «Sostén el latido». El texto no la nombra.
- [[character/orla|Orla]] — Vendedora de especias de Vardel-Nhar y tía de Teo. Es llevada al tablado de la garganta de Vael y apuñalada por Hask; sobrevive.
- [[character/quill|Quill]] — Analista de primer rango de Praetoria-I. Detecta la firma dual de Iván en el paquete de una sonda Vanguard-4 y se atreve a corregir a sus superiores.
- [[character/razi|Razi]] — Una de las tres personas que despiertan sin memoria en el mismo instante que Iván y Kimura. El prólogo solo la nombra; su historia no se narra en Año Primero.
- [[character/saren|Saren]] — Anciano que encabeza a los habitantes de Vardel. Negocia con Dren el traslado de los 934 civiles y le escupe en la cara cuando comprende que los usan como cebo.
- [[character/tala|Tala]] — Niña herida de Vardel, evacuada al Desierto de Sombras. Pregunta a Dren y a Vesh si los Modeladores van a salvarlos y sobrevive a la marcha.
- [[character/tarn|Tarn]] — Teniente de la Tercera Falange. Al quedar como oficial superior con vida en la garganta de Vael, declara cerrada la operación y entrega a Korvan la petaca y el cigarro de Vesh.
- [[character/teo|Teo]] — Niño de ocho años de Vardel-Nhar, sobrino de Orla. Regala a Iván un amuleto de hueso y sobrevive al tablado de la garganta de Vael.
- [[character/vesh|Vesh]] — Comandante de los Modeladores. En El Arco de Korvan es apodado «el Yunque» y cubre su cuerpo de un gris de herrería capaz de absorber golpes. Sirve a Dren por lealtad, no por el imperio. Muere en la garganta de Vael luchando contra Iván.

<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
