# Crear un test de regresión

Convierte un fallo concreto en una prueba automática que quedará en el proyecto.

## Prompt

```text
Fallo: [Indica la entrada, el resultado actual y el esperado]

1. Localiza el flujo afectado y el test más parecido. Usa su framework, sus fixtures y su forma de invocar la funcionalidad.
2. Añade el test mínimo que falle por el motivo descrito y pase con el comportamiento esperado. Comprueba el resultado observable. Edita solo las pruebas necesarias.
3. Ejecuta el test aislado si existe un entorno de pruebas separado. Indica el comando, el resultado observado y qué falta verificar. No retires un arreglo existente para forzar el fallo.

Para cambios de BD, entrega SQL del motor del proyecto. Yo lo ejecuto. Sin migraciones.
```
