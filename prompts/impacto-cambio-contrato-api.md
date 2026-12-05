# Medir el impacto de cambiar un campo o una respuesta

Identifica qué consumidores y pruebas dependen del contrato actual de la API.

## Prompt

```text
Cambio propuesto: [Campo o respuesta actual → nuevo comportamiento]

1. Localiza la definición y el nombre que recibe o devuelve la API. Comprueba sus usos en escrituras, lecturas, serialización y consumidores visibles.
2. Devuelve solo los usos afectados: ruta y símbolo | qué podría dejar de funcionar | ajuste mínimo. Incluye las pruebas relevantes.
3. Menciona consumidores externos únicamente como pendientes de comprobar si hay evidencia de que existen. Solo lectura.

Para cambios de BD, entrega SQL del motor del proyecto. Yo lo ejecuto. Sin migraciones.
```
