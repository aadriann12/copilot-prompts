# Colección de Postman para el próximo commit

Genera una colección de Postman importable para comprobar el comportamiento, los permisos y las posibles regresiones de los cambios preparados para el próximo commit.

## Prompt

Genera una colección de Postman v2.1 en formato JSON para probar las funcionalidades afectadas por los cambios preparados con `git add` para el próximo commit y detectar fallos lógicos, funcionales y de seguridad.

Antes de comenzar, pregúntame la URL base del proyecto.

Usa `git diff --cached` para identificar los cambios preparados. Si un archivo también tiene cambios sin preparar, consulta la versión del índice con `git show :ruta/del/archivo` para verificar el contenido que entrará en el commit.

Analiza esos cambios y todo el código relacionado necesario para comprender los endpoints, controladores, servicios, modelos, validaciones, permisos y reglas de negocio. Respeta las convenciones del proyecto y verifica que las rutas, parámetros, cuerpos de petición y formatos de respuesta existen realmente.

La colección debe incluir:

* Variables de colección: baseUrl, adminToken y, si procede, userToken para usuarios con permisos inferiores. Deja los tokens vacíos para que pueda introducirlos manualmente.
* Si al ejecutar la colección falta el token que requiere una petición, omítela y señálala como pendiente indicando la variable que falta. Cuenta como superadas solo las pruebas ejecutadas con éxito. Las pruebas anónimas deben usar autenticación desactivada y ejecutarse igualmente.
* Pruebas de todas las funcionalidades afectadas.
* Casos positivos, negativos y casos límite.
* Pruebas con distintos roles, sin autenticación y con permisos insuficientes.
* Datos inválidos, campos obligatorios ausentes, duplicados y recursos inexistentes.
* Comprobaciones de posibles regresiones y estados inconsistentes.
* Scripts de validación automática para códigos HTTP, respuestas, datos y comportamientos esperados.
* Encadenamiento de peticiones mediante variables dinámicas cuando sea necesario.
* Creación y limpieza controlada de datos de prueba, sin afectar a datos ajenos a las pruebas.

Organiza la colección por funcionalidades, con nombres descriptivos que permitan identificar rápidamente qué comportamiento se está comprobando.

Prioriza las pruebas que puedan descubrir fallos reales, no únicamente las que comprueben que los endpoints responden correctamente.

Si alguna regla de negocio o permiso es ambiguo, pregúntame antes de establecer el resultado esperado de la prueba. No inventes endpoints, datos, permisos ni comportamientos.

Genera un archivo JSON directamente importable en Postman. No modifiques el código fuente ni el estado de Git, y no ejecutes las peticiones sin mi autorización.

Finalmente, resume brevemente la cobertura de las pruebas, las funcionalidades que no se han podido cubrir y las variables que debo configurar.
