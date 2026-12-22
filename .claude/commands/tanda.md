---
description: Explica la tanda que pegué en Tanda actual.md del vault (repetible, una vez por tanda)
argument-hint: [opcional: qué hay en la tanda, ej "páginas 446-453 en texto" o "4 pantallazos"]
---

Tanda nueva. $ARGUMENTS

El texto lo pegué desde Obsidian en
`~/Documents/Java/50 Libro - Head First Java/Tanda actual.md`
(reemplazando la traducción anterior). Si hay pantallazos, están en la
raíz de `paginas/`. No entres a `paginas/leidas/`: eso ya está explicado.

Aplicá el **flujo por tanda** completo de CLAUDE.md (no lo leas con
Read: ya lo tenés cargado), respetando el presupuesto de contexto:

1. Leé el material de la tanda en orden de página.
2. TRADUCÍ FIEL Y COMPLETO cada página REESCRIBIENDO ENTERO el único
   archivo `~/Documents/Java/50 Libro - Head First Java/Tanda actual.md`
   (la tanda anterior se borra; flujo, paso 2):
   `## Página X`, traducción literal sin saltear nada (anotaciones a
   mano incluidas), el código idéntico, y tus aportes aparte en
   callouts `> [!tip] 🧑‍🏫 Del profe`. Nunca dentro del repo.
3. En el chat NO repitas la traducción: decime qué páginas quedaron,
   los puntos clave en una línea cada uno y lo que haga falta para
   entender. Si aparece sintaxis o una base que no vimos, frená y
   explicala primero.
4. Si la tanda trae ejercicios del libro, hacémelos EN EL CHAT (te
   contesto ahí). Archivo de arranque solo si hay que escribir un
   programa; los opcionales (crucigramas, puzzles) ofrecelos en una
   línea. Si la tanda cierra el capítulo, proponé su programa.
5. Verificá que entendí con 1-2 preguntas cortas antes de cerrar. Cuando
   las conteste y me corrijas, vaciá `Tanda actual.md` (CLAUDE.md, paso
   5-bis).

Cuando termines de explicar, en el mismo turno:
- si hubo pantallazos, movelos a `paginas/leidas/` (el texto del vault
  ya quedó reemplazado por la traducción);
- actualizá `GUIA-JAVA.md`: la sesión en FORMATO CORTO (5-8 bullets,
  máx ~15 líneas), el vocabulario nuevo y el INICIO RÁPIDO, incluida
  la línea **PRÓXIMA SESIÓN**;
- agregá 1-2 frases nuevas a `MECANOGRAFIA.md` y volcá cada frase
  NUEVA a su propio archivo de ttyper (append-only);
- agregá las tarjetas 80/20 de esta tanda a `ANKI.txt`
  (autocontenidas, separadas por tab);
- revisá si hace falta crear o actualizar un checklist de `ToDo/`;
- guardá en Engram los conceptos clave y la última página vista.

Cerrá con el bloque `▶ SIGUE` y **decidí vos si seguimos acá o
cortamos**, aplicando la regla "Cuándo cortar la sesión lo decide
Claude" de CLAUDE.md. Nunca me preguntes "¿seguimos?" a secas: decime
qué conviene y POR QUÉ en una línea (otra tanda acá, `/cambio` a sesión
limpia, o cerrar el día con `/cierre`). Yo puedo pedirte lo contrario,
pero la recomendación la ponés vos.

Si además se cumple alguno de los disparadores de `/examen` (regla
"Cuándo proponer /examen"), sumalo ahí en UNA línea.
