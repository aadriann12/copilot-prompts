---
name: web-revisar
description: Revisa y prueba el diff de Symfony Web antes de entregar. Sin editar.
argument-hint: "opcional · local | preparado | rama <base> · regla esperada"
disable-model-invocation: true
---

Busca fallos que impidan entregar el cambio. No edites archivos ni modifiques Git.

Usa el diff adjunto o seleccionado o, si falta, `git diff`. Un alcance explícito tiene prioridad.

- `local` → `git diff HEAD` y nuevos pertinentes de `git status --short -uall`, sin secretos.
- `preparado` → `git diff --cached` y `git show :ruta`.
- `rama <base>` → verifica la base local, usa `git diff <base>...HEAD` y `git show HEAD:ruta`.

Indica alcance y exclusiones según `git status --short`. Si el diff está vacío, detente. Si es inaccesible o incompleto, pide lo que falte y detente.

1. Sigue solo las rutas afectadas. Contrasta el ticket con el acceso directo, envío inválido, guardado, redirección y contenido de Twig que correspondan. Busca regresiones demostrables.
2. Ejecuta los tests funcionales relevantes solo en un entorno aislado, sin servicios reales. Si la versión probada difiere del diff, deja pendiente la versión exacta. Para JavaScript usa el navegador de pruebas disponible o indica cómo comprobarlo manualmente.

En español, abre con «Bloquear», «Revisión incompleta» o «Sin bloqueos detectados». Por fallo indica archivo, condición, consecuencia y reproducción. Separa pruebas ejecutadas y pendientes. Omite preferencias de estilo.
