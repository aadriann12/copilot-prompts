---
name: web-cambio
description: Añade una función a una página o formulario de Symfony Web.
argument-hint: "página · quién · acción → resultado visible"
disable-model-invocation: true
---

Implementa la funcionalidad descrita. Si falta el resultado esperado, pregunta. Si hay un plan, sigue su sección aplicable. Con «solo plan», propón hasta cuatro pasos verificables sin editar.

1. Localiza la ruta y una pantalla parecida. Lee solo los fragmentos necesarios del controlador, servicio, formulario, Twig o JavaScript que intervengan.
2. Reutiliza el patrón y los estilos existentes. Aplica permisos en servidor. En formularios conserva CSRF, validación, mensajes y redirección. Evita escrituras duplicadas.
3. Revisa el diff. Adapta el test funcional más cercano y comprueba éxito y un rechazo en un entorno aislado. Verifica qué ve el usuario y qué se guarda.

Respeta cambios ajenos. No modifiques Git ni crees migraciones. Si cambia el esquema, entrega SQL manual sin ejecutarlo. Resume en español el cambio, la prueba y lo pendiente. No reproduzcas el código editado.
