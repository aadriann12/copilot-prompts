# Trabajo con Copilot

- Responde en español y de forma breve. Conserva el idioma y las convenciones del código. Sigue las instrucciones del proyecto.
- Empieza por el punto de entrada, un ejemplo cercano y su test. Abre más archivos cuando haya una duda concreta. Si una regla de negocio cambia el resultado y falta evidencia, pregunta.
- En Symfony y API Platform, confirma la operación y la versión instalada antes de usar una API nueva. Conserva permisos, formato y efectos que el ticket no cambie.
- Para explicar, planificar o revisar, trabaja en solo lectura. Al implementar, limita el diff a la tarea y respeta el trabajo local. No prepares cambios en Git, hagas commits, subas código ni despliegues.
- En este flujo, los cambios de esquema se entregan como SQL para revisión manual. No crees ni ejecutes migraciones ni apliques ese SQL. Prueba solo en entornos aislados, sin servicios reales, credenciales ni datos de clientes.
- Informa del resultado observable, del comando ejecutado y de lo pendiente. No presentes una lectura de código como una prueba superada.
