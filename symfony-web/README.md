# Symfony Web en VS Code

[Volver al inicio](../README.md) · [Bloque final para una petición libre](../prompts/bloque-final.md) · [Trucos de Copilot](../guias/trucos-vscode.md)

**¿Tienes un plan escrito?** Usa `/web-plan` para ejecutarlo. Si sabes qué quieres que pase en pantalla y aún no hay plan, empieza por `/web-cambio`.

| Situación | Ejemplo para el chat |
| --- | --- |
| [Ejecutar un plan existente](web-plan/SKILL.md) | `/web-plan PLAN.md` |
| [Añadir una funcionalidad](web-cambio/SKILL.md) | `/web-cambio En /facturas, conserva el filtro de estado al paginar. Al limpiarlo vuelve a la página 1.` |
| [Arreglar un fallo](web-bug/SKILL.md) | `/web-bug Al editar el perfil con un correo repetido, redirige sin guardar. Debe mantener los datos y mostrar el error junto al correo.` |
| [Probar y revisar antes de subir](web-revisar/SKILL.md) | `/web-revisar preparado Solo el propietario puede editar, incluso entrando por URL directa.` |

## Instalar

Copia las cuatro carpetas `web-*` de este directorio a `~/.copilot/skills/` o a `%USERPROFILE%\.copilot\skills\` en Windows. Debe quedar, por ejemplo, `~/.copilot/skills/web-plan/SKILL.md`. Abre tu proyecto Symfony en VS Code e inicia un chat nuevo con Copilot. Escribe `/web-` y selecciona la tarea. También puedes copiar el cuerpo de cada archivo debajo de la cabecera YAML.

## Cómo ahorrar contexto

- Si el plan es largo, indica la ruta y la sección, por ejemplo `/web-plan docs/PLAN.md sección 3, alta de clientes`. Copilot debe respetar las reglas comunes y limitar la tarea a esa sección. Sin sección debe completar el plan.
- Para retomar en el mismo chat escribe `Continúa`. En uno nuevo usa `/web-plan PLAN.md` con las tres líneas de avance anteriores. Comprueba en el diff dónde se quedó.
- Para aprender sin editar, prueba `/web-bug solo diagnóstico` o `/web-cambio solo plan` con tu caso.
- `/web-revisar` acepta los [mismos alcances de Git](../README.md#qué-diff-se-revisa) que los comandos de API. Si solo tienes una captura o una traza, usa `/web-bug`.

Los ejemplos usan rutas ficticias. Para formularios, comprueba los datos guardados y lo que ve el usuario después del envío. Una prueba HTTP por sí sola no comprueba una interacción JavaScript. Consulta [formularios](https://symfony.com/doc/current/forms.html) y [pruebas funcionales de Symfony](https://symfony.com/doc/current/testing.html).
