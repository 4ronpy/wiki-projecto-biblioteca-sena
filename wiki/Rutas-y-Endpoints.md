# Rutas y Endpoints

Referencia completa de todas las rutas HTTP definidas en `routes/web.php`.

## Resumen de grupos de rutas

| Grupo | Prefijo | Middleware | Descripción |
|-------|---------|-----------|-------------|
| Pública | `/` | – | Página de inicio, redirige si autenticado |
| Invitados | `/login`, `/registro`, etc. | `guest`, `prevent.back` | Autenticación de usuarios |
| Autenticados | `/inicio`, `/dashboard`, etc. | `auth`, `no.biblioteca` | Panel principal |
| Terminal login | `/terminal-login` | `guest`, `prevent.back` | Login del terminal |
| Terminal | `/terminal-acceso/*` | `CheckTerminalAccess` | Terminal de registro rápido |

---

## Rutas públicas

### `GET /`

- **Nombre:** `landing`
- **Vista:** `landing.blade.php`
- **Descripción:** Página de aterrizaje pública. Si el usuario ya está autenticado, redirige a `/inicio`.

---

## Rutas para invitados (guest)

Accesibles solo para usuarios **no autenticados**. Aplican middleware `guest` y `prevent.back` (evita caché del navegador).

### `GET /login`

- **Nombre:** `login`
- **Vista:** `autenticacion/login.blade.php`
- **Descripción:** Formulario de inicio de sesión.

### `POST /login`

- **Nombre:** `login.post`
- **Controlador:** `AuthController@login`
- **Descripción:** Procesa las credenciales de login. Si válidas, redirige a `/inicio`; si el usuario tiene rol `biblioteca`, redirige a `/terminal-acceso`.

### `GET /registro`

- **Nombre:** `registro`
- **Controlador:** `RegisterController@showRegistrationForm`
- **Vista:** `autenticacion/registro.blade.php`
- **Descripción:** Formulario de registro de nuevos usuarios.

### `POST /registro`

- **Nombre:** `registro.store`
- **Controlador:** `RegisterController@registration`
- **Descripción:** Procesa el registro de un nuevo usuario.

### `GET /password/reset`

- **Nombre:** `password.request`
- **Controlador:** `ResetPasswordController@showRequestForm`
- **Descripción:** Formulario para solicitar el enlace de reset de contraseña.

### `POST /password/email`

- **Nombre:** `password.send-link`
- **Controlador:** `ResetPasswordController@sendResetLinkEmail`
- **Descripción:** Envía el correo con el enlace para restablecer la contraseña.

### `GET /password/reset/{token}`

- **Nombre:** `password.reset`
- **Controlador:** `ResetPasswordController@showResetForm`
- **Descripción:** Formulario de nueva contraseña (validado con token).

### `POST /password/reset`

- **Nombre:** `password.update`
- **Controlador:** `ResetPasswordController@resetPassword`
- **Descripción:** Procesa el cambio de contraseña.

---

## Rutas autenticadas

Accesibles solo para usuarios autenticados que **no** tienen el rol `biblioteca`. Aplican middleware `auth` y `no.biblioteca`.

### Páginas principales

#### `GET /inicio`

- **Nombre:** `inicio`
- **Controlador:** `IngresoController@index`
- **Descripción:** Página principal del usuario autenticado. Muestra el formulario para registrar ingresos.

#### `GET /dashboard`

- **Nombre:** `dashboard`
- **Controlador:** `DashboardController@index`
- **Descripción:** Panel administrativo con métricas y estadísticas. Disponible para todos los usuarios autenticados con acceso al panel.

### Registro de ingresos

#### `POST /ingreso-biblioteca`

- **Nombre:** `ingreso.biblioteca`
- **Controlador:** `IngresoController@storeBiblioteca`
- **Descripción:** Registra un ingreso a biblioteca para el usuario autenticado.
- **Campos del formulario:**

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `motivo` | string (ENUM) | Sí | `sala_consulta`, `sala_computo` o `asesoria_sbs` |
| `ingresa_portatil` | boolean | No | Si trae portátil |
| `marca_portatil` | string (max 100) | No | Marca del portátil |
| `observaciones` | string (max 500) | No | Observaciones |

