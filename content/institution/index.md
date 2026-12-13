---
title: "Instituciones"
description: "Organizaciones formales con doctrina, jerarquía, alianzas y poder de actuación."
tags:
  - onlyworlds
  - institution
aliases:
  - Institution
---

# Instituciones

> [!info] Categoría oficial de OnlyWorlds
> Slug: `institution` · Nombre oficial: **Institution** · 10 campos · 7 enlaces salientes.

Organizaciones formales con doctrina, jerarquía, alianzas y poder de actuación.

**Supertipos sugeridos:** `Conglomerate`, `Culture`, `Division`, `Enterprise`, `Faction`, `Familial`, `Military`, `Organization`, `Sovereignty`

## Campos

### Fundación · `Foundation`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `doctrine` | texto | Core belief, mission, or purpose that drives the institution | — |
| `founding_date` | entero | Date when the institution was established, in the world's time unit (World time_basic_unit) | — |
| `parent_institution` | enlace único | Institution that governs, embodies, or originated this one | [[institution/index\|Instituciones]] |

### Dominios y vínculos · `Claims`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `zones` | enlaces múltiples | Areas the institution controls or claims authority over | [[zone/index\|Zonas]] |
| `objects` | enlaces múltiples | Significant objects owned or tied to the institution's operations, holdings, or identity | [[object/index\|Objetos]] |
| `creatures` | enlaces múltiples | Creatures under the institution's protection, use, or symbolic control | [[creature/index\|Criaturas]] |

### Mundo · `World`

| Campo | Tipo | Descripción | Enlaza a |
| --- | --- | --- | --- |
| `status` | texto | Current political, cultural, or functional standing of the institution in the world | — |
| `allies` | enlaces múltiples | Institutions this one actively cooperates or aligns with | [[institution/index\|Instituciones]] |
| `adversaries` | enlaces múltiples | Institutions this one opposes, competes with, or is in conflict with | [[institution/index\|Instituciones]] |
| `constructs` | enlaces múltiples | Conceptual, procedural, or structural systems created or maintained by the institution | [[construct/index\|Constructos]] |

## Plantilla base

[[institution/plantilla|Abrir la plantilla de Instituciones]] — copia el archivo, renómbralo y rellena los campos del frontmatter.

## Categorías relacionadas

[[institution/index|Instituciones]] · [[zone/index|Zonas]] · [[object/index|Objetos]] · [[creature/index|Criaturas]] · [[construct/index|Constructos]]

<!-- fichas:start -->
## Fichas de esta categoría

- [[institution/consejo-comercial|Consejo Comercial]] — Oligarquía que domina los niveles altos de Kester-Vireo. Sus guardias tratan a los mineros como herramientas prescindibles.
- [[institution/imperio-del-auditor|Imperio del Auditor]] — Estructura de mando que aprueba las operaciones de Praetoria-I mediante un Auditor que firma con una tasa de éxito esperada. No se declara su relación con los Modeladores.
- [[institution/modeladores|Modeladores]] — Secta convertida en imperio que vende una falsa doctrina de orden absoluto y convierte el sufrimiento ajeno en mercancía.
- [[institution/orden-raziel|Orden Raziel]] — Linaje de guardianes que custodia la Pluma de la Síntesis y protege la capacidad de los seres libres para elegir su propio destino. Actúa en las sombras y no busca gobernar.
- [[institution/tercera-falange|Tercera Falange]] — Unidad militar de Praetoria-I. Dos mil hombres en la cresta este de Vael, con anclas de gravedad y la consigna «Hasta el cierre». Su teniente Tarn cierra la operación.

<!-- fichas:end -->

## Navegación

[[index|← Volver al índice general]] · [[onlyworlds/index|Esquema OnlyWorlds]]
