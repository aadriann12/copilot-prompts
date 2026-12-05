# Convertir un ticket en un plan técnico

Localiza una implementación de referencia y los archivos que habría que tocar.

## Prompt

```text
Ticket: [Pega el ticket]

1. Extrae los requisitos comprobables. Busca una implementación parecida en el módulo afectado y cita su ruta.
2. A partir de esa referencia, ordena los cambios por archivo o método. Marca como nuevo cualquier archivo propuesto.
3. Devuelve una línea por paso: ruta → cambio → cómo comprobarlo. Si dos interpretaciones cambian el resultado, hazme una pregunta concreta. Solo planificación.

Para cambios de BD, entrega SQL del motor del proyecto. Yo lo ejecuto. Sin migraciones.
```
