# Crear o ampliar un endpoint

Implementa una operación siguiendo la estructura del endpoint más parecido del proyecto.

## Prompt

```text
Operación y comportamiento esperado: [Describe el endpoint]

1. Encuentra una operación comparable. Comprueba en ella la ruta, entrada, permisos, validación y respuesta. Reutiliza sus componentes cuando encajen.
2. Si falta una regla que cambie quién puede actuar o qué se guarda, pregúntame. Implementa el cambio mínimo siguiendo el patrón encontrado.
3. Comprueba el caso con el test relacionado en el entorno de pruebas, si está disponible. Resume archivos cambiados y resultado o comprobación pendiente. No hagas `git add` ni commit.

Para cambios de BD, entrega SQL del motor del proyecto. Yo lo ejecuto. Sin migraciones.
```
