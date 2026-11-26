---
layout: posts
title: "JKrosEmu: las 60 recompensas demoníacas, una a una"
date: 2026-11-26 10:00:00 +0100
category: gamedev
tag: gamedev
header-image: /assets/images/jkrosemu/kros3d.jpg
---

Vuelvo con la primera entrada de progreso de **JKrosEmu**. Desde la [entrada de presentación](/jkrosemu-devolviendo-vida-a-krosmaster-arena/) he estado metido de lleno en un bloque que es, con diferencia, la pieza de contenido más gorda que me quedaba pendiente: **las recompensas demoníacas**. Básicamente la tienda de potenciadores que hay en el centro del tablero y con la que los Krosmasters compran objetos que les dan ventajas durante la partida.

El juego trae **60 cartas de recompensa**, cada una con su propia mecánica. Son el equivalente a la "profundidad estratégica" del juego — sin ellas la partida se vuelve previsible muy rápido. Al cerrar los servidores oficiales, toda esa capa se perdió, así que había que reconstruirla desde cero mirando el manual, el cliente del juego descompilado y mucha prueba y error.

## El plan: no implementarlas todas de golpe

Cuando miras una lista de 60 cosas por hacer te entra vértigo. La tentación es decir "venga, me pongo todo un fin de semana y las wiero de un tirón". Mala idea — te metes 20 horas en algo que luego no funciona, tienes que debuggear 60 cartas a la vez y no sabes qué parte se rompió. Mejor **tandas pequeñas, cada una probable y entregable**. Eso es lo que llevo haciendo.

Las cartas del juego se dividen en 4 categorías:

- **BOOSTS** (20 cartas) — Un solo uso. La cartita arde al activarla.
- **BUFFS** (19 cartas) — Duran hasta tu siguiente turno. Modifican tu personaje temporalmente.
- **EQUIPMENT** (13 cartas) — Permanentes. Armas, armaduras, mascotas, dofus… hasta que te matan al Krosmaster.
- **Techniques** (8 cartas) — Un subtipo especial de Equipment que modifica el puñetazo (el ataque básico que todos los personajes conocen).

En este bloque he conseguido cerrar **toda la categoría de BOOSTS**, que es la más grande y variada. Y de propina he arreglado un bug chulo que afectaba al shop.

## Infraestructura previa. Datos reales del cliente

Antes de wirear nada necesitaba saber qué cartas existían exactamente y cómo se llamaban. En el cliente del juego hay un bundle de texto (`arena_rd`) con los nombres, descripciones y tooltips en varios idiomas de las 60 cartas. Lo extraje y lo guardé en el proyecto como JSON (`docs/krosarchive/demonic_rewards.json`, 60 cartas con ES/EN + tooltips).

Esto me da la "fuente de verdad" de qué carta es cada ID del 1 al 60, y me permite comparar lo que el servidor envía con lo que el cliente espera. Sin este paso, estaba mandando IDs al azar y el cliente mostraba `!dr.X.title!` en la UI en lugar del nombre real.

## BOOSTS: cuatro sub-tandas

Los 20 BOOSTS los dividí en 4 tipos según la complejidad del flujo del cliente:

### Tanda 1a: los fáciles (4 cartas)

Efectos inmediatos sobre el portador, sin flujos nuevos ni targeting. Un rato y listo.

- **Poción Bulbosa** — cura 3 HP
- **Pahoa Reid** — por ahora cura 2 HP (la carta ofrece elegir entre +1 AP, +1 MP o cura 2; la UI de elección la dejo pendiente)
- **E.P.O.ción** — gana 3 AP inmediatos
- **Bola Roja** — gana 2 MP inmediatos

Simple. Build limpio. A otra cosa.

### Tanda 1b: "daño extra en el siguiente hechizo" (10 cartas)

Aquí ya hubo que meter infraestructura nueva: un sistema de **bonus de daño pendiente** que se consume en el próximo hechizo que lance el portador. Lo bueno es que luego sirve para todas las cartas de la tanda:

