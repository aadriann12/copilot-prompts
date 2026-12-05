# Resolver un comentario de revisión

Traduce el comentario de un revisor en un cambio concreto que puedas validar.

## Prompt

```text
Comentario del revisor: [Pega el comentario y la ruta o el fragmento si lo tienes]

1. Localiza el código señalado y comprueba si el comentario sigue aplicando a la versión actual. Lee un uso o test si aclara la intención.
2. Resume qué pide el revisor, en qué afecta al comportamiento y cuál es el cambio mínimo. Si ya está resuelto, cita la evidencia y termina.
3. Muestra el ajuste propuesto y cómo verificarlo. Espera mi confirmación antes de editar. Si el comentario admite dos soluciones con efectos distintos, pregúntame cuál busca el equipo.

Para cambios de BD, entrega SQL del motor del proyecto. Yo lo ejecuto. Sin migraciones.
```
