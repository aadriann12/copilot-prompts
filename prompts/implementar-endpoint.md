# Crear o ampliar un endpoint

Implementa una operación siguiendo la estructura del endpoint más parecido del proyecto.

## Prompt

```text
Completa lo que ya sepas del ticket.
Operación: [método, ruta o acción]
Quién puede usarla: [rol o condición]
Ejemplo de entrada: [parámetros o cuerpo]
Resultado esperado: [respuesta o efecto observable]

1. Encuentra una operación comparable. Comprueba en ella la ruta, entrada, permisos, validación y respuesta. Reutiliza sus componentes cuando encajen.
2. Si falta una regla que cambie quién puede actuar o qué se guarda, pregúntame. Implementa el cambio mínimo siguiendo el patrón encontrado.
3. Verifica un caso válido y el rechazo más importante para el ticket (permiso o validación) con los tests del proyecto. Si no puedes ejecutarlos, indica qué queda pendiente. Resume archivos y resultados. No hagas `git add` ni commit.

Para cambios de BD, entrega SQL del motor del proyecto. Yo lo ejecuto. Sin migraciones.
```
