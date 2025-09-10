# Datos por Defecto en el Registro de Usuarios

## Descripción

Cuando un nuevo usuario se registra en el sistema, automáticamente se crean datos por defecto para su tenant, incluyendo unidades de medida, métodos de pago y un producto de prueba. Esto permite que el usuario pueda comenzar a usar el sistema inmediatamente sin tener que configurar estos elementos básicos.

## Datos que se Crean Automáticamente

### 📏 **Unidades de Medida (11 unidades)**
- **unidad** (und) - Unidad básica de medida
- **kilogramo** (kg) - Kilogramo
- **metro** (m) - Metro
- **litro** (L) - Litro
- **hora** (h) - Hora de servicio
- **día** (día) - Día de trabajo
- **pieza** (pza) - Pieza individual
- **par** (par) - Par de elementos
- **docena** (doc) - Docena de elementos
- **metro cuadrado** (m²) - Metro cuadrado
- **metro cúbico** (m³) - Metro cúbico

### 💳 **Métodos de Pago (10 métodos)**
- **Efectivo** - Pago en efectivo
- **Transferencia Bancaria** - Transferencia a cuenta bancaria
- **Depósito Bancario** - Depósito en cuenta bancaria
- **Cheque** - Pago mediante cheque
- **Tarjeta de Crédito** - Pago con tarjeta de crédito
- **Tarjeta de Débito** - Pago con tarjeta de débito
- **Yape** - Pago mediante Yape
- **Plin** - Pago mediante Plin
- **PayPal** - Pago mediante PayPal
- **Otro** - Otro método de pago

### 📦 **Producto de Prueba (1 producto)**
- **Nombre**: "Producto de Prueba"
- **Descripción**: "Este es un producto de ejemplo para que puedas comenzar a crear cotizaciones. Puedes editarlo o eliminarlo según tus necesidades."
- **Precio**: $100.00
- **Unidad**: unidad (und)
- **Estado**: Activo

## Implementación Técnica

### 🔧 **Servicio Principal**
- **Archivo**: `app/Services/DefaultDataService.php`
- **Método principal**: `createDefaultData(Tenant $tenant)`
- **Funciones privadas**:
  - `createDefaultUnits(Tenant $tenant)`
  - `createDefaultPaymentMethods(Tenant $tenant)`
  - `createDefaultProduct(Tenant $tenant)`

### 🎯 **Integración en el Registro**
- **Archivo**: `app/Http/Controllers/Auth/RegisteredUserController.php`
- **Línea**: Se llama después de crear el usuario y antes del commit de la transacción
- **Código**: `DefaultDataService::createDefaultData($tenant);`

### 🛠️ **Comando Artisan**
- **Comando**: `php artisan app:create-default-data`
- **Uso**: Crear datos por defecto para tenants existentes
- **Opciones**:
  - Sin argumentos: Crea datos para todos los tenants que no los tengan
  - Con tenant_id: Crea datos para un tenant específico

### 🌱 **Seeder**
- **Archivo**: `database/seeders/DefaultDataSeeder.php`
- **Uso**: Aplicar datos por defecto a tenants existentes
- **Ejecución**: `php artisan db:seed --class=DefaultDataSeeder`

## Flujo de Registro

```
1. Usuario llena formulario de registro
2. Se valida la información
3. Se inicia transacción de base de datos
4. Se crea el Tenant
5. Se crea la Company
6. Se crea el User (admin)
7. ✅ Se crean datos por defecto (NUEVO)
8. Se confirma la transacción
9. Se inicia sesión automáticamente
10. Se redirige al dashboard
```

## Ventajas

### 🚀 **Experiencia de Usuario**
- **Inicio inmediato**: El usuario puede crear cotizaciones desde el primer momento
- **Sin configuración**: No necesita configurar unidades o métodos de pago básicos
- **Ejemplo práctico**: El producto de prueba sirve como referencia

### 🔧 **Mantenimiento**
- **Código centralizado**: Todos los datos por defecto están en un servicio
- **Fácil modificación**: Cambiar datos por defecto solo requiere modificar el servicio
- **Reutilizable**: El servicio se puede usar en otros contextos

### 📊 **Gestión**
- **Comando manual**: Permite crear datos para tenants existentes
- **Seeder**: Para aplicar en entornos de desarrollo/producción
- **Verificación**: Solo crea datos si no existen

## Uso del Comando

### Para todos los tenants:
```bash
php artisan app:create-default-data
```

### Para un tenant específico:
```bash
php artisan app:create-default-data 1
```

### Para aplicar a tenants existentes:
```bash
php artisan db:seed --class=DefaultDataSeeder
```

## Personalización

### Agregar Nuevas Unidades
Edita el array `$defaultUnits` en `DefaultDataService::createDefaultUnits()`:

```php
$defaultUnits = [
    // ... unidades existentes
    ['name' => 'nueva unidad', 'symbol' => 'nu', 'description' => 'Descripción'],
];
```

### Agregar Nuevos Métodos de Pago
Edita el array `$defaultPaymentMethods` en `DefaultDataService::createDefaultPaymentMethods()`:

```php
$defaultPaymentMethods = [
    // ... métodos existentes
    ['name' => 'Nuevo Método', 'description' => 'Descripción del método'],
];
```

### Modificar el Producto de Prueba
Edita el método `DefaultDataService::createDefaultProduct()`:

```php
Product::create([
    'tenant_id' => $tenant->id,
    'name' => 'Nuevo Nombre',
    'description' => 'Nueva descripción',
    'unit_id' => $defaultUnit->id,
    'price' => 150.00,
    'is_active' => true,
]);
```

## Notas Importantes

- ✅ **Transaccional**: Los datos se crean dentro de la transacción de registro
- ✅ **Seguro**: Si falla la creación de datos, se revierte todo el registro
- ✅ **Eficiente**: Solo se crean datos si no existen
- ✅ **Flexible**: Se puede personalizar fácilmente
- ✅ **Mantenible**: Código bien estructurado y documentado 