---
name: web-cambio
description: Añade una función a una página o formulario de Symfony Web.
argument-hint: "página · quién · acción → resultado visible"
disable-model-invocation: true
---

Implementa la funcionalidad descrita. Si falta el resultado esperado, pregunta. Si hay un plan, sigue su sección aplicable. Con «solo plan», propón hasta cuatro pasos verificables sin editar.

1. Revisa el estado inicial. Localiza la ruta y una pantalla parecida. Lee solo los fragmentos del controlador, servicio, formulario, Twig o JavaScript que intervengan. Si tocas algo compartido, comprueba los otros usos.
2. Reutiliza el patrón y los estilos existentes. Aplica permisos en servidor. En formularios conserva CSRF, validación, mensajes y redirección. Evita escrituras duplicadas.
3. Adapta o añade un test funcional. Comprueba éxito y un rechazo en un entorno aislado. Verifica qué ve el usuario y qué se guarda. Para JavaScript indica si falta probar la interacción real. Revisa tu diff y archivos nuevos, corrige tus regresiones y repite las pruebas.

Respeta cambios ajenos. Git solo para lectura, sin add, commit, push ni despliegue. Sin migraciones. Si cambia el esquema, entrega SQL manual sin ejecutarlo. Resume en español archivo, cambio, motivo, comando, resultado y pendientes.
