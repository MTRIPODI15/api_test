# BUG-02 – Crear una reserva sin un campo obligatorio devuelve 500 en lugar de 400

| Campo | Valor |
| --- | --- |
| ID | BUG-02 |
| Caso de prueba relacionado | NEG-02 |
| Severidad | Mayor |
| Prioridad | Media |
| Endpoint | `POST /booking` |
| Entorno | restful-booker.herokuapp.com – Postman – 2026-10-27 |
| Reportado por | Matias Tripodi |

## Pasos para reproducir

1. Enviar `POST /booking` con los headers `Content-Type: application/json` y `Accept: application/json`, y este body (sin `firstname`):

```json
{
  "lastname": "Lopez",
  "totalprice": 150,
  "depositpaid": true,
  "bookingdates": { "checkin": "2026-12-01", "checkout": "2026-12-05" },
  "additionalneeds": "Breakfast"
}
```

## Resultado esperado

Status `400 Bad Request`, con un mensaje que indique qué campo falta.

## Resultado obtenido

Status `500 Internal Server Error`.

## Impacto

La API no valida la solicitud antes de procesarla, y el campo faltante provoca un error del servidor. El cliente no sabe qué estuvo mal en la solicitud. Además, un error 500 significa que una entrada inválida puede romper la lógica del servidor, y estos errores generan ruido en el monitoreo de producción.

## Evidencia

- Resultado de Newman / Postman: `expected response to have status code 400 but got 500`
- Captura de pantalla: [images/BUG-02.png](../images/BUG-02.png)
