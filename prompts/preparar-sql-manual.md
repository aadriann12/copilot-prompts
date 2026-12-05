# Preparar SQL para ejecución manual

Genera SQL compatible con el proyecto y consultas para comprobar los datos antes y después.

## Prompt

```text
Cambio de base de datos: [Describe el estado actual y el deseado]

1. Identifica el motor en la configuración y las tablas, columnas, tipos y restricciones afectados. Si falta el esquema real o la versión cambia la sintaxis, pídeme ese dato.
2. Devuelve tres bloques SQL en orden: comprobaciones previas, cambio mínimo y verificación final. Antes de un UPDATE o DELETE, incluye un SELECT con el mismo filtro.
3. Si hay que resolver nulos, duplicados o pérdida de datos, pregúntame qué conservar antes de dar SQL destructivo. No generes migraciones, no edites archivos y no ejecutes SQL. Yo lo ejecutaré.
```
