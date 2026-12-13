---
title: "Habilidades"
description: "Habilidades, poderes y técnicas que un elemento puede ejecutar, invocar o controlar."
tags:
  - onlyworlds
  - ability
aliases:
  - Ability
---

# Habilidades

> [!info] Categoría oficial de OnlyWorlds
> Slug: `ability` · Nombre oficial: **Ability** · 14 campos · 8 enlaces salientes.

Habilidades, poderes y técnicas que un elemento puede ejecutar, invocar o controlar.

**Supertipos sugeridos:** `Combat`, `Magical`, `Mental`, `Musical`, `Physical`, `Social`, `Professional`, `Spiritual`, `Survival`, `Transformative`, `Technological`

## Campos

### Mecánica · `Mechanics`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `activation` | texto | Method or conditions under which the ability is activated | — |
| `duration` | entero | Length of time the ability remains active or its effects persist, in the world's time unit (World time_basic_unit) | — |
| `potency` | entero | Relative measure of the ability's inherent potency or force, used for scaling or comparison purposes | — |
| `range` | entero | Effective reach or distance at which the ability can be used, in the world's distance unit (World distance_unit) | — |
| `effects` | enlaces múltiples | Phenomena that result from the ability's use, such as environmental changes or sensory effects | [[phenomenon/index\|Fenómenos]] |
| `challenges` | texto | Describes specific difficulties or constraints that make the ability hard to master or use effectively | — |
| `talents` | enlaces múltiples | Traits that naturally enhance or improve performance with this ability | [[trait/index\|Rasgos]] |
| `requisites` | enlaces múltiples | Constructs that must be satisfied for the ability to be used, such as rituals, permissions, or required roles | [[construct/index\|Constructos]] |

### Mundo · `World`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `prevalence` | texto | How widely the ability is known or practiced, and potential clues to its origins and cultural diffusion | — |
| `tradition` | enlace único | A construct that expresses the conceptual, social, or institutional system this ability operates within | [[construct/index\|Constructos]] |
| `source` | enlace único | The phenomenon that serves as the enabling force or condition that allows this ability to function | [[phenomenon/index\|Fenómenos]] |
| `locus` | enlace único | Location where the ability is most strongly rooted, developed, or traditionally practiced | [[location/index\|Lugares]] |
| `instruments` | enlaces múltiples | Objects or tools required to activate, channel, or perform the ability | [[object/index\|Objetos]] |
| `systems` | enlaces múltiples | Magic frameworks or structures that the ability associates with | [[construct/index\|Constructos]] |

## Plantilla base

[[ability/plantilla|Abrir la plantilla de Habilidades]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[phenomenon/index|Fenómenos]] · [[trait/index|Rasgos]] · [[construct/index|Constructos]] · [[location/index|Lugares]] · [[object/index|Objetos]]





<!-- fichas:start -->
## Fichas de esta categoría

- [[ability/ancla|Ancla]] — Principio indispensable para usar Umbra sin perder el mundo: un punto de verdad fijo al que amarrarse cuando la nada se sube al cuerpo.
- [[ability/estilo-equilibrado|Estilo Equilibrado]] — Disciplina de respiración, postura y tensión de tendones para canalizar Lux y Umbra sin que las cadenas consuman al portador.
- [[ability/ojos-de-la-claridad|Ojos de la Claridad]] — Técnica de percepción que muestra lo que es: las líneas de plata que traza un cuerpo antes de golpear. Funciona con los ojos vendados y alcanza unos tres metros.
- [[ability/ojos-del-caos|Ojos del Caos]] — Técnica de percepción que muestra lo que quiere ser: el temblor de calor que marca la intención antes de que el cuerpo se mueva.
- [[ability/palma-del-vacio|Palma del Vacío]] — Técnica de Umbra que retira el cuerpo en lugar de oponerlo: la carne se vuelve humo gris y el golpe la atraviesa. Sin ancla, el vacío se sube al cuerpo.
- [[ability/pliegue-de-la-raiz-cosmica|Pliegue de la Raíz Cósmica]] — Viaje mediante un pliegue en la Raíz Cósmica: Korvan une Lux y Umbra en un patrón espiral que dobla el espacio.
- [[ability/puno-primordial|Puño Primordial]] — Golpe de Lux que concentra la fuerza hacia adentro y perfora la materia con un hueco de bordes lisos. Sin ancla, revienta el brazo del que lo lanza.

<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
