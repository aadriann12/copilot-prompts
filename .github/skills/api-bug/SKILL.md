---
name: api-bug
description: Reproduce y corrige un fallo de la API con una prueba de regresión. Admite solo diagnóstico.
argument-hint: "método y ruta · entrada o traza limpia · actual → esperado"
disable-model-invocation: true
---

Corrige el fallo. Con «solo diagnóstico», limita el trabajo al paso 1 sin editar. Indica en español evidencia, hipótesis y prueba decisiva.

1. Desde la petición o primera línea propia de la traza, sigue el valor hasta la primera desviación. Lee solo fragmentos relevantes. Si falta el resultado esperado o la causa es incierta, pide el dato decisivo antes de editar.
2. Comprueba el estado inicial. Intenta reproducirlo con un test de regresión que falle por el motivo descrito. Usa datos ficticios, entorno aislado y dobles para servicios externos.
3. Compara con un flujo que funcione. Corrige la causa siguiendo el patrón del proyecto. Si tocas código compartido, revisa otros usos. Conserva cambios ajenos, permisos, validaciones y aserciones.
4. Repite la prueba y un caso que ya funcionaba. Verifica el resultado observable, incluida la persistencia si procede. Revisa tu diff y archivos nuevos, corrige tus regresiones y vuelve a probar.

Git solo para lectura, sin add, commit, push ni despliegue. Sin migraciones. Para cambios de esquema entrega SQL manual del motor confirmado, sin ejecutarlo. Resume en español causa y archivo, arreglo, comandos, resultados antes/después y cómo verificar lo pendiente.
