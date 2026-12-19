---
name: api-cambio
description: Implementa una funcionalidad de Symfony o API Platform con un ejemplo del proyecto y pruebas. Admite solo plan.
argument-hint: "operación · quién · resultado esperado · qué conservar"
disable-model-invocation: true
---

Implementa la tarea. Si falta el objetivo, pide entrada y resultado. Con «solo plan», limita el análisis al paso 1 sin editar y propón en español hasta cuatro pasos con archivo, cambio y prueba.

1. Lee la operación y un ejemplo con su test. Amplía solo por dudas concretas. Confirma versiones en `composer.lock` si afectan a la sintaxis. Aclara permisos, datos o contrato ambiguos antes de editar.
2. Cambia solo lo necesario. Sigue la entrada hasta la salida real. Comprueba los grupos y validaciones efectivos de esa operación. En escrituras identifica quién persiste y evita duplicar efectos. Conserva el resto del contrato y los cambios ajenos.
3. Revisa el diff. Adapta o añade una prueba de éxito y otra del rechazo o límite más relevante. Comprueba el efecto de negocio. Ejecuta las pruebas pertinentes solo en un entorno aislado, sin servicios reales.

No modifiques Git ni crees migraciones. Si cambia el esquema, entrega SQL manual del motor confirmado sin ejecutarlo. Resume en español cambio, archivo, comandos, resultados y pendientes.
