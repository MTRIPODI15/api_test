# BUG-03 – Se crea una reserva con fecha de checkout anterior a la de checkin

| Campo | Valor |
| --- | --- |
| ID | BUG-03 |
| Caso de prueba relacionado | NEG-03 |
| Severidad | Mayor |
| Prioridad | Alta |
| Endpoint | `POST /booking` |
| Entorno | restful-booker.herokuapp.com – Postman – 2026-10-27 |
| Reportado por | Matias Tripodi |

## Pasos para reproducir

1. Enviar `POST /booking` con los headers `Content-Type: application/json` y `Accept: application/json`, y estas fechas:

```json
{
  "firstname": "Ana",
  "lastname": "Lopez",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": { "checkin": "2026-12-10", "checkout": "2026-12-01" },
  "additionalneeds": "Breakfast"
}
```

## Resultado esperado

Status `400 Bad Request`. La reserva no se crea.

## Resultado obtenido

Status `200 OK`. La reserva se crea y se guarda con las fechas inválidas (por ejemplo, ID de reserva 722).

## Impacto

La API no aplica una regla de negocio básica. Se guardan reservas con fechas imposibles en el sistema. Esto puede generar disponibilidad incorrecta, precios erróneos para la estadía y problemas en todos los procesos que usan las fechas de la reserva (facturación, reportes, asignación de habitaciones).

## Evidencia

- Resultado de Newman / Postman: `expected response to have status code 400 but got 200` y `expected '{"bookingid":722, ...' to not include 'bookingid'`
- Captura de pantalla: [images/BUG-03.png](../images/BUG-03.png)
