---
name: web-bug
description: Aísla y corrige fallos de páginas, formularios o redirecciones en Symfony Web.
argument-hint: "ruta · pasos · qué ocurre → qué esperabas"
disable-model-invocation: true
---

Localiza el fallo. Con «solo diagnóstico», haz solo el primer paso en modo lectura y devuelve evidencia y la siguiente comprobación.

1. Parte de la acción del usuario o de la primera línea útil de la traza. Sigue solo el flujo afectado. Si un formulario no guarda, distingue envío, errores de validación, persistencia y redirección. Si la causa es incierta, pide el dato que la aclare antes de editar.
2. Intenta reproducir el fallo con un test funcional aislado. Confirma que falla por la causa prevista. Corrígela sin desactivar validación, CSRF ni permisos.
3. Revisa el diff, repite el test y prueba un caso que ya funcionaba. Si depende de JavaScript y no tienes navegador, deja la interacción pendiente con pasos concretos.

Respeta cambios ajenos. No modifiques Git ni crees migraciones. Si cambia el esquema, entrega SQL manual sin ejecutarlo. Resume en español causa y archivo, ajuste y resultado antes/después.
