# EJERCICIOS — JAVA (Head First Java, 3ra ed.)

Solo lo VIVO: pendientes [ ], en curso [~], repasos no cumplidos y
CONCEPTOS DOMINADOS. Lo cerrado vive en EJERCICIOS-ARCHIVO.md, que NO se
lee al inicio. Estados: [ ] · [~] · [x] (fecha). Corrección escrita acá:
MÁXIMO 3 líneas, el detalle al chat. Los punteros dicen "de la guía",
nunca "de GUIA-JAVA.md" (las sesiones viejas migran y mentirían).
TOPE: máximo 3 cosas abiertas (ejercicios + repasos). Borrón de deuda
aplicado el 2026-11-30 (ver PENDIENTES.md, DADAS DE BAJA).

FORMATOS (copiar y llenar):

EJERCICIO #NN — [tema] (Ubicación pág. X, Sesión #Y) — [ ] pendiente
Tipo: programa desde cero | completar/corregir código | conceptual | mini-diseño
Arranque: ejercicios/ejNN-nombre/ | Si te trabás: Sesión #Y de la guía

REPASO — [nombre] (rX) — programado: AAAA-MM-DD — [ ] pendiente
Arranque: ejercicios/repasos/... (desde cero, sin mirar el original) (lo crea `/repaso`)

# ============================================================
# EJERCICIOS ABIERTOS (tope 3: hoy ej20 + 2 repasos = 3, LLENO)
# ============================================================

EJERCICIO #20 — RE-ESTUDIO "¿quién compara y qué compara?" (== vs. equals() vs. toString()) — [ ] pendiente
Tipo: programa desde cero + tabla de predicciones
Arranque: ejercicios/ej20-quien-compara/ | Si te trabás: Sesiones #104 y #55 de GUIA-ARCHIVO.md (releerlas ANTES)
Motivo: r1 y r1 bis de "== vs. equals()" mal dos veces seguidas. Si sale MAL, UN repaso a ~3 días; si sale bien, se cierra.

# ============================================================
# REPASOS PROGRAMADOS (ordenados por fecha: el de arriba es el que toca)
# ============================================================

Entra un repaso solo cuando una práctica sale MAL o un concepto se cae en
un `/examen`: UNO, a ~3 días. El arranque lo crea `/repaso` en el momento.

REPASO — CONCEPTO "el compilador mira la referencia, la JVM mira el objeto" (getClass + cast hacia abajo) — programado: 2026-12-03 — [ ] pendiente
Arranque: ejercicios/repasos/concepto-compilador-vs-jvm-r4.md (lo crea `/repaso`; caso NUEVO)
EXAMEN 30/11: `Woof` bien, pero `getClass()` con `Animal a = new Dog()` dijo "Animal" (2ª caída en examen) y arregló `a.fetch()` agregando el método al padre en vez de `((Dog) a).fetch()`. Mirar: que `getClass()` sea `class Dog`, el downcast y cuándo da `ClassCastException`. ToDo/entregar-un-ejercicio.md (Nivel 3).

REPASO — CONCEPTO "interface vs. clase abstracta" — programado: 2026-12-03 — [ ] pendiente
Arranque: ejercicios/repasos/concepto-interface-vs-abstracta-r2.md (lo crea `/repaso`; caso NUEVO)
EXAMEN 30/11: "no recuerdo la diferencia" (06/10 había salido a medias). Mirar: que diga qué puede tener cada una, una sola `extends` vs. muchas `implements`, y que mire los `extends` existentes ANTES de elegir.


# ============================================================
# CONCEPTOS DOMINADOS (entra un concepto SÓLIDO en dos /examen distintos)
# ============================================================

- Compile-time vs. runtime: un programa bien anidado COMPILA aunque tenga un bucle infinito; eso es un problema de EJECUCIÓN.
- Toda instrucción ejecutable (`while`, `if`...) vive DENTRO de un método (con cualquier nombre), nunca suelta en la clase.
- `main` es un MÉTODO (`public static void main(String[] args)`), no una clase: la JVM lo busca dentro de la clase que se nombra en `java NombreClase`. Cualquier cantidad de clases puede tenerlo; los demás `main` se ignoran.
- Una clase sin `main` compila igual: `main` no lo exige el compilador, solo hace falta para ARRANCAR. Sin él da error al EJECUTAR (`Main method not found in class X`); `Could not find or load main class X` es otra cosa (carpeta o nombre equivocados).
- `+` entre un String y otra cosa CONCATENA (une texto): `"Dog: " + name` → `Dog: Fido`. `{2, 4, 6, 8}` con `int[]` es un ARREGLO, no una lista.
- Antes de decir qué hace un `if`/`while`, EVALUAR la condición con el valor real (x = 22 → `22 < 15` es falso); un `while` cuya variable nunca cambia es un bucle infinito.
