# Roles y Permisos

Documentación del sistema de control de acceso basado en roles (RBAC) del **SENA Sistema Biblioteca**, implementado con [Spatie Laravel Permission](https://spatie.be/docs/laravel-permission).

## Roles del sistema

El sistema define tres roles principales:

| Rol | Descripción | Usuario de prueba |
|-----|-------------|-------------------|
| `Admin` | Acceso completo al sistema | `admin@sena.edu.co` |
| `Usuario` | Acceso básico: registrar ingresos propios y ver métricas | Creado en el registro |
| `biblioteca` | Solo acceso al Terminal de Registro Rápido | `terminal@sena.edu.co` |

---

## Permisos del sistema

### Permisos generales (creados por `RolesAndPermissionsSeeder`)

| Permiso | Descripción | Roles que lo tienen |
|---------|-------------|---------------------|
| `user-list` | Ver listado de usuarios e ingresos | Admin |
| `user-create` | Crear nuevos usuarios | Admin |
| `user-edit` | Editar usuarios existentes | Admin |
| `user-delete` | Eliminar usuarios | Admin |
| `rol-list` | Ver listado de roles | Admin |
| `rol-create` | Crear roles | Admin |
| `rol-edit` | Editar roles | Admin |
| `rol-delete` | Eliminar roles | Admin |
| `producto-list` | Ver listado de productos | Admin, Usuario |
| `producto-create` | Crear productos | Admin |
| `producto-edit` | Editar productos | Admin |
| `producto-delete` | Eliminar productos | Admin |
| `pedido-list` | Ver listado de pedidos | Admin, Usuario |
| `pedido-create` | Crear pedidos | Admin, Usuario |
| `pedido-edit` | Editar pedidos | Admin |
| `pedido-delete` | Eliminar pedidos | Admin |
| `pedido-view` | Ver detalle de pedido | Admin, Usuario |
| `pedido-cancel` | Cancelar pedidos | Admin, Usuario |
| `dashboard-admin` | Acceso al dashboard administrativo | Admin |
| `dashboard-user` | Acceso al dashboard de usuario | Admin, Usuario |
| `reports-view` | Ver reportes | Admin |
| `metrics-view` | Ver métricas personales | Admin, Usuario |
| `perfil-view` | Ver perfil | Admin, Usuario |
| `perfil-edit` | Editar perfil | Admin, Usuario |
| `perfil-password` | Cambiar contraseña | Admin, Usuario |

### Permisos del terminal (creados por `BibliotecaRoleSeeder`)

| Permiso | Descripción | Roles que lo tienen |
|---------|-------------|---------------------|
| `access-terminal` | Acceder al Terminal de Registro Rápido | biblioteca |
| `register-biblioteca` | Registrar ingresos a biblioteca desde el terminal | biblioteca |
| `register-taller` | Registrar ingresos a talleres desde el terminal | biblioteca |
| `search-users` | Buscar usuarios por cédula o código QR | biblioteca |

---

## Asignación de permisos por rol

### Rol `Admin`

El rol Admin tiene **todos los permisos** del sistema:

```php
$adminRole->syncPermissions(Permission::all());
```

### Rol `Usuario`

El rol Usuario tiene permisos básicos de uso:

```php
$usuarioRole->syncPermissions([
    'pedido-list', 'pedido-create', 'pedido-view', 'pedido-cancel',
    'producto-list',
    'dashboard-user', 'metrics-view',
    'perfil-view', 'perfil-edit', 'perfil-password',
]);
```

### Rol `biblioteca`

El rol biblioteca tiene permisos exclusivos del terminal:

```php
$bibliotecaRole->syncPermissions([
    'access-terminal',
    'register-biblioteca',
    'register-taller',
    'search-users',
]);
```

---

## Seeders de roles y permisos

### RolesAndPermissionsSeeder

**Archivo:** `database/seeders/RolesAndPermissionsSeeder.php`

Crea los roles `Admin` y `Usuario` con sus permisos respectivos, y el usuario administrador por defecto.

```bash
php artisan db:seed --class=RolesAndPermissionsSeeder
```

**Crea:**
- Rol `Admin` con todos los permisos
- Rol `Usuario` con permisos básicos
- Usuario `admin@sena.edu.co` con contraseña `admin123` y rol `Admin`

### BibliotecaRoleSeeder

**Archivo:** `database/seeders/BibliotecaRoleSeeder.php`

Crea el rol `biblioteca` con sus permisos específicos del terminal y el usuario de terminal.

```bash
php artisan db:seed --class=BibliotecaRoleSeeder
```

**Crea:**
- Rol `biblioteca` con permisos del terminal
- Usuario `terminal@sena.edu.co` con contraseña `terminal123` y rol `biblioteca`

### Ejecutar todos los seeders

```bash
php artisan db:seed
```

El `DatabaseSeeder` llama a ambos seeders en orden.

---

## Cómo usar roles y permisos en el código

### En controladores y lógica de negocio

```php
// Verificar rol
if (auth()->user()->hasRole('Admin')) {
    // acciones de admin
}

// Verificar permiso
if (auth()->user()->can('user-list')) {
    // mostrar listado de usuarios
}

// Verificar múltiples roles
if (auth()->user()->hasAnyRole(['Admin', 'Usuario'])) {
    // ...
}
```

### En rutas (middleware)

```php
// Requerir permiso específico
Route::get('/usuarios', [UserController::class, 'index'])
    ->middleware('can:user-list');

// Grupo con permiso
Route::middleware(['auth', 'can:user-list'])->group(function () {
    // rutas protegidas
});
```

### En plantillas Blade

```blade
{{-- Mostrar elemento solo si tiene permiso --}}
@can('user-list')
    <a href="{{ route('usuarios.index') }}">Gestionar Usuarios</a>
@endcan

{{-- Mostrar elemento por rol --}}
@role('Admin')
    <a href="{{ route('dashboard') }}">Dashboard Admin</a>
@endrole

{{-- Ocultar si tiene un rol --}}
@unlessrole('biblioteca')
    <a href="{{ route('inicio') }}">Inicio</a>
@endunlessrole
```

---

## Gestión de roles desde la interfaz

Los administradores pueden gestionar roles desde el panel:

- **Ver roles:** `GET /roles`
- **Crear rol:** `GET /roles/create`
- **Editar rol:** `GET /roles/{id}/edit`
- **Eliminar rol:** `DELETE /roles/{id}`

El `RoleController` maneja estas operaciones.

---

## Crear un nuevo usuario con rol específico

### Desde artisan (CLI)

```bash
php artisan tinker

# Crear usuario administrador
$user = App\Models\User::create([
    'name'      => 'Nuevo Admin',
    'email'     => 'nuevo@sena.edu.co',
    'password'  => bcrypt('contraseña'),
    'cedula'    => '1234567890',
]);
$user->assignRole('Admin');
```

### Desde el panel web

1. Iniciar sesión como administrador
2. Ir a **Usuarios → Agregar Admin** (`/agregar-admin`)
3. Completar el formulario
4. El sistema asigna el rol automáticamente

---

## Configuración de Spatie Permission

La configuración se encuentra en `config/permission.php`:

- **Guard por defecto:** `web`
- **Caché de permisos:** Habilitada para optimizar consultas a base de datos
- **Expiración de caché:** Configurable (por defecto 24 horas)

Para limpiar el caché de permisos:

```bash
php artisan permission:cache-reset
```

O desde código:

```php
app()[\Spatie\Permission\PermissionRegistrar::class]->forgetCachedPermissions();
```

> **Nota:** Los seeders llaman a `forgetCachedPermissions()` al inicio de su ejecución para evitar inconsistencias.

---

## Diagrama de herencia de permisos

```
Admin (todos los permisos)
  ├── user-list, user-create, user-edit, user-delete
  ├── rol-list, rol-create, rol-edit, rol-delete
  ├── producto-list, producto-create, producto-edit, producto-delete
  ├── pedido-list, pedido-create, pedido-edit, pedido-delete, pedido-view, pedido-cancel
  ├── dashboard-admin, dashboard-user
  ├── reports-view, metrics-view
  └── perfil-view, perfil-edit, perfil-password

Usuario (permisos básicos)
  ├── pedido-list, pedido-create, pedido-view, pedido-cancel
  ├── producto-list
  ├── dashboard-user, metrics-view
  └── perfil-view, perfil-edit, perfil-password

biblioteca (solo terminal)
  ├── access-terminal
  ├── register-biblioteca
  ├── register-taller
  └── search-users
```