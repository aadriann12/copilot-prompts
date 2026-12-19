---
name: api-cambio
description: Implementa una funcionalidad de Symfony o API Platform con un ejemplo del proyecto y pruebas. Admite solo plan.
argument-hint: "operación · quién · resultado esperado · qué conservar"
disable-model-invocation: true
---

Implementa el cambio descrito. Si falta el objetivo, pide un ejemplo de entrada y resultado. Con «solo plan», haz únicamente el paso 1 en modo lectura y propone en español hasta cuatro pasos con archivo, cambio y prueba.

1. Localiza la operación y un caso similar con su test. Confirma versiones en `composer.lock` si la sintaxis importa. Si hay ambigüedad sobre permisos, datos o contrato, pregunta antes de elegir.
2. Cambia solo lo necesario. Sigue la entrada hasta la salida real. Comprueba los grupos y validaciones efectivos de esa operación. En escrituras identifica quién persiste y evita duplicar efectos. Conserva el resto del contrato y los cambios ajenos.
3. Revisa el diff. Adapta o añade una prueba de éxito y otra del rechazo o límite más relevante. Comprueba el efecto de negocio. Ejecuta las pruebas pertinentes solo en un entorno aislado, sin servicios reales.

Sin operaciones de escritura en Git ni migraciones. Si cambia el esquema, entrega SQL manual del motor confirmado sin aplicarlo. Resume en español qué cambió y dónde, qué comando pasó o falló y qué falta comprobar.
