# Añadir lógica a una operación con un Processor

Amplía una operación de escritura respetando la persistencia existente y el orden de sus efectos.

## Prompt

```text
[Método y ruta] · [acción que debe ocurrir al crear, actualizar o borrar]
Reintentos (opcional): [qué debe ocurrir si la operación se repite, según el ticket]

1. Localiza la operación, su Processor y quién persiste o elimina. Consulta un Processor parecido y verifica en composer.lock la versión si necesitas una API nueva.
2. Implementa el cambio mínimo reutilizando los servicios del proyecto. Conserva permisos, resultado y persistencia. Evita guardar dos veces. Si un fallo o reintento puede cambiar el resultado y la regla sigue sin estar clara en el ticket y el código, pregúntame antes de editar.
3. Verifica el éxito y el fallo relevante con un test aislado, simulando envíos externos. Resume archivos y resultado o comprobación pendiente. No hagas git add ni commit.

Si requiere cambios de BD, entrega SQL del motor del proyecto para ejecución manual, sin migraciones.
```
