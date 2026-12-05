# Revisar qué registros puede ver cada usuario

Compara quién puede acceder al listado y al detalle, y qué registros devuelve realmente cada operación.

## Prompt

```text
[Recurso o ruta] · [qué debería ver cada rol o propietario, si se sabe]

1. Localiza las operaciones de listado y detalle. Sigue sus reglas de acceso y la consulta real del provider, repositorio o extensión que usen.
2. Para los perfiles del proyecto, contrasta acceso a registros propios y ajenos en ambas operaciones. Cita la condición y el archivo que determinan cada diferencia.
3. Resume en una tabla: perfil | listado | detalle | evidencia. Pregúntame por reglas ambiguas antes de marcar un fallo. Solo lectura.

Si indico «próximo commit», usa el índice de Git. Si procede cambiar la BD, dame SQL para ejecución manual, sin migraciones.
```
