---
name: api-bug
description: Reproduce y corrige un fallo de la API con una prueba de regresión. Admite solo diagnóstico.
argument-hint: "método y ruta · entrada o traza limpia · actual → esperado"
disable-model-invocation: true
---

Corrige el fallo. Con «solo diagnóstico», limita el trabajo al paso 1 sin editar. Indica en español evidencia, hipótesis y prueba decisiva.

1. Desde la petición o primera línea propia de la traza, sigue el valor hasta la primera desviación. Lee solo fragmentos relevantes. Si falta el resultado esperado o la causa es incierta, pide el dato decisivo antes de editar.
2. Intenta reproducirlo con una prueba de regresión del proyecto. Comprueba que falla por el motivo descrito. Usa datos ficticios, entorno de test aislado y dobles para servicios externos.
3. Corrige la causa con el menor cambio posible. Respeta los cambios ajenos. Revisa el diff, repite la prueba y comprueba un caso relacionado que ya funcionaba. No debilites permisos, validaciones ni aserciones.

No modifiques Git ni crees migraciones. Para cambios de esquema entrega SQL manual del motor confirmado, sin ejecutarlo. Resume en español causa y archivo, arreglo, comandos, resultados antes/después y cómo verificar lo pendiente.