- **Multibaff** (4 copias iguales) — te metes 1 pt de daño a cambio de +1 al siguiente hechizo elemental
- **4 Elemental Punch** (Terra, Pyro, Aqua, Aero) — +1 al siguiente hechizo; +2 si es cuerpo a cuerpo y del elemento correspondiente
- **Woolly Punch** — +2 si el siguiente hechizo es cuerpo a cuerpo elemental
- **Multibaff XL** — te metes 3 pts de daño a cambio de +2 al siguiente hechizo elemental

La mecánica interesante es que la carta "se quema" al lanzar el siguiente hechizo, aplique o no el bonus. Si tienes Multibaff activa y lanzas un hechizo neutral (que no cuenta), la carta se gasta igual sin darte nada. Fiel a la letra del manual.

### Tanda 1c: hechizos que concede la carta (5 cartas)

Esta tanda fue la más complicada. Son cartas que, al activarlas, **dan al Krosmaster un hechizo nuevo** que puede lanzar normalmente (gastando AP, eligiendo objetivo, etc.). La carta se queda boca arriba en el portrait hasta que efectivamente lanzas el hechizo.

- **Rayo** — hechizo nuevo de 1 AP, rango 2-5, 1 pt de daño neutral
- **Cifrado** — hechizo de 2 AP, -3 AP al objetivo (le pones 3 marcadores -1 AP)
- **Incrustación** — hechizo de 2 AP, -3 MP al objetivo (análogo)
- **Retorno del Ojo Reactor** — hechizo de 2 AP, atrae 1 casilla al objetivo (sin tirada de placaje/esquiva)
- **Maestro del Ojo Reactor** — hechizo de 2 AP, empuja 2 casillas al objetivo (idem)

Para que esto funcione tuve que inventar un pipeline nuevo: el servidor dice "esta DR te concede el hechizo X", el cliente abre el targeter, el jugador lanza el hechizo, el servidor resuelve el daño/efecto normalmente, y al final del lanzamiento la DR se descarta automáticamente. Un hook post-cast en la máquina de hechizos se encarga de limpiar.

Una anécdota: al implementar estos hechizos descubrí que **las DLLs que uso del cliente Beta tienen nombres de enum distintos** a los que veía en otro cliente 3D del juego que también tenía descompilado. Después de debuggear un rato, confirmé que `DEMONIC_REWARD_RETURN_OF_THE_JET_EYE_SPELL` (nombre del cliente Beta) y `DEMONIC_REWARD_PANDAWA_STYLE_SPELL` (nombre del 3D export) son el mismo valor numérico (15003). El 3D export es una versión mobile posterior con renaming. Lección: para enum names autoritativos, siempre el DLL del cliente que emulas.

### Tanda 1d: invocación (1 carta)

- **Pulguita Rosa** — invoca una Pupuce rosa en una casilla adyacente libre. Toma su turno justo después del portador. Si matan al portador, la invocación desaparece.

Flujo distinto a los anteriores: el servidor le dice al cliente "esta DR es de tipo summon, abre el selector de casillas adyacentes", el cliente envía la celda elegida junto con la activación, y el servidor invoca el bicho en esa posición. En el ataque, la Pulguita Rosa comparte el ataque "Parásito" (-1 MP) con la Pulguita normal del juego — mismas stats.

**Con esta última cerré la categoría completa: 20/20 BOOSTS funcionando end-to-end.**

## Bug chulo: la tienda vacía

Mientras probaba las BOOSTS, descubrí que la tienda del juego solo mostraba las 3 pilas ocultas (donde compras a ciegas) pero **las pilas visibles estaban vacías**. En las reglas, la tienda debería tener 6 cartas destapadas visibles al jugador antes de comprarlas, de manera que puedas elegir la que quieras pagando un extra por saber qué te llevas.

El diagnóstico: el servidor estaba enviando `DemonicRewardStackCount = 0` en las reglas de la partida. El cliente interpreta ese 0 como "cero stacks por rango, no crees ninguno", y por eso no aparecía nada visible.

