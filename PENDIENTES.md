# PENDIENTES — la deuda del proyecto

**Este archivo NO se lee al inicio de sesión.** Lo lee `/pendientes`, una vez
por semana. Acá vive lo que quedó colgando y NO es un ejercicio (los
ejercicios viven en `EJERCICIOS.md`).

## La regla que hace que esto sirva

**Un número de página suelto no es accionable.** "Falta la 213" no se puede
triagear nunca: nadie sabe si eso era una figura decorativa, medio capítulo o
un chiste. Toda entrada de este archivo dice **QUÉ** falta, no solo dónde.

Cuando una página no llega en una tanda, Claude la clasifica **en el momento**,
en una de estas tres, y lo dice en una línea:

| Clase | Qué es | Qué se hace |
| --- | --- | --- |
| **Hueco de formato** | Kindle web no la dejó copiar (figura, viñeta, código como imagen) y el concepto NO quedó cubierto por las páginas vecinas | entra acá; Claude pide ESE pantallazo puntual en la próxima tanda |
| **Diferido a propósito** | contenido que se saltea con criterio (una solución que sería spoiler, un Ready-Bake) | entra acá, con la condición de rescate |
| **Cubierto igual** | la página repetía o el concepto ya quedó explicado con las vecinas | **NO entra**: se descarta y se dice en una línea |

La tercera es la más importante. La mayoría de las páginas "salteadas" de este
libro son huecos de formato de Kindle web, no contenido faltante — meterlas
todas en una lista las convierte en una deuda falsa que se relee para siempre
y no se salda nunca.

# ============================================================
# HUECOS DE FORMATO — falta el contenido, hay que recuperarlo
# ============================================================

