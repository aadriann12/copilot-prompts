---
name: web-plan
description: Ejecuta un plan existente de Symfony Web hasta completar el alcance indicado.
argument-hint: "PLAN.md o plan adjunto · sección opcional"
disable-model-invocation: true
---

Implementa el plan indicado o adjunto. Por defecto usa `PLAN.md`. Si falta, pide su ubicación. Si indico una sección, limítate a ella. «Continúa» retoma el primer punto pendiente.

1. Lee títulos, reglas comunes y criterios de aceptación. Confirma en el código lo ya hecho. Abre solo la sección actual y sus dependencias. Evita reescribir el plan.
2. Sigue el orden y las dependencias del plan. Completa cada flujo desde la ruta hasta el resultado visible, reutilizando los patrones del proyecto. Si falta una decisión esencial, señala el bloqueo y avanza en lo independiente.
3. Revisa el diff y ejecuta la prueba funcional pertinente en un entorno aislado. Corrige regresiones propias y continúa hasta cubrir el alcance. Contrasta el resultado con cada criterio.

Respeta cambios ajenos. No modifiques Git ni crees migraciones. Si cambia el esquema, entrega SQL manual sin ejecutarlo. Resume en español en tres líneas qué se completó, qué pruebas se ejecutaron con su resultado y qué queda pendiente, con sección y archivo para retomar.
