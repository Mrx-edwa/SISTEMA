# Sistema de Monedas

## Descripción

El sistema de monedas permite configurar múltiples monedas para cada tenant, con soporte para tasas de cambio y una moneda base de referencia. Esto facilita la creación de cotizaciones en diferentes monedas y la conversión automática entre ellas.

## Características Principales

### 💰 **Gestión de Monedas**
- **Múltiples monedas**: Cada tenant puede configurar varias monedas
- **Moneda base**: Una moneda de referencia para conversiones
- **Tasas de cambio**: Configuración manual de tasas de conversión
- **Estados activo/inactivo**: Control de disponibilidad de monedas

### 🔄 **Conversión de Monedas**
- **Conversión automática**: Entre cualquier par de monedas
- **Moneda base como referencia**: Todas las conversiones pasan por la moneda base
- **Precisión decimal**: Tasas de cambio con 4 decimales

### 🛡️ **Seguridad y Validaciones**
- **Una moneda base**: Solo puede haber una moneda base por tenant
- **Protección de moneda base**: No se puede eliminar ni desactivar
- **Validaciones**: Códigos ISO únicos por tenant

## Estructura de Datos

### 📊 **Tabla: currencies**
```sql
- id (Primary Key)
- tenant_id (Foreign Key)
- name (Nombre de la moneda)
- code (Código ISO de 3 letras)
- symbol (Símbolo de la moneda)
- exchange_rate (Tasa de cambio respecto a la base)
- is_base_currency (Si es la moneda base)
- is_active (Estado activo/inactivo)
- timestamps
```

### 🏷️ **Campos Principales**
- **name**: Nombre completo (ej: "Dólar Estadounidense")
- **code**: Código ISO (ej: "USD")
- **symbol**: Símbolo (ej: "$")
- **exchange_rate**: Tasa respecto a la moneda base
- **is_base_currency**: Boolean para identificar la moneda base

## Monedas por Defecto

Al registrar un nuevo usuario, se crean automáticamente:

### 🇵🇪 **Sol Peruano (PEN)**
- **Código**: PEN
- **Símbolo**: S/
- **Tasa**: 1.0000 (Moneda base)
- **Estado**: Base

### 🇺🇸 **Dólar Estadounidense (USD)**
- **Código**: USD
- **Símbolo**: $
- **Tasa**: 3.7500
- **Estado**: Secundaria

### 🇪🇺 **Euro (EUR)**
- **Código**: EUR
- **Símbolo**: €
- **Tasa**: 4.1000
- **Estado**: Secundaria

## Funcionalidades del Controlador

### 📋 **CRUD Completo**
- **Index**: Lista todas las monedas del tenant
- **Create**: Formulario para crear nueva moneda
- **Store**: Guardar nueva moneda
- **Edit**: Formulario para editar moneda
- **Update**: Actualizar moneda existente
- **Destroy**: Eliminar moneda (con validaciones)

### ⚙️ **Funciones Especiales**
- **toggleStatus**: Activar/desactivar moneda
- **setAsBase**: Establecer como moneda base
- **Validaciones**: Protección de moneda base

## Métodos del Modelo

### 🔍 **Métodos Estáticos**
```php
// Obtener moneda base del tenant
Currency::getBaseCurrency($tenantId = null)

// Obtener todas las monedas activas
Currency::getActiveCurrencies($tenantId = null)
```

### 💱 **Métodos de Instancia**
```php
// Convertir monto a otra moneda
$currency->convertAmount($amount, $targetCurrency)

// Formatear monto con símbolo
$currency->formatAmount($amount)
```

## Rutas Disponibles

### 🔗 **Rutas Principales**
```php
// CRUD básico
GET    /currencies              // Lista de monedas
GET    /currencies/create       // Formulario crear
POST   /currencies              // Guardar moneda
GET    /currencies/{id}/edit    // Formulario editar
PUT    /currencies/{id}         // Actualizar moneda
DELETE /currencies/{id}         // Eliminar moneda

// Funciones especiales
PATCH  /currencies/{id}/toggle-status    // Cambiar estado
POST   /currencies/{id}/set-as-base      // Establecer como base
```

## Interfaz de Usuario

### 📱 **Vistas Implementadas**
- **index.blade.php**: Lista de monedas con acciones
- **create.blade.php**: Formulario para crear moneda
- **edit.blade.php**: Formulario para editar moneda

### 🎨 **Características de la UI**
- **Tabla responsiva**: Con columnas ordenadas
- **Badges de estado**: Visualización clara del estado
- **Acciones contextuales**: Botones según el tipo de moneda
- **Validaciones en tiempo real**: JavaScript para mejor UX
- **Información contextual**: Ayuda y explicaciones

## Validaciones

### ✅ **Reglas de Validación**
```php
'name' => 'required|string|max:255'
'code' => 'required|string|max:3|unique:currencies,code,NULL,id,tenant_id,{tenant_id}'
'symbol' => 'required|string|max:5'
'exchange_rate' => 'required|numeric|min:0.0001'
'is_base_currency' => 'boolean'
```

### 🛡️ **Protecciones Especiales**
- **Moneda base**: No se puede eliminar ni desactivar
- **Código único**: Por tenant (no global)
- **Tasa mínima**: Mayor a 0.0001
- **Una base**: Solo una moneda base por tenant

## Integración con el Sistema

### 🔗 **Menú de Navegación**
- Ubicado en la sección "Configuración"
- Icono de monedas distintivo
- Estado activo cuando se está en la sección

### 🎯 **Datos por Defecto**
- Se crean automáticamente al registrar usuario
- Incluidas en el `DefaultDataService`
- Seeder disponible para tenants existentes

## Comandos y Seeders

### 🛠️ **Comando Artisan**
```bash
# Crear monedas para todos los tenants
php artisan db:seed --class=CurrencySeeder

# Crear datos por defecto (incluye monedas)
php artisan app:create-default-data
```

### 🌱 **Seeder**
- **Archivo**: `database/seeders/CurrencySeeder.php`
- **Función**: Crear monedas por defecto para tenants existentes
- **Verificación**: Solo crea si no existen monedas

## Casos de Uso

### 💼 **Escenarios Comunes**
1. **Nuevo tenant**: Se crean monedas por defecto automáticamente
2. **Configuración manual**: Usuario agrega monedas adicionales
3. **Cambio de moneda base**: Establecer nueva moneda de referencia
4. **Actualización de tasas**: Modificar tasas de cambio
5. **Desactivación**: Ocultar monedas no utilizadas

### 🔄 **Flujo de Conversión**
```
Moneda A → Moneda Base → Moneda B
   $100  →    S/375   →   €91.46
```

## Próximas Mejoras

### 🚀 **Funcionalidades Futuras**
1. **API de tasas**: Integración con servicios externos
2. **Actualización automática**: Cron job para tasas
3. **Historial de cambios**: Tracking de modificaciones
4. **Múltiples monedas base**: Por categoría de producto
5. **Redondeo configurable**: Reglas de redondeo por moneda

## Notas Técnicas

### ⚡ **Rendimiento**
- **Índices**: En tenant_id, code y is_base_currency
- **Caché**: Para monedas activas frecuentemente consultadas
- **Eager loading**: Para relaciones en consultas

### 🔒 **Seguridad**
- **Tenant isolation**: Cada tenant solo ve sus monedas
- **Validación de acceso**: Middleware de autenticación
- **Sanitización**: Limpieza de datos de entrada

### 📊 **Mantenimiento**
- **Logs**: Registro de cambios importantes
- **Backup**: Incluido en respaldos de base de datos
- **Documentación**: Código bien comentado 