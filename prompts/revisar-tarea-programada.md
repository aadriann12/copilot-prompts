# Revisar un comando o una tarea programada

Comprueba si un reintento, un solapamiento o un fallo parcial puede duplicar u omitir trabajo.

## Prompt

```text
Tarea: [Nombre del comando, job o tarea]

1. Localiza el disparador, la selección de registros, el efecto que produce y cuándo queda registrado como completado.
2. Sigue tres escenarios: segunda ejecución con los mismos datos, dos ejecuciones simultáneas y fallo tras el efecto pero antes de guardar el estado.
3. Informa solo de riesgos respaldados por código: escenario → consecuencia → ruta y método → comprobación propuesta. Si la repetición puede ser intencionada, pregúntame. No ejecutes la tarea ni la edites.

Para cambios de BD, entrega SQL del motor del proyecto. Yo lo ejecuto. Sin migraciones.
```
