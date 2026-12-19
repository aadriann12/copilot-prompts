---
name: api-impacto
description: Localiza el patrón y los usos afectados antes de cambiar un campo, una operación o un servicio compartido. Solo lectura.
argument-hint: "campo u operación · cambio previsto · qué conservar"
disable-model-invocation: true
---

Indica dónde hacer el cambio y qué podría romperse. Solo lectura, sin editar ni modificar Git. Si falta el objetivo, pide un ejemplo de entrada y salida.

1. Localiza la operación y una referencia comparable del proyecto. Sigue el valor entre entrada, lógica, persistencia y respuesta solo donde intervenga. Distingue el nombre JSON del interno.
2. Busca por símbolo y configuración quién comparte ese DTO, grupo, servicio o consulta. Comprueba los contextos efectivos por operación, incluidos listado y detalle si existen. Lee solo fragmentos que puedan confirmar un efecto.
3. En español, recomienda el punto de cambio más acotado y cita la referencia. Para cada uso afectado, da archivo y símbolo, riesgo concreto y una prueba que lo detecte. Separa consumidores externos sin verificar. Si falta una regla, indícala sin inventarla.
