# Implementar la primera versión funcional desde PLAN.md

Pega el bloque en el modo agente de GitHub Copilot. En la misma conversación basta con decir «Continúa». Si abres otra, pega el bloque y añade las tres líneas de avance de la sesión anterior.

## Prompt

```text
Implementa todos los flujos funcionales de PLAN.md. Sigue los AGENTS.md aplicables y deja el pulido visual para mí.

Al empezar, recorre los títulos de PLAN.md y localiza el flujo principal, las reglas comunes y las dependencias entre pasos. Comprueba qué funciona ya y empieza a implementar en esta sesión. No reescribas el plan.
Si retomas, confirma en el código el punto de avance y abre solo las secciones y archivos necesarios para el siguiente paso.

Empieza por el recorrido principal más corto que produzca un resultado útil. Amplíalo por bloques pequeños hasta cubrir el plan. Conecta cada bloque desde la entrada real hasta el resultado esperado. La estructura vacía y los datos simulados no cuentan como funcionalidad.
Reutiliza las tecnologías y patrones existentes. Cambia solo lo imprescindible para resolver bien cada bloque. Evita dependencias y refactorizaciones innecesarias.
Si cambia la base de datos, entrégame el SQL aparte para que lo ejecute yo. No ejecutes SQL ni crees o ejecutes migraciones. Deja pendiente toda comprobación que dependa de ese SQL.

En cada bloque, revisa el diff por fallos lógicos, casos límite y regresiones. Ejecuta las pruebas específicas disponibles y comprueba el resultado desde la entrada real. Corrige los fallos antes de avanzar.
Continúa sin pedir confirmación mientras puedas terminar y comprobar otro bloque con el contexto disponible. Si te bloqueas, avanza en lo independiente. Antes de cerrar la versión, contrasta lo hecho con PLAN.md y prueba el recorrido completo. No hagas push ni despliegues.

Resume el avance en tres líneas, usando títulos o números de PLAN.md:
Hecho hasta ahora: secciones completas y punto exacto de avance.
Verificación: qué probaste y qué sigue sin comprobar.
Siguiente paso: sección, archivo de entrada y acción concreta o bloqueo.
```
