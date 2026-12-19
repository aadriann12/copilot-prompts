---
name: api-cambio
description: Implementa una funcionalidad de Symfony o API Platform con un ejemplo del proyecto y pruebas. Admite solo plan.
argument-hint: "operación · quién · resultado esperado · qué conservar"
disable-model-invocation: true
---

Implementa la tarea. Si falta el objetivo, pide entrada y resultado. Con «solo plan», limita el análisis al paso 1 sin editar y propón en español hasta cuatro pasos con archivo, cambio y prueba.

1. Revisa el estado inicial. Desde la operación, sigue la entrada hasta la respuesta y los efectos reales. Busca por símbolo un caso similar, su test y los usos compartidos. Confirma versiones en `composer.lock` si importan. Aclara reglas ambiguas antes de editar.
2. Reutiliza el patrón que encaje. Si necesitas otro, explica por qué. Limita el diff al requisito. Comprueba grupos y validaciones efectivos por operación. En escrituras identifica quién persiste y evita duplicar efectos. Conserva contratos y cambios ajenos.
3. Adapta o añade pruebas de éxito y de rechazo o regresión. Ejecútalas en un entorno aislado, sin servicios reales. Comprueba los datos, no solo el estado HTTP. Si debe persistir un cambio, relee el valor. Revisa el diff y los archivos nuevos, corrige tus regresiones y repite las pruebas afectadas.

Git solo para lectura, sin add, commit, push ni despliegue. Sin migraciones. Si cambia el esquema, entrega SQL manual del motor confirmado sin ejecutarlo. Resume en español cambio, motivo, archivo, comandos, resultados y cómo verificar lo pendiente.