**SALDADO 2026-10-02** — la tabla del Sharpen "Abstract versus Concrete"
(pág. 558-560) llegó en la misma sesión (#103): arranque lib28 creado.

(Antes: vacío desde el 2026-09-23, cuando las 4 entradas que quedaban se
dieron de baja. Ver DADAS DE BAJA.)

**SALDADO 2026-09-10** — la página 476 (Brain Power del capítulo 7) llegó con
texto en la Sesión #87 y quedó explicada: era la pregunta del gato doméstico
vs. el tigre.

# ============================================================
# DIFERIDO A PROPÓSITO
# ============================================================

(Vacío desde el 2026-11-30: el Ready-Bake de `GameHelper` se dio de baja.
Ver DADAS DE BAJA.)

# ============================================================
# BACKLOG VIEJO — VACÍO (saldado el 2026-09-08)
# ============================================================

Ya no hay páginas sin clasificar. Las 41 que quedaban se dieron de baja en
el triage del 2026-09-08: ver DADAS DE BAJA.

De acá en más, toda página que no llegue en una tanda se clasifica EN EL
MOMENTO con la tabla de arriba. Si esta sección vuelve a llenarse de
números pelados, el sistema se rompió.

# ============================================================
# DADAS DE BAJA (decisión tomada, no vuelven)
# ============================================================

## Backlog viejo COMPLETO — baja el 2026-09-08 (41 páginas)

Motivo (explicado por el usuario en el triage): **la versión web de Kindle
saltea números de página**. Esas páginas no son contenido que se haya
salteado: en muchos casos ni siquiera existen como página mostrada. Anotar
el número sin saber qué había adentro generaba deuda falsa — imposible de
triagear y que se releía para siempre.

Páginas dadas de baja: 177 (la nota decía "código de la clase Player", pero
después se escribió el juego completo a mano), 201, 209, 213, 215-217, 226,
233, 237-238, 241, 253, 256, 261, 268-269, 271, 285, 287, 300, 306, 310,
326, 328, 332, 334, 336, 342, 344, 347, 355, 364, 366, 385, 399, 404, 406,
409, 411 y 421.

Rescate: si al releer el libro aparece que faltaba un concepto real en
alguna, se pide ESE pantallazo puntual y se anota como hueco de formato con
su QUÉ. Nunca se reabre la lista de números.

## Páginas del backlog viejo — baja el 2026-09-03

- **428, 431, 434-435**: tramos intermedios ya cubiertos por las páginas
  vecinas explicadas (el triage del 2026-08-25 ya las había marcado como
  cubiertas; acá se aplica la decisión).
- **440 y 444**: tramos intermedios del mismo bloque, dados de baja junto
  con los anteriores. Si al releer el libro aparece que faltaba un
  concepto real ahí, se rescata pidiendo ESE pantallazo puntual.

## Ejercicios — baja el 2026-09-03 (triage: llevaban 27 a 40 días abiertos)

- **LIBRO lib07 "Sharpen your pencil: ¿legal o no?" (pág. 210)** — abierto
  40 días. Mismo músculo que lib10 "What's legal?", ya completado y con
  repaso vivo: asignaciones entre primitivas y casts. Repetirlo no agrega
  un concepto nuevo.
- **LIBRO lib12 "Five-Minute Mystery" (Jai/Buchanan, pág. 315-316)** —
  abierto 35 días. Lectura pura, sin código para compilar. lib09, del mismo
  formato, ya está completado y con repaso vivo.
- **LIBRO lib17 Crucigrama "JavaCross" (pág. 383-384)** — abierto 27 días.
  32 pistas de vocabulario; ese trabajo ya lo hacen ANKI.txt (con
  repetición espaciada real) y la tabla de vocabulario de la guía. Costo
  alto, valor bajo.
- **LIBRO lib18 "Mixed Messages" #3 (pág. 386-387)** — abierto 27 días.
  Marcado OPCIONAL por el libro, y lib11 (mismo formato: matchear
  candidatos contra la salida de un bucle) ya está hecho y con repaso vivo.

Los archivos de arranque de estos cuatro siguen en ejercicios/ por si
alguna vez se quieren retomar: la baja saca el ejercicio de la lista viva,
no borra el enunciado.

## Huecos de formato — baja el 2026-09-23 (triage: capítulos 6 y 7 cerrados)

Los cuatro son tramos de capítulos que ya se terminaron de explicar. Pedir
esos pantallazos ahora es arqueología: el concepto está cubierto y el
capítulo está cerrado.

- **Páginas 447-448** (anotadas el 2026-09-03, Sesión #82) — probable
  ejercicio de fin del capítulo 6. 20 días sin aparecer y el capítulo hace
  rato que se cerró.
- **Páginas 479-480** (anotadas el 2026-09-10, Sesión #87) — texto de
  presentación del ejemplo `Doctor`. Ya estaba PARCIALMENTE saldado: el
  diagrama del árbol llegó en la pág. 482 y el ejemplo se explicó entero.
- **Página 483** (anotada el 2026-09-10, Sesión #88) — lista de los seis
  animales del simulador. La 484 trae la foto con las 5 variables y los 4
  métodos comunes: el concepto quedó cubierto.
- **Páginas 502-503** (anotadas el 2026-09-17, Sesión #92) — consigna del
  recuadro sobre la dirección única de ES-UN. La propia entrada decía que el
  concepto SÍ quedó cubierto por la 504 (Triangle/Shape); faltaba solo la
  consigna de un ejercicio del capítulo 7, ya terminado.

Rescate (para las cuatro): si al releer aparece que faltaba un concepto real,
se pide ESE pantallazo puntual y se anota de nuevo como hueco con su QUÉ.

## Repasos y ejercicios — baja el 2026-10-01 (triage: la cola no convergía)

La cola tenía 32 repasos y sale uno por día: no se vacía nunca. Se dan de
baja los que repiten lo que el examen del 2026-10-01 mostró sólido en frío
(trazar un bucle, incluido el borde `1 > 1`) o lo que otro repaso vivo ya
cubre. La baja corta las repeticiones; no marca nada como dominado.

- **ej01 DooBee r2** (vencía 05/08) — bucles del cap. 1, sólidos en el examen.
- **ej03 Shuffle1 r2** (vencía 06/08) — lo mismo; ej13 MultiFor sigue vivo.
- **ej02 BottleSong r2** (vencía 09/08) — lo mismo.
- **lib11 Mixed Messages r1** (vencía 02/08) — mismo formato que lib02 r3, vivo.
- **lib20 StartupBust anotado r1** (vencía 15/08) — original 21/21; los
  `break` y el ArrayList siguen vivos en lib19 y ej16.
- **lib24 "el árbol de los músicos" [~]** (entregado 14/09, pausado 17/09) —
  quedó parado; ES-UN y árboles de herencia siguen vivos en lib23 r2 y lib25 r1.

Los archivos quedan en ejercicios/. Rescate: si el concepto se cae en un
examen, se agenda un repaso nuevo (como parseInt el 2026-10-01).

## Repasos — baja el 2026-10-19 (triage: vuelta de una semana de vacaciones)

25 vencidos de 28 en cola. Criterio: salió perfecto o bien, y otro repaso
vivo (o CONCEPTOS DOMINADOS) sigue entrenando el mismo músculo. Cola 28 → 15.

- **lib04 Movie objects r2** (vencía 08/09) — r1 perfecto; objetos con valores propios, base de todo lo posterior.
- **ej13 MultiFor r1** (vencía 11/09) — original perfecto; trazar bucles vive en lib02 r3 y DOMINADOS.
- **lib16 BE the JVM r2** (vencía 18/09) — misma traza de bucle que lib02 r3.
- **ej06 DrumKit r2** (vencía 23/09) — r1 perfecto; lib05 r3 cubre leer qué método se llama.
- **lib21 Leer el javadoc r1** (vencía 12/09) — reaparece en la Fase 3; hoy es nicho.
- **ej16 ArrayListMagnet r1** (vencía 13/09) — recorrer un ArrayList sigue vivo en ej15.
- **lib19 ArrayList vs. arreglo r2** (vencía 22/09) — r1 bis bien; ej15 cubre el recorrido.
- **lib15 bug SimpleStartupGame r2** (vencía 17/09) — r1 bien; ej15 + ToDo/recorrer-una-coleccion.md.
- **ej05 Robot r2** (vencía 23/09) — clase con `private` y validación sigue en ej14 r3.
- **ej09 TestArrays r2** (vencía 01/10) — r1 mejor que el original; arreglos siguen en ej08 r3.
- **lib09 Five-Minute Mystery r2** (vencía 03/10) — r1 bien; garbage collector es 20%, contar con precisión vive en lib23 r2.
- **lib26 Mixed2 r2** (vencía 16/10) — r1 bien 4/4; mismo músculo que el repaso de sobrescritura r2.
- **ej18 Pool Puzzle los botes r2** (vencía 19/10) — r1 bien; "corre el objeto" vive en compilador vs. JVM y sobrescritura.

Los archivos quedan en ejercicios/. Rescate: igual que arriba (si se cae
en un examen, repaso nuevo).

## BORRÓN DE DEUDA — baja el 2026-11-30 (paso 1 del PLAN DE REGRESO, RUTA.md)

Vuelta tras 5 semanas sin libro. Con la reforma "práctica liviana" (repasos
solo de lo que sale MAL, tope de 3 cosas abiertas) la cola vieja no tiene
sentido: lo que se caiga lo vuelve a detectar el `/examen` diagnóstico de
los caps. 1-9. Se conserva solo el ej20 (== vs. equals, falló dos veces).

**Repasos (15)** — todos con el original o el último repaso BIEN, salvo
interface vs. abstracta (lo mide el diagnóstico):
- ej11 XCopy/Clock r1 (vencía 03/08) · ej15 Agenda de contactos r1 (06/09)
  · lib25 relaciones r1 (22/09) · lib02 Mixed Messages r3 (26/09)
- concepto sobrescritura r2 (07/10) · lib05 BE the Compiler 2 r3 (08/10)
  · lib03 Television r3 (09/10) · concepto interface vs. abstracta r1 (09/10)
- lib23 árbol Doctor r2 (12/10) · lib27 Monster/Vampire r2 (17/10)
  · concepto parseInt r2 (18/10) · lib10 What's legal? r2 (21/10)
- ej08 arreglos r3 (29/10) · ej14 Termometro r3 (30/10)
  · concepto compilador vs. JVM r3 (09/12; el r2 ter salió BIEN → se cierra)

**Ejercicios (6)** — 54 a 59 días abiertos:
- lib28 Abstract vs. Concrete, lib29 What's the Picture?, lib30 What's the
  Declaration? — en papel; abstractas e interfaces las mide el diagnóstico.
- ej19 Pool Puzzle Of76 — puzzle de nicho (opcional por regla).
- lib31 constructor de Car, lib32 constructores de Duck — constructores son
  80%: se hacen EN EL CHAT al repasar el cap. 9 (paso 3 del plan).

**Diferido**: Ready-Bake de `GameHelper` — código para copiar, no para
aprender; el juego StartupBust no se va a correr.

**Spoilers del INICIO RÁPIDO**: pág. 319-321, 388-391, 538-540 (cap. 7) y
620-624 (cap. 8) — capítulos cerrados o ejercicios dados de baja. Quedan
197-199, 257 y 260-263 para el próximo triage.

Los archivos quedan en ejercicios/. Rescate: si el concepto se cae en un
examen, UN repaso nuevo a ~3 días.
