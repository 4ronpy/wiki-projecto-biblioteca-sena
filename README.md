# SENA Sistema Biblioteca

Sistema de gestión de acceso a la biblioteca y talleres del SENA. Permite registrar el ingreso de aprendices y funcionarios a los espacios de la biblioteca (sala de consulta, sala de cómputo, asesoría personalizada) y a los talleres, con seguimiento de métricas y un terminal de registro rápido con código QR.

## Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Framework | Laravel 12.x (PHP 8.2+) |
| Frontend | Blade, Tailwind CSS 4.0, Alpine JS |
| Base de datos | MariaDB |
| ORM | Eloquent |
| Autenticación | Laravel Auth + Spatie Laravel Permission |
| Build | Vite 7.x |

## Inicio Rápido

```bash
# 1. Instalar dependencias
composer install
npm install

# 2. Configurar entorno
cp .env.example .env
php artisan key:generate
# Editar .env con credenciales de base de datos

# 3. Ejecutar migraciones y seeders
php artisan migrate
php artisan db:seed

# 4. Iniciar servidor de desarrollo
composer run dev
```

La aplicación queda disponible en `http://localhost:8000`.

**Credenciales de prueba:**
- Administrador: `admin@sena.edu.co` / `admin123`
- Terminal biblioteca: `terminal@sena.edu.co` / `terminal123`

## Documentación

La documentación completa del proyecto se encuentra en la carpeta [`wiki/`](wiki/):

| Página | Descripción |
|--------|-------------|
| [Inicio](wiki/Home.md) | Visión general del proyecto |
| [Instalación y Configuración](wiki/Instalacion-y-Configuracion.md) | Guía de instalación paso a paso |
| [Arquitectura del Sistema](wiki/Arquitectura-del-Sistema.md) | Estructura y arquitectura general |
| [Base de Datos](wiki/Base-de-Datos.md) | Esquema de tablas y migraciones |
| [Rutas y Endpoints](wiki/Rutas-y-Endpoints.md) | Referencia de todas las rutas HTTP |
| [Modelos](wiki/Modelos.md) | Modelos Eloquent y relaciones |
| [Controladores](wiki/Controladores.md) | Descripción de cada controlador |
| [Middleware y Seguridad](wiki/Middleware-y-Seguridad.md) | Middleware y controles de seguridad |
| [Roles y Permisos](wiki/Roles-y-Permisos.md) | Sistema RBAC con Spatie Permission |
| [Terminal de Acceso](wiki/Terminal-de-Acceso.md) | Terminal de registro rápido QR |
| [Vistas y Frontend](wiki/Vistas-y-Frontend.md) | Plantillas Blade y componentes UI |
| [Pruebas](wiki/Pruebas.md) | Guía de pruebas con PHPUnit |
| [Despliegue](wiki/Despliegue.md) | Guía de despliegue en producción |

## Comandos Útiles

```bash
composer run dev     # Levantar entorno de desarrollo completo
composer run test    # Ejecutar pruebas
npm run build        # Compilar assets para producción
php artisan pail     # Ver logs en tiempo real
./vendor/bin/pint    # Verificar estilo de código
```

## Licencia

Este proyecto está licenciado bajo la [Licencia MIT](https://opensource.org/licenses/MIT).
