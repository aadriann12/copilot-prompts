# Una frase para cada atasco

[Volver a los cinco comandos](../README.md) · [Guía de trabajo](trabajar-con-copilot.md)

Elige **una** situación y cambia el ejemplo por tus datos ficticios. Las líneas que empiezan por `/api-` usan las cinco instrucciones instaladas. Las demás se pegan directamente en el chat. No hace falta copiar la página.

## Antes de tocar código

**1. El ticket es ambiguo.** Úsalo si la respuesta de negocio puede cambiar la solución.

```text
/api-cambio solo plan El ticket pide «ocultar pedidos cancelados». Comprueba si afecta a listado, detalle y totales. Separa lo que demuestra el código de la única decisión que tengo que consultar al equipo.
```

**2. No sé por dónde entra la petición.**

```text
Sigue GET /pedidos/42 desde la operación hasta el JSON. En cinco líneas, cita archivo y símbolo de cada paso real. Señala dónde pondrías el primer breakpoint para saber de dónde sale el estado. Solo lectura.
```

**3. Voy a cambiar un contrato compartido.**

```text
/api-cambio solo plan Queremos renombrar fecha a fechaEntrega en la respuesta de detalle. Localiza usos, grupos, consumidores visibles y tests afectados. Dime cómo conservar el listado actual y qué consumidores externos no puedes verificar.
```

## Algo falla en la API

**4. El campo existe pero falta en el JSON.**

```text
/api-bug solo diagnóstico GET /pedidos/42 debe devolver fechaEntrega al propietario. Sale en el listado pero falta en detalle. Compara los contextos de normalización efectivos, DTO de salida y mapeo. Localiza el primer punto donde se pierde.
```

**5. PATCH ignora un valor válido.**

```text
/api-bug PATCH /pedidos/42 con {"urgente":false} no desactiva el indicador. Comprueba desnormalización, DTO, mapper y persistencia donde existan. Prueba que false se guarda y que omitir urgente conserva el valor previo.
```

**6. La validación no salta o salta donde no toca.**

```text
/api-bug POST /pedidos acepta cantidad 0. El contrato exige un entero positivo. Comprueba qué objeto y grupos se validan en esta operación. Verifica el rechazo sin persistencia y el éxito con 1. Conserva la validación del PATCH.
```

**7. Un usuario ve registros ajenos.** Usa dos cuentas de prueba autorizadas y datos ficticios.

```text
/api-bug solo diagnóstico Un cliente ve pedidos ajenos en GET /pedidos. Solo debe ver los propios. Contrasta listado, total y detalle para propietario y otro cliente. Revisa la consulta efectiva del provider o extensión y el control de acceso al detalle. Devuelve perfil, resultado y evidencia.
```

**8. Postman devuelve un error y no sabes si falla tu petición.**

```text
/api-bug solo diagnóstico PATCH /pedidos/42 devuelve 415. Envío Content-Type application/json y {"urgente":false}. Comprueba los formatos admitidos por la operación y la configuración. Dame una petición mínima válida o la evidencia del fallo del servidor. No envíes nada.
```

## Quiero implementar algo concreto

**9. Filtro con paginación.**

```text
/api-cambio GET /pedidos debe admitir estado=pendiente. Reutiliza el patrón de filtros instalado. Conserva el resultado sin filtro y comprueba que tanto la página como el total respetan estado y propietario.
```

**10. Nueva regla en una operación de escritura.**

```text
/api-cambio Al pasar un pedido de pendiente a confirmado registra la fecha una vez. Localiza el Processor o servicio que ya guarda el cambio. Prueba que repetir la confirmación no altera la fecha ni duplica efectos.
```

**11. Solo quiero dejar un test de regresión.**

```text
Edita solo pruebas. Añade al test de API más cercano el caso de PATCH con urgente=false y compruébalo con una lectura nueva. Usa el entorno aislado del proyecto. Indica comando y resultado. No retires la corrección para provocar un fallo ni modifiques Git.
```

**12. El equipo pide SQL manual.**

```text
Prepara SQL manual para que fechaEntrega admita nulos. Confirma motor, versión y esquema reales o pide los datos que falten. Devuelve comprobación previa, cambio mínimo, verificación y límites de reversión. Para cambios de filas muestra antes un SELECT con el mismo filtro. No ejecutes SQL, crees migraciones ni edites archivos.
```

## Ya he escrito el código

**13. He tocado un servicio compartido.**

```text
/api-probar local He cambiado el cálculo de descuentos. Incluye los consumidores que calculan el total, el redondeo en el límite y el caso sin descuento. Identifica qué reglas no tienen prueba.
```

**14. Necesito repetir un flujo en Postman.**

```text
/api-postman local Crea un pedido de prueba, actualiza urgente a false y vuelve a leerlo. Verifica persistencia, rechazo para otro cliente y que el rechazo no cambió los datos. Solo usa operaciones confirmadas. No envíes peticiones.
```

**15. Quiero comprobar el ticket antes de subirlo.**

```text
/api-revisar preparado El cliente solo puede cancelar pedidos propios pendientes. Comprueba también un pedido enviado y el de otro cliente. Indica qué condición del ticket carece de evidencia.
```

**16. Un comando puede procesar lo mismo dos veces.**

```text
/api-revisar rama origin/main Revisa el comando de facturación. Simula en papel un reintento, dos procesos simultáneos y un fallo entre el envío y el guardado. Cita la condición que evita o permite duplicados. No ejecutes el comando.
```

**17. Me han dejado un comentario de revisión.**

```text
Comprueba este comentario contra el código actual y el test más cercano. Explica qué escenario preocupa al revisor, si sigue ocurriendo y qué cambio mínimo lo verificaría. Solo lectura. Comentario del equipo entre comillas «[pega el comentario sin datos privados]».
```

**18. Tengo que explicar la entrega al equipo.**

```text
Con el diff y los resultados de pruebas que te adjunto, redacta cuatro líneas para la PR. Explica el fallo o necesidad, la decisión tomada, cómo reproducir la comprobación y qué queda pendiente. No inventes resultados, edites archivos ni publiques nada.
```

Para contrastar el comportamiento de tu versión, consulta [serialización por operación](https://api-platform.com/docs/core/serialization/), [seguridad y filtrado de colecciones](https://api-platform.com/docs/symfony/security/) y [procesadores de estado](https://api-platform.com/docs/core/state-processors/).
