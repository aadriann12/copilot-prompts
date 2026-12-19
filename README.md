# Copilot para Symfony y API Platform

**¿Qué estás haciendo ahora?** Elige una fila. Escribe `/api-` en el chat de Copilot de VS Code y completa la petición en una frase. Puedes empezar directamente por cualquiera de los cinco comandos.

| Estoy… | Comando | Ejemplo con una API ficticia |
| --- | --- | --- |
| Añadiendo algo | [`/api-cambio`](.github/skills/api-cambio/SKILL.md) | `/api-cambio GET /pedidos permite filtrar por estado. Sin filtro conserva la paginación y la visibilidad actuales.` |
| Arreglando un fallo | [`/api-bug`](.github/skills/api-bug/SKILL.md) | `/api-bug PATCH /pedidos/42 con {"urgente":false} responde 200 pero al releer sigue en true. Debe quedar en false.` |
| Comprobando lo que he tocado | [`/api-probar`](.github/skills/api-probar/SKILL.md) | `/api-probar local` ejecuta pruebas disponibles y señala huecos. |
| Preparando pruebas HTTP | [`/api-postman`](.github/skills/api-postman/SKILL.md) | `/api-postman El propietario ve el detalle. Otro cliente recibe 404.` genera la colección sin enviarla. |
| A punto de subir el cambio | [`/api-revisar`](.github/skills/api-revisar/SKILL.md) | `/api-revisar preparado El descuento solo se aplica una vez.` busca bloqueos sin editar. |

**Si solo quieres entender**, añade `solo diagnóstico` a `/api-bug` o `solo plan` a `/api-cambio`. Si ya tienes pruebas suficientes, pasa a la revisión. Para lógica sin HTTP, salta Postman.

## Instalar una vez en VS Code

1. [Descarga el ZIP](https://github.com/aadriann12/copilot-prompts/archive/refs/heads/main.zip) y descomprímelo. Dentro de `.github/skills/` están las cinco carpetas `api-*`. Si no ves `.github`, muestra los archivos ocultos.
2. Para uso personal, copia **las cinco carpetas completas** en `~/.copilot/skills/` (Windows, `%USERPROFILE%\.copilot\skills\`). Crea la carpeta si falta. Debe quedar, por ejemplo, `~/.copilot/skills/api-bug/SKILL.md`. Revisa cualquier copia anterior antes de reemplazarla.
3. Abre **el backend** en VS Code. Inicia un chat nuevo con el agente **Copilot**, escribe `/api-` y selecciona un comando. Para comprobar la instalación sin editar, prueba `/api-cambio solo plan` seguido de una tarea real.

Estas *skills* se invocan manualmente. El modelo se elige en el chat. Las [instrucciones generales](.github/copilot-instructions.md) son opcionales. En una sesión de Copilot puedes integrar las preferencias que quieras en `~/.copilot/copilot-instructions.md`. La regla de SQL manual es específica de este flujo. Para compartir la configuración con el equipo, acordad qué integrar en `.github/skills/` y `.github/copilot-instructions.md` del proyecto. Conservad las instrucciones existentes.

**¿No aparecen?** Busca `Chat: Open Customizations` → `Skills`, comprueba el nombre de la carpeta y la sesión activa. En versiones o equipos sin soporte, abre el enlace del comando, copia el texto debajo de la cabecera YAML y añade tu frase. [Formatos y ubicaciones en VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) · [Instrucciones personales y del proyecto](https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference).

## Qué diff se revisa

Se aplica a `/api-probar`, `/api-postman` y `/api-revisar`. Si has adjuntado un diff, úsalo tal cual. Un argumento de alcance explícito tiene prioridad.

| Qué quieres incluir | Ejemplo | Fuente |
| --- | --- | --- |
| Solo el diff | `/api-revisar` | Diff adjunto o seleccionado. En su defecto, `git diff` entre índice y archivos de trabajo. |
| Todo lo local antes de preparar | `/api-revisar local` | `git diff HEAD` más archivos nuevos pertinentes sin seguimiento. |
| El próximo commit | `/api-revisar preparado` | `git diff --cached` y versión del índice, aunque el archivo tenga más ediciones. |
| Commits de la rama antes del push o PR | `/api-revisar rama origin/main` | `git diff origin/main...HEAD`. Sustituye la base por la referencia actualizada de tu equipo. Excluye cambios locales sin commit. |

**Un diff vacío no significa que todo esté bien.** Mira `git status --short`. Tras `git add` usa `preparado`. Tras el commit usa `rama`. Si el código ejecutado difiere del revisado, la comprobación de esa versión sigue pendiente. [Cómo compara Git](https://git-scm.com/docs/git-diff) · [Contenido del índice](https://git-scm.com/docs/gitrevisions).

## Para el próximo ticket

- [Casos concretos para copiar](guias/casos.md) · Campo ausente, PATCH, permisos, filtros, Processor, SQL, revisión de un compañero y más.
- [Cómo ahorrar créditos y aprender del cambio](guias/trabajar-con-copilot.md) · Cuándo usar Haiku o Sonnet, qué contexto pasar y cómo explicar la solución.
- [Probar con Postman](guias/postman.md) · Ejemplo importable, variables, aserciones y cómo distinguir una prueba omitida de un éxito.
