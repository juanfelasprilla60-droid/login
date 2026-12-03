# Documentación de API — `login`

## 1. Alcance del repositorio

`login` es un front-end estático (HTML, CSS y JavaScript nativo) para los flujos de
inicio de sesión, registro y recuperación de contraseña. **No expone una API propia**:
la lógica de red vive en el navegador y se activa cuando un formulario declara el
atributo `data-endpoint`.

Este documento describe el contrato HTTP que `assets/js/main.js` espera del backend
y las validaciones que aplica antes de enviar. Sirve como especificación para
implementar o probar el servidor con Postman.

## 2. Configuración del endpoint

| Elemento | Valor |
|---|---|
| Atributo | `data-endpoint` en el `<form data-auth-form>` |
| Método | `POST` (fijo en `main.js`) |
| Cuerpo del front | `multipart/form-data` construido con `FormData` |
| Cancelación | `AbortController`; el botón `[data-cancel-submit]` aborta |
| Sin `data-endpoint` | Envío simulado de 900 ms, sin tráfico de red |
| Respuesta | JSON opcional; si no es JSON se asume `{ "ok": true }` |

Ejemplo de activación:

```html
<form action="/login" method="POST" data-auth-form data-endpoint="/api/login" novalidate>
```

## 3. Endpoints esperados

| # | Formulario | Endpoint sugerido | Acción |
|---|---|---|---|
| 1 | `index.html` | `POST /api/login` | Autenticar |
| 2 | `register.html` | `POST /api/register` | Registrar usuario |
| 3 | `forgot-password.html` | `POST /api/forgot-password` | Solicitar recuperación |
| 4 | `reset-password.html` | `POST /api/reset-password` | Cambiar contraseña |

Los nombres son una convención del contrato opcional: el front no impone la ruta,
solo envía al valor de `data-endpoint`. La colección Postman usa exactamente estos
cuatro endpoints.

## 4. Campos por formulario

### 4.1 Inicio de sesión (`index.html`)

| Campo | Tipo HTML | Obligatorio | Regla |
|---|---|---|---|
| `username` | `text` | Sí | 4–20 caracteres `[A-Za-z0-9_]` |
| `password` | `password` | Sí | 8+ con mayúscula, minúscula y número |

### 4.2 Registro (`register.html`)

| Campo | Tipo HTML | Obligatorio | Regla |
|---|---|---|---|
| `username` | `text` | Sí | 4–20 caracteres `[A-Za-z0-9_]` |
| `email` | `email` | Sí | Formato `usuario@dominio.tld` |
| `phone` | `tel` | No | `+` opcional; 7–20 caracteres de dígitos, espacios, `-`, `()` |
| `password` | `password` | Sí | 8+ con mayúscula, minúscula y número |
| `confirmPassword` | `password` | Sí | Debe coincidir con `password` |
| `terms` | `checkbox` | Sí | Valor `accepted` |

### 4.3 Recuperación (`forgot-password.html`)

| Campo | Tipo HTML | Obligatorio | Regla |
|---|---|---|---|
| `email` | `email` | Sí | Formato `usuario@dominio.tld` |

### 4.4 Restablecimiento (`reset-password.html`)

| Campo | Tipo HTML | Obligatorio | Regla |
|---|---|---|---|
| `token` | `text` | Sí | 6–64 caracteres `[A-Za-z0-9_-]` |
| `password` | `password` | Sí | 8+ con mayúscula, minúscula y número |
| `confirmPassword` | `password` | Sí | Debe coincidir con `password` |

## 5. Ejemplo de petición del front

```http
POST /api/login HTTP/1.1
Host: localhost
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="username"

admin
------WebKitFormBoundary
Content-Disposition: form-data; name="password"

Admin123
------WebKitFormBoundary--
```

La colección Postman envía el mismo contenido como `application/json`, para que las
pruebas sean legibles. Un backend real debería aceptar `multipart/form-data` (front)
o documentar explícitamente que solo acepta JSON y adaptar el front.

## 6. Respuestas

`main.js` solo comprueba `response.ok`:

- **2xx**: intenta `response.json()`. Si el cuerpo no es JSON válido, usa `{ "ok": true }`.
  Muestra «Formulario enviado correctamente (simulación).».
- **4xx/5xx**: lanza `Error("HTTP <status>")` y muestra «Error al enviar los datos.».
- **Abort**: muestra «Solicitud cancelada.» (salvo cancelación interna por validación).

Contrato mínimo sugerido:

```json
{
  "ok": true,
  "message": "Credenciales válidas"
}
```

Como el front no muestra `message`, cualquier cuerpo 2xx es aceptado. Se recomienda
que el backend devuelva JSON con `message` para facilitar futuras integraciones.

## 7. CORS y seguridad

- Al usar `FormData` sin cabeceras personalizadas, el navegador envía una petición
  simple; el backend debe permitir el origen del front (`Access-Control-Allow-Origin`).
- En producción usar HTTPS; las credenciales nunca deben viajar por HTTP.
- Validar de nuevo en el servidor: la validación del cliente es solo UX.
- No registrar contraseñas en consola (el código solo imprime nombres de campos).
- No almacenar tokens en `localStorage` sin evaluar el riesgo de XSS.

## 8. Pruebas con Postman

Archivo: `postman/Login-Frontend-API-Opcional.postman_collection.json` (4 peticiones).

| Petición | Método | Ruta | Cuerpo |
|---|---|---|---|
| 1. Login | `POST` | `/api/login` | `username`, `password` |
| 2. Registro | `POST` | `/api/register` | `username`, `email`, `password`, `phone` |
| 3. Solicitar recuperación | `POST` | `/api/forgot-password` | `email` |
| 4. Restablecer contraseña | `POST` | `/api/reset-password` | `token`, `password` |

Las peticiones son de ejemplo: apuntan a un backend que no forma parte de este
repositorio. Su objetivo es fijar el contrato y permitir probar una implementación
futura sin modificar el JavaScript del front.
