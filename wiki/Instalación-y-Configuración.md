# Instalación y Configuración

Esta guía cubre todos los pasos necesarios para instalar, configurar y levantar el **SENA Sistema Biblioteca** en un entorno local o de desarrollo.

## Requisitos del sistema

| Requisito | Versión mínima |
|-----------|---------------|
| PHP | 8.2 |
| Composer | 2.x |
| Node.js | 18.x |
| npm | 9.x |
| MariaDB / MySQL | 10.x / 8.x |
| Apache / Nginx | Cualquier versión moderna |

### Extensiones PHP requeridas

Las siguientes extensiones de PHP deben estar habilitadas:

- `php-mbstring`
- `php-xml`
- `php-bcmath`
- `php-pdo`
- `php-pdo_mysql`
- `php-tokenizer`
- `php-json`
- `php-curl`
- `php-openssl`

---

## Instalación paso a paso

### 1. Clonar el repositorio

```bash
git clone https://github.com/4ronpy/sena-sistema-biblioteca.git
cd sena-sistema-biblioteca
```

### 2. Instalar dependencias de PHP

```bash
composer install
```

### 3. Instalar dependencias de Node.js

```bash
npm install
```

### 4. Copiar el archivo de entorno

```bash
cp .env.example .env
```

### 5. Generar la clave de la aplicación

```bash
php artisan key:generate
```

---

## Configuración del entorno (`.env`)

Edite el archivo `.env` y ajuste los siguientes valores:

### Configuración de la aplicación

```env
APP_NAME="SENA Sistema Biblioteca"
APP_ENV=local
APP_KEY=              # Generado con php artisan key:generate
APP_DEBUG=true
APP_URL=http://localhost:8000
```

### Configuración de la base de datos

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3307          # Puerto personalizado de MariaDB (ajustar según su instalación)
DB_DATABASE=sena_biblioteca
DB_USERNAME=root
DB_PASSWORD=tu_password
```

> **Nota:** El puerto por defecto de MariaDB es `3306`. El proyecto usa `3307` en su configuración de ejemplo; ajústelo según su instalación.

### Configuración de correo electrónico

```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=tucorreo@gmail.com
MAIL_PASSWORD=tu_password_de_aplicacion
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=tucorreo@gmail.com
MAIL_FROM_NAME="SENA Sistema Biblioteca"
```

> **Importante:** Para Gmail, use una [contraseña de aplicación](https://support.google.com/accounts/answer/185833), no la contraseña normal.

### Configuración del terminal de acceso

```env
TERMINAL_ALLOWED_IPS=127.0.0.1,192.168.1.100
TERMINAL_SESSION_TIMEOUT=300
```

- `TERMINAL_ALLOWED_IPS`: IPs desde las que se permite acceder al terminal de registro rápido (separadas por coma).
- `TERMINAL_SESSION_TIMEOUT`: Tiempo en segundos antes de que expire la sesión del terminal (por defecto 300 segundos = 5 minutos).

Para configuración adicional del terminal, copie también:

```bash
cp .env.terminal.example .env.terminal
```

---

## Configuración de la base de datos

### 1. Crear la base de datos

Conéctese a MariaDB/MySQL y ejecute:

```sql
CREATE DATABASE sena_biblioteca CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 2. Ejecutar las migraciones

```bash
php artisan migrate
```

Esto crea todas las tablas necesarias (ver [Base de Datos](Base-de-Datos) para el esquema completo).

### 3. Poblar con datos iniciales (Seeders)

```bash
# Ejecutar todos los seeders
php artisan db:seed

# O ejecutar seeders individuales
php artisan db:seed --class=RolesAndPermissionsSeeder
php artisan db:seed --class=BibliotecaRoleSeeder
```

Los seeders crean:
- Roles: `Admin`, `Usuario`, `biblioteca`
- Permisos del sistema
- Usuario administrador: `admin@sena.edu.co` / `admin123`
- Usuario terminal: `terminal@sena.edu.co` / `terminal123`

---

## Levantar el entorno de desarrollo

### Opción 1: Comando combinado (recomendado)

```bash
composer run dev
```

Este comando lanza en paralelo:
- `php artisan serve` — Servidor de desarrollo en `http://localhost:8000`
- `php artisan queue:listen --tries=1` — Procesador de colas
- `npm run dev` — Servidor Vite con hot-reload

### Opción 2: Comandos individuales

En terminales separadas:

```bash
# Terminal 1: Servidor Laravel
php artisan serve

# Terminal 2: Vite (hot-reload CSS/JS)
npm run dev

# Terminal 3: Cola de trabajos
php artisan queue:listen --tries=1
```

---

## Compilar para producción

```bash
npm run build
```

Genera los assets compilados en `public/build/`. Ver [Despliegue](Despliegue) para instrucciones completas de producción.

---

## Comandos de utilidad

```bash
# Crear un usuario administrador manualmente
php artisan create:admin

# Limpiar caché de configuración
php artisan config:clear
php artisan cache:clear

# Ver logs en tiempo real
php artisan pail

# Verificar formato de código (Laravel Pint)
./vendor/bin/pint --test    # Solo verificar
./vendor/bin/pint           # Aplicar correcciones

# Ejecutar pruebas
composer run test
# Equivalente a:
php artisan config:clear && php artisan test
```

---

## Solución de problemas comunes

### Error: `php artisan key:generate` falla

Asegúrese de que el archivo `.env` exista:

```bash
cp .env.example .env
php artisan key:generate
```

### Error de conexión a base de datos

Verifique que:
1. El servicio de MariaDB/MySQL esté corriendo.
2. Las credenciales en `.env` sean correctas.
3. La base de datos exista.
4. El puerto configurado (`DB_PORT`) coincida con el de su instalación.

### Error de permisos en `storage/`

```bash
chmod -R 775 storage/
chmod -R 775 bootstrap/cache/
```

### Las migraciones fallan

Asegúrese de ejecutar las migraciones en orden. Si hubo algún error, puede reiniciar con:

```bash
php artisan migrate:fresh --seed
```

> ⚠️ **Advertencia:** `migrate:fresh` elimina todas las tablas y vuelve a crearlas. Úselo solo en entornos de desarrollo.

### Los assets CSS/JS no cargan

Asegúrese de que Vite esté corriendo en desarrollo:

```bash
npm run dev
```

O de haber compilado para producción:

```bash
npm run build
```