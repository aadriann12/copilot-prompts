# Diagnosticar un error

Encuentra el origen probable de un error a partir de una traza, un log o una respuesta inesperada.

## Prompt

```text
Error y operación que lo produjo: [Pega el error y explica qué esperabas]

1. Empieza por el primer punto del proyecto que aparezca en la traza o por la operación indicada. Sigue las llamadas hasta la primera diferencia entre lo esperado y lo observado.
2. Devuelve ubicación, evidencia y la comprobación más corta para confirmar la causa. Si faltan datos, pide el log, valor o archivo concreto que decidiría el diagnóstico.
3. Si la causa está confirmada, propone el arreglo mínimo. No edites.

Para cambios de BD, entrega SQL del motor del proyecto. Yo lo ejecuto. Sin migraciones.
```
