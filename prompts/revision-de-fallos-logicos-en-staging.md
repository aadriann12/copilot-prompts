# Revisión de fallos lógicos en staging

Detecta posibles fallos lógicos y regresiones en los cambios preparados para el commit y presenta los hallazgos para que puedas validarlos.

## Prompt

Revisa `git diff --cached` para detectar fallos lógicos y funcionales en los cambios preparados para el próximo commit. Si un archivo también tiene cambios sin preparar, usa `git show :ruta/del/archivo` para leer y citar la versión del índice.

Revisa el código relacionado y amplía el contexto únicamente cuando sea necesario para comprender la lógica de negocio, el flujo de ejecución y las dependencias afectadas. Utiliza implementaciones similares del proyecto como referencia.

Presta especial atención a:

* Roles, permisos y condiciones de acceso incorrectas.
* Validaciones ausentes o incorrectas.
* Condiciones lógicas erróneas y comportamientos inesperados.
* Casos límite y estados inconsistentes.
* Regresiones en funcionalidades existentes.

Por cada posible fallo, indica:

* Archivo, método y línea.
* Descripción del problema y escenario en el que ocurriría.
* Motivo por el que consideras que puede ser incorrecto.
* Gravedad del problema.

Distingue entre errores comprobados y posibles errores que dependan de reglas de negocio. Si desconoces si un comportamiento es intencionado, pregúntame antes de considerarlo un fallo definitivo.

No inventes problemas ni confundas preferencias técnicas con errores funcionales. No modifiques código ni el estado de Git. Presenta los hallazgos de forma concisa y numerada para que pueda confirmar o descartar cada uno antes de realizar correcciones.
