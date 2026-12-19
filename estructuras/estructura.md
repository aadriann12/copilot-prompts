# Estructura de un prompt para GitHub Copilot

Elige el comando en el chat, completa los apartados útiles y elimina el resto.

```text
/[skill]

Objetivo
[Qué quieres implementar, corregir o analizar y en qué operación o pantalla.]

Actualmente
[Qué ocurre ahora y cómo reproducirlo.]

Debe cumplir
- [Quién puede hacerlo y en qué condiciones.]
- [Resultado esperado con un ejemplo de entrada y salida.]

Referencia
[Archivo, test o funcionalidad similar del proyecto, si la conoces.]

Debe conservar
[Qué comportamiento existente debe seguir funcionando.]

Comprobar
- [Caso principal y efecto observable.]
- [Caso límite o regresión y resultado esperado.]
```

## Ejemplo

```text
/api-bug

Corrige PATCH /api/pedidos/42. Si urgente vale true y envío
{"urgente":false}, la respuesta es 200 pero al releer sigue en true.

El GET posterior debe devolver el booleano false.
Si omito urgente, debe conservar su valor anterior.

Prueba ambos casos partiendo de urgente=true.
```
