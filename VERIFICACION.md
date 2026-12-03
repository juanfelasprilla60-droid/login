# Verificación — `login`

Fecha de la verificación: **2026-12-02**.
Entorno: Windows 11, XAMPP (Apache 2.4 + PHP 8.2) y Node.js 18+ para comprobar sintaxis.

## 1. Páginas y archivos estáticos

Se sirvió el proyecto desde `http://localhost/TRIMESTRE%205/login/` con Apache activo.
Todas las URLs respondieron **HTTP 200**:

| # | Recurso | Resultado |
|---|---|---|
| 1 | `/login/` | 200 |
| 2 | `/login/index.html` | 200 |
| 3 | `/login/register.html` | 200 |
| 4 | `/login/forgot-password.html` | 200 |
| 5 | `/login/reset-password.html` | 200 |
| 6 | `/login/taller-componentes/` | 200 |
| 7 | `assets/css/style.css` | 200 |
| 8 | `assets/js/main.js` | 200 |
| 9 | `assets/img/favicon.png` | 200 |
| 10 | `taller-componentes/assets/css/style.css` | 200 |
| 11 | `taller-componentes/assets/js/main.js` | 200 |
| 12 | `taller-componentes/assets/js/validation.js` | 200 |
| 13 | `taller-componentes/assets/js/components/AuthForm.js` | 200 |
| 14 | `taller-componentes/assets/js/components/HeaderComponent.js` | 200 |
| 15 | `taller-componentes/assets/img/favicon.png` | 200 |

**Resumen: 5 páginas HTML distintas + 9 archivos estáticos = 14 recursos; 15 respuestas
`200` contando `/login/` como alias de `index.html`.**

Comando utilizado (PowerShell):

```powershell
$base = 'http://localhost/TRIMESTRE%205/login'
$urls = @(
  "$base/", "$base/index.html", "$base/register.html",
  "$base/forgot-password.html", "$base/reset-password.html",
  "$base/taller-componentes/",
  "$base/assets/css/style.css", "$base/assets/js/main.js",
  "$base/assets/img/favicon.png",
  "$base/taller-componentes/assets/css/style.css",
  "$base/taller-componentes/assets/js/main.js",
  "$base/taller-componentes/assets/js/validation.js",
  "$base/taller-componentes/assets/js/components/AuthForm.js",
  "$base/taller-componentes/assets/js/components/HeaderComponent.js",
  "$base/taller-componentes/assets/img/favicon.png"
)
foreach ($u in $urls) {
  $r = Invoke-WebRequest -Uri $u -Method Head -UseBasicParsing
  "{0}  {1}" -f $r.StatusCode, $u
}
```

## 2. Sintaxis JavaScript

Se validaron los 5 archivos `.js` del repositorio con `node --check`:

| Archivo | Resultado |
|---|---|
| `assets/js/main.js` | OK |
| `taller-componentes/assets/js/main.js` | OK |
| `taller-componentes/assets/js/validation.js` | OK |
| `taller-componentes/assets/js/components/AuthForm.js` | OK |
| `taller-componentes/assets/js/components/HeaderComponent.js` | OK |

**Total: 5 archivos, 0 errores.**

```powershell
Get-ChildItem -LiteralPath 'login' -Recurse -File -Filter '*.js' |
  ForEach-Object { node --check $_.FullName }
```

## 3. Comportamiento verificado en el navegador

- Los 4 formularios usan `novalidate` y delegan el mensaje a `main.js`.
- Usuario, contraseña, correo, teléfono, código y confirmación aplican las reglas de
  `API.md` (sección 4).
- El envío sin `data-endpoint` es simulado; con `data-endpoint` usa `fetch` +
  `AbortController`.
- El botón **Cancelar** aborta la petición y muestra «Solicitud cancelada.».
- El preloader y el estado «Enviando…» se activan y desactivan en cada envío.
- Los mensajes usan `aria-live` y los campos inválidos `aria-invalid="true"`.

## 4. Búsqueda de secretos

- No hay credenciales reales ni tokens en archivos versionados.
- `postman/Login-Frontend-API-Opcional.postman_collection.json` solo contiene datos de
  ejemplo (`usuario_demo`, `Password123`).
- `.gitignore` excluye archivos temporales y de entorno.

## 5. Checklist de la rúbrica

| Criterio | Estado | Evidencia |
|---|---|---|
| Repositorio público | ✅ | `https://github.com/juanfelasprilla60-droid/login` |
| Documentación de API | ✅ | `API.md` + `postman/` |
| Commits del proceso | ✅ | Historial en `main` (inicio, features y documentación) |
| Creación ≥ 1 mes antes de la entrega | ✅ | Creado el `2026-11-27`; entrega `2026-12-27` o después |
