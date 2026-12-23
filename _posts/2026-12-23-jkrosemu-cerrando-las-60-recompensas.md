---
layout: posts
title: "JKrosEmu: 60/60 recompensas demoníacas"
date: 2026-12-23 10:00:00 +0100
category: gamedev
tag: gamedev
header-image: /assets/images/jkrosemu/kros3d.jpg
---

Vuelvo con la segunda entrega del progreso de **JKrosEmu**. En la [bitácora anterior](/jkrosemu-recompensas-demoniacas/) cerré los 20 BOOSTS y arreglé un par de bugs de la tienda. Quedaban **40 recompensas** por wirear repartidas en dos categorías mecánicamente muy distintas: los **BUFFS** (19 recompensas temporales) y los **EQUIPMENT** (21 recompensas permanentes). Spoiler: se acabó :D

**60/60 Recompensas demoniacas funcionando.**

No me quiero poner tremendista, pero es un milestone grande para el proyecto. Las recompensas eran, con diferencia, el bloque de contenido más gordo que me quedaba. A partir de aquí lo que queda es pulir mecánicas puntuales y contenido secundario, no reconstruir subsistemas enteros.

Voy a contar cómo ha ido cada bloque.

![Tienda de recompensas demoníacas con las 3 pilas (Granite 3 · Jade 6 · Silver 9) pobladas y el tooltip de Aguafuerza](/assets/images/jkrosemu/shop-aguafuerza.png)

*La tienda con las 3 pilas de recompensas (Granite 3 · Jade 6 · Silver 9) y los stacks visibles poblados. A la derecha, el tooltip de **Aguafuerza** — una de las Elemental Strengths de los BUFFS que cubro en este post.*

## BUFFS: la mecánica del ciclo de vida

Los BUFFS son las recompensas que se quedan **boca arriba en el retrato del Krosmaster** durante un turno y luego desaparecen. Modifican temporalmente al personaje — le dan resistencia, un punto de daño extra en un elemento, le hacen inmune a placajes, lo que sea.

El reto gordo aquí no era el efecto de cada recompensa (que suelen ser fáciles: "añade este marker") sino el **ciclo de vida**. Hasta ahora todas las recompensas del juego tenían el ciclo "one-shot": se activan y se desrecompensan en el mismo evento. Los BUFFS rompen eso. Necesitan quedarse "activos" durante un tiempo y expirar en el momento correcto.

### El tiempo correcto

El manual dice que los BUFFS expiran al **inicio del siguiente turno propio** del portador. Parece sencillo, pero hay un gotcha: el sistema de markers del servidor ya tiene un expiración automática, pero se dispara al **final** del turno, no al inicio del siguiente. Si usaba ese sistema directamente, la recompensa duraría medio turno menos.

Solución: ciclo de vida manual. Un dict nuevo `_activeBuffs: Dict<figureId, List<(rewardId, markers, elementBonuses)>>` que rastrea qué BUFFS tiene activos cada figura. Un hook en el cambio de fase del turno (justo antes de que empiece el turno propio del portador) recorre la lista, quita los markers y broadcast un `DEMONIC_REWARD_DISCARD`. recompensa fuera, marker fuera, sincronizado con el cliente.

### Elemento condicional: la cosa fea

Una de las sub-mecánicas interesantes fueron las **Elemental Charges**. Son 4 recompensas (Vapor, Magma, Niebla, Polvo) que dan "+1 daño en **dos** elementos" (según el tooltip real; el manual simplifica). Mi sistema de markers solo entendía abilities tipo yes/no, no "este marker añade +1 al daño cuando el hechizo es de elemento X".

Refactor: nuevo dict `_elementalDamageBonuses: Dict<figureId, Dict<Element, int>>`. Al activar un buff que da daño elemental, suma. Al expirar, resta y limpia. El `SpellCaster` consulta el dict cuando calcula el daño final y añade el bonus si el elemento del hechizo coincide. Soporta múltiples buffs contribuyendo al mismo elemento (con decrement en vez de delete).

Un detalle sutil pero importante: resulta que el marker de "+1 die en ataques de elemento X" (stat power) ya existía como ability permanente de algunos Krosmasters. Pero el código que lo leía solo miraba las abilities innatas, no los markers. Así que un buff que dijera "+1 die en fuego" via marker se ignoraba al tirar los dados. Un par de líneas en la ruta de dice para que lea markers además de abilities y arreglado — pero es exactamente el tipo de bug que no detectas hasta que una recompensa que creías wireada en realidad no hace nada.

