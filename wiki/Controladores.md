# Controladores

Documentación de todos los controladores del **SENA Sistema Biblioteca**, sus métodos, parámetros y comportamiento.

## Listado de controladores

| Controlador | Archivo | Descripción |
|------------|---------|-------------|
| [`AuthController`](#authcontroller) | `app/Http/Controllers/AuthController.php` | Autenticación de usuarios |
| [`RegisterController`](#registercontroller) | `app/Http/Controllers/Auth/RegisterController.php` | Registro de nuevos usuarios |
| [`ResetPasswordController`](#resetpasswordcontroller) | `app/Http/Controllers/Auth/ResetPasswordController.php` | Restablecimiento de contraseña |
| [`IngresoController`](#ingresocontroller) | `app/Http/Controllers/IngresoController.php` | Registro de ingresos (biblioteca y taller) |
| [`TerminalAccesoController`](#terminalaccesocontroller) | `app/Http/Controllers/TerminalAccesoController.php` | Terminal de registro rápido |
| [`UserController`](#usercontroller) | `app/Http/Controllers/UserController.php` | Gestión de usuarios (CRUD) |
| [`DashboardController`](#dashboardcontroller) | `app/Http/Controllers/DashboardController.php` | Dashboard administrativo |
| [`MetricsController`](#metricscontroller) | `app/Http/Controllers/MetricsController.php` | Métricas de usuario |
| [`PerfilController`](#perfilcontroller) | `app/Http/Controllers/PerfilController.php` | Gestión de perfil |
| [`RoleController`](#rolecontroller) | `app/Http/Controllers/RoleController.php` | Gestión de roles |
| [`ProductoController`](#productocontroller) | `app/Http/Controllers/ProductoController.php` | Gestión de productos |

---

## AuthController

**Responsabilidad:** Maneja el proceso de inicio de sesión de usuarios regulares.

### `login(Request $request)`

**Ruta:** `POST /login`

Valida las credenciales del usuario y lo autentica.

**Validaciones:**
- `email`: requerido, formato email
- `password`: requerido

**Flujo:**
1. Valida los campos del formulario.
2. Intenta autenticar con `Auth::attempt()`.
3. Si el usuario tiene rol `biblioteca`, redirige a `/terminal-acceso`.
4. Si la autenticación es exitosa, regenera la sesión y redirige a `/inicio`.
5. Si falla, retorna con mensaje de error.

---

## RegisterController

**Responsabilidad:** Maneja el registro de nuevos usuarios en el sistema.

### `showRegistrationForm()`

**Ruta:** `GET /registro`

Retorna la vista del formulario de registro.

### `registration(Request $request)`

**Ruta:** `POST /registro`

**Validaciones:**
- `name`: requerido, máximo 255 caracteres
- `email`: requerido, formato email, único en tabla `users`
- `password`: requerido, mínimo 8 caracteres, confirmado
- `tipo_usuario`: requerido
- `tipo_documento`: requerido
- `cedula`: requerida

**Flujo:**
1. Valida los datos del formulario.
2. Crea el usuario con `User::create()`.
3. Asigna el rol `Usuario` automáticamente.
4. Autentica al usuario recién creado.
5. Redirige a `/inicio`.

---

## ResetPasswordController

**Responsabilidad:** Maneja el flujo completo de restablecimiento de contraseña por correo electrónico.

### `showRequestForm()`

**Ruta:** `GET /password/reset`

Muestra el formulario para solicitar el enlace de reset.

### `sendResetLinkEmail(Request $request)`

**Ruta:** `POST /password/email`

Envía el correo con el enlace de reset al email proporcionado.

### `showResetForm(Request $request, string $token)`

**Ruta:** `GET /password/reset/{token}`

Muestra el formulario de nueva contraseña, validando el token.

### `resetPassword(Request $request)`

**Ruta:** `POST /password/reset`

Procesa el cambio de contraseña y redirige al login.

---

## IngresoController

**Responsabilidad:** Gestión del registro de ingresos a biblioteca y talleres para usuarios autenticados.

### `index()`

**Ruta:** `GET /inicio`

Muestra la página principal con los formularios de registro de ingreso.

### `storeBiblioteca(Request $request)`

**Ruta:** `POST /ingreso-biblioteca`

Registra un ingreso a biblioteca del usuario autenticado.

**Validaciones:**
- `motivo`: requerido, debe ser `sala_consulta`, `sala_computo` o `asesoria_sbs`
- `ingresa_portatil`: opcional, booleano
- `marca_portatil`: opcional, máximo 100 caracteres
- `observaciones`: opcional, máximo 500 caracteres

**Flujo:**
1. Valida el formulario.
2. Crea registro en `ingresos_biblioteca` con `user_id = auth()->id()`.
3. Retorna redirección con mensaje de éxito.

### `storeTaller(Request $request)`

**Ruta:** `POST /ingreso-taller`

Registra una participación en taller del usuario autenticado.

### `listarIngresosBiblioteca()`

**Ruta:** `GET /admin/ingresos-biblioteca`  
**Permiso requerido:** `user-list`

Retorna vista paginada con todos los ingresos a biblioteca, con opción de filtros.

### `listarIngresosTalleres()`

**Ruta:** `GET /admin/ingresos-talleres`  
**Permiso requerido:** `user-list`

Retorna vista paginada con todos los ingresos a talleres.

---

## TerminalAccesoController

**Responsabilidad:** Gestión completa del Terminal de Registro Rápido para operadores de biblioteca.

### `authenticate(Request $request)`

**Ruta:** `POST /terminal-login`

Autentica al operador de biblioteca.

**Validaciones:**
- `email`: requerido, formato email
- `password`: requerido

**Flujo:**
1. Valida credenciales con `Auth::attempt()`.
2. Verifica que el usuario tenga el rol `biblioteca`.
3. Si no tiene el rol, cierra sesión y retorna error de acceso denegado.
4. Si válido, redirige a `/terminal-acceso`.

### `index()`

**Ruta:** `GET /terminal-acceso/`

Muestra la interfaz principal del terminal con el campo de búsqueda.

### `buscarUsuario(Request $request)`

**Ruta:** `POST /terminal-acceso/buscar`

Busca un usuario por cédula y guarda su ID en sesión temporal.

**Validaciones:**
- `identificador`: requerido, string

**Sesión temporal creada:**
```php
session([
    'terminal_user_id'   => $usuario->id,
    'terminal_user_name' => $usuario->name,
    'terminal_user_tipo' => $usuario->tipo_usuario,
]);
```

**Manejo de errores:** Si no encuentra el usuario, retorna con mensaje de error.

### `mostrarOpciones()`

**Ruta:** `GET /terminal-acceso/opciones`

Muestra las opciones de registro (Biblioteca o Taller). Verifica que exista sesión temporal activa.

### `bibliotecaForm()`

**Ruta:** `GET /terminal-acceso/biblioteca`

Muestra el formulario de ingreso a biblioteca. Verifica sesión temporal.

### `registrarBiblioteca(Request $request)`

**Ruta:** `POST /terminal-acceso/biblioteca`

Registra el ingreso a biblioteca del usuario en sesión temporal.

**Flujo:**
1. Verifica sesión temporal (`terminal_user_id`).
2. Valida el formulario.
3. Crea `IngresoBiblioteca` con el `user_id` de la sesión temporal.
4. Limpia la sesión temporal (pero **mantiene** la sesión del operador).
5. Redirige a `/terminal-acceso/exito`.

### `tallerForm()`

**Ruta:** `GET /terminal-acceso/taller`

Muestra el formulario de participación en taller. Verifica sesión temporal.

### `registrarTaller(Request $request)`

**Ruta:** `POST /terminal-acceso/taller`

Registra la participación en taller del usuario en sesión temporal.

### `exito()`

**Ruta:** `GET /terminal-acceso/exito`

Muestra la pantalla de confirmación de registro exitoso.

### `cancelar()`

**Ruta:** `POST /terminal-acceso/cancelar`

Cancela el proceso en curso, limpia la sesión temporal y redirige al inicio del terminal.

### `logoutProtected(Request $request)`

**Ruta:** `POST /terminal-acceso/logout`

Cierra la sesión del operador, verificando primero su contraseña.

**Validaciones:**
- `password`: requerido

**Flujo:**
1. Obtiene el usuario autenticado.
2. Verifica la contraseña con `Hash::check()`.
3. Si incorrecta, retorna con error.
4. Si correcta, limpia toda la sesión y desautentica con `Auth::logout()`.
5. Redirige a `/terminal-login`.

---

## UserController

**Responsabilidad:** CRUD completo de usuarios del sistema.

### `index()`

**Ruta:** `GET /usuarios`

Lista todos los usuarios paginados. Muestra nombre, email, rol y opciones de gestión.

### `create()`

**Ruta:** `GET /usuarios/create`

Muestra el formulario de creación de usuario regular.

### `store(UserRequest $request)`

**Ruta:** `POST /usuarios`

Almacena un nuevo usuario. Utiliza `UserRequest` para validación.

### `show($id)`

**Ruta:** `GET /usuarios/{usuario}`

Muestra el detalle de un usuario.

### `edit($id)`

**Ruta:** `GET /usuarios/{usuario}/edit`

Muestra el formulario de edición de usuario.

### `update(UserRequest $request, $id)`

**Ruta:** `PUT /usuarios/{usuario}`

Actualiza los datos del usuario.

### `destroy($id)`

**Ruta:** `DELETE /usuarios/{usuario}`

Elimina un usuario del sistema.

### `verIngresos($id)`

**Ruta:** `GET /usuarios/{id}/ingresos`

Muestra el historial completo de ingresos (biblioteca y talleres) de un usuario específico.

### `createAdmin()`

**Ruta:** `GET /agregar-admin`

Muestra formulario especial para crear usuarios con rol de administrador.

---

## DashboardController

**Responsabilidad:** Proveer métricas y estadísticas al panel administrativo.

### `index()`

**Ruta:** `GET /dashboard`

Calcula y pasa a la vista las métricas del sistema:

- Total de usuarios registrados
- Total de ingresos a biblioteca (histórico y del día)
- Total de ingresos a talleres (histórico y del día)
- Distribución por motivo de visita a biblioteca
- Estadísticas de satisfacción en talleres
- Distribución por centro
- Ingresos por período (semana, mes)

---

## MetricsController

**Responsabilidad:** Métricas personalizadas para el usuario autenticado.

### `index()`

**Ruta:** `GET /mis-metricas`  
**Permiso requerido:** `metrics-view`

Muestra las métricas de ingresos del usuario autenticado:
- Historial de visitas a biblioteca
- Historial de participación en talleres
- Estadísticas de uso por período

---

## PerfilController

**Responsabilidad:** Gestión del perfil personal del usuario autenticado.

### `index()`

**Ruta:** `GET /perfil`

Muestra el formulario con los datos del perfil del usuario autenticado.

### `actualizar(Request $request)`

**Ruta:** `PUT /perfil`

Actualiza los datos personales del usuario (nombre, teléfono, programa, etc.). No permite cambiar email ni contraseña desde este método.

### `cambiarPassword(Request $request)`

**Ruta:** `PUT /perfil/password`

**Validaciones:**
- `password_actual`: requerido, debe coincidir con la contraseña actual
- `password`: requerido, mínimo 8 caracteres, confirmado

Cambia la contraseña del usuario autenticado.

---

## RoleController

**Responsabilidad:** Gestión de roles del sistema.

Implementa las operaciones básicas de CRUD para roles, usadas por administradores para gestionar qué permisos tiene cada rol.

---

## ProductoController

**Responsabilidad:** Gestión de productos (implementación futura).

Actualmente con implementación mínima. Previsto para una futura expansión del sistema de biblioteca que incluya gestión de inventario.

---

## Convenciones de controladores

| Convención | Descripción |
|-----------|-------------|
| Nombres | PascalCase + sufijo `Controller` |
| Métodos CRUD | `index`, `create`, `store`, `show`, `edit`, `update`, `destroy` |
| Validación | Con `Request` classes en `app/Http/Requests/` o inline |
| Respuestas | Siempre `redirect()->route()` con `->with('success/error', 'mensaje')` |
| Autorización | Con middleware `can:permiso` en las rutas, no en controladores |