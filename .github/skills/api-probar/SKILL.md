---
name: api-probar
description: Ejecuta verificaciones del diff sin editar código. Relaciona cada comportamiento cambiado con pruebas reales y huecos.
argument-hint: "opcional · local | preparado | rama <base> · criterio del ticket"
disable-model-invocation: true
---

Comprueba los cambios en el backend. No edites código, pruebas ni Git. No apliques SQL ni migraciones.

Por defecto usa el diff adjunto o seleccionado y, si falta, `git diff` (sin preparar). Un alcance explícito tiene prioridad.

- `local` → `git diff HEAD` y nuevos pertinentes de `git status --short -uall`, sin secretos.
- `preparado` → `git diff --cached` y `git show :ruta` para leer el índice.
- `rama <base>` → verifica la base local y usa `git diff <base>...HEAD` y `git show HEAD:ruta`.

Indica alcance y exclusiones según `git status --short`. Si el diff está vacío, avisa y termina. Si no puedes leer el diff completo, pide lo que falte y detente.

1. Agrupa los cambios por comportamiento, incluidos servicios o tareas sin endpoint. Para cada uno identifica una prueba que detectaría el fallo y un caso previo que deba seguir funcionando.
2. Encuentra comandos reales en la documentación, Composer o CI. Ejecuta las pruebas específicas y los controles pertinentes disponibles (sintaxis PHP, análisis estático, suite del módulo). Amplía si hay código compartido. Usa solo entornos aislados, sin servicios reales ni herramientas que reescriban archivos.
3. Los tests se ejecutan sobre el árbol de trabajo. Si difiere de lo revisado, indica la diferencia y deja pendiente la comprobación de la versión exacta. No apartes cambios.

Devuelve en español una fila por comportamiento con prueba, resultado y evidencia. Lista los comandos una sola vez. Separa fallos, omisiones y casos sin cubrir. Si falta entorno, da el siguiente paso reproducible. Una revisión estática no acredita el comportamiento.
