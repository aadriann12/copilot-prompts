# Probar el diff con Postman

[Comandos](../README.md) · [Colección de ejemplo en JSON](../ejemplos/pedidos.postman_collection.json)

## En tu backend

1. **Delimita el cambio.** Adjunta el diff o indica el [alcance de Git](../README.md#qué-diff-se-revisa). Añade la regla que conoces tú. Si Copilot deduce el resultado esperado del mismo código que contiene el bug, puede generar una prueba que lo dé por bueno.
2. **Pide la colección.** Por ejemplo, si todavía estás trabajando con archivos nuevos, usa este comando.

   ```text
   /api-postman local Un cliente puede marcar su pedido como no urgente. Tras un PATCH válido, el GET debe devolver el booleano false. Omitir el campo conserva su valor. Otro cliente no puede modificarlo.
   ```

3. **Revisa el JSON antes de importarlo.** Comprueba rutas, autenticación, scripts y operaciones que escriban o borren datos. Usa en Postman **Import** y selecciona el archivo. Configura `baseUrl` sin barra final y las variables solicitadas en un entorno de pruebas. Guarda los secretos en el mecanismo local aprobado por tu equipo. No los pegues en el chat ni los exportes con la colección.
4. **Ejecuta en orden** con Collection Runner sobre la versión que quieres validar. Comprueba que cada ID de escritura corresponde a un dato desechable de esa ejecución. Si no existe borrado seguro, identifica lo que queda por limpiar. Si el servidor ejecuta otra rama, ese resultado no valida tu diff.
5. **Lee los resultados por petición.** Compara casos previstos, ejecutados, fallidos y omitidos. Una petición sin respuesta y sin tests puede haberse omitido por falta de una variable. Mira la consola y repite el caso. Para cambios de lógica sin HTTP, usa `/api-probar`.

Si falla algo, vuelve al mismo chat con una petición anonimizada y el valor que falló. Por ejemplo, `/api-bug solo diagnóstico Tras PATCH, el GET devuelve "false" como cadena. El contrato exige el booleano false. ¿Dónde cambia el tipo?`

## Una colección pequeña para practicar

[Descarga el archivo de ejemplo](../ejemplos/pedidos.postman_collection.json) con **Download raw file** en GitHub. Describe una API ficticia y solo hace lecturas. Para ejecutarlo necesitas un servidor de pruebas que implemente este contrato o adaptar las peticiones y expectativas a tu proyecto.

| Variable | Qué configurar en pruebas |
| --- | --- |
| `baseUrl` | URL del servidor de pruebas, sin barra final |
| `pedidoId` | ID de un pedido de prueba cuyo campo `urgente` vale `false` |
| `tokenPropietario` | Token de prueba del propietario, sin el prefijo Bearer |
| `tokenOtro` | Token de otro cliente de prueba, sin el prefijo Bearer |

Las tres peticiones hacen `GET /pedidos/{{pedidoId}}` con `Accept: application/json`. Para este ejemplo, se han definido estas reglas.

| Quién llama | Estado | Qué comprueban las aserciones |
| --- | --- | --- |
| Propietario | 200 | El ID coincide, `urgente` es el booleano `false` y falta `notaInterna`. |
| Otro cliente | 404 | El error no devuelve los campos `urgente` o `notaInterna`. |
| Anónimo | 401 | Se envía sin autenticación y el error tampoco devuelve esos campos. |

Son **tres peticiones y ocho aserciones**. Sin los tokens, pero con URL e ID, quedan una petición y dos aserciones. La aplicación de tu equipo podría responder 403 en vez de 404. Decide el estado esperado a partir del contrato del equipo antes de probar.

## Dos errores que merece la pena detectar

- `"false"` y `false` tienen distinto tipo. `pm.expect(pm.response.json().urgente).to.eql(false)` detecta la diferencia.
- Si falta un token, hay que omitir la petición que lo requiere **antes de enviarla**. De lo contrario un 401 podría confundirse con una denegación correcta a un cliente autenticado. La prueba anónima lleva su propia configuración `noauth`.

Consulta [las aserciones de Postman](https://learning.postman.com/docs/tests-and-scripts/write-scripts/test-scripts/), [cómo funciona skipRequest](https://learning.postman.com/docs/tests-and-scripts/write-scripts/postman-sandbox-reference/pm-execution/), [el alcance de las variables](https://learning.postman.com/docs/use/send-requests/variables/variables/) y [el esquema oficial v2.1](https://schema.getpostman.com/json/collection/v2.1.0/collection.json).
