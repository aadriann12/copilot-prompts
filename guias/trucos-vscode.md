# Trucos de GitHub Copilot para VS Code

[Comandos](../README.md) · [Symfony Web](../symfony-web/README.md) · [Cuándo usar Haiku o Sonnet](trabajar-con-copilot.md)

Si hoy pruebas solo tres cosas, **adjunta un ejemplo que ya funcione, dale el test que falla y mide los créditos del ticket completo**. Los atajos siguientes son los predeterminados en Windows y Linux. Algunas opciones dependen de la versión, el tipo de sesión y la configuración de tu empresa.

## 1. Dale una referencia y una excepción

Arrastra desde el explorador el controlador o el test más parecido al chat. Escribe `#` para elegir un archivo o `#selection` para adjuntar solo el fragmento seleccionado. Añade lo único que cambia.

```text
/web-cambio Sigue el formulario de alta adjunto. En edición, dejar la contraseña vacía debe conservar la actual. No cambies el alta. Prueba ambos casos.
```

Así el modelo puede reutilizar la validación y las convenciones del equipo sin explorar otros módulos. Comprueba qué archivos se han adjuntado antes de enviar. [Contexto en VS Code](https://code.visualstudio.com/docs/chat/copilot-chat-context).

## 2. Usa el editor para los cambios pequeños

| Situación | Atajo o ajuste |
| --- | --- |
| Solo quieres modificar una condición | Selecciona el bloque y pulsa **Ctrl+I**. Pide «Conserva el valor false y distingue un campo ausente». Si el archivo pertenece a una sesión activa, puede abrirse ese chat. |
| La sugerencia en gris acierta al principio y luego se desvía | **Ctrl+→** acepta la siguiente palabra. **Esc** descarta el resto. |
| Cambiaste una firma y quedan llamadas que adaptar | Busca `github.copilot.nextEditSuggestions.enabled` en Ajustes. Si aparece una flecha de edición, **Tab** salta a ella y otro **Tab** acepta la propuesta tras revisarla. |

[Chat en el editor](https://code.visualstudio.com/docs/chat/inline-chat) · [Sugerencias parciales y siguiente edición](https://code.visualstudio.com/docs/editing/ai-powered-suggestions).

## 3. Pásale el fallo de PHPUnit y protege la aserción

Si tu extensión de PHPUnit muestra el caso en la vista de pruebas de VS Code, haz clic derecho en el fallo → **Add to Chat**. También puedes usar **+ → Test Results**. Si ejecutas desde terminal, pega el nombre del test, el valor esperado, el obtenido y la primera línea útil de tu código.

```text
/api-bug El test adjunto esperaba 403 para otro cliente y recibió 200. Confirma la regla de acceso y corrige la causa sin relajar la aserción. Ejecuta primero solo este test y después el del propietario.
```

[Adjuntar resultados a Copilot](https://code.visualstudio.com/docs/chat/copilot-chat-context#_add-test-results-context).

## 4. Rompe el ciclo de «prueba otra vez» con Xdebug

Si usas Xdebug, pausa justo después de `handleRequest()` o al entrar en el Processor. En **Variables** o **Watch**, adjunta solo el valor relevante con **Add to Chat** si está disponible. Si hay secretos o datos personales, transcribe el valor ficticio en su lugar.

```text
El DTO ya contiene false al entrar. La lectura posterior devuelve true. ¿Qué valor comprobarías en qué línea para distinguir un fallo de mapeo de uno de persistencia? Solo diagnóstico.
```

La captura del depurador corresponde a un instante. Repite el caso para confirmar la hipótesis. [Contexto de depuración](https://code.visualstudio.com/docs/chat/copilot-chat-context#_add-debug-session-context).

## 5. Pide un plan solo cuando haya una decisión importante

Si dos soluciones cambian permisos o datos, usa primero el modo **Plan** o `/web-cambio solo plan`. Una vez decidido, deja en el plan criterios verificables y referencias a los archivos. Para una tarea larga abre un chat nuevo y usa `/web-plan PLAN.md sección 2`. Una edición obvia de un campo suele caber en una sola petición.

Con Haiku empezaría por tareas acotadas con un patrón existente. Reservaría Sonnet para una duda concreta que siga abierta tras revisar evidencia. Comprueba el coste de los modelos habilitados en tu selector. [Guía de Microsoft sobre contexto y planificación](https://code.visualstudio.com/docs/agents/guides/context-engineering-guide).

## 6. Acorta una conversación sin perder el dato decisivo

Mantén el chat si sigues con el mismo error. Cuando ya arrastre demasiadas salidas, usa este comando si aparece en tu sesión.

```text
/compact Conserva el contrato, el fallo reproducido, las causas descartadas, los archivos tocados y el comando de prueba pendiente.
```

Revisa que se haya conservado la regla clave. Para otro ticket abre **New Chat**. Si quieres explorar una alternativa conservando el historial, usa `/fork`. La bifurcación hereda el contexto y también puede consumir créditos. [Buenas prácticas de VS Code](https://code.visualstudio.com/docs/agents/best-practices) · [Guía de GitHub para gestionar el chat](https://docs.github.com/en/copilot/tutorials/optimize-chat-usage).

## 7. Aísla el cambio antes de pedir la revisión

Si un mismo archivo mezcla dos tareas, abre el diff de Git, selecciona las líneas de la tarea y usa **Git: Stage Selected Ranges** desde la paleta. Comprueba lo preparado. En un chat nuevo, envía el criterio del ticket y el comando de revisión.

```text
/api-revisar preparado Un pedido cancelado no admite descuentos, ni siquiera si se llama a la operación directamente. Busca un caso que contradiga esta regla y cita la línea.
```

Para una pantalla usa `/web-revisar preparado`. Una prueba local puede incluir líneas que siguen sin preparar. [Preparar líneas concretas](https://code.visualstudio.com/docs/sourcecontrol/staging-commits).

## 8. Mide cuánto costó llegar al resultado

En versiones compatibles, pasa el ratón sobre una respuesta para ver sus créditos. En el control de contexto del chat consulta el acumulado de la sesión. En la barra de estado, el panel de Copilot indica el consumo del mes.

Durante cinco tickets parecidos anota **créditos totales, correcciones que pediste y pruebas que pasaron**. Si hay consumo inesperado, mira **Agent Debug Logs → Summary**. Si ves búsquedas repetidas, adjunta el archivo directamente. Si se repiten llamadas irrelevantes, revisa **Configure Tools**. Si tu sesión ofrece `/chronicle:cost-tips`, puedes pedir recomendaciones basadas en tu uso reciente.

Cambia una cosa cada vez. Compara tareas que cumplan el mismo criterio de aceptación. [Medir y optimizar el consumo en VS Code](https://code.visualstudio.com/docs/agents/guides/optimize-usage) · [Recomendaciones de GitHub sobre créditos](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage).

## 9. Recupera el trabajo si el agente se desvía

Lee el diff antes de aceptar. Si tu sesión ofrece **Restore Checkpoint**, elige el mensaje anterior a la desviación y revisa qué perderías antes de confirmar. Se restauran archivos afectados y se retiran los turnos posteriores. Las peticiones enviadas, comandos ejecutados y cambios en una base de datos pueden seguir teniendo efecto. [Revisar y restaurar cambios](https://code.visualstudio.com/docs/agents/run/review-code-edits).

## 10. Convierte el feedback en algo que puedas comprobar

Tras un comentario de revisión, escribe primero qué caso habría detectado el fallo. Si puede automatizarse, pide una prueba de regresión. Si es una convención estable del equipo, integra una línea en sus instrucciones con una referencia real. Evita añadir el ticket entero a todas las conversaciones.

```text
Explica con una petición concreta el riesgo que señala el revisor. Identifica el test más cercano y la única aserción que faltaría para detectar el fallo. Solo lectura.
```

[Prácticas recomendadas por GitHub](https://docs.github.com/en/copilot/get-started/best-practices).
