# Middleware y Seguridad

Documentación de los middleware personalizados del **SENA Sistema Biblioteca** y las medidas de seguridad implementadas.

## Middleware personalizados

El proyecto define tres middleware personalizados, además de los middleware nativos de Laravel.

### Registro de middleware (`bootstrap/app.php`)

Los middleware personalizados están registrados con alias:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->alias([
        'no.biblioteca'  => \App\Http\Middleware\RedirectBibliotecaToTerminal::class,
        'prevent.back'   => \App\Http\Middleware\PreventBackHistory::class,
    ]);
})
```

El middleware `CheckTerminalAccess` se referencia directamente por su clase en las rutas del terminal.

---

## CheckTerminalAccess

**Archivo:** `app/Http/Middleware/CheckTerminalAccess.php`

**Propósito:** Protege las rutas del Terminal de Registro Rápido (`/terminal-acceso/*`), asegurando que solo los usuarios autenticados con el rol `biblioteca` puedan acceder.

**Comportamiento:**

1. Verifica que el usuario esté autenticado (`Auth::check()`).
2. Verifica que el usuario tenga el rol `biblioteca` (`$user->hasRole('biblioteca')`).
3. Si no está autenticado → redirige a `/terminal-login`.
4. Si está autenticado pero no tiene el rol → cierra sesión, redirige a `/terminal-login` con error.

**Uso en rutas:**

```php
Route::middleware(['App\Http\Middleware\CheckTerminalAccess'])
    ->prefix('terminal-acceso')
    ->group(function () {
        // rutas del terminal...
    });
```

**Separación de contextos:** Este middleware garantiza que los operadores de biblioteca solo puedan usar el terminal, y que los usuarios regulares no puedan acceder al terminal sin el rol adecuado.

---

## PreventBackHistory

**Archivo:** `app/Http/Middleware/PreventBackHistory.php`  
**Alias:** `prevent.back`

**Propósito:** Previene que el navegador almacene en caché las páginas de autenticación. Evita que al presionar "Atrás" en el navegador se pueda volver a páginas de login/registro después de autenticarse o cerrar sesión.

**Comportamiento:** Agrega las siguientes cabeceras HTTP a la respuesta:

```
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: Sun, 02 Jan 1990 00:00:00 GMT
```

**Uso en rutas:**

```php
Route::middleware(['guest', 'prevent.back'])->group(function () {
    Route::get('login', ...);
    Route::get('/registro', ...);
    // ...
});
```

---

## RedirectBibliotecaToTerminal

**Archivo:** `app/Http/Middleware/RedirectBibliotecaToTerminal.php`  
**Alias:** `no.biblioteca`

**Propósito:** Redirige automáticamente a los usuarios con rol `biblioteca` al Terminal de Registro Rápido cuando intentan acceder al panel principal.

**Comportamiento:**

1. Verifica si el usuario autenticado tiene el rol `biblioteca`.
2. Si tiene el rol → redirige a `/terminal-acceso` (ruta `terminal.index`).
3. Si no tiene el rol → deja pasar la solicitud normalmente.

**Uso en rutas:**

```php
Route::middleware(['auth', 'no.biblioteca'])->group(function () {
    // rutas del panel principal
});
```

**Por qué es necesario:** Los operadores de biblioteca se autentican con el mismo sistema de login, pero deben ser enviados al terminal en lugar del panel. Este middleware asegura esa separación de experiencias sin necesidad de crear sistemas de autenticación separados.

---

## RedirectIfAuthenticated

**Archivo:** `app/Http/Middleware/RedirectIfAuthenticated.php`

**Propósito:** Middleware estándar de Laravel que redirige a usuarios ya autenticados cuando intentan acceder a rutas de invitado (ej: `/login`).

**Comportamiento:** Si el usuario ya está autenticado, redirige a `/inicio` (ruta `inicio`).

---

## Middleware de autorización (Spatie)

Además de los middleware personalizados, el sistema usa los middleware de Spatie Laravel Permission para control de acceso basado en permisos:

```php
// Proteger con permiso específico
Route::get('/admin/ingresos-biblioteca', [...])->middleware('can:user-list');
Route::get('/mis-metricas', [...])->middleware('can:metrics-view');
```

El middleware `can:` es nativo de Laravel y trabaja con el sistema de permisos de Spatie.

---

## Capas de seguridad del sistema

### 1. Autenticación de sesión

- Laravel utiliza sesiones con driver `database` para almacenar el estado de autenticación.
- Las contraseñas se almacenan con el algoritmo **bcrypt** (automáticamente por el cast `hashed` del modelo `User`).
- El token CSRF se verifica en todas las peticiones POST, PUT, PATCH y DELETE.

### 2. Protección CSRF

Todos los formularios incluyen el token CSRF de Laravel:

```blade
<form method="POST" action="{{ route('ingreso.biblioteca') }}">
    @csrf
    ...
</form>
```

### 3. Control de acceso basado en roles (RBAC)

Tres niveles de acceso:

| Nivel | Rol | Acceso |
|-------|-----|--------|
| Administrador | `Admin` | Panel completo + gestión de usuarios |
| Usuario | `Usuario` | Panel básico: registrar ingresos y ver métricas propias |
| Operador | `biblioteca` | Solo terminal de registro rápido |

### 4. Autorización por permisos granulares

Los permisos del sistema definen acciones específicas:

| Permiso | Descripción |
|---------|-------------|
| `user-list` | Ver listados de usuarios e ingresos |
| `user-create` | Crear usuarios |
| `user-edit` | Editar usuarios |
| `user-delete` | Eliminar usuarios |
| `metrics-view` | Ver métricas personales |
| `dashboard-admin` | Acceso al dashboard administrativo |
| `access-terminal` | Usar el terminal de registro rápido |
| `register-biblioteca` | Registrar ingresos a biblioteca (terminal) |
| `register-taller` | Registrar ingresos a talleres (terminal) |
| `search-users` | Buscar usuarios por cédula o QR (terminal) |

### 5. Logout protegido del terminal

El logout del terminal requiere verificación de contraseña para evitar que usuarios no autorizados cierren la sesión del operador:

```php
// TerminalAccesoController@logoutProtected
if (!Hash::check($request->password, $user->password)) {
    return back()->with('error', 'Contraseña incorrecta.');
}
```

### 6. Validación de sesión temporal en el terminal

Cada acción del terminal verifica que exista una sesión temporal activa antes de proceder:

```php
if (!session()->has('terminal_user_id')) {
    return redirect()->route('terminal.index')
        ->with('error', 'Sesión expirada.');
}
```

### 7. Restricción de IPs para el terminal

La configuración `TERMINAL_ALLOWED_IPS` en `.env` permite restringir desde qué IPs se puede acceder al terminal. Esto se configura en `config/terminal.php`.

### 8. Validación de entradas

Todos los formularios utilizan validación de Laravel con mensajes en español. Ejemplos de reglas aplicadas:

- Longitud máxima de campos de texto
- Validación de ENUM para motivos y centros
- Validación de email con formato correcto
- Contraseñas con mínimo 8 caracteres y confirmación

### 9. Cabeceras de no caché en autenticación

El middleware `PreventBackHistory` evita que las páginas de login se almacenen en caché del navegador, impidiendo que se acceda a ellas con el botón "Atrás" después de cerrar sesión.

---

## Registro de errores y monitoreo

- Los logs de la aplicación se almacenan en `storage/logs/laravel.log`.
- Se puede monitorear en tiempo real con `php artisan pail`.
- El driver de logging por defecto es `stack` (combina `single` y `daily`).
- En producción, se recomienda configurar alertas por email para errores críticos en `config/logging.php`.