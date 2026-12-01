# Configurar el vault de Obsidian "Java" (`~/Documents/Java`)

El vault vive en `~/Documents/Java` (bóveda "Java"), la MISMA ruta en los dos PCs:
`/nota` la busca ahí. NO viaja por git: solo llega
a otro PC con Obsidian Sync. Vos escribís borradores; Claude los corrige,
los divide en notas y las ordena con `/nota`.

## 1. En el PC donde ya existe el vault

- [ ] Obsidian → *Abrir carpeta como bóveda* → `~/Documents/Java`.
- [ ] Ajustes → *Plantillas* → ubicación de la carpeta de plantillas: `90 Plantillas`.
- [ ] Ajustes → *Archivos y enlaces* → ubicación de notas nuevas: `00 Bandeja`.
- [ ] Ajustes → *Sync* → crear una bóveda remota nueva (cifrado de extremo a extremo, contraseña en 1Password) y conectarla.
      Por qué: sin Sync el vault queda SOLO en ese PC.

## 2. En el otro PC

- [ ] Crear la carpeta vacía `~/Documents/Java` y abrirla con *Abrir carpeta como bóveda* (NO "Crear bóveda nueva": arma OTRA carpeta adentro y queda `Java/Java`).
- [ ] Ajustes → *Sync* → conectar la bóveda remota del paso 1 y esperar a que bajen los archivos.
      Ojo: si el vault ya está en Sync, no le pidas a Claude que vuelva a crear la estructura: se duplicaría. Si NO está en Sync todavía, Claude la crea en este PC y el Sync se activa desde acá (paso 1).
- [ ] Repetir los ajustes de *Plantillas* y *Archivos y enlaces* (algunos no se sincronizan solos).

## 3. Cada nota nueva

- [ ] Escribí el borrador en `00 Bandeja`, DE MEMORIA (sin mirar la guía ni el libro): eso es lo que fija.
      Por qué: copiar no entrena el recuerdo; intentar acordarte sí, aunque salga con errores.
- [ ] Sin formato ni plantilla: como te salga, todas las ideas juntas si querés.
- [ ] Corré `/nota` (procesa toda la Bandeja) y LEÉ en el chat qué estaba mal: ahí está el aprendizaje.

## Carpetas

| Carpeta | Para qué |
| --- | --- |
| `Inicio.md` | Índice: una sección por tema, con el enlace a cada nota |
| `00 Bandeja` | Tus borradores. Claude la deja vacía al procesar |
| `10 Conceptos/NN Tema` | Las notas, una subcarpeta por tema (mismo orden que `Inicio.md`) |
| `20 Mapas` | Mapa propio de un tema cuando junta ~7 notas |
| `90 Plantillas` | La plantilla *Concepto* (la usa Claude) |
