# Vistas y Frontend

Documentación de las plantillas Blade, layouts y componentes del frontend del **SENA Sistema Biblioteca**.

## Stack del frontend

| Tecnología | Versión | Uso |
|-----------|---------|-----|
| Blade | Laravel 12 | Motor de plantillas PHP |
| Tailwind CSS | 4.0 | Framework de utilidades CSS |
| Alpine.js | – | Interactividad JS ligera |
| AdminLTE | 3.x | Framework de administración UI |
| Vite | 7.x | Bundler y servidor de desarrollo |

---

## Estructura de vistas

```
resources/views/
│
├── plantilla/                  # Layouts principales
│   ├── app.blade.php           # Layout principal con navegación
│   ├── header.blade.php        # Componente cabecera
│   └── menu.blade.php          # Componente menú lateral
│
├── autenticacion/              # Vistas de autenticación
│   ├── app.blade.php           # Layout especial para auth
│   ├── login.blade.php         # Formulario de login
│   ├── registro.blade.php      # Formulario de registro
│   ├── reset.blade.php         # Formulario de reset de contraseña
│   ├── perfil.blade.php        # Vista de perfil (autenticación)
│   └── email.blade.php         # Plantilla de email
│
├── terminal/                   # Vistas del terminal de acceso
│   ├── login.blade.php         # Login del terminal
│   ├── index.blade.php         # Pantalla de búsqueda por cédula
│   ├── opciones.blade.php      # Selección Biblioteca/Taller
│   ├── biblioteca.blade.php    # Formulario ingreso a biblioteca
│   ├── taller.blade.php        # Formulario ingreso a taller
│   ├── exito.blade.php         # Confirmación de éxito
│   └── terminal.blade.php      # Vista legacy
│
├── usuario/                    # Gestión de usuarios
│   ├── index.blade.php         # Listado de usuarios
│   ├── action.blade.php        # Formulario crear/editar usuario
│   ├── activate.blade.php      # Activar usuario
│   ├── delete.blade.php        # Confirmación de eliminación
│   └── ingresos.blade.php      # Historial de ingresos del usuario
│
├── admin/                      # Vistas administrativas
│   ├── ingresos-biblioteca.blade.php  # Listado de ingresos a biblioteca
│   └── ingresos-talleres.blade.php    # Listado de ingresos a talleres
│
├── perfil/
│   └── index.blade.php         # Gestión de perfil personal
│
├── metrics/
│   └── index.blade.php         # Dashboard de métricas personales
│
├── role/                       # Gestión de roles
│   ├── index.blade.php         # Listado de roles
│   ├── action.blade.php        # Crear/editar rol
│   └── delete.blade.php        # Confirmar eliminación
│
├── emails/
│   └── reset-password.blade.php  # Plantilla de email para reset
│
├── errors/                     # Páginas de error personalizadas
│   ├── 403.blade.php           # Acceso denegado
│   ├── 404.blade.php           # Página no encontrada
│   └── 500.blade.php           # Error interno del servidor
│
├── landing.blade.php           # Página de inicio pública
├── inicio.blade.php            # Dashboard del usuario autenticado
├── dashboard.blade.php         # Dashboard administrativo
└── welcome.blade.php           # Página de bienvenida (legacy)
```

---

## Layout principal (`plantilla/app.blade.php`)

El layout principal es la base de todas las páginas del panel. Incluye:

- **Cabecera** (`plantilla/header.blade.php`): Logo SENA, nombre del usuario, botón de logout
- **Menú lateral** (`plantilla/menu.blade.php`): Navegación con links según el rol del usuario
- **Área de contenido**: Bloque `@yield('content')` donde cada vista inyecta su contenido
- **Assets**: CSS de AdminLTE, Tailwind (compilado por Vite), JS

### Uso en vistas

```blade
@extends('plantilla.app')

@section('content')
    {{-- Contenido de la página --}}
@endsection
```

---

## Layout de autenticación (`autenticacion/app.blade.php`)

Layout simplificado para las páginas de login, registro y reset de contraseña. No incluye menú lateral ni cabecera de usuario.

### Uso en vistas de auth

```blade
@extends('autenticacion.app')

@section('content')
    {{-- Formulario de login/registro --}}
@endsection
```

---

## Menú de navegación (`plantilla/menu.blade.php`)

El menú lateral se adapta dinámicamente según el rol del usuario usando las directivas de Spatie Permission:

