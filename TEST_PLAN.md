# Plan de Pruebas – API de Restful-Booker

## 1. Objetivo

Verificar que la API de Restful-Booker gestione las reservas correctamente: autenticación, creación, consulta, actualización y eliminación. Además, verificar que la API rechace datos inválidos y acciones sin permiso.

## 2. Alcance

**Dentro del alcance**

- `GET /ping` – health check
- `POST /auth` – generar token
- `POST /booking` – crear reserva
- `GET /booking/{id}` – consultar reserva
- `PUT /booking/{id}` – actualizar reserva
- `PATCH /booking/{id}` – actualización parcial
- `DELETE /booking/{id}` – eliminar reserva

## 3. Enfoque de pruebas

- **Referencia:** la documentación oficial de la API es el contrato. Cuando la documentación define un código de estado, la prueba usa ese código.
- **Reglas de validación:** cuando la documentación no dice nada, la prueba usa los estándares REST habituales.
- **Verificaciones en cada prueba:** código de estado y tiempo de respuesta (menor a 5000 ms). Cuando corresponde, también valores y tipos de datos del body.
- **Flujo E2E:** el ID de la reserva y el token se guardan en variables y se usan en las requests siguientes.
- **Pruebas negativas independientes:** cada prueba negativa crea sus propios datos, para no depender de otras pruebas.

## 4. Riesgos

| Riesgo | Impacto | Cubierto por |
| --- | --- | --- |
| Se aceptan credenciales inválidas | Alto – acceso no autorizado | AUTH-02 |
| Se modifica o elimina una reserva sin permiso | Alto – pérdida de datos, fraude | NEG-04, NEG-05 |
| Los datos guardados son distintos de los enviados | Alto – reservas incorrectas para los clientes | E2E-01, E2E-02 |
| Se crean reservas con datos faltantes o ilógicos | Medio – datos incorrectos en el sistema | NEG-02, NEG-03 |
| Las reservas eliminadas siguen apareciendo | Medio – datos inconsistentes | E2E-06 |

## 5. Entorno de pruebas

- **API:** https://restful-booker.herokuapp.com (demo pública)
- **Herramientas:** Postman, Newman, GitHub Actions (con Node.js)
- **Datos de prueba:** creados por las pruebas en cada ejecución

## 6. Criterios de entrada

- La API responde a `GET /ping`
- La colección y el environment de Postman están disponibles

## 7. Criterios de salida

- Se ejecutaron todos los casos de prueba
- Cada prueba fallida tiene un reporte de bug con el request y la respuesta como evidencia
- Los resultados están documentados en TEST_CASES.md

## 8. Severidad de defectos

| Severidad | Descripción |
| --- | --- |
| Crítica | Seguridad o pérdida de datos: acceso no autorizado, datos modificados sin permiso |
| Mayor | Regla de negocio no aplicada, se guardan datos inválidos |
| Menor | Código de estado o mensaje incorrecto, pero el resultado es correcto |
| Trivial | Problema estético |
