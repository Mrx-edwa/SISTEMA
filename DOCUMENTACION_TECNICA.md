# Documentación Técnica del Sistema de Cotizaciones

## 1. Descripción General del Sistema

### 1.1 Propósito
El Sistema de Cotizaciones es una aplicación web multi-tenant desarrollada en Laravel 10 que permite a múltiples empresas gestionar sus procesos de cotización, órdenes de compra, facturación y pagos de manera independiente y segura.

### 1.2 Arquitectura
- **Framework**: Laravel 10.x
- **Base de Datos**: MySQL/PostgreSQL
- **Frontend**: Blade Templates + Tailwind CSS + Alpine.js
- **Multi-tenancy**: Spatie Laravel Multitenancy
- **Autenticación**: Laravel Breeze + Sanctum
- **PDF**: DomPDF
- **Excel**: Maatwebsite Excel

## 2. Arquitectura Multi-Tenant

### 2.1 Modelo de Datos
El sistema utiliza un modelo de multi-tenancy basado en **separación por tenant_id**, donde cada tabla contiene un campo `tenant_id` que permite la segregación de datos entre diferentes empresas.

### 2.2 Componentes Principales
- **Tenant**: Entidad principal que representa una empresa
- **User**: Usuarios del sistema (pertenecen a un tenant)
- **Company**: Información de la empresa (configuración, logo, etc.)
- **Trait BelongsToTenant**: Garantiza la separación automática de datos

### 2.3 Estructura de Base de Datos
```sql
-- Tablas principales con tenant_id
tenants (id, name, domain, database, is_active)
users (id, tenant_id, name, email, password, role)
companies (id, tenant_id, business_name, trade_name, ...)
clients (id, tenant_id, name, email, phone, ...)
quotations (id, tenant_id, quotation_number, client_id, ...)
orders (id, tenant_id, order_number, quotation_id, ...)
invoices (id, tenant_id, invoice_number, order_id, ...)
payments (id, tenant_id, payment_number, invoice_id, ...)
```

## 3. Módulos del Sistema

### 3.1 Gestión de Cotizaciones
**Controlador**: `QuotationController`
**Modelo**: `Quotation`

#### Funcionalidades:
- Crear, editar, eliminar cotizaciones
- Generación de PDF profesionales
- Cálculo automático de totales e impuestos
- Gestión de estados (borrador, enviada, aprobada, rechazada)
- Adjuntos de archivos
- Numeración automática

#### Estructura de Datos:
```php
protected $fillable = [
    'tenant_id', 'quotation_number', 'client_id', 'issue_date',
    'expiry_date', 'status', 'subtotal', 'tax_amount', 'total_amount',
    'currency_id', 'tax_mode', 'tax_percentage', 'notes'
];
```

### 3.2 Gestión de Órdenes
**Controlador**: `OrderController`
**Modelo**: `Order`

#### Funcionalidades:
- Crear órdenes desde cotizaciones
- Gestión de tipos (venta, servicio)
- Control de prioridades y fechas de entrega
- Seguimiento de estado de producción
- Integración con facturación

### 3.3 Gestión de Facturas
**Controlador**: `InvoiceController`
**Modelo**: `Invoice`

#### Funcionalidades:
- Generación automática desde órdenes
- Numeración secuencial
- Cálculo de impuestos
- Gestión de pagos
- Exportación a Excel

### 3.4 Gestión de Pagos
**Controlador**: `PaymentController`
**Modelo**: `Payment`

#### Funcionalidades:
- Registro de pagos por factura
- Múltiples métodos de pago
- Adjuntos de comprobantes
- Conciliación bancaria
- Reportes de cobranza

### 3.5 Gestión de Clientes
**Controlador**: `ClientController`
**Modelo**: `Client`

#### Funcionalidades:
- CRUD completo de clientes
- Información de contacto
- Historial de transacciones
- Validación de datos únicos por tenant

### 3.6 Gestión de Productos
**Controlador**: `ProductController`
**Modelo**: `Product`

#### Funcionalidades:
- Catálogo de productos y servicios
- Códigos SKU únicos
- Precios en múltiples monedas
- Unidades de medida
- Estados activo/inactivo

### 3.7 Sistema de Monedas
**Controlador**: `CurrencyController`
**Modelo**: `Currency`

#### Funcionalidades:
- Múltiples monedas por tenant
- Moneda base configurable
- Tasas de cambio manuales
- Conversión automática
- Formateo de montos

### 3.8 Configuración Empresarial
**Controlador**: `CompanyController`
**Modelo**: `Company`

#### Funcionalidades:
- Información de la empresa
- Configuración de numeración
- Logos y branding
- Configuración de impuestos
- Moneda nativa

## 4. Características Técnicas

### 4.1 Sistema de Archivos
- **Storage**: Laravel Storage con múltiples disks
- **URLs**: Sistema configurable de URLs para archivos
- **CDN**: Soporte para CDN opcional
- **Adjuntos**: Gestión de archivos adjuntos en cotizaciones y pagos

### 4.2 Generación de PDF
- **Librería**: DomPDF
- **Templates**: Blade templates personalizables
- **Logos**: Integración automática de logos empresariales
- **Estilos**: CSS personalizado para documentos profesionales

### 4.3 Exportación de Datos
- **Excel**: Maatwebsite Excel para reportes
- **Formatos**: XLSX, CSV
- **Filtros**: Exportación con filtros aplicados
- **Personalización**: Headers y estilos personalizables

### 4.4 Manejo de Errores
- **Middleware**: DatabaseErrorHandler para errores de BD
- **Trait**: DatabaseErrorHandler para controladores
- **JavaScript**: Manejo de errores en frontend
- **Logging**: Registro detallado de errores

### 4.5 Validaciones
- **Request Classes**: Validaciones específicas por módulo
- **Reglas únicas**: Por tenant (no globales)
- **Mensajes**: Personalizados en español
- **Frontend**: Validaciones en tiempo real con JavaScript

## 5. Seguridad

### 5.1 Autenticación y Autorización
- **Laravel Breeze**: Sistema de autenticación
- **Sanctum**: API tokens para integraciones
- **Middleware**: Protección de rutas por tenant
- **Roles**: Sistema de roles (admin, user)

### 5.2 Protección de Datos
- **Tenant Isolation**: Separación automática de datos
- **SQL Injection**: Protección con Eloquent ORM
- **XSS**: Escape automático en Blade
- **CSRF**: Protección en formularios

### 5.3 Validación de Entrada
- **Sanitización**: Limpieza automática de datos
- **Validación**: Reglas estrictas por campo
- **Tipado**: Casting automático de tipos
- **Únicos**: Validación por tenant

## 6. Rendimiento

### 6.1 Optimizaciones de Base de Datos
- **Índices**: En campos tenant_id y búsquedas frecuentes
- **Eager Loading**: Carga optimizada de relaciones
- **Scopes**: Filtros automáticos por tenant
- **Caché**: Para datos estáticos

### 6.2 Frontend
- **Tailwind CSS**: CSS utility-first optimizado
- **Alpine.js**: JavaScript reactivo ligero
- **Lazy Loading**: Carga diferida de componentes
- **CDN**: Soporte para assets externos

### 6.3 Caché
- **Configuración**: Cache de configuración
- **Vistas**: Cache de templates Blade
- **Rutas**: Cache de rutas
- **Base de Datos**: Cache de consultas frecuentes

## 7. Configuración del Sistema

### 7.1 Variables de Entorno
```env
# Aplicación
APP_NAME="Sistema de Cotizaciones"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://tu-dominio.com

# Base de Datos
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=cotizaciones
DB_USERNAME=usuario
DB_PASSWORD=password

# Archivos
FILE_BASE_URL=https://tu-dominio.com
FILE_DEFAULT_DISK=public
FILE_FORCE_HTTPS=true

# Correo
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=tu-email@gmail.com
MAIL_PASSWORD=tu-password
MAIL_ENCRYPTION=tls
```

### 7.2 Configuración de Multi-Tenancy
```php
// config/multitenancy.php
'tenant_finder' => Spatie\Multitenancy\TenantFinder\DomainTenantFinder::class,
'tenant_model' => App\Models\Tenant::class,
'switch_tenant_database' => false,
```

### 7.3 Configuración de Archivos
```php
// config/files.php
'default_disk' => env('FILE_DEFAULT_DISK', 'public'),
'base_url' => env('FILE_BASE_URL', env('APP_URL')),
'force_https' => env('FILE_FORCE_HTTPS', false),
'cdn_enabled' => env('FILE_CDN_ENABLED', false),
'cdn_url' => env('FILE_CDN_URL'),
```

## 8. APIs y Integraciones

### 8.1 API REST
- **Sanctum**: Autenticación por tokens (configurado pero no implementado)
- **Rutas API**: No implementadas actualmente
- **Respuestas**: JSON estandarizado (preparado para futuras implementaciones)

### 8.2 Integraciones Externas
- **Email**: Sistema de correo configurado para notificaciones
- **PayPal**: Integración básica configurada (vista de éxito disponible)

## 9. Monitoreo y Logs

### 9.1 Logging
- **Laravel Logs**: Logs estándar de Laravel
- **Custom Logs**: Logs específicos del sistema
- **Niveles**: DEBUG, INFO, WARNING, ERROR
- **Rotación**: Rotación automática de logs

### 9.2 Métricas
- **Performance**: Logs de tiempo de respuesta básicos
- **Errores**: Registro de errores en logs de Laravel
- **Uso**: Logs de actividad del sistema
- **Base de Datos**: Logs de errores de conexión

### 9.3 Alertas
- **Errores críticos**: Registro en logs del sistema
- **Base de Datos**: Manejo de errores con DatabaseErrorHandler

## 10. Mantenimiento y Actualizaciones

### 10.1 Migraciones
- **Versionado**: Control de versiones de BD
- **Rollback**: Reversión de cambios
- **Seeds**: Datos de prueba y configuración
- **Factories**: Generación de datos de prueba

### 10.2 Comandos Artisan
```bash
# Datos por defecto
php artisan app:create-default-data

# Pruebas de conexión
php artisan db:test-connection

# Limpieza de archivos
php artisan storage:clean

# Optimización
php artisan optimize
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### 10.3 Backup y Recuperación
- **Backup manual**: Comandos para respaldos manuales
- **Migraciones**: Sistema de versionado de base de datos
- **Seeds**: Datos de prueba y configuración inicial
- **Rollback**: Capacidad de revertir migraciones

## 11. Escalabilidad

### 11.1 Horizontal
- **Multi-tenancy**: Separación completa de datos por tenant
- **Base de datos**: Estructura preparada para escalado
- **Archivos**: Sistema de archivos independiente por tenant

### 11.2 Vertical
- **Optimización**: Caché de configuración, rutas y vistas
- **OPcache**: Configuración para mejor rendimiento
- **Base de datos**: Índices optimizados por tenant_id

### 11.3 Multi-Tenancy
- **Separación**: Datos completamente separados por tenant_id
- **Configuración**: Configuración independiente por empresa
- **Escalado**: Capacidad de escalar por tenant individual

## 12. Consideraciones de Desarrollo

### 12.1 Estándares de Código
- **PSR-12**: Estándares de codificación PHP
- **Laravel**: Convenciones de Laravel
- **Documentación**: Comentarios en código
- **Testing**: Tests unitarios y de integración

### 12.2 Git Workflow
- **Branches**: Feature, develop, main
- **Commits**: Mensajes descriptivos
- **Pull Requests**: Revisión de código
- **Tags**: Versionado semántico

### 12.3 Testing
- **Feature Tests**: Tests de funcionalidades básicas (Auth, Profile, Quotation, Invoice)
- **Unit Tests**: Tests unitarios básicos
- **Browser Tests**: No implementados actualmente
- **Coverage**: Cobertura básica de funcionalidades principales

## 13. Soporte y Documentación

### 13.1 Documentación Disponible
- **README.md**: Documentación general
- **CURRENCY_SYSTEM.md**: Sistema de monedas
- **DATABASE_ERROR_HANDLING.md**: Manejo de errores
- **DEFAULT_DATA_REGISTRATION.md**: Datos por defecto
- **FILE_URL_CONFIGURATION.md**: Configuración de archivos
- **LOGIN_MODERN_DESIGN.md**: Diseño de login
- **MATERIAL_DESIGN_THEME.md**: Tema Material Design
- **MODAL_COMPONENTS.md**: Componentes de modal

### 13.2 Contacto y Soporte
- **Documentación**: Archivos de documentación en el proyecto
- **Issues**: Sistema de tickets en GitHub (si está configurado)
- **Comandos**: Comandos Artisan para diagnóstico y mantenimiento

---

**Versión**: 1.0.0  
**Última actualización**: Diciembre 2024  
**Framework**: Laravel 10.x  
**Licencia**: MIT 