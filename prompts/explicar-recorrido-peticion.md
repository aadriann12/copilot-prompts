# Explicar el recorrido de una petición

Traza una petición desde la ruta hasta la respuesta con referencias al código real.

## Prompt

```text
Petición: [Método HTTP y ruta]

1. Localiza la operación y sigue solo las llamadas o la configuración que determinan su comportamiento.
2. Enumera en orden los pasos que existan: entrada, acceso, validación, lógica, persistencia y respuesta. Una línea por paso: archivo y método/configuración → qué ocurre.
3. Señala dónde termina lo verificable si interviene un servicio externo. Solo lectura.

Para cambios de BD, entrega SQL del motor del proyecto. Yo lo ejecuto. Sin migraciones.
```
