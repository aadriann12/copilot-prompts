# Diagnosticar un campo que falta o sobra en el JSON

Localiza por qué una operación de API Platform acepta, omite o devuelve un campo inesperado.

## Prompt

```text
[Método y ruta] · [campo] · [JSON enviado o recibido] · [resultado esperado]

1. Localiza la operación. Para la petición, sigue el DTO de entrada y la desnormalización. Para la respuesta, sigue el DTO de salida y la normalización. Usa los que existan.
2. Comprueba el nombre del campo y los grupos efectivos de esa operación. Sigue un mapper, provider o normalizador solo si puede explicar la diferencia.
3. Devuelve causa → archivo y símbolo → ajuste mínimo → comprobación. Si falta evidencia, pide el dato concreto. Solo lectura.

Si indico «próximo commit», usa el índice de Git. Si procede cambiar la BD, dame SQL para ejecución manual, sin migraciones.
```
