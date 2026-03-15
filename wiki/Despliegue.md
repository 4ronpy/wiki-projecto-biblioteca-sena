# Despliegue

Guía para desplegar el **SENA Sistema Biblioteca** en un servidor de producción.

## Requisitos del servidor

| Requisito | Versión mínima |
|-----------|---------------|
| PHP | 8.2 |
| Extensiones PHP | mbstring, xml, bcmath, pdo, pdo_mysql, tokenizer, json, curl, openssl |
| Servidor web | Apache 2.4+ o Nginx 1.18+ |
| MariaDB | 10.5+ |
| Composer | 2.x |
| Node.js | 18.x (solo para compilar assets) |
| npm | 9.x (solo para compilar assets) |

---

## Pasos de despliegue

### 1. Subir el código al servidor

```bash
# Con Git (recomendado)
git clone https://github.com/4ronpy/sena-sistema-biblioteca.git /var/www/sena-biblioteca
cd /var/www/sena-biblioteca

# O transferir los archivos con scp/rsync
rsync -avz ./ usuario@servidor:/var/www/sena-biblioteca/
```

### 2. Instalar dependencias de PHP (sin dev)

```bash
composer install --optimize-autoloader --no-dev
```

### 3. Compilar assets para producción

```bash
npm install
npm run build
```

Los assets compilados se generan en `public/build/`.

> **Nota:** Node.js y npm solo son necesarios para este paso. Una vez compilados los assets, ya no son requeridos en el servidor de producción.

### 4. Configurar el archivo de entorno

```bash
cp .env.example .env
```

Editar `.env` con la configuración de producción:

```env
APP_NAME="SENA Sistema Biblioteca"
APP_ENV=production
APP_KEY=              # Generar con: php artisan key:generate
APP_DEBUG=false       # ¡Importante! false en producción
APP_URL=https://biblioteca.sena.edu.co

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sena_biblioteca
DB_USERNAME=sena_user
DB_PASSWORD=contraseña_segura

MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=correo@sena.edu.co
MAIL_PASSWORD=app_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=correo@sena.edu.co

SESSION_DRIVER=database
CACHE_STORE=database
QUEUE_CONNECTION=database

TERMINAL_ALLOWED_IPS=192.168.1.100,192.168.1.101
TERMINAL_SESSION_TIMEOUT=300
```

### 5. Generar la clave de la aplicación

```bash
php artisan key:generate
```

### 6. Crear la base de datos

```sql
CREATE DATABASE sena_biblioteca CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'sena_user'@'localhost' IDENTIFIED BY 'contraseña_segura';
GRANT ALL PRIVILEGES ON sena_biblioteca.* TO 'sena_user'@'localhost';
FLUSH PRIVILEGES;
```

### 7. Ejecutar migraciones y seeders

```bash
php artisan migrate --force
php artisan db:seed --force
```

> El flag `--force` es necesario en entornos de producción para confirmar la operación.

### 8. Configurar permisos de archivos

```bash
# El servidor web debe poder escribir en storage/ y bootstrap/cache/
sudo chown -R www-data:www-data /var/www/sena-biblioteca
sudo chmod -R 755 /var/www/sena-biblioteca
sudo chmod -R 775 /var/www/sena-biblioteca/storage
sudo chmod -R 775 /var/www/sena-biblioteca/bootstrap/cache
```

### 9. Optimizar para producción

```bash
# Cachear configuración
php artisan config:cache

# Cachear rutas
php artisan route:cache

# Cachear vistas
php artisan view:cache

# Cachear eventos y listeners
php artisan event:cache

# Optimizar autoloader de Composer
composer dump-autoload --optimize
```

---

## Configuración de Apache

Crear un virtual host en `/etc/apache2/sites-available/sena-biblioteca.conf`:

```apache
<VirtualHost *:80>
    ServerName biblioteca.sena.edu.co
    ServerAlias www.biblioteca.sena.edu.co
    DocumentRoot /var/www/sena-biblioteca/public

    <Directory /var/www/sena-biblioteca/public>
        AllowOverride All
        Require all granted
        Options -Indexes
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/sena-biblioteca-error.log
    CustomLog ${APACHE_LOG_DIR}/sena-biblioteca-access.log combined
</VirtualHost>
```

Habilitar el sitio y el módulo rewrite:

```bash
sudo a2ensite sena-biblioteca.conf
sudo a2enmod rewrite
sudo systemctl reload apache2
```

### Asegurarse de que `.htaccess` funcione

El archivo `public/.htaccess` ya incluye las reglas necesarias para Laravel. Requiere `AllowOverride All` en la configuración de Apache.

---

## Configuración de Nginx

Crear la configuración en `/etc/nginx/sites-available/sena-biblioteca`:

