---
name: api-postman
description: Genera una colección Postman v2.1 importable para las operaciones HTTP afectadas por el diff. No envía peticiones.
argument-hint: "opcional · local | preparado | rama <base> · regla de negocio o URL de pruebas"
disable-model-invocation: true
---

Prepara una colección Postman v2.1 para el diff. No envíes peticiones, sobrescribas archivos ni modifiques Git.

Por defecto usa el diff adjunto o seleccionado y, si falta, `git diff` (sin preparar). Un alcance explícito tiene prioridad.

- `local` → `git diff HEAD` y nuevos pertinentes de `git status --short -uall`, sin secretos.
- `preparado` → `git diff --cached` y `git show :ruta` para leer el índice.
- `rama <base>` → verifica la base local y usa `git diff <base>...HEAD` y `git show HEAD:ruta`.

Indica alcance y exclusiones según `git status --short`. Si el diff está vacío, avisa y termina. Si no puedes leer el diff completo, pide lo que falte y detente.

1. Identifica las operaciones afectadas. Confirma método, ruta, formato, autenticación, permisos y resultado en contrato, tests y ticket. Si falta una regla decisiva, pregunta. Sin efecto HTTP, indica qué probar por otro medio y termina sin archivo.
2. Crea solo `<tarea>.postman_collection.json` con `info.name`, `info.schema`, `item` y `variable`. Sin permiso de escritura, entrega el JSON completo. Deja los tokens vacíos y `{{baseUrl}}` vacía si falta. Usa `noauth` para anónimos. Si falta una variable necesaria, registra solo su nombre y llama a `pm.execution.skipRequest()` en el script previo de esa petición.
3. Por regla, prueba éxito y el rechazo, límite o regresión pertinente. En `pm.test` exige estado exacto y efecto observable, incluidos campos prohibidos. Verifica persistencia releyendo cuando sea posible. Para escribir o borrar usa solo datos desechables e IDs validados de esta ejecución. Prevé limpieza segura.
4. Valida JSON, variables y scripts sin red. Resume en español archivo, configuración, cobertura y pendientes. Distingue generación, ejecución y omisiones.