#### `POST /ingreso-taller`

- **Nombre:** `ingreso.taller`
- **Controlador:** `IngresoController@storeTaller`
- **Descripción:** Registra una participación en taller para el usuario autenticado.

### Administración de ingresos

#### `GET /admin/ingresos-biblioteca`

- **Nombre:** `admin.ingresos.biblioteca`
- **Controlador:** `IngresoController@listarIngresosBiblioteca`
- **Middleware adicional:** `can:user-list`
- **Descripción:** Lista paginada de todos los ingresos a biblioteca.

#### `GET /admin/ingresos-talleres`

- **Nombre:** `admin.ingresos.talleres`
- **Controlador:** `IngresoController@listarIngresosTalleres`
- **Middleware adicional:** `can:user-list`
- **Descripción:** Lista paginada de todos los ingresos a talleres.

### Gestión de usuarios (CRUD Resource)

Estas rutas están disponibles solo para usuarios con permiso `user-list`.

| Método | Ruta | Nombre | Controlador | Descripción |
|--------|------|--------|-------------|-------------|
| GET | `/usuarios` | `usuarios.index` | `UserController@index` | Lista todos los usuarios |
| GET | `/usuarios/create` | `usuarios.create` | `UserController@create` | Formulario de creación |
| POST | `/usuarios` | `usuarios.store` | `UserController@store` | Almacena nuevo usuario |
| GET | `/usuarios/{usuario}` | `usuarios.show` | `UserController@show` | Ver detalle de usuario |
| GET | `/usuarios/{usuario}/edit` | `usuarios.edit` | `UserController@edit` | Formulario de edición |
| PUT/PATCH | `/usuarios/{usuario}` | `usuarios.update` | `UserController@update` | Actualizar usuario |
| DELETE | `/usuarios/{usuario}` | `usuarios.destroy` | `UserController@destroy` | Eliminar usuario |

#### `GET /usuarios/{id}/ingresos`

- **Nombre:** `usuarios.ingresos`
- **Controlador:** `UserController@verIngresos`
- **Middleware adicional:** `can:user-list`
- **Descripción:** Historial de ingresos de un usuario específico.

#### `GET /agregar-admin`

- **Nombre:** `usuarios.create.admin`
- **Controlador:** `UserController@createAdmin`
- **Middleware adicional:** `can:user-list`
- **Descripción:** Formulario especial para crear un usuario administrador.

### Perfil de usuario

#### `GET /perfil`

- **Nombre:** `perfil.index`
- **Controlador:** `PerfilController@index`
- **Descripción:** Muestra el formulario de edición del perfil.

#### `PUT /perfil`

- **Nombre:** `perfil.actualizar`
- **Controlador:** `PerfilController@actualizar`
- **Descripción:** Actualiza los datos del perfil del usuario.

#### `PUT /perfil/password`

- **Nombre:** `perfil.password`
- **Controlador:** `PerfilController@cambiarPassword`
- **Descripción:** Cambia la contraseña del usuario autenticado.

### Métricas

#### `GET /mis-metricas`

- **Nombre:** `metrics.index`
- **Controlador:** `MetricsController@index`
- **Middleware adicional:** `can:metrics-view`
- **Descripción:** Muestra las métricas personales del usuario autenticado.

### Sesión

#### `POST /logout`

- **Nombre:** `logout`
- **Descripción:** Cierra la sesión del usuario y redirige a `/login`.

---

## Rutas del Terminal de Registro Rápido

### Login del terminal

#### `GET /terminal-login`

- **Nombre:** `terminal.login`
- **Middleware:** `guest`, `prevent.back`
- **Vista:** `terminal/login.blade.php`
- **Descripción:** Formulario de inicio de sesión exclusivo para usuarios con rol `biblioteca`.

#### `POST /terminal-login`

- **Nombre:** `terminal.authenticate`
- **Middleware:** `guest`, `prevent.back`
- **Controlador:** `TerminalAccesoController@authenticate`
- **Descripción:** Autentica al operador de biblioteca. Solo permite el acceso si el usuario tiene el rol `biblioteca`.

### Rutas del terminal (prefijo `/terminal-acceso`)

Todas estas rutas requieren el middleware `CheckTerminalAccess` (usuario autenticado con rol `biblioteca`).

