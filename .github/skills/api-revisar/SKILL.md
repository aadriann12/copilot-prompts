---
name: api-revisar
description: Busca bloqueos demostrables en el diff antes del commit o push y contrasta el ticket. Solo lectura.
argument-hint: "opcional · local | preparado | rama <base> · criterio del ticket"
disable-model-invocation: true
---

Revisa en solo lectura si el cambio introduce un fallo que deba frenar la entrega. No edites, ejecutes la aplicación ni modifiques Git.

Por defecto usa el diff adjunto o seleccionado y, si falta, `git diff` (sin preparar). Un alcance explícito tiene prioridad.

- `local` → `git diff HEAD` y nuevos pertinentes de `git status --short -uall`, sin secretos.
- `preparado` → `git diff --cached` y `git show :ruta` para leer el índice.
- `rama <base>` → verifica la base local y usa `git diff <base>...HEAD` y `git show HEAD:ruta`.

Indica alcance y exclusiones según `git status --short`. Si el diff está vacío, avisa y termina. Si no puedes leer el diff completo, pide lo que falte y detente.

1. Contrasta cada requisito disponible con el diff. Sigue solo las llamadas necesarias para demostrar un problema introducido o un requisito incumplido. Busca archivos olvidados, errores de ejecución, accesos indebidos, pérdida o duplicación de datos y rupturas de contrato. Ignora estilo y mejoras ajenas.
2. Intenta refutar cada hallazgo con el código existente. Para bloquear exige archivo y línea o símbolo, entrada concreta, resultado esperado frente al real y consecuencia grave o incumplimiento del ticket. Una regla desconocida es una duda.
3. Abre en español con **BLOQUEAR**, **REVISIÓN INCOMPLETA** si falta evidencia esencial, o **SIN BLOQUEOS DETECTADOS**. Ordena los fallos por impacto e indica cómo reproducir cada uno. Separa dudas y pruebas pendientes. Si el alcance excluye cambios, limita el veredicto a lo leído. No des por pasadas pruebas sin resultados.