### Perfect Block / Perfect Dodge

Las dos últimas BUFFS que cerré fueron las que tocan **movimiento**:

- **Placaje Perfecto** — los enemigos adyacentes al portador no pueden gastar MP para moverse (los "desplazamientos especiales" tipo empuje/atracción sí funcionan).
- **Esquiva Perfecta** — el portador ignora las tiradas de placaje y además ignora el Placaje Perfecto enemigo.

Ambos son el primer DR que modifica el flujo del `MovementResolver`. Perfect Dodge es trivial: un early-return igual que TOUPITI. Perfect Block es un **gate** al inicio del handler de movimiento: antes de empezar a caminar, miro si hay enemigos adyacentes con el marker activo y, si los hay y yo no tengo Perfect Dodge, rechazo con el truquito de "mandar event vacío para que el cliente no se cuelgue" (el bugfix de la bitácora anterior).

**19/19 BUFFS cerrados.** Categoría al galope.

## EQUIPMENT: cuatro sub-tandas distintas

Los EQUIPMENT son las recompensas **permanentes hasta que te matan al Krosmaster**. Son armas, armaduras (sets), mascotas con stats, dofus (los huevos clásicos de Dofus), y las **Techniques** que modifican el puñetazo. Mecánicamente son más heterogéneos: no hay un patrón único como con los BUFFS.

### 4a: solo-stats (5 recompensas)

Las más fáciles. Dofus que dan +1 PM max, outfits que suben PA max, mascotas que bumpean vida. Infraestructura nueva pero pequeña: un helper `ActivateEquipmentStats` que emite efectos con `Duration = PERMANENT`.

Aprendí leyendo el cliente que `PERMANENT` tiene una semántica muy específica: **bumpea tanto el valor actual como el máximo**. Es decir, si estás a 8/10 HP y una recompensa te da +5 HP permanentes, pasas a **13/15 HP**, no a 8/15. Para HP tuve que replicar eso en el servidor (reemplazar el record de la figura con un `MaxHp` nuevo + subir el `_hp` actual) porque el servidor clampa las curas al `MaxHp`. Si no actualizaba el max, curarte después del equip te clampeaba al max viejo. Para PA/PM/rango no hace falta porque el servidor no trackea esos valores — los lleva el cliente.

### 4b: armas con hechizos (5 recompensas)

Las armas conceden al Krosmaster un **hechizo nuevo** permanente. Básicamente el mismo patrón que la tanda 1c de BOOSTS (las recompensas que te daban Rayo, Cifrado, etc.) pero sin el discard al lanzar. La recompensa se queda boca arriba todo el match y el hechizo se puede castear infinitas veces (modulo el `UsageType` del hechizo, que para armas es `UNLIMITED`).

La única complicación aquí es que **no tengo las stats reales de cada hechizo-arma** en los datos extraídos del cliente. El bundle `arena_rd` tiene el nombre de la recompensa y su tooltip de texto, pero los stats concretos (coste, rango, daño, elemento) viven en otra tabla del cliente que no he conseguido extraer limpiamente. Puse placeholders basados en el tema del arma (el Cetro Bontariano es WATER porque los Bontarianos son del clan pandawa; el Arco Vergüenza es AIR y rango 2-5 lineal porque es un arco; etc.). Dejé TODOs y seguiremos adelante.

### 4c: outfits con habilidades (3 recompensas)

Los sets de ropa complejos: no solo dan stats sino que **añaden abilities** al Krosmaster (Placaje, Armadura, Prospección, Craftor). Combinación directa de `ActivateEquipmentStats` + markers con duración `UntilRemoved` (nunca expiran).

Dos cosas me llamaron la atención:

Primera, el **Set de Guarda** no solo da Placaje, también tiene un efecto nuevo que no había visto antes en el juego: **"los Krosmasters adyacentes enemigos no pueden activar Recompensas Demoníacas"**. Es un gate explícito en el handler de activación. Muy chulo porque introduce control de zona en el micromanagement de las DRs — un enemigo con Set de Guarda al lado te bloquea físicamente el acceso a tus propios combos.

Segunda, el **Set de Consejero** da Craftor, una habilidad que en teoría **reduce el coste de comprar DRs**. Pero el flow de compra actualmente no aplica ese descuento. Marker registrado, efecto mecánico pendiente, nota en el gap list. Es el típico problema del "100% completo" versus "100% correcto" — todas las recompensas tienen su marker en el sitio, pero un par aún necesitan afinar.

