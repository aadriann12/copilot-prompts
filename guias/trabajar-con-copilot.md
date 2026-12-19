# Cómo trabajar con Copilot y aprender del ticket

[Comandos](../README.md) · [Ejemplos para copiar](casos.md) · [Postman](postman.md)

**Empieza por predecir el resultado.** Si te dan un bug, escribe qué petición lo reproduce y qué debería ocurrir al volver a leer el dato. Si te piden una funcionalidad, escribe quién puede usarla y un caso que debe seguir funcionando. Esas dos líneas sirven para guiar al modelo y para comprobar su trabajo.

## Un ejemplo de principio a fin

Imagina que en Postman marcas un pedido como no urgente. PATCH devuelve 200 pero, al volver a abrirlo, continúa como urgente.

1. **Reproduce.** Con datos de prueba, comprueba el valor inicial, envía `{"urgente":false}` y haz un GET nuevo. Anota método, ruta, tipo de contenido, rol y los dos valores. Elimina identificadores y credenciales reales.
2. **Formula una hipótesis.** ¿Se pierde `false` al leer el JSON, al copiarlo a la entidad o al guardar? Antes de mirar la respuesta de la IA, piensa qué valor esperarías ver en el Processor.
3. **Pide el arreglo** con [el ejemplo de PATCH](casos.md). Si quieres practicar la depuración, usa primero `solo diagnóstico` y pon tú el breakpoint. Un condicional que descarta `false` es una posibilidad que hay que demostrar.
4. **Intenta romper el arreglo.** Comprueba las dos filas de la tabla. Si el primer caso ya tiene un test ejecutado, céntrate en el segundo. Usa `/api-probar local` para cambios que afecten a más operaciones o si faltan pruebas por ejecutar.
5. **Revisa lo que vas a entregar.** Lee el diff tú mismo. Tras preparar los archivos, pide `/api-revisar preparado` con las dos reglas. Si ya hay commits, usa `rama` y la base de tu equipo.

| Valor anterior | Petición | Qué debe mostrar el GET posterior |
| --- | --- | --- |
| `true` | Envía `urgente` con valor `false` | `false` |
| `true` | Cambia otro campo válido y omite `urgente` | `true` |

Cada fila parte de su propio estado inicial. Si el ticket distingue `null` de un campo ausente, añade ese tercer caso. [Las pruebas de API Platform](https://api-platform.com/docs/symfony/testing/) permiten comprobar respuestas y efectos. [Symfony recomienda una base de datos separada](https://symfony.com/doc/current/testing.html) para las pruebas que la necesitan.

## Cuándo merece la pena gastar más créditos

Esta es una regla de trabajo para probar con tu presupuesto. Consulta los modelos y costes habilitados por tu empresa. Los comandos no fuerzan ningún modelo.

| Situación | Qué usaría | Cuándo parar |
| --- | --- | --- |
| Completar código repetitivo mientras escribes | Autocompletado del editor | El patrón está claro y puedes revisarlo tú. |
| Hay una operación parecida, un test que adaptar o una traza localizada | Haiku si es la opción económica disponible | El caso pasa y puedes explicar el cambio. |
| Cruce de permisos, persistencia y varios servicios, o dos hipótesis que sobreviven a un test | Sonnet para esa decisión concreta, si está disponible | Tienes la evidencia decisiva y una prueba que distingue las dos causas. |
| Falta saber si el negocio permite cancelar un pedido enviado | Pregunta al responsable funcional con un ejemplo | Ya tienes un criterio que se puede probar. |

**Si repite una solución que ha fallado**, evita otro «inténtalo de nuevo». Dale el resultado nuevo y acota la siguiente acción.

```text
El DTO ya contiene false al entrar en el Processor. Tras guardar, el GET devuelve true. No edites todavía. Localiza la siguiente asignación y dime qué valor comprobar para distinguir un fallo de mapeo de uno de persistencia.
```

[GitHub recomienda ajustar el modelo y limitar el contexto](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage). Cambiar de modelo a mitad de una sesión puede perder la reutilización del contexto. Si escalas un caso, pasa al nuevo chat la regla, lo probado, la evidencia y la pregunta pendiente.

## Cuatro hábitos que reducen vueltas

- **Adjunta una referencia útil.** En el chat de VS Code, usa el selector de contexto para añadir la operación o un test parecido. Incluye la primera línea útil de la traza de tu código. Evita pegar el repositorio, archivos de entorno, volcados de clientes o tokens. [Contexto en VS Code](https://code.visualstudio.com/docs/chat/copilot-chat-context).
- **Mantén el hilo mientras depures el mismo error.** Abre otro cuando cambies de ticket o cuando el historial arrastre intentos descartados. También cuentan los archivos y los resultados de herramientas. [Guía de GitHub sobre créditos y contexto](https://docs.github.com/en/copilot/tutorials/optimize-chat-usage).
- **Guarda lo estable una vez.** Completa las instrucciones del proyecto con rutas reales de una operación y su test, cómo arrancar el entorno aislado y el comando exacto que usa CI. Compruébalos primero. Para una excepción de un ticket basta una frase en ese chat. [Instrucciones en VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions).
- **Exige evidencia suficiente.** Pide el nombre del test, el comando y qué valor se comprobó. Una colección generada, un test omitido y un 200 sin comprobación del dato dejan preguntas abiertas. [Buenas prácticas de GitHub](https://docs.github.com/en/copilot/get-started/best-practices) y [de Anthropic](https://code.claude.com/docs/en/best-practices).

## Cómo demostrar que entiendes lo que subes

Antes de abrir la PR, intenta explicar el cambio en treinta segundos sin mirar el chat. **¿En qué archivo se decide el resultado? ¿Qué entrada rompía la regla? ¿Qué prueba fallaría si mañana se deshiciera el arreglo?** Si dudas, utiliza esta petición.

```text
Hazme una pregunta sobre la decisión más delicada de este diff. Espera mi respuesta. Después corrige solo lo que esté mal con una referencia al código y propón un caso que yo pueda predecir antes de ejecutarlo. No edites archivos.
```

En [un estudio de Anthropic con 52 desarrolladores](https://www.anthropic.com/research/AI-assistance-coding-skills) que aprendían una biblioteca de Python, el grupo con IA obtuvo de media un 50 % en la evaluación y el otro un 67 %. En el análisis cualitativo, varios de los participantes que entendieron mejor el código pidieron explicaciones o hicieron preguntas conceptuales. El estudio trata de aprendizaje en una tarea concreta. No permite estimar tu rendimiento con Symfony.

**Prueba esta rutina durante cinco tickets.** Anota en privado cuántas veces tuviste que reconducir el chat, qué prueba detectó un fallo y qué comentó tu revisor. Si repites una corrección en dos tickets, conviértela en una prueba automática o en una instrucción concreta del proyecto. Si ya usas poco un comando, déjalo para cuando se dé ese caso.
