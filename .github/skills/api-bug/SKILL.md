---
name: api-bug
description: Reproduce y corrige un fallo de la API con una prueba de regresión. Admite solo diagnóstico.
argument-hint: "método y ruta · entrada o traza limpia · actual → esperado"
disable-model-invocation: true
---

Localiza y corrige el fallo. Con «solo diagnóstico», haz únicamente el paso 1 en modo lectura. Devuelve en español evidencia, causa probable y la comprobación que la confirmaría o descartaría.

1. Parte de la petición o de la primera línea de la traza que pertenezca al proyecto. Sigue el valor hasta la primera diferencia entre lo esperado y lo observado. Si falta el resultado esperado o no puedes aislar la causa, pide el dato mínimo antes de editar.
2. Intenta reproducirlo con una prueba de regresión del proyecto. Comprueba que falla por el motivo descrito. Usa datos ficticios, entorno de test aislado y dobles para servicios externos.
3. Corrige la causa con el menor cambio posible. Respeta los cambios ajenos. Revisa el diff, repite la prueba y comprueba un caso relacionado que ya funcionaba. No debilites permisos, validaciones ni aserciones.

No modifiques Git ni apliques SQL o migraciones. Si hace falta cambiar el esquema, entrega solo SQL manual del motor confirmado. Resume en español causa y archivo, arreglo y resultados antes/después con comandos. Marca lo no ejecutado y cómo verificarlo.