El fix fue más complicado de lo que parece porque el estado interno del servidor tenía **una sola pila oculta por rango**, y el cliente esperaba **varias pilas por rango** cada una con su slot visible y oculto propio. Refactoricé todo el estado para poder implementarlo:

- Antes: `pilas[GRANITE]` = una cola de 20 cartas
- Ahora: `pilas[(GRANITE, 0)]` = 10 cartas, `pilas[(GRANITE, 1)]` = 10 cartas (round-robin shuffle)

Y añadí el flujo de "revelar la siguiente carta de la pila oculta en la casilla visible" tanto al inicio de la partida (los 6 slots se rellenan de golpe) como al comprar una carta visible (auto-refill del siguiente).

Me queda por hacer el "revelado escalonado" normal de las reglas (que las reveladas vayan ocurriendo turno a turno durante los dos primeros turnos de cada jugador) pero no es prioritario — el fix ya da al jugador la teienda completa desde el principio.

## Pequeño detalle UX: el cliente ya no se cuelga

De paso arreglé otro bug feo. Si el servidor rechazaba una compra de DR (por ejemplo, intentas comprar una segunda vez en el mismo ciclo y el manual lo prohíbe), el cliente se quedaba **colgado para siempre** esperando una respuesta que nunca llegaba. Resulta que el cliente marca un flag "estoy esperando que el servidor responda" al enviar la acción, y solo lo desmarca cuando recibe CUALQUIER mensaje del servidor. Mi código silencioso de rechazo no mandaba nada → cliente congelado.

Fix simple: añadí un helper que envía un `EventMessage` vacío en cada rechazo. El cliente lo recibe, procesa que "no hay nada que animar", dispara su evento de "acción resuelta" y desbloquea la UI. Dos líneas de código, un comportamiento desastroso evitado.

## Metodología

Para los curiosos de cómo trabajo esto: cada tanda es una sesión de 30-60 minutos donde:

1. **Planteo scope** — qué cartas entran, qué infra necesitan, qué queda fuera para la siguiente tanda
2. **Reverso la parte cliente** — leo el código descompilado para entender qué espera el cliente
3. **Codeo + build limpio** — 0 warnings, 0 errors, build antes de cada commit mental
4. **Documento** — actualizo STATUS.md del repo (el documento vivo del estado) y la memoria del proyecto
5. **Entrego y espero prueba** — si rompe algo en partida, la siguiente sesión empieza por el bugfix

Las actualizaciones de doc son innegociables. Me he obligado (y he dejado una regla en el AGENTS.md del repo) a que ninguna sesión termine sin la doc al día. Me ha pasado demasiadas veces volver a un proyecto meses después y no entender qué estaba pendiente ni por qué había tomado tal decisión.

## Lo siguiente

El siguiente bloque natural es **BUFFS (19 cartas)**, las temporales que duran hasta tu siguiente turno. Mecánicamente son más complejas que los BOOSTS porque implican un ciclo de vida: la carta se queda visible en el portrait, modifica al Krosmaster durante uno o varios turnos, y expira automáticamente. Hoy el server trata TODAS las cartas como one-shot (se descartan al activarlas) y eso hay que arreglarlo para que BUFFS y EQUIPMENT funcionen bien.

Después vendrán **EQUIPMENT (13)** que son los permanentes, y para rematar **Techniques (8)** que modifican el puñetazo. Este último bloque está acoplado con algo más: el servidor hoy no procesa el puñetazo (el cliente lo ejecuta primero en local), así que para que las Techniques tengan efecto habrá que mover el puñetazo al lado servidor primero.

Resumen numérico del estado actual de recompensas:

- **20/60** cartas con efecto real wireado
- **40/60** cartas visibles en el shop y comprables, pero al activarlas solo se descartan sin efecto
- Shop con pilas visibles + ocultas funcionando
- Pipeline completo de compra, asignación a Krosmaster y activación

No está mal para una semana larga de tardeos. Toca seguir.

¡Hasta la próxima bitácora!
