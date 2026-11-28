# Restful-Booker – Testing de API

Proyecto de testing de API para [Restful-Booker](https://restful-booker.herokuapp.com/apidoc/index.html), una API pública de reservas hoteleras creada para practicar testing.

Las pruebas están escritas en Postman y se ejecutan automáticamente con Newman en GitHub Actions en cada push.

## Qué muestra este proyecto

- Testing de una API REST: métodos HTTP, códigos de estado, headers y autenticación por token
- Validación del cuerpo de la respuesta: valores, tipos de datos y tiempo de respuesta
- Un flujo end-to-end a nivel de API, con datos pasados entre requests mediante variables
- Pruebas negativas basadas en riesgos: credenciales inválidas, datos faltantes, fechas inválidas, acciones sin permiso
- Integración continua: la colección se ejecuta en cada push y genera un reporte HTML

## Contenido

| Archivo | Descripción |
| --- | --- |
| [TEST_PLAN.md](TEST_PLAN.md) | Alcance, enfoque, riesgos y criterios |
| [TEST_CASES.md](TEST_CASES.md) | 14 casos de prueba con resultados esperados y obtenidos |
| [collection/](collection) | Colección de Postman y environment |
| [.github/workflows/api-tests.yml](.github/workflows/api-tests.yml) | Pipeline de GitHub Actions |
| [bugs/](bugs) | Reportes de bugs de los defectos encontrados |
| [images/](images) | Capturas de pantalla de resultados clave |

## Cobertura de pruebas

| Carpeta | Casos | Descripción |
| --- | --- | --- |
| 01 - Health check | 1 | La API está disponible |
| 02 - Authentication | 2 | Login con credenciales válidas e inválidas |
| 03 - Booking E2E flow | 6 | Crear, consultar, actualizar, actualizar parcialmente, eliminar y verificar la eliminación |
| 04 - Negative tests | 5 | Datos inválidos y acciones sin token |

## Cómo ejecutarlo

**En Postman**

1. Importar los dos archivos de la carpeta `collection`.
2. Seleccionar el environment **Restful-Booker**.
3. Abrir la colección y hacer clic en **Run**.

## Resultados

**Ejecución: 2026-10-27 – 14 casos de prueba – 11 aprobados, 3 fallidos.**

| Bug | Título | Severidad |
| --- | --- | --- |
| [BUG-01](bugs/BUG-01.md) | El login con credenciales inválidas devuelve 200 en lugar de 401 | Menor |
| [BUG-02](bugs/BUG-02.md) | Un campo obligatorio faltante devuelve 500 en lugar de 400 | Mayor |
| [BUG-03](bugs/BUG-03.md) | Se crea una reserva con checkout anterior al checkin | Mayor |

## Por qué Newman

Las mismas requests podrían enviarse con herramientas como cURL, pero cURL solo envía requests: no valida las respuestas, no comparte variables entre requests ni genera reportes. Newman ejecuta la colección de Postman tal cual está, incluyendo todas las aserciones y el flujo E2E, por lo que las pruebas que diseño en Postman son las mismas que corren en el pipeline de CI en cada push. Además, genera un reporte HTML que se guarda como artefacto de cada ejecución.

## Autor

Matias Tripodi – QA Manual | Analista Funcional – Banca y Fintech | Email: matiasrtripodi@gmail.com
