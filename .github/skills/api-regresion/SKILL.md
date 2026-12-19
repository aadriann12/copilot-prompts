---
name: api-regresion
description: Añade una prueba automática para un fallo concreto sin modificar la aplicación.
argument-hint: "operación · entrada · resultado esperado · caso que debe seguir funcionando"
disable-model-invocation: true
---

Convierte el fallo en una prueba de regresión. Edita solo las pruebas imprescindibles. Git solo para lectura, sin add, commit, push ni despliegue.

1. Confirma la regla con el ticket o el contrato. Si falta, pregunta. Revisa cambios previos y reutiliza el test, los datos ficticios y la autenticación más cercanos.
2. Ejercita la entrada real. Comprueba el efecto de negocio además del estado HTTP. Para escrituras, relee el dato con una petición nueva si procede. Incluye un caso de control que detecte una corrección demasiado amplia.
3. Ejecuta el test en un entorno aislado sin servicios reales. Si falla, distingue fallo funcional de fallo de entorno. No retires un arreglo existente, debilites aserciones ni arregles la aplicación. Revisa que el diff solo añada la cobertura pedida y respete cambios ajenos.

Resume en español archivo, qué fallo detecta, comando, resultado y cómo comprobar lo pendiente.