```nginx
server {
    listen 80;
    server_name biblioteca.sena.edu.co www.biblioteca.sena.edu.co;
    root /var/www/sena-biblioteca/public;
    index index.php;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

Activar el sitio:

```bash
sudo ln -s /etc/nginx/sites-available/sena-biblioteca /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## Configuración de SSL/HTTPS (recomendado)

Usar [Certbot](https://certbot.eff.org/) con Let's Encrypt:

```bash
sudo apt install certbot python3-certbot-apache
# Para Apache:
sudo certbot --apache -d biblioteca.sena.edu.co

# Para Nginx:
sudo certbot --nginx -d biblioteca.sena.edu.co
```

Actualizar la URL en `.env`:

```env
APP_URL=https://biblioteca.sena.edu.co
```

---

## Configurar el worker de colas

El sistema usa colas de Laravel (driver `database`) para trabajos en segundo plano (ej: envío de correos de reset de contraseña).

### Con Supervisor (recomendado)

Instalar Supervisor:

```bash
sudo apt install supervisor
```

Crear configuración en `/etc/supervisor/conf.d/sena-biblioteca-worker.conf`:

```ini
[program:sena-biblioteca-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/sena-biblioteca/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=2
redirect_stderr=true
stdout_logfile=/var/log/sena-biblioteca-worker.log
stopwaitsecs=3600
```

Iniciar Supervisor:

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start sena-biblioteca-worker:*
```

---

## Mantenimiento y actualizaciones

### Poner la aplicación en modo mantenimiento

```bash
# Activar modo mantenimiento
php artisan down --message="Sistema en mantenimiento. Volvemos pronto." --retry=60

# Desactivar
php artisan up
```

### Proceso de actualización

```bash
# 1. Activar modo mantenimiento
php artisan down

# 2. Traer cambios
git pull origin main

# 3. Actualizar dependencias
composer install --optimize-autoloader --no-dev
npm install
npm run build

# 4. Ejecutar migraciones
php artisan migrate --force

# 5. Limpiar y reconstruir caché
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache

# 6. Reiniciar workers de cola
sudo supervisorctl restart sena-biblioteca-worker:*

# 7. Desactivar modo mantenimiento
php artisan up
```

---

## Monitoreo y logs

### Ver logs de Laravel

```bash
# En tiempo real (requiere Laravel Pail)
php artisan pail

# Ver directamente
tail -f /var/www/sena-biblioteca/storage/logs/laravel.log
```

### Limpiar logs antiguos

```bash
# Limpiar el log actual
> /var/www/sena-biblioteca/storage/logs/laravel.log
```

### Configurar rotación de logs

En `config/logging.php`, el canal `daily` crea un archivo de log por día y mantiene los últimos 14 días por defecto.

---

## Respaldo de base de datos

### Respaldo manual

```bash
mysqldump -u sena_user -p sena_biblioteca > backup_$(date +%Y%m%d_%H%M%S).sql
```

### Respaldo automático con cron

Agregar a crontab (`crontab -e`):

```cron
# Respaldo diario a las 2:00 AM
0 2 * * * mysqldump -u sena_user -p'contraseña' sena_biblioteca > /backups/sena_$(date +\%Y\%m\%d).sql
```

---

## Variables de entorno críticas para producción

| Variable | Valor recomendado | Por qué |
|---------|-------------------|---------|
| `APP_ENV` | `production` | Deshabilita debug y activa optimizaciones |
| `APP_DEBUG` | `false` | ¡Nunca `true` en producción! Expone información sensible |
| `APP_URL` | URL real del servidor | Para generación correcta de URLs y emails |
| `SESSION_DRIVER` | `database` | Sesiones persistentes en multi-servidor |
| `CACHE_STORE` | `database` o `redis` | Caché compartida en multi-servidor |
| `QUEUE_CONNECTION` | `database` o `redis` | Colas persistentes |
| `LOG_LEVEL` | `error` o `warning` | Solo registrar errores importantes |

---

## Checklist de despliegue

Antes de poner en producción, verificar:

- [ ] `APP_DEBUG=false` en `.env`
- [ ] `APP_ENV=production` en `.env`
- [ ] Clave `APP_KEY` generada y configurada
- [ ] Base de datos creada con usuario dedicado
- [ ] Migraciones ejecutadas con `--force`
- [ ] Seeders ejecutados con `--force`
- [ ] Assets compilados con `npm run build`
- [ ] Caché de configuración con `php artisan config:cache`
- [ ] Caché de rutas con `php artisan route:cache`
- [ ] Permisos de `storage/` y `bootstrap/cache/` correctos
- [ ] SSL/HTTPS configurado
- [ ] Worker de colas corriendo con Supervisor
- [ ] Respaldo de base de datos configurado
- [ ] Logs de servidor web revisados y funcionales