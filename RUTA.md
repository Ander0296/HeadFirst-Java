# RUTA — el plan completo: del libro al primer empleo

Este archivo define las FASES del proyecto. La fase actual siempre está
marcada con (⬅ FASE ACTUAL). Claude lo lee para saber hacia dónde va
todo y puede "plantar semillas": al explicar un tema, mencionar en una
línea dónde se va a usar más adelante (ej: "esto reaparece en los tests
con JUnit, Fase 3"). Los detalles finos de cada fase se definen AL
LLEGAR a ella, con el profe proponiendo lo más vigente en ese momento.

## Lo que NUNCA cambia (en todas las fases)

- Las sesiones numeradas, Engram, GUIA-JAVA.md y EJERCICIOS.md.
- Yo escribo todo el código a mano; Claude explica, corrige y guía.
- Los repasos: Anki diario + `/examen` cada ~2 semanas + UN repaso de lo
  que sale mal (reforma "práctica liviana", 2026-11-30).
- git pull al empezar / git push al terminar (dos PCs).
- Todo en español; todo inglés citado va con su traducción al lado.

## FASE 1 — El libro (⬅ FASE ACTUAL)

Objetivo: terminar Head First Java ENTENDIENDO, no solo leyendo.
Cómo (reforma "práctica liviana", 2026-11-30): tanda primero con
traducción fiel en el vault; ejercicios del libro en el chat; UN programa
por capítulo; repasos solo de lo que sale mal; tope de 3 cosas abiertas.

### PLAN DE REGRESO — ACTIVO (desde 2026-11-30, tras 5 semanas sin libro)

Decisión: NO se reinicia el libro (serían ~4-5 meses sin material nuevo,
y releer fija poco). En cambio:
1. [x] Borrón de deuda con `/pendientes` (2026-11-30): bajas de 15
   repasos y 6 ejercicios; se conservó el ej20 (== vs. equals).
2. [x] Diagnóstico: `/examen` en frío de los caps. 1-9 (2026-11-30).
   Flojos: cap. 5 (parseInt), caps. 7-8 (getClass, downcast, interface
   vs. abstracta), cap. 9 (encadenamiento de constructores).
REORDENADO el 2026-11-30 (decisión del usuario, tras el diagnóstico: los
caps. 1-6 salieron firmes y lo que lo hace sentir perdido son los 7-9):
3. [ ] **Relectura SELECTIVA con traducción fiel de los caps. 7 y 8**,
   ANTES de seguir con el 9. No el capítulo entero: Claude saca de la
   guía (y de GUIA-ARCHIVO.md) los rangos de páginas de los conceptos
   que se cayeron (polimorfismo + `getClass()`, cast hacia abajo, clase
   abstracta vs. interface, por qué una sola `extends`) y el usuario
   trae solo esos. Tandas chicas; ejercicios del libro en el chat.
   Elegida la selectiva (no el cap. 7 entero) el 2026-11-30, java-s156:
   ~100 pág. (~19 tandas) contra ~150 (~28). Si un tramo se apoya en una
   página salteada, se agrega en el momento. TRAMOS (marcar al terminar):
   - [x] T1 pág. 493-500: qué método corre; compilador vs. JVM (Ses. #90-91) → Sesión #129, 30/11
   - [ ] T2 pág. 514-520: polimorfismo, arreglos y argumentos (#94-95) → 512-516 en la Sesión #130 (22/12); falta 517-520
   - [ ] T3 pág. 541-557: clases y métodos abstractos (#100-102)
   - [ ] T4 pág. 565-591: Object, `getClass()`, cast hacia abajo (#104-109)
   - [ ] T5 pág. 591-609: herencia múltiple, interfaces, cuándo cada una (#110-112)
   - [ ] T6 pág. 662-685: encadenamiento de constructores y `super()` (#124-128)
4. [ ] Volver al cap. 9 en la pág. 687, directo después del T6.
5. [ ] Repaso de los caps. 1-6 con el vault, RÁPIDO y opcional
   (intercalado cuando no haya tanda): Claude da la lista de conceptos,
   el usuario escribe de memoria en `00 Bandeja`, `/nota` corrige. El
   cap. 5 primero (`parseInt` salió flojo).
Termina cuando el paso 4 arranca: se borra esta sección y se anota en Engram.

Termina la fase cuando: último capítulo explicado + nada abierto en
EJERCICIOS.md.

## FASE 2 — Consolidación (2 a 4 semanas, apenas termine el libro)

Objetivo: demostrar que puedo construir algo completo SIN el libro.
- PROYECTO INTEGRADOR: una aplicación de consola real que combine todo
  (clases, herencia, interfaces, colecciones, excepciones, archivos).
  El tema lo elegimos juntos al llegar — idealmente algo que me guste,
  se aprende más. La diseño PRIMERO en UML (diagramas/, puente con el
  proyecto UML-Java) y recién después la escribo. Claude hace de
  cliente y de revisor de código, NO de programador.
  ORDEN: el proyecto UML-Java está en pausa y se retoma ANTES de este
  integrador — para diseñarlo en UML primero hay que tener UML. Al
  cerrar F1: primero se reactiva UML-Java (desde uml-s10, contenido
  desde el principio del libro), después se arma el integrador.
- ENTREVISTA SIMULADA #1: Claude me hace preguntas de entrevista
  junior usando la tabla de vocabulario de GUIA-JAVA.md (el concepto
  en inglés, yo lo explico en español y digo el término en inglés).
- Los repasos individuales que queden vivos se terminan en esta fase;
  de acá en adelante, solo repasos integradores.
Termina cuando: el proyecto funciona, está en GitHub con un README
claro, y la entrevista simulada sale decente.

## FASE 3 — Herramientas del trabajo real

Objetivo: cerrar la brecha entre "sé Java" y "puedo trabajar de esto".
Temas, en orden tentativo (el profe propone recursos actualizados al
llegar a cada uno):
1. IntelliJ IDEA — el IDE que usan casi todas las empresas.
2. Maven o Gradle — cómo se construyen los proyectos de verdad.
3. JUnit 5 — tests automáticos: lo que más distingue a un junior
   preparado de uno que solo leyó un libro.
4. SQL + JDBC — bases de datos.
5. Spring Boot básico — el framework backend número 1 en Java.
Método: igual que ahora, pero el "libro" pasa a ser documentación
oficial, tutoriales o un libro nuevo que el profe proponga en ese
momento. Cada herramienta se practica SOBRE el proyecto integrador:
se le agregan tests, se migra a Maven, se le conecta base de datos...
Termina cuando: el proyecto integrador quedó con build, tests y base
de datos, y entiendo qué hace cada pieza.

## FASE 4 — Portafolio y búsqueda de empleo

Objetivo: conseguir el primer empleo.
- 2-3 proyectos en GitHub, cada uno con README claro: qué hace, cómo
  correrlo, qué aprendí haciéndolo.
- CV y LinkedIn redactados con Claude, apoyados en los proyectos.
- Katas / ejercicios tipo entrevista (2-3 por semana).
- ENTREVISTAS SIMULADAS periódicas, cada vez más exigentes: preguntas
  técnicas + "contame tu proyecto" + algo de código en vivo.
- Aplicar a vacantes junior / trainee / practicante mientras sigo
  estudiando (no esperar a "estar listo": nadie se siente listo).
Termina cuando: firmo el contrato.

## Decisiones que se toman AL LLEGAR (a propósito no se fijan hoy)

- El tema exacto del proyecto integrador (Fase 2).
- Qué recursos usar en Fase 3: cambian rápido; el profe busca lo
  vigente en ese momento y lo propone con opciones.
- Si conviene un segundo libro o solo documentación (Fase 3).
- El orden fino de Fase 4 según cómo esté el mercado en ese momento.