```blade
{{-- Solo visible para Admin --}}
@can('user-list')
<li class="nav-item">
    <a href="{{ route('usuarios.index') }}" class="nav-link">
        <i class="nav-icon fas fa-users"></i>
        <p>Usuarios</p>
    </a>
</li>
@endcan

{{-- Visible para todos los usuarios autenticados --}}
<li class="nav-item">
    <a href="{{ route('inicio') }}" class="nav-link">
        <i class="nav-icon fas fa-home"></i>
        <p>Inicio</p>
    </a>
</li>
```

---

## Vistas principales

### `landing.blade.php`

Página pública visible antes de iniciar sesión. Muestra:
- Descripción del sistema
- Botones de acceso (Login, Registro)
- Información del SENA

### `inicio.blade.php`

Página principal del usuario autenticado. Contiene:
- Formulario de registro de ingreso a biblioteca
- Formulario de registro de participación en taller
- Mensajes de éxito/error de sesión

### `dashboard.blade.php`

Panel administrativo con métricas. Muestra:
- Tarjetas con contadores (total usuarios, ingresos del día, etc.)
- Gráficas de distribución por motivo de visita
- Estadísticas de talleres (satisfacción promedio, distribución por centro)
- Tabla de ingresos recientes

---

## Componentes y helpers de Blade

### Mensajes flash

Los mensajes de éxito y error se pasan mediante la sesión flash y se muestran en el layout principal:

```blade
{{-- En el layout --}}
@if (session('success'))
    <div class="alert alert-success alert-dismissible">
        {{ session('success') }}
    </div>
@endif

@if (session('error'))
    <div class="alert alert-danger alert-dismissible">
        {{ session('error') }}
    </div>
@endif
```

### Mostrar errores de validación

```blade
@if ($errors->any())
    <div class="alert alert-danger">
        <ul>
            @foreach ($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    </div>
@endif

{{-- Error de campo específico --}}
@error('email')
    <span class="text-danger">{{ $message }}</span>
@enderror
```

### CSRF en formularios

```blade
<form method="POST" action="{{ route('ingreso.biblioteca') }}">
    @csrf
    {{-- campos --}}
</form>

{{-- Para PUT/DELETE --}}
<form method="POST" action="{{ route('usuarios.update', $usuario) }}">
    @csrf
    @method('PUT')
    {{-- campos --}}
</form>
```

---

## Assets del frontend

### CSS

| Archivo | Descripción |
|---------|-------------|
| `public/css/adminlte.min.css` | Framework AdminLTE (minificado) |
| `public/css/sena-custom.css` | Estilos personalizados del SENA |
| `resources/css/app.css` | Estilos Tailwind (compilados por Vite) |

### JavaScript

| Archivo | Descripción |
|---------|-------------|
| `public/js/adminlte.min.js` | JavaScript de AdminLTE |
| `resources/js/app.js` | JS principal (compilado por Vite) |

### Imágenes

| Directorio | Contenido |
|-----------|----------|
| `public/assets/img/` | Logos, avatares, iconos |
| `public/assets/img/logoSena.png` | Logo oficial del SENA |

---

## Configuración de Vite (`vite.config.js`)

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,
        }),
        tailwindcss(),
    ],
});
```

**Entradas:**
- `resources/css/app.css` → compila Tailwind CSS
- `resources/js/app.js` → compila JavaScript

**Salida:** `public/build/` con assets con hash para cache-busting.

### Incluir assets en Blade

```blade
{{-- En el layout --}}
@vite(['resources/css/app.css', 'resources/js/app.js'])
```

---

## Localización (Español)

Las validaciones y mensajes de autenticación están en español:

| Archivo | Contenido |
|---------|----------|
| `resources/lang/es/auth.php` | Mensajes de autenticación |
| `resources/lang/es/passwords.php` | Mensajes de reset de contraseña |
| `resources/lang/es/validation.php` | Mensajes de validación de formularios |

El locale de la aplicación se configura en `config/app.php`:

```php
'locale' => 'es',
'fallback_locale' => 'en',
```

---

## Páginas de error personalizadas

El proyecto incluye páginas de error con diseño consistente:

| Vista | Código HTTP | Descripción |
|-------|-------------|-------------|
| `errors/403.blade.php` | 403 Forbidden | El usuario no tiene permiso |
| `errors/404.blade.php` | 404 Not Found | La página no existe |
| `errors/500.blade.php` | 500 Server Error | Error interno del servidor |

Laravel las carga automáticamente cuando ocurre el error correspondiente.