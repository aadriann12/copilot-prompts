---
name: api-permisos
description: Contrasta visibilidad y acciones por perfil, propietario y organización en API Platform. Solo lectura.
argument-hint: "recurso o ruta · quién debería poder ver o modificar qué"
disable-model-invocation: true
---

Comprueba en el código si cada perfil accede solo a los datos previstos. Solo lectura, sin peticiones, ediciones ni cambios en Git.

1. Localiza las operaciones existentes y sus reglas de acceso. Usa los perfiles y relaciones reales. Si falta una regla de negocio, pregunta antes de calificar una diferencia como fallo.
2. En listados sigue la consulta del provider, repositorio o extensión. Comprueba filtros, total y paginación. En detalle y escritura revisa el acceso directo, el propietario y, si aplica, la organización y los cambios de titular. Considera campos sensibles en la respuesta.
3. Devuelve en español una fila por escenario relevante con perfil, operación, esperado, comportamiento deducido y archivo o símbolo. Prioriza discrepancias. Propón una prueba mínima con datos ficticios y marca lo que requiera ejecución.
