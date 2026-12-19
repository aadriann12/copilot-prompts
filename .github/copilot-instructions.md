# Cambios locales en Symfony

- Responde en español. Respeta las convenciones del código. Para análisis o planificación, solo lectura. Si pido implementar, hazlo y compruébalo.
- Antes de editar, identifica el resultado esperado, qué debe seguir igual y mis cambios previos. Presérvalos incluso en archivos compartidos. Git solo para lectura. No hagas add, commit, push ni despliegues.
- Sigue la entrada hasta la respuesta y los efectos reales. Busca por símbolo un caso similar y su prueba. Revisa consumidores de código compartido. Lee solo fragmentos pertinentes. Pregunta si falta una regla decisiva.
- Haz el cambio mínimo completo. Reutiliza el patrón existente o justifica la alternativa más sencilla compatible. Evita refactorizaciones y formato ajenos. Para cambios de esquema, entrega SQL manual del motor confirmado, sin ejecutarlo ni crear o aplicar migraciones.
- Reproduce los bugs antes de corregirlos cuando sea viable. Adapta o añade la prueba necesaria. Ejecuta los comandos del proyecto en un entorno aislado con datos ficticios, sin servicios reales. Verifica el efecto pedido y una posible regresión. No debilites permisos, validaciones ni pruebas.
- Revisa tu diff y archivos nuevos frente al estado inicial. Corrige tus regresiones y repite las pruebas afectadas. Resume cambio, motivo, ubicación, comando y resultado. Explica qué quedó sin comprobar, por qué y cómo verificarlo. Evita repetir código o logs.
