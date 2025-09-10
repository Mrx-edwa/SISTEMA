# Componentes de Modal Modernos

Este proyecto ahora incluye componentes de modal modernos y atractivos con un tema de Tailwind CSS mejorado.

## Configuración del Tema

El tema incluye:
- **Colores personalizados**: primary, secondary, success, warning, danger
- **Sombras suaves**: soft, medium, large, xl-soft
- **Animaciones**: fade-in, fade-out, slide-up, slide-down, scale-in, scale-out
- **Tipografía**: Inter como fuente principal

## Componentes Disponibles

### 1. Modal Principal (`x-modal`)

```blade
<x-modal name="mi-modal" maxWidth="2xl">
    {{-- Contenido del modal --}}
</x-modal>
```

**Propiedades:**
- `name`: Identificador único del modal
- `show`: Estado inicial (opcional)
- `maxWidth`: Tamaño máximo (sm, md, lg, xl, 2xl, 3xl, 4xl, 5xl, 6xl, 7xl)

### 2. Encabezado del Modal (`x-modal-header`)

```blade
<x-modal-header title="Título del Modal" modal-name="mi-modal" />
```

**Propiedades:**
- `title`: Título del modal
- `modal-name`: Nombre del modal para el botón de cerrar
- `closeButton`: Mostrar botón de cerrar (true/false)

### 3. Cuerpo del Modal (`x-modal-body`)

```blade
<x-modal-body>
    {{-- Contenido principal del modal --}}
</x-modal-body>
```

### 4. Pie del Modal (`x-modal-footer`)

```blade
<x-modal-footer>
    <x-secondary-button>Cancelar</x-secondary-button>
    <x-primary-button>Confirmar</x-primary-button>
</x-modal-footer>
```

## Ejemplo Completo

```blade
{{-- Botón para abrir el modal --}}
<x-primary-button
    x-data=""
    x-on:click.prevent="$dispatch('open-modal', 'ejemplo-modal')"
>
    Abrir Modal
</x-primary-button>

{{-- Modal --}}
<x-modal name="ejemplo-modal" maxWidth="2xl">
    <x-modal-header title="Título del Modal" modal-name="ejemplo-modal" />
    
    <x-modal-body>
        <p>Contenido del modal aquí...</p>
    </x-modal-body>

    <x-modal-footer>
        <x-secondary-button x-on:click="$dispatch('close-modal', 'ejemplo-modal')">
            Cancelar
        </x-secondary-button>
        
        <x-primary-button>
            Confirmar
        </x-primary-button>
    </x-modal-footer>
</x-modal>
```

## Botones Mejorados

### Botón Primario
```blade
<x-primary-button>Texto del Botón</x-primary-button>
```

### Botón Secundario
```blade
<x-secondary-button>Texto del Botón</x-secondary-button>
```

### Botón de Peligro
```blade
<x-danger-button>Texto del Botón</x-danger-button>
```

## Componentes de Formulario

### Entrada de Texto
```blade
<x-text-input name="campo" placeholder="Placeholder" />
```

### Etiqueta
```blade
<x-input-label for="campo">Etiqueta</x-input-label>
```

### Error
```blade
<x-input-error :messages="$errors->get('campo')" />
```

## Clases CSS Utilitarias

### Botones
- `.btn`: Clase base para botones
- `.btn-primary`: Botón primario
- `.btn-secondary`: Botón secundario
- `.btn-success`: Botón de éxito
- `.btn-warning`: Botón de advertencia
- `.btn-danger`: Botón de peligro

### Formularios
- `.form-input`: Entrada de formulario
- `.form-label`: Etiqueta de formulario
- `.form-error`: Error de formulario

### Tarjetas y Modales
- `.card`: Tarjeta básica
- `.modal-backdrop`: Fondo del modal
- `.modal-content`: Contenido del modal

### Utilidades
- `.text-gradient`: Texto con gradiente
- `.bg-gradient-primary`: Fondo con gradiente primario
- `.bg-gradient-secondary`: Fondo con gradiente secundario

## Características del Tema

1. **Diseño Moderno**: Bordes redondeados, sombras suaves
2. **Colores Consistentes**: Paleta de colores coherente
3. **Animaciones Suaves**: Transiciones fluidas
4. **Backdrop Blur**: Efecto de desenfoque en el fondo
5. **Responsive**: Diseño adaptable a diferentes tamaños
6. **Accesibilidad**: Navegación por teclado y focus management

## Eventos Alpine.js

- `$dispatch('open-modal', 'nombre-modal')`: Abrir modal
- `$dispatch('close-modal', 'nombre-modal')`: Cerrar modal
- `$dispatch('close')`: Cerrar modal actual (legacy)

## Personalización

Puedes personalizar los colores y estilos editando:
- `tailwind.config.js`: Configuración del tema
- `resources/css/app.css`: Estilos CSS personalizados
- Componentes individuales en `resources/views/components/` 