#### `GET /terminal-acceso/`

- **Nombre:** `terminal.index`
- **Controlador:** `TerminalAccesoController@index`
- **Vista:** `terminal/index.blade.php`
- **Descripción:** Interfaz principal del terminal. Muestra el campo para ingresar la cédula o código QR.

#### `POST /terminal-acceso/buscar`

- **Nombre:** `terminal.buscar`
- **Controlador:** `TerminalAccesoController@buscarUsuario`
- **Descripción:** Busca un usuario por su número de cédula. Guarda el ID del usuario en sesión temporal y redirige a opciones.
- **Campo:** `identificador` (string, requerido)

#### `GET /terminal-acceso/opciones`

- **Nombre:** `terminal.opciones`
- **Controlador:** `TerminalAccesoController@mostrarOpciones`
- **Vista:** `terminal/opciones.blade.php`
- **Descripción:** Muestra las opciones de registro: Biblioteca o Taller.

#### `GET /terminal-acceso/biblioteca`

- **Nombre:** `terminal.biblioteca.form`
- **Controlador:** `TerminalAccesoController@bibliotecaForm`
- **Vista:** `terminal/biblioteca.blade.php`
- **Descripción:** Formulario de registro de ingreso a biblioteca desde el terminal.

#### `POST /terminal-acceso/biblioteca`

- **Nombre:** `terminal.biblioteca.registrar`
- **Controlador:** `TerminalAccesoController@registrarBiblioteca`
- **Descripción:** Registra el ingreso a biblioteca del usuario identificado en la sesión temporal.
- **Campos:** Mismo esquema que `POST /ingreso-biblioteca`

#### `GET /terminal-acceso/taller`

- **Nombre:** `terminal.taller.form`
- **Controlador:** `TerminalAccesoController@tallerForm`
- **Vista:** `terminal/taller.blade.php`
- **Descripción:** Formulario de registro de participación en taller desde el terminal.

#### `POST /terminal-acceso/taller`

- **Nombre:** `terminal.taller.registrar`
- **Controlador:** `TerminalAccesoController@registrarTaller`
- **Descripción:** Registra la participación en taller del usuario identificado.
- **Campos requeridos:**

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `taller_seleccionado` | string (max 200) | Nombre del taller |
| `centro` | ENUM | `CIES`, `CEDRUM` o `Externo` |
| `condicion_especial` | string | Condición especial del participante |
| `grupo_etnico` | string | Grupo étnico |
| `sugerencia_taller` | text | Opcional |
| `recomendaciones` | text | Opcional |

#### `GET /terminal-acceso/exito`

- **Nombre:** `terminal.exito`
- **Controlador:** `TerminalAccesoController@exito`
- **Vista:** `terminal/exito.blade.php`
- **Descripción:** Pantalla de confirmación de registro exitoso.

#### `POST /terminal-acceso/cancelar`

- **Nombre:** `terminal.cancelar`
- **Controlador:** `TerminalAccesoController@cancelar`
- **Descripción:** Cancela el registro en curso, limpia la sesión temporal y vuelve al inicio del terminal.

#### `POST /terminal-acceso/logout`

- **Nombre:** `terminal.logout`
- **Controlador:** `TerminalAccesoController@logoutProtected`
- **Descripción:** Cierra la sesión del terminal. Requiere que el operador ingrese su contraseña para confirmar.
- **Campo:** `password` (string, requerido)

---

## Convenciones de nombres de rutas

Los nombres de rutas siguen estas convenciones:

| Patrón | Ejemplo | Descripción |
|--------|---------|-------------|
| `recurso.accion` | `usuarios.index` | Rutas de recursos (CRUD) |
| `area.subarea.accion` | `admin.ingresos.biblioteca` | Rutas administrativas |
| `terminal.accion` | `terminal.buscar` | Rutas del terminal |
| `perfil.accion` | `perfil.password` | Rutas de perfil |
| `ingreso.tipo` | `ingreso.biblioteca` | Rutas de ingreso |

Usar los nombres de ruta en las vistas con la helper `route()`:

```blade
<form action="{{ route('ingreso.biblioteca') }}" method="POST">
<a href="{{ route('usuarios.index') }}">Usuarios</a>
```