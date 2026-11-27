# Guía para el instructor — `login`

**Repositorio:** https://github.com/juanfelasprilla60-droid/login  
**Tema:** Taller de Desarrollo Front-End — autenticación, validación y Web Components.  
**Estado:** funcional, sin dependencias ni backend requerido.

## Requisitos

- XAMPP con Apache (o cualquier servidor estático).
- Navegador moderno con soporte de módulos ES.

## Ejecución

1. Clonar: `git clone https://github.com/juanfelasprilla60-droid/login.git`
2. Colocar la carpeta en `htdocs` (o servirla con cualquier servidor HTTP).
3. Abrir:
   - `http://localhost/login/` → formularios de login, registro, olvidé mi contraseña y reset.
   - `http://localhost/login/taller-componentes/` → SPA con Web Components.

> No abrir los HTML con `file://`: el taller de componentes usa módulos ES y necesita HTTP.

## Qué revisar

| Aspecto | Dónde |
|---|---|
| Validación HTML5 + JS (`checkValidity`, regex, coincidence de contraseñas) | `assets/js/main.js` |
| Cancelación de peticiones con un `AbortController` por envío | `assets/js/main.js` y `taller-componentes/assets/js/main.js` |
| Preloader y estados de carga sin retardos artificiales | `assets/css/style.css`, `assets/js/main.js` |
| Accesibilidad (`aria-live`, `aria-invalid`, `aria-expanded`, `Escape`) | HTML y JS de ambas vistas |
| Encapsulamiento con Shadow DOM y eventos que cruzan el shadow boundary | `taller-componentes/assets/js/components/` |
| Reactividad por atributo (`type`) y enrutado por hash | `AuthForm.js`, `HeaderComponent.js`, `main.js` |

## Postman

Este proyecto es **solo front-end**: el envío está simulado (900 ms) y no requiere API ni Postman.
Se incluye `postman/Login-Frontend-API-Opcional.postman_collection.json` con los contratos
que `main.js` utilizaría si se añade `data-endpoint` / `endpoint` a los formularios.
Es documentación de la integración opcional, no una dependencia para ejecutar el proyecto.

## Seguridad

No hay credenciales ni secretos en el repositorio. Los datos de los formularios nunca se
imprimen en consola y la práctica recomendada es enviarlos por HTTPS a un backend que valide también.
