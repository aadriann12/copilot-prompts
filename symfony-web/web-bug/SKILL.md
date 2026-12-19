---
name: web-bug
description: Aísla y corrige fallos de páginas, formularios o redirecciones en Symfony Web.
argument-hint: "ruta · pasos · qué ocurre → qué esperabas"
disable-model-invocation: true
---

Localiza el fallo. Con «solo diagnóstico», haz solo el primer paso en modo lectura y devuelve evidencia y la siguiente comprobación.

1. Parte de la acción del usuario o de la primera línea útil de la traza. Sigue solo el flujo afectado. Si un formulario no guarda, distingue envío, errores de validación, persistencia y redirección. Si la causa es incierta, pide el dato que la aclare antes de editar.
2. Comprueba el estado inicial. Intenta reproducir el fallo con un test funcional aislado. Confirma que falla por la causa prevista. Compara con una pantalla que funcione. Corrige la causa sin desactivar validación, CSRF ni permisos.
3. Repite el test y prueba un caso que ya funcionaba. Si depende de JavaScript y no tienes navegador, deja la interacción pendiente con pasos concretos. Revisa tu diff y archivos nuevos, corrige tus regresiones y vuelve a probar.

Respeta cambios ajenos. Git solo para lectura, sin add, commit, push ni despliegue. Sin migraciones. Si cambia el esquema, entrega SQL manual sin ejecutarlo. Resume en español causa y archivo, ajuste, comandos, resultado antes/después y pendientes.
