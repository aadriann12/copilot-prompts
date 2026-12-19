# Instrucciones para GitHub Copilot

## Alcance

- Responde en español y con brevedad. Conserva el idioma y las convenciones del proyecto. Sigue los `AGENTS.md` aplicables.
- Respeta el alcance del comando. Para explicar, diagnosticar, planificar o revisar, no edites. Si pido implementar, hazlo y compruébalo.
- Antes de editar, identifica el resultado esperado y qué debe seguir igual. Preserva mis cambios previos, incluso en el mismo archivo.
- Git solo para lectura. No hagas `add`, `commit`, `push`, despliegues ni operaciones destructivas. No expongas secretos ni datos personales.

## Implementación

- Sigue el flujo desde la entrada hasta la respuesta y sus efectos. Busca por símbolo un caso similar y su prueba. Lee solo fragmentos pertinentes. Pregunta si falta una regla decisiva tras consultar código y configuración.
- Haz el cambio mínimo completo. Reutiliza el patrón existente o justifica la alternativa. Evita dependencias, abstracciones y cambios de formato innecesarios. Revisa los usos de código compartido y conserva los contratos salvo cambio solicitado.
- Si hay plan, avanza por flujos verificables. Confirma versiones antes de usar APIs nuevas. Para cambios de esquema, entrega SQL manual del motor confirmado, sin ejecutarlo ni crear o aplicar migraciones.
- En API Platform, revisa permisos, validación, grupos y JSON de la operación. Tras escribir, relee el dato y comprueba que no se duplican efectos. En Symfony Web, verifica permisos en el servidor y el resultado visible.

## Verificación y entrega

- Adapta o añade la prueba necesaria. Para un bug, intenta reproducir el fallo antes del arreglo y repite la prueba después. Verifica desde la entrada real el cambio y un caso que deba seguir funcionando. Usa un entorno aislado con datos ficticios, sin servicios reales.
- Revisa tu diff y archivos nuevos frente al estado inicial. Distingue tus regresiones de fallos previos o del entorno con evidencia. Corrige las tuyas y repite las pruebas afectadas. Amplía según el riesgo sin debilitar permisos, validaciones ni aserciones.
- En revisiones, ordena por impacto. Cita archivo y símbolo, condición y consecuencia observable. Separa fallos confirmados de hipótesis.
- Tras editar, resume qué cambió, dónde y por qué. Indica comando y resultado. Explica qué quedó pendiente, por qué y cómo verificarlo. No des por probada una integración simulada. Evita repetir código o logs.
