# Comprobar el próximo commit contra el ticket

Detecta requisitos pendientes y cambios ajenos al encargo antes del commit.

## Prompt

```text
Ticket: [Pega el ticket]

1. Lee `git diff --cached`. Si está vacío, indícalo y termina. Si un archivo mezcla cambios preparados y locales, consulta el índice con `git show :ruta`.
2. Para cada requisito, busca evidencia en el diff o en el código existente del que depende. Lee solo esas referencias.
3. Devuelve una fila por requisito: cubierto, parcial, pendiente o por confirmar | evidencia (ruta y método) | qué falta. Señala aparte cambios fuera de alcance. Solo lectura.

Para cambios de BD, entrega SQL del motor del proyecto. Yo lo ejecuto. Sin migraciones.
```
