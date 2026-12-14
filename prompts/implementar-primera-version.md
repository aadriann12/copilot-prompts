# Implementar la primera versión funcional desde PLAN.md

Pega el bloque en el modo agente de GitHub Copilot. Si retomas en otra sesión, añade al final las tres líneas de la sesión anterior.

## Prompt

```text
Implementa lo imprescindible de PLAN.md para que la app funcione. Sigue los AGENTS.md aplicables. No copies ni rehagas el plan.

Empieza por el flujo principal o retoma desde el último resumen. Comprueba qué existe y abre solo los archivos necesarios para el bloque actual.
Completa un flujo pequeño de principio a fin, desde la entrada real hasta un resultado observable. No des por hecho un flujo con solo estructura o datos simulados.
Reutiliza las tecnologías y patrones del proyecto. Cambia lo mínimo para resolver bien la tarea. Evita dependencias y refactorizaciones injustificadas. Deja el pulido para después.
Si hay cambios de BD, entrégame el SQL sin ejecutarlo ni crear migraciones. Deja pendiente la verificación que dependa de ese SQL.
En cada bloque, revisa el diff por fallos lógicos y casos límite, ejecuta las pruebas específicas disponibles y comprueba el flujo desde su entrada real.
Si el plan es pequeño, continúa hasta completar lo esencial. Si es grande, termina tras un bloque por sesión. No hagas push ni despliegues.

Responde en tres líneas para poder retomar: resultado, qué comprobaste y qué quedó sin verificar, siguiente paso concreto o bloqueo.
```
