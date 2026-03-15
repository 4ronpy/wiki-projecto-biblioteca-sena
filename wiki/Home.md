# SENA Sistema Biblioteca – Wiki

Bienvenido a la documentación oficial del **Sistema de Gestión de Acceso a la Biblioteca y Talleres del SENA**.

## ¿Qué es este sistema?

El **SENA Sistema Biblioteca** es una aplicación web desarrollada en Laravel 12 para la gestión y seguimiento del acceso de aprendices y funcionarios a los espacios de la biblioteca y talleres del SENA (Servicio Nacional de Aprendizaje, Colombia).

### Funcionalidades principales

- **Registro de ingresos a biblioteca**: Sala de consulta, sala de cómputo y asesoría personalizada SBS.
- **Registro de ingresos a talleres**: Con seguimiento de satisfacción, condición especial y grupo étnico.
- **Terminal de registro rápido**: Kiosco de autoservicio con búsqueda por cédula o código QR.
- **Panel administrativo**: Dashboard con métricas y estadísticas de uso.
- **Gestión de usuarios**: CRUD de aprendices, funcionarios y administradores.
- **Sistema de roles y permisos**: Control de acceso basado en roles (Admin, Usuario, Biblioteca).
- **Gestión de perfil**: Actualización de datos personales y contraseña.

## Arquitectura de alto nivel

```
Navegador
    │
    ▼
┌──────────────────────────────────┐
│         Laravel 12 App           │
│  ┌─────────┐  ┌────────────────┐ │
│  │  Rutas  │→ │ Controladores  │ │
│  └─────────┘  └───────┬────────┘ │
│                       │          │
│              ┌────────▼────────┐ │
│              │    Modelos      │ │
│              │  (Eloquent ORM) │ │
│              └────────┬────────┘ │
└───────────────────────│──────────┘
                        │
                        ▼
               ┌─────────────────┐
               │    MariaDB      │
               └─────────────────┘
```

## Stack tecnológico

| Componente | Tecnología | Versión |
|-----------|-----------|---------|
| Framework backend | Laravel | 12.x |
| Lenguaje | PHP | 8.2+ |
| Frontend templating | Blade | – |
| CSS framework | Tailwind CSS | 4.0 |
| JS interactividad | Alpine.js | – |
| Admin UI | AdminLTE | 3.x |
| Base de datos | MariaDB | – |
| ORM | Eloquent | – |
| Autenticación | Laravel Auth | – |
| Roles/Permisos | Spatie Laravel Permission | 6.21 |
| Build tool | Vite | 7.x |
| Testing | PHPUnit | 11.5.3 |

## Páginas de la Wiki

| Página | Descripción |
|--------|-------------|
| [Instalación y Configuración](Instalacion-y-Configuracion) | Requisitos, instalación y configuración del entorno |
| [Arquitectura del Sistema](Arquitectura-del-Sistema) | Estructura de carpetas, patrones y componentes |
| [Base de Datos](Base-de-Datos) | Esquema completo, tablas y migraciones |
| [Rutas y Endpoints](Rutas-y-Endpoints) | Referencia completa de todas las rutas HTTP |
| [Modelos](Modelos) | Modelos Eloquent, atributos y relaciones |
| [Controladores](Controladores) | Descripción detallada de cada controlador |
| [Middleware y Seguridad](Middleware-y-Seguridad) | Middleware de la aplicación y mecanismos de seguridad |
| [Roles y Permisos](Roles-y-Permisos) | Sistema RBAC: roles, permisos y seeders |
| [Terminal de Acceso](Terminal-de-Acceso) | Flujo del terminal de registro rápido |
| [Vistas y Frontend](Vistas-y-Frontend) | Plantillas Blade, layouts y componentes |
| [Pruebas](Pruebas) | Cómo ejecutar y escribir pruebas |
| [Despliegue](Despliegue) | Guía de despliegue en servidor de producción |

## Inicio rápido

```bash
git clone <repo-url>
cd sena-sistema-biblioteca
composer install && npm install
cp .env.example .env
php artisan key:generate
# Configurar DB en .env
php artisan migrate && php artisan db:seed
composer run dev
```

Ver la guía completa en [Instalación y Configuración](Instalacion-y-Configuracion).