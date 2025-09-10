# Sistema de Manejo de Errores de Base de Datos

## Descripción General

Este sistema proporciona un manejo robusto y consistente de errores de base de datos en toda la aplicación, mostrando mensajes de error amigables para el usuario mientras registra información detallada para el debugging.

## Componentes del Sistema

### 1. Trait DatabaseErrorHandler

**Ubicación**: `app/Traits/DatabaseErrorHandler.php`

Proporciona métodos reutilizables para manejar errores de base de datos:

- `getDatabaseErrorMessage($e, $action)`: Genera mensajes de error amigables
- `handleDatabaseException($e, $action, $context)`: Maneja excepciones con logging
- `isDatabaseConnectionError($e)`: Detecta errores de conexión
- `isDataIntegrityError($e)`: Detecta errores de integridad de datos

### 2. Middleware DatabaseErrorHandler

**Ubicación**: `app/Http/Middleware/DatabaseErrorHandler.php`

Captura errores de base de datos a nivel global:

- Intercepta excepciones PDO y de base de datos
- Registra errores con contexto detallado
- Retorna respuestas apropiadas (JSON o redirección)
- Mantiene la funcionalidad normal para otros errores

### 3. JavaScript DatabaseErrorHandler

**Ubicación**: `resources/js/app.js`

Maneja errores de base de datos en el frontend:

- Muestra notificaciones visuales de errores
- Intercepta errores de AJAX
- Maneja errores de formularios
- Proporciona feedback inmediato al usuario

### 4. Comando de Prueba

**Ubicación**: `app/Console/Commands/TestDatabaseConnection.php`

Permite probar la conexión a la base de datos:

```bash
# Prueba básica
php artisan db:test-connection

# Prueba detallada
php artisan db:test-connection --detailed
```

## Tipos de Errores Manejados

### Errores de Conexión
- `SQLSTATE[HY000]`: Error general de conexión
- `SQLSTATE[08000]`: Error de conexión
- `SQLSTATE[08003]`: Conexión perdida
- `SQLSTATE[08006]`: Conexión cerrada
- `SQLSTATE[08S01]`: No se puede conectar al servidor

### Errores de Integridad de Datos
- `SQLSTATE[23000]`: Error de integridad de datos
- `SQLSTATE[23505]`: Error de duplicación
- `SQLSTATE[23503]`: Error de referencia (foreign key)

### Errores de Estructura
- `SQLSTATE[42S22]`: Error de estructura de base de datos
- `SQLSTATE[42000]`: Error de sintaxis

## Uso en Controladores

### Ejemplo Básico

```php
use App\Traits\DatabaseErrorHandler;

class InvoiceController extends Controller
{
    use DatabaseErrorHandler;
    
    public function store(Request $request)
    {
        try {
            DB::beginTransaction();
            
            // Lógica de negocio...
            
            DB::commit();
            return redirect()->route('invoices.index')->with('success', 'Factura creada');
            
        } catch (\Exception $e) {
            DB::rollBack();
            $errorMessage = $this->getDatabaseErrorMessage($e, 'crear la factura');
            return back()->withInput()->withErrors(['error' => $errorMessage]);
        }
    }
}
```

### Ejemplo con Contexto

```php
try {
    // Lógica de negocio...
} catch (\Exception $e) {
    $context = [
        'invoice_id' => $invoice->id,
        'user_id' => auth()->id(),
        'tenant_id' => session('current_tenant_id')
    ];
    
    $result = $this->handleDatabaseException($e, 'actualizar la factura', $context);
    return back()->withInput()->withErrors(['error' => $result['message']]);
}
```

## Configuración

### 1. Registrar el Middleware

El middleware ya está registrado en `app/Http/Kernel.php`:

```php
'web' => [
    // ... otros middlewares
    \App\Http\Middleware\DatabaseErrorHandler::class,
],
```

### 2. Usar el Trait en Controladores

Agregar el trait a los controladores que manejan operaciones de base de datos:

```php
use App\Traits\DatabaseErrorHandler;

class YourController extends Controller
{
    use DatabaseErrorHandler;
    // ...
}
```

## Mensajes de Error Personalizados

Los mensajes se pueden personalizar editando el trait `DatabaseErrorHandler`:

```php
protected function getDatabaseErrorMessage(\Exception $e, string $action = 'procesar'): string
{
    // Agregar nuevos códigos de error aquí
    if (str_contains($e->getMessage(), 'SQLSTATE[TU_CODIGO]')) {
        return "Tu mensaje personalizado";
    }
    
    // ...
}
```

## Logging

Todos los errores de base de datos se registran automáticamente con:

- Mensaje de error completo
- Stack trace
- Contexto de la operación
- Información del usuario y tenant
- URL y método de la petición

### Ubicación de Logs

Los logs se guardan en `storage/logs/laravel.log` con el nivel `error`.

## Testing

### Probar Conexión

```bash
php artisan db:test-connection
```

### Probar en Desarrollo

Para simular errores de base de datos en desarrollo:

1. Detener el servidor de base de datos
2. Intentar realizar operaciones
3. Verificar que se muestren los mensajes de error apropiados

## Monitoreo

### Métricas Recomendadas

- Número de errores de conexión por hora
- Tiempo de respuesta de la base de datos
- Errores por tipo de operación
- Errores por tenant

### Alertas

Configurar alertas para:

- Errores de conexión frecuentes
- Tiempo de respuesta alto
- Errores de integridad de datos

## Troubleshooting

### Problemas Comunes

1. **Error de conexión persistente**
   - Verificar configuración de base de datos
   - Comprobar que el servidor esté funcionando
   - Revisar logs de Laravel

2. **Mensajes de error no se muestran**
   - Verificar que el middleware esté registrado
   - Comprobar que el trait esté incluido en el controlador
   - Revisar la consola del navegador para errores JavaScript

3. **Logs no se generan**
   - Verificar permisos de escritura en `storage/logs`
   - Comprobar configuración de logging en `config/logging.php`

### Comandos Útiles

```bash
# Limpiar logs
php artisan log:clear

# Ver logs en tiempo real
tail -f storage/logs/laravel.log

# Probar conexión
php artisan db:test-connection --detailed
```

## Mejores Prácticas

1. **Siempre usar transacciones** para operaciones complejas
2. **Logging detallado** para debugging
3. **Mensajes amigables** para el usuario final
4. **Rollback automático** en caso de error
5. **Contexto completo** en los logs
6. **Testing regular** de la conexión

## Contribución

Para agregar nuevos tipos de errores o mejorar el sistema:

1. Editar el trait `DatabaseErrorHandler`
2. Actualizar el middleware si es necesario
3. Agregar tests para los nuevos casos
4. Actualizar esta documentación 