# Manual de Instalación - Sistema de Cotizaciones

## Índice
1. [Requisitos del Sistema](#1-requisitos-del-sistema)
2. [Preparación del Entorno](#2-preparación-del-entorno)
3. [Instalación del Sistema](#3-instalación-del-sistema)
4. [Configuración Inicial](#4-configuración-inicial)
5. [Configuración del Servidor Web](#5-configuración-del-servidor-web)
6. [Configuración de Base de Datos](#6-configuración-de-base-de-datos)
7. [Configuración de Correo](#7-configuración-de-correo)
8. [Configuración de Archivos](#8-configuración-de-archivos)
9. [Optimización del Sistema](#9-optimización-del-sistema)
10. [Verificación de la Instalación](#10-verificación-de-la-instalación)
11. [Solución de Problemas](#11-solución-de-problemas)
12. [Mantenimiento](#12-mantenimiento)

---

## 1. Requisitos del Sistema

### 1.1 Requisitos Mínimos del Servidor
- **Sistema Operativo**: Ubuntu 20.04+ / CentOS 8+ / Debian 11+
- **PHP**: 8.1 o superior
- **Base de Datos**: MySQL 8.0+ o PostgreSQL 13+
- **Servidor Web**: Apache 2.4+ o Nginx 1.18+
- **Memoria RAM**: 2GB mínimo (4GB recomendado)
- **Espacio en Disco**: 10GB mínimo
- **Procesador**: 2 cores mínimo

### 1.2 Extensiones PHP Requeridas
```bash
# Extensiones obligatorias
php8.1-cli
php8.1-fpm
php8.1-mysql (o php8.1-pgsql para PostgreSQL)
php8.1-mbstring
php8.1-xml
php8.1-curl
php8.1-json
php8.1-zip
php8.1-gd
php8.1-bcmath
php8.1-intl
php8.1-fileinfo
php8.1-opcache
php8.1-redis (opcional, para caché)

# Extensiones recomendadas
php8.1-imagick (para procesamiento de imágenes)
php8.1-soap (para integraciones)
```

### 1.3 Herramientas Requeridas
- **Composer**: 2.0+ para gestión de dependencias
- **Node.js**: 16+ y npm para compilación de assets
- **Git**: Para control de versiones
- **Cron**: Para tareas programadas

---

## 2. Preparación del Entorno

### 2.1 Actualización del Sistema
```bash
# Ubuntu/Debian
sudo apt update && sudo apt upgrade -y

# CentOS/RHEL
sudo yum update -y
```

### 2.2 Instalación de PHP
```bash
# Ubuntu/Debian
sudo apt install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt install php8.1 php8.1-fpm php8.1-cli php8.1-mysql php8.1-mbstring \
    php8.1-xml php8.1-curl php8.1-json php8.1-zip php8.1-gd php8.1-bcmath \
    php8.1-intl php8.1-fileinfo php8.1-opcache php8.1-redis php8.1-imagick

# CentOS/RHEL
sudo yum install epel-release
sudo yum install php php-fpm php-cli php-mysqlnd php-mbstring \
    php-xml php-curl php-json php-zip php-gd php-bcmath \
    php-intl php-fileinfo php-opcache php-redis php-imagick
```

### 2.3 Instalación de Composer
```bash
# Descargar e instalar Composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
sudo chmod +x /usr/local/bin/composer

# Verificar instalación
composer --version
```

### 2.4 Instalación de Node.js
```bash
# Usando NodeSource
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verificar instalación
node --version
npm --version
```

### 2.5 Instalación de Base de Datos
```bash
# MySQL (Ubuntu/Debian)
sudo apt install mysql-server mysql-client

# PostgreSQL (Ubuntu/Debian)
sudo apt install postgresql postgresql-contrib

# Configurar MySQL
sudo mysql_secure_installation
```

---

## 3. Instalación del Sistema

### 3.1 Clonar el Repositorio
```bash
# Crear directorio del proyecto
sudo mkdir -p /var/www/html
cd /var/www/html

# Clonar el repositorio
sudo git clone https://github.com/tu-usuario/cotizacion.git
sudo chown -R www-data:www-data cotizacion
cd cotizacion
```

### 3.2 Instalar Dependencias PHP
```bash
# Instalar dependencias de Composer
composer install --no-dev --optimize-autoloader

# Para desarrollo (incluye dependencias de desarrollo)
composer install
```

### 3.3 Instalar Dependencias Node.js
```bash
# Instalar dependencias de npm
npm install

# Compilar assets para producción
npm run build

# Para desarrollo
npm run dev
```

### 3.4 Configurar Permisos
```bash
# Establecer permisos correctos
sudo chown -R www-data:www-data /var/www/html/cotizacion
sudo chmod -R 755 /var/www/html/cotizacion
sudo chmod -R 775 /var/www/html/cotizacion/storage
sudo chmod -R 775 /var/www/html/cotizacion/bootstrap/cache
```

---

## 4. Configuración Inicial

### 4.1 Archivo de Entorno
```bash
# Copiar archivo de ejemplo
cp .env.example .env

# Generar clave de aplicación
php artisan key:generate
```

### 4.2 Configuración del Archivo .env
```env
# Configuración de la aplicación
APP_NAME="Sistema de Cotizaciones"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://tu-dominio.com

# Configuración de base de datos
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=cotizaciones
DB_USERNAME=usuario_bd
DB_PASSWORD=password_segura

# Configuración de caché
CACHE_DRIVER=file
SESSION_DRIVER=file
QUEUE_CONNECTION=sync

# Configuración de correo
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=tu-email@gmail.com
MAIL_PASSWORD=tu-app-password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=tu-email@gmail.com
MAIL_FROM_NAME="${APP_NAME}"

# Configuración de archivos
FILE_BASE_URL=https://tu-dominio.com
FILE_DEFAULT_DISK=public
FILE_FORCE_HTTPS=true
FILE_CDN_ENABLED=false
FILE_CDN_URL=

# Configuración de logs
LOG_CHANNEL=stack
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug
```

### 4.3 Crear Base de Datos
```sql
-- Conectar a MySQL
mysql -u root -p

-- Crear base de datos
CREATE DATABASE cotizaciones CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Crear usuario
CREATE USER 'usuario_bd'@'localhost' IDENTIFIED BY 'password_segura';
GRANT ALL PRIVILEGES ON cotizaciones.* TO 'usuario_bd'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 4.4 Ejecutar Migraciones
```bash
# Ejecutar migraciones
php artisan migrate

# Ejecutar seeders para datos iniciales
php artisan db:seed --class=DatabaseSeeder
```

---

## 5. Configuración del Servidor Web

### 5.1 Configuración de Apache

#### Crear Virtual Host
```bash
sudo nano /etc/apache2/sites-available/cotizacion.conf
```

```apache
<VirtualHost *:80>
    ServerName tu-dominio.com
    ServerAlias www.tu-dominio.com
    DocumentRoot /var/www/html/cotizacion/public
    
    <Directory /var/www/html/cotizacion/public>
        AllowOverride All
        Require all granted
    </Directory>
    
    ErrorLog ${APACHE_LOG_DIR}/cotizacion_error.log
    CustomLog ${APACHE_LOG_DIR}/cotizacion_access.log combined
</VirtualHost>
```

#### Habilitar el sitio
```bash
sudo a2ensite cotizacion.conf
sudo a2enmod rewrite
sudo systemctl reload apache2
```

### 5.2 Configuración de Nginx

#### Crear configuración del sitio
```bash
sudo nano /etc/nginx/sites-available/cotizacion
```

```nginx
server {
    listen 80;
    server_name tu-dominio.com www.tu-dominio.com;
    root /var/www/html/cotizacion/public;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

#### Habilitar el sitio
```bash
sudo ln -s /etc/nginx/sites-available/cotizacion /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 5.3 Configuración de SSL (HTTPS)
```bash
# Instalar Certbot
sudo apt install certbot python3-certbot-apache

# Para Apache
sudo certbot --apache -d tu-dominio.com -d www.tu-dominio.com

# Para Nginx
sudo apt install python3-certbot-nginx
sudo certbot --nginx -d tu-dominio.com -d www.tu-dominio.com
```

---

## 6. Configuración de Base de Datos

### 6.1 Optimización de MySQL
```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

```ini
[mysqld]
# Configuración básica
innodb_buffer_pool_size = 1G
innodb_log_file_size = 256M
innodb_flush_log_at_trx_commit = 2
innodb_flush_method = O_DIRECT

# Configuración de consultas
query_cache_type = 1
query_cache_size = 128M
query_cache_limit = 2M

# Configuración de conexiones
max_connections = 200
max_allowed_packet = 64M
```

### 6.2 Reiniciar MySQL
```bash
sudo systemctl restart mysql
```

### 6.3 Crear Usuario para la Aplicación
```sql
-- Conectar a MySQL
mysql -u root -p

-- Crear usuario específico para la aplicación
CREATE USER 'cotizacion_user'@'localhost' IDENTIFIED BY 'password_muy_segura';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER ON cotizaciones.* TO 'cotizacion_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## 7. Configuración de Correo

### 7.1 Configuración de Gmail SMTP
```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=tu-email@gmail.com
MAIL_PASSWORD=tu-app-password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=tu-email@gmail.com
MAIL_FROM_NAME="Sistema de Cotizaciones"
```

### 7.2 Configuración de Mailgun (Alternativa)
```env
MAIL_MAILER=mailgun
MAILGUN_DOMAIN=tu-dominio.com
MAILGUN_SECRET=tu-api-key
MAIL_FROM_ADDRESS=noreply@tu-dominio.com
```

### 7.3 Probar Configuración de Correo
```bash
# Probar envío de correo
php artisan tinker
Mail::raw('Test email', function($message) { $message->to('test@example.com')->subject('Test'); });
```

---

## 8. Configuración de Archivos

### 8.1 Configurar Storage
```bash
# Crear enlace simbólico para storage
php artisan storage:link

# Configurar permisos
sudo chown -R www-data:www-data storage
sudo chmod -R 775 storage
```

### 8.2 Configuración de CDN (Opcional)
```env
FILE_CDN_ENABLED=true
FILE_CDN_URL=https://cdn.tu-dominio.com
```

### 8.3 Configuración de Backup de Archivos
```bash
# Crear script de backup
sudo nano /usr/local/bin/backup-cotizacion-files.sh
```

```bash
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/files"
SOURCE_DIR="/var/www/html/cotizacion/storage"

mkdir -p $BACKUP_DIR
tar -czf $BACKUP_DIR/files_$DATE.tar.gz -C $SOURCE_DIR .
find $BACKUP_DIR -name "files_*.tar.gz" -mtime +7 -delete
```

```bash
sudo chmod +x /usr/local/bin/backup-cotizacion-files.sh
```

---

## 9. Optimización del Sistema

### 9.1 Optimización de Laravel
```bash
# Cache de configuración
php artisan config:cache

# Cache de rutas
php artisan route:cache

# Cache de vistas
php artisan view:cache

# Optimizar autoloader
composer install --optimize-autoloader --no-dev
```

### 9.2 Configuración de OPcache
```bash
sudo nano /etc/php/8.1/fpm/conf.d/10-opcache.ini
```

```ini
opcache.enable=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=4000
opcache.revalidate_freq=2
opcache.fast_shutdown=1
opcache.enable_cli=1
```

### 9.3 Configuración de PHP-FPM
```bash
sudo nano /etc/php/8.1/fpm/pool.d/www.conf
```

```ini
[www]
user = www-data
group = www-data
listen = /run/php/php8.1-fpm.sock
listen.owner = www-data
listen.group = www-data
pm = dynamic
pm.max_children = 50
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 35
pm.max_requests = 500
```

### 9.4 Reiniciar Servicios
```bash
sudo systemctl restart php8.1-fpm
sudo systemctl restart apache2  # o nginx
```

---

## 10. Verificación de la Instalación

### 10.1 Verificar Instalación
```bash
# Verificar versión de PHP
php --version

# Verificar extensiones PHP
php -m | grep -E "(mysql|mbstring|xml|curl|json|zip|gd|bcmath|intl)"

# Verificar permisos
ls -la /var/www/html/cotizacion/storage
ls -la /var/www/html/cotizacion/bootstrap/cache

# Verificar configuración
php artisan config:show
```

### 10.2 Probar Funcionalidades
```bash
# Probar conexión a base de datos
php artisan db:test-connection

# Probar generación de PDF
php artisan tinker
$pdf = PDF::loadView('quotations.pdf', ['quotation' => null]);
$pdf->save(storage_path('test.pdf'));

# Probar envío de correo
php artisan tinker
Mail::raw('Test', function($message) { $message->to('test@example.com'); });
```

### 10.3 Verificar URLs
- **Aplicación**: https://tu-dominio.com
- **Login**: https://tu-dominio.com/login
- **API**: https://tu-dominio.com/api/v1

---

## 11. Solución de Problemas

### 11.1 Problemas Comunes

#### Error de Permisos
```bash
# Solucionar permisos
sudo chown -R www-data:www-data /var/www/html/cotizacion
sudo chmod -R 755 /var/www/html/cotizacion
sudo chmod -R 775 /var/www/html/cotizacion/storage
sudo chmod -R 775 /var/www/html/cotizacion/bootstrap/cache
```

#### Error de Base de Datos
```bash
# Verificar conexión
php artisan db:test-connection --detailed

# Recrear base de datos
php artisan migrate:fresh --seed
```

#### Error de Correo
```bash
# Verificar configuración SMTP
php artisan tinker
config('mail')

# Probar envío
php artisan tinker
Mail::raw('Test', function($message) { $message->to('test@example.com'); });
```

#### Error de Archivos
```bash
# Recrear enlace simbólico
php artisan storage:link

# Verificar configuración de archivos
php artisan tinker
config('files')
```

### 11.2 Logs del Sistema
```bash
# Logs de Laravel
tail -f /var/www/html/cotizacion/storage/logs/laravel.log

# Logs de Apache
sudo tail -f /var/log/apache2/cotizacion_error.log

# Logs de Nginx
sudo tail -f /var/log/nginx/cotizacion_error.log

# Logs de PHP-FPM
sudo tail -f /var/log/php8.1-fpm.log
```

### 11.3 Comandos de Diagnóstico
```bash
# Verificar estado de servicios
sudo systemctl status apache2 nginx php8.1-fpm mysql

# Verificar espacio en disco
df -h

# Verificar memoria
free -h

# Verificar procesos PHP
ps aux | grep php
```

---

## 12. Mantenimiento

### 12.1 Tareas Programadas
```bash
# Editar crontab
crontab -e

# Agregar tareas
# Backup diario de base de datos
0 2 * * * /usr/local/bin/backup-database.sh

# Backup diario de archivos
0 3 * * * /usr/local/bin/backup-cotizacion-files.sh

# Limpieza de logs
0 4 * * * find /var/www/html/cotizacion/storage/logs -name "*.log" -mtime +30 -delete

# Optimización semanal
0 5 * * 0 php /var/www/html/cotizacion/artisan optimize
```

### 12.2 Scripts de Mantenimiento

#### Backup de Base de Datos
```bash
sudo nano /usr/local/bin/backup-database.sh
```

```bash
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/database"
DB_NAME="cotizaciones"
DB_USER="cotizacion_user"
DB_PASS="password_muy_segura"

mkdir -p $BACKUP_DIR
mysqldump -u$DB_USER -p$DB_PASS $DB_NAME > $BACKUP_DIR/db_$DATE.sql
gzip $BACKUP_DIR/db_$DATE.sql
find $BACKUP_DIR -name "db_*.sql.gz" -mtime +7 -delete
```

#### Limpieza de Archivos Temporales
```bash
sudo nano /usr/local/bin/cleanup-temp.sh
```

```bash
#!/bin/bash
# Limpiar archivos temporales
find /tmp -type f -mtime +7 -delete
find /var/tmp -type f -mtime +7 -delete

# Limpiar logs antiguos
find /var/www/html/cotizacion/storage/logs -name "*.log" -mtime +30 -delete

# Limpiar caché
php /var/www/html/cotizacion/artisan cache:clear
php /var/www/html/cotizacion/artisan view:clear
```

### 12.3 Monitoreo del Sistema
```bash
# Instalar herramientas de monitoreo
sudo apt install htop iotop nethogs

# Monitorear recursos
htop
iotop
nethogs
```

### 12.4 Actualizaciones
```bash
# Actualizar código
cd /var/www/html/cotizacion
git pull origin main

# Actualizar dependencias
composer install --no-dev --optimize-autoloader
npm install && npm run build

# Ejecutar migraciones
php artisan migrate

# Limpiar caché
php artisan optimize
```

---

## Información de Contacto

Para soporte técnico o consultas sobre la instalación:

- **Email**: soporte@tu-empresa.com
- **Documentación**: https://docs.tu-empresa.com
- **GitHub**: https://github.com/tu-usuario/cotizacion
- **Issues**: https://github.com/tu-usuario/cotizacion/issues

---

**Versión del Manual**: 1.0.0  
**Última actualización**: Diciembre 2024  
**Compatible con**: Sistema de Cotizaciones v1.0.0 