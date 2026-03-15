# Arquitectura del Sistema

Esta página describe la arquitectura general del **SENA Sistema Biblioteca**, incluyendo la estructura de directorios, los patrones utilizados y cómo se relacionan los componentes entre sí.

## Patrón MVC con Laravel

El sistema sigue el patrón **MVC (Modelo-Vista-Controlador)** a través del framework Laravel:

```
Solicitud HTTP
      │
      ▼
  [ Router ]  ←── routes/web.php
      │
      ▼
[ Middleware ]  ←── Autenticación, roles, seguridad
      │
      ▼
[ Controlador ]  ←── app/Http/Controllers/
      │
      ├──▶ [ Modelo ]  ←── app/Models/  ←──▶ [ Base de datos MariaDB ]
      │
      └──▶ [ Vista ]  ←── resources/views/  →  Respuesta HTML
```

---

## Estructura de directorios

```
sena-sistema-biblioteca/
│
├── app/                          # Lógica de la aplicación
│   ├── Http/
│   │   ├── Controllers/          # Controladores MVC
│   │   │   ├── Auth/             # Controladores de autenticación
│   │   │   ├── AuthController.php
│   │   │   ├── DashboardController.php
│   │   │   ├── IngresoController.php
│   │   │   ├── MetricsController.php
│   │   │   ├── PerfilController.php
│   │   │   ├── ProductoController.php
│   │   │   ├── RoleController.php
│   │   │   ├── TerminalAccesoController.php
│   │   │   └── UserController.php
│   │   ├── Middleware/           # Middleware personalizado
│   │   │   ├── CheckTerminalAccess.php
│   │   │   ├── PreventBackHistory.php
│   │   │   └── RedirectBibliotecaToTerminal.php
│   │   └── Requests/             # Form Requests (validación)
│   │       ├── ProductoRequest.php
│   │       └── UserRequest.php
│   ├── Models/                   # Modelos Eloquent
│   │   ├── IngresoBiblioteca.php
│   │   ├── IngresoTaller.php
│   │   ├── Producto.php
│   │   └── User.php
│   └── Providers/
│       └── AppServiceProvider.php
│
├── bootstrap/                    # Inicialización de Laravel
│   ├── app.php                   # Registro de middleware y providers
│   └── cache/                    # Caché generada por Laravel
│
├── config/                       # Archivos de configuración
│   ├── app.php
│   ├── auth.php
│   ├── cache.php
│   ├── database.php
│   ├── filesystems.php
│   ├── logging.php
│   ├── mail.php
│   ├── permission.php            # Configuración Spatie
│   ├── queue.php
│   ├── services.php
│   ├── session.php
│   └── terminal.php             # Configuración del terminal QR
│
├── database/
│   ├── migrations/               # 17 migraciones de base de datos
│   ├── seeders/                  # Datos iniciales
│   │   ├── BibliotecaRoleSeeder.php
│   │   ├── DatabaseSeeder.php
│   │   └── RolesAndPermissionsSeeder.php
│   └── factories/                # Fábricas para testing
│
├── public/                       # Web root (document root del servidor)
│   ├── index.php                 # Punto de entrada de Laravel
│   ├── .htaccess                 # Reglas de reescritura Apache
│   ├── css/                      # AdminLTE CSS
│   ├── js/                       # AdminLTE JS
│   └── assets/img/               # Imágenes y logos
│
├── resources/
│   ├── views/                    # Plantillas Blade
│   │   ├── plantilla/            # Layouts principales
│   │   ├── autenticacion/        # Login, registro, reset
│   │   ├── terminal/             # Vistas del terminal
│   │   ├── usuario/              # Gestión de usuarios
│   │   ├── admin/                # Vistas administrativas
│   │   ├── perfil/               # Perfil de usuario
│   │   ├── metrics/              # Métricas
│   │   ├── role/                 # Gestión de roles
│   │   ├── emails/               # Plantillas de email
│   │   └── errors/               # Páginas de error
│   ├── css/
│   │   └── app.css               # CSS principal (importa Tailwind)
│   ├── js/
│   │   └── app.js                # JS principal
│   └── lang/
│       └── es/                   # Textos en español
│
├── routes/
│   └── web.php                   # Definición de todas las rutas
│
├── storage/                      # Almacenamiento de la app
│   ├── app/                      # Archivos de aplicación
│   ├── framework/                # Caché, sesiones, vistas compiladas
│   └── logs/                     # Logs de Laravel
│
├── tests/                        # Suite de pruebas
│   ├── Feature/                  # Pruebas de integración
│   └── Unit/                     # Pruebas unitarias
│
├── .env                          # Variables de entorno (no versionado)
├── .env.example                  # Plantilla de variables de entorno
├── .env.terminal.example         # Plantilla de configuración del terminal
├── artisan                       # CLI de Laravel
├── composer.json                 # Dependencias PHP
├── package.json                  # Dependencias Node.js
├── phpunit.xml                   # Configuración de pruebas
└── vite.config.js                # Configuración del bundler
```

---

## Componentes principales

### 1. Sistema de autenticación

Utiliza el sistema de autenticación nativo de Laravel con dos flujos diferenciados:

- **Usuarios regulares**: Login estándar → redirección a `/inicio`
- **Usuarios de biblioteca**: Login especial en `/terminal-login` → redirección a `/terminal-acceso`

El middleware `RedirectBibliotecaToTerminal` asegura que los usuarios con rol `biblioteca` sean redirigidos al terminal y no puedan acceder al panel regular.

### 2. Control de acceso basado en roles (RBAC)

Implementado con **Spatie Laravel Permission**. Los tres roles principales son:

| Rol | Descripción |
|-----|-------------|
| `Admin` | Acceso total: gestión de usuarios, dashboard, ingresos |
| `Usuario` | Acceso básico: registrar ingresos propios, ver métricas |
| `biblioteca` | Solo acceso al Terminal de Registro Rápido |

### 3. Terminal de Registro Rápido

Componente independiente del panel principal. Funciona como un kiosco de autoservicio:

1. Operador de biblioteca inicia sesión con sus credenciales
2. El aprendiz ingresa su cédula o escanea su código QR
3. El sistema muestra las opciones: Biblioteca o Taller
4. Se completa el formulario y se registra el ingreso
5. El terminal vuelve al estado inicial para el siguiente usuario

### 4. Gestión de ingresos

Existen dos tipos de ingresos:

| Tipo | Modelo | Tabla |
|------|--------|-------|
| Biblioteca | `IngresoBiblioteca` | `ingresos_biblioteca` |
| Taller | `IngresoTaller` | `ingresos_talleres` |

Ambos pueden registrarse desde el panel de usuario autenticado o desde el Terminal de Registro Rápido.

### 5. Dashboard y métricas

El `DashboardController` provee datos agregados para:
- Totales de ingresos por tipo
- Ingresos por período de tiempo
- Estadísticas de talleres (satisfacción, centro, etc.)

El `MetricsController` provee métricas personalizadas por usuario.

---

## Flujo de una solicitud típica

### Registro de ingreso a biblioteca (usuario autenticado)

```
POST /ingreso-biblioteca
        │
        ▼
Middleware: auth + no.biblioteca
        │
        ▼
IngresoController@storeBiblioteca
        │
        ├── Validar Request
        ├── Crear IngresoBiblioteca::create([...])
        └── Redirect con mensaje de éxito
```

### Registro desde terminal

```
POST /terminal-acceso/biblioteca
        │
        ▼
Middleware: CheckTerminalAccess (verifica rol "biblioteca")
        │
        ▼
TerminalAccesoController@registrarBiblioteca
        │
        ├── Verificar sesión temporal (terminal_user_id)
        ├── Validar Request
        ├── Crear IngresoBiblioteca::create([...])
        ├── Limpiar sesión temporal
        └── Redirect a /terminal-acceso/exito
```

---

## Configuración de middleware en `bootstrap/app.php`

Los middleware personalizados están registrados con alias:

| Alias | Clase | Propósito |
|-------|-------|----------|
| `no.biblioteca` | `RedirectBibliotecaToTerminal` | Redirige usuarios `biblioteca` al terminal |
| `prevent.back` | `PreventBackHistory` | Evita caché del navegador en páginas de auth |

---

## Variables de entorno relevantes

| Variable | Descripción |
|---------|-------------|
| `APP_KEY` | Clave de encriptación (generada con `artisan key:generate`) |
| `APP_ENV` | Entorno: `local`, `production` |
| `DB_*` | Conexión a base de datos |
| `MAIL_*` | Configuración de correo (Gmail SMTP) |
| `TERMINAL_ALLOWED_IPS` | IPs permitidas para el terminal |
| `TERMINAL_SESSION_TIMEOUT` | Timeout de sesión del terminal (segundos) |
| `QUEUE_CONNECTION` | Driver de colas (por defecto: `database`) |
| `CACHE_STORE` | Driver de caché (por defecto: `database`) |
| `SESSION_DRIVER` | Driver de sesiones (por defecto: `database`) |