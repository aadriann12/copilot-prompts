---
name: api-probar
description: Ejecuta verificaciones del diff sin editar código. Relaciona cada comportamiento cambiado con pruebas reales y huecos.
argument-hint: "opcional · local | preparado | rama <base> · criterio del ticket"
disable-model-invocation: true
---

Comprueba los cambios en el backend. No edites código, pruebas ni Git. No apliques SQL ni migraciones.

Usa el diff adjunto o seleccionado o, si falta, `git diff`. Un alcance explícito tiene prioridad.

- `local` → `git diff HEAD` y nuevos pertinentes de `git status --short -uall`, sin secretos.
- `preparado` → `git diff --cached` y `git show :ruta`.
- `rama <base>` → verifica la base local, usa `git diff <base>...HEAD` y `git show HEAD:ruta`.

Indica alcance y exclusiones según `git status --short`. Si el diff está vacío, detente. Si es inaccesible o incompleto, pide lo que falte y detente.

1. Agrupa por comportamiento, incluso sin endpoint. Identifica una prueba por cambio y una regresión relevante. Reutiliza pruebas comunes.
2. Encuentra comandos reales en la documentación, Composer o CI. Ejecuta las pruebas específicas y los controles pertinentes disponibles (sintaxis PHP, análisis estático, suite del módulo). Amplía si hay código compartido. Usa solo entornos aislados, sin servicios reales ni herramientas que reescriban archivos.
3. Los tests se ejecutan sobre el árbol de trabajo. Si difiere de lo revisado, indica la diferencia y deja pendiente la comprobación de la versión exacta. No apartes cambios.

En español, una fila por comportamiento con prueba, resultado y evidencia breve. Lista comandos una vez. Separa fallos, pruebas omitidas y casos sin cubrir. Si falta entorno, indica cómo probar. No cuentes la lectura como ejecución.
