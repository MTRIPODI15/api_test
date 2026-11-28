# Casos de Prueba – API de Restful-Booker

URL base: `https://restful-booker.herokuapp.com`

Todas las pruebas también verifican que el tiempo de respuesta sea menor a 5000 ms para analizar el rendimiento.

Ejecución: 2026-10-27, Postman Runner, 14 casos: 11 aprobados, 3 fallidos (3 defectos reportados).

## Resumen

| ID | Título | Método | Endpoint | Esperado | Obtenido | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| HC-01 | La API está disponible | GET | /ping | 201 | 201 | Aprobado |
| AUTH-01 | Login con credenciales válidas | POST | /auth | 200 + token | 200 + token | Aprobado |
| AUTH-02 | Login con credenciales inválidas | POST | /auth | 401, sin token | 200, sin token | Fallido – [BUG-01](bugs/BUG-01.md) |
| E2E-01 | Crear reserva | POST | /booking | 200 + ID de reserva | 200 + ID de reserva | Aprobado |
| E2E-02 | Consultar reserva creada | GET | /booking/{id} | 200 + mismos datos | 200 + mismos datos | Aprobado |
| E2E-03 | Actualizar reserva | PUT | /booking/{id} | 200 + nuevos datos | 200 + nuevos datos | Aprobado |
| E2E-04 | Actualización parcial | PATCH | /booking/{id} | 200 + solo cambia el precio | 200 + solo cambia el precio | Aprobado |
| E2E-05 | Eliminar reserva | DELETE | /booking/{id} | 201 | 201 | Aprobado |
| E2E-06 | Consultar reserva eliminada | GET | /booking/{id} | 404 | 404 | Aprobado |
| NEG-01 | Reserva que no existe | GET | /booking/999999999 | 404 | 404 | Aprobado |
| NEG-02 | Crear sin firstname | POST | /booking | 400 | 500 | Fallido – [BUG-02](bugs/BUG-02.md) |
| NEG-03 | Checkout anterior al checkin | POST | /booking | 400, no creada | 200, reserva creada | Fallido – [BUG-03](bugs/BUG-03.md) |
| NEG-04 | Actualizar sin token | PUT | /booking/{id} | 403 | 403 | Aprobado |
| NEG-05 | Eliminar sin token | DELETE | /booking/{id} | 403 | 403 | Aprobado |


## 01 – Health check

### HC-01 – La API está disponible

- Request: `GET /ping`
- Resultado esperado: status 201 (según la documentación de la API)
- Resultado obtenido: Según lo esperado.
- Estado: Aprobado

## 02 – Autenticación

### AUTH-01 – Login con credenciales válidas

- Request: `POST /auth` con usuario y contraseña válidos
- Resultado esperado: status 200 y un token en el body. El token se guarda para las pruebas siguientes.
- Resultado obtenido: Según lo esperado.
- Estado: Aprobado

### AUTH-02 – Login con credenciales inválidas

- Request: `POST /auth` con una contraseña incorrecta
- **Resultado esperado:** status 401 Unauthorized y sin token en el body
- Resultado obtenido: Status 200 OK. No se devuelve token, por lo que el acceso se deniega, pero el código de estado es incorrecto.
- Estado: **Fallido** – [BUG-01](bugs/BUG-01.md)

## 03 – Flujo E2E de reservas

Estas pruebas se ejecutan en orden. Cada una usa el ID de reserva creado en E2E-01.

### E2E-01 – Crear reserva

- Request: `POST /booking` con todos los campos
- Resultado esperado: status 200, un ID de reserva numérico y los datos guardados iguales a los enviados
- Resultado obtenido: Según lo esperado.
- Estado: Aprobado

### E2E-02 – Consultar reserva creada

- Request: `GET /booking/{id}`
- Resultado esperado: status 200, los mismos valores enviados en E2E-01 y tipos de datos correctos
- Resultado obtenido: Según lo esperado.
- Estado: Aprobado

### E2E-03 – Actualizar reserva (PUT)

- Request: `PUT /booking/{id}` con token y nuevos valores para todos los campos
- Resultado esperado: status 200 y todos los campos actualizados
- Resultado obtenido: Según lo esperado.
- Estado: Aprobado

### E2E-04 – Actualización parcial (PATCH)

- Request: `PATCH /booking/{id}` con token, cambiando solo `totalprice`
- Resultado esperado: status 200, precio actualizado, el resto de los campos sin cambios
- Resultado obtenido: Según lo esperado.
- Estado: Aprobado

### E2E-05 – Eliminar reserva

- Request: `DELETE /booking/{id}` con token
- Resultado esperado: status 201 (según la documentación de la API)
- Resultado obtenido: Según lo esperado.
- Estado: Aprobado

### E2E-06 – Consultar reserva eliminada

- Request: `GET /booking/{id}`
- Resultado esperado: status 404 Not Found
- Resultado obtenido: Según lo esperado.
- Estado: Aprobado

## 04 – Pruebas negativas

### NEG-01 – Consultar reserva que no existe

- Request: `GET /booking/999999999`
- Resultado esperado: status 404 Not Found
- Resultado obtenido: Según lo esperado.
- Estado: Aprobado

### NEG-02 – Crear reserva sin firstname

- Request: `POST /booking` sin el campo `firstname`
- Resultado esperado: status 400 Bad Request
- Resultado obtenido: Status 500 Internal Server Error. La API no valida el campo faltante.
- Estado: **Fallido** – [BUG-02](bugs/BUG-02.md)

### NEG-03 – Crear reserva con checkout anterior al checkin

- Request: `POST /booking` con checkin 2026-12-10 y checkout 2026-12-01
- Resultado esperado: status 400 Bad Request y la reserva no se crea
- Resultado obtenido: Status 200 OK. La reserva se creó con fechas inválidas (ID de reserva 722).
- Estado: **Fallido** – [BUG-03](bugs/BUG-03.md)

### NEG-04 – Actualizar reserva sin token

- **Request:** `PUT /booking/{id}` sin token. La prueba crea su propia reserva primero.
- **Resultado esperado:** status 403 Forbidden y la reserva no cambia
- **Resultado obtenido:** Según lo esperado.
- **Estado:** Aprobado

### NEG-05 – Delete booking without token

- Request: `DELETE /booking/{id}` without the token. The test creates its own booking first.
- Expected result: status 403 Forbidden and the booking is not deleted
- Actual result: As expected.
- Status: Passed
