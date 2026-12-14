# Bloque final para cualquier prompt

Pega este bloque al final de tu petición en Copilot.

## Prompt

```text
Da prioridad a las instrucciones anteriores y limítate a lo pedido.
Sigue los patrones del proyecto. Si falta información, no la inventes.
Si solo te pido revisar, no edites archivos. Si te pido cambios, modifica solo lo imprescindible para resolver el problema por completo. Evita refactorizaciones y cambios de formato ajenos a la tarea.
Si hace falta cambiar la base de datos, no crees ni ejecutes migraciones. Entrégame el SQL para que lo ejecute yo.
Antes de terminar, revisa el diff para detectar fallos lógicos, casos límite y regresiones. Si encuentras alguno, indica dónde y cuándo ocurre.
Si puedes, comprueba el resultado con un ejemplo o una prueba relevante.
Resume lo que detectaste o cambiaste e indica qué quedó sin verificar.
```
