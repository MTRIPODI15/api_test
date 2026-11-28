# BUG-01 – El login con credenciales inválidas devuelve 200 OK en lugar de 401 Unauthorized

| Campo | Valor |
| --- | --- |
| ID | BUG-01 |
| Caso de prueba relacionado | AUTH-02 |
| Severidad | Menor |
| Prioridad | Media |
| Endpoint | `POST /auth` |
| Entorno | restful-booker.herokuapp.com – Postman – 2026-10-27 |
| Reportado por | Matias Tripodi |

## Pasos para reproducir

1. Enviar `POST /auth` con este body:

```json
{
  "username": "admin",
  "password": "wrong_password"
}
```

## Resultado esperado

Status `401 Unauthorized`, y ningún token en la respuesta.

## Resultado obtenido

Status `200 OK`. No se devuelve ningún token, por lo que no se concede el acceso.

## Impacto

El acceso se deniega correctamente, pero el código de estado indica que la solicitud fue exitosa. Cualquier cliente o herramienta de monitoreo que solo revise el código de estado va a tratar un login fallido como exitoso. Esto dificulta detectar intentos fallidos de login, incluidos posibles ataques de fuerza bruta.

## Evidencia

- Resultado de Newman / Postman: `expected response to have status code 401 but got 200`
- Captura de pantalla: [images/BUG-01.png](../images/BUG-01.png)