### 4d: Techniques (8 recompensas) y mi metida de pata

Las Techniques son recompensas que modifican el **puñetazo** (el ataque básico cuerpo a cuerpo que todos los Krosmasters tienen, spell id 10065 en el código). Todas dan "cuesta 1 PA menos" más un efecto secundario distinto: cura al atacante, roba kama, da +PA/+PM al atacante, mete -PA al objetivo, añade daño extra, cambia el rango, cambia la zona de efecto…

Y aquí está mi cagada. **En la entrega anterior afirmé que para implementar las Techniques "primero habría que mover el puñetazo al servidor"** porque creía que el servidor no lo procesaba. El usuario me señaló: "eso ya existía server-side, verifícalo". Grep'eé.

Resulta que el puñetazo **ya estaba server-side desde hace rato**, con stats hardcoded en `SpellCaster.ExecuteSpellCast` (4 PA, 1 daño, melee, neutral) porque no tiene fila en el catálogo normal. Yo lo había olvidado, asumí que no estaba, y le pasé al usuario la mala información como prerequisito del iter.

**Moraleja**: cuando una afirmación sobre el estado del código es un "no existe X", es muy barato verificarlo con grep antes de dejarla caer como hecho. Si hubiera gastado 10 segundos, nos ahorramos el detour. Lo apunté a memoria interna del proyecto para no repetirlo.

Una vez cerrado ese despiste, las Techniques salieron en media hora:

- Nuevo dict `_activeTechniques: Dict<figureId, HashSet<int>>` para saber qué Techniques tiene activas cada figura
- Hook en el cast del puñetazo: si el caster tiene Techniques, aplica -1 AP (y +1 daño si es la del Balón)
- Helper nuevo `ApplyPunchTechniqueSideEffects` que, tras el cast, emite un evento secundario con los efectos: cura, kama, deltas de PA/PM en caster/target

No implementé 3 cosas por decisión de scope:
- El cambio de **rango** del Puñetazo de Cuerbok (1-4 casillas) — requiere mandarle al cliente una SpellData modificada en la Phase B del lobby, lo cual es cambio más gordo del que quería hacer en esta iter
- La **zona "soplido"** del Puñetazo de Dragón — misma razón
- El "pierde todos los PM" del Puñetazo de Baló — necesita trackear PM actual en el servidor, cosa que hoy lleva el cliente

Las tres quedan apuntadas como gaps. El resto va.

**21/21 EQUIPMENT cerrados, incluidas las Techniques.**

## Resumen

Sumando lo de hoy con lo de la entrega anterior:

- **BOOSTS 20/20** ✅
- **BUFFS 19/19** ✅
- **EQUIPMENT 21/21** ✅
- **Total: 60/60 Demonic Rewards wireadas**

Infraestructura nueva añadida durante este bloque:

- Ciclo de vida BUFF con expiración al inicio del turno propio
- Daño condicional por elemento (`_elementalDamageBonuses`)
- Lifecycle EQUIPMENT permanente con bump de MaxHp server-side mirror
- Gate "enemigos adyacentes no pueden activar DRs" (Set de Guarda)
- Pipeline de modificación de puñetazo (Techniques)
- Primera DR que altera MovementResolver (Perfect Block / Dodge)

Gaps conocidos (candidatos a iters futuras):

- Stats reales de los 5 hechizos de armas (hoy placeholders)
- Craftor sin efecto mecánico aún
- Range/zone modifiers client-side de las Techniques (3 recompensas)
- "Pierde todos los PM" del Puñetazo de Baló
- Revelado escalonado turno-a-turno de las pilas visibles (hoy aparecen todas al inicio)
- Enforce de "una activación de DR por Krosmaster por turno"

## Lo siguiente

Ahora que la capa de contenido más gorda está cerrada, toca pulir. Candidatos:

1. Los gaps menores de arriba (todos son <1 hora de trabajo cada uno)
2. Afinar las stats de los hechizos de armas cuando consiga la data real
3. Habilidades bespoke de algunos Krosmasters sueltos que llevan desde el principio pendientes (una lista de 7-8 figures con mecánicas personalizadas)
4. Multi-tablero (hoy solo cargo board id 1)
5. Steles y mecanismos del tablero

Nada tan gordo como el bloque de las DRs. Esto empieza a verse como un emulador terminable.

¡Hasta la próxima bitácora!
