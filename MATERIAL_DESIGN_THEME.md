# Material Design Theme

Este documento describe el nuevo tema Material Design implementado en la aplicación Laravel.

## Características del Tema

### 🎨 Paleta de Colores Material Design

#### Colores Primarios (Indigo)
- **50**: `#e8eaf6` - Muy claro
- **100**: `#c5cae9` - Claro
- **200**: `#9fa8da` - Medio claro
- **300**: `#7986cb` - Medio
- **400**: `#5c6bc0` - Medio oscuro
- **500**: `#3f51b5` - Principal
- **600**: `#3949ab` - Oscuro
- **700**: `#303f9f` - Muy oscuro
- **800**: `#283593` - Extra oscuro
- **900**: `#1a237e` - Más oscuro

#### Colores Secundarios (Pink)
- **50**: `#fce4ec` - Muy claro
- **100**: `#f8bbd9` - Claro
- **200**: `#f48fb1` - Medio claro
- **300**: `#f06292` - Medio
- **400**: `#ec407a` - Medio oscuro
- **500**: `#e91e63` - Principal
- **600**: `#d81b60` - Oscuro
- **700**: `#c2185b` - Muy oscuro
- **800**: `#ad1457` - Extra oscuro
- **900**: `#880e4f` - Más oscuro

#### Colores de Superficie (Grises)
- **50**: `#fafafa` - Muy claro
- **100**: `#f5f5f5` - Claro
- **200**: `#eeeeee` - Medio claro
- **300**: `#e0e0e0` - Medio
- **400**: `#bdbdbd` - Medio oscuro
- **500**: `#9e9e9e` - Principal
- **600**: `#757575` - Oscuro
- **700**: `#616161` - Muy oscuro
- **800**: `#424242` - Extra oscuro
- **900**: `#212121` - Más oscuro

### 📐 Sistema de Elevación

El tema incluye un sistema completo de elevación Material Design:

```css
.elevation-1  /* 0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.24) */
.elevation-2  /* 0 3px 6px rgba(0,0,0,0.16), 0 3px 6px rgba(0,0,0,0.23) */
.elevation-3  /* 0 10px 20px rgba(0,0,0,0.19), 0 6px 6px rgba(0,0,0,0.23) */
.elevation-4  /* 0 14px 28px rgba(0,0,0,0.25), 0 10px 10px rgba(0,0,0,0.22) */
.elevation-5  /* 0 19px 38px rgba(0,0,0,0.30), 0 15px 12px rgba(0,0,0,0.22) */
.elevation-6  /* 0 24px 48px rgba(0,0,0,0.35), 0 20px 16px rgba(0,0,0,0.22) */
.elevation-8  /* 0 32px 64px rgba(0,0,0,0.40), 0 28px 24px rgba(0,0,0,0.22) */
.elevation-12 /* 0 48px 96px rgba(0,0,0,0.45), 0 44px 40px rgba(0,0,0,0.22) */
.elevation-16 /* 0 64px 128px rgba(0,0,0,0.50), 0 60px 56px rgba(0,0,0,0.22) */
.elevation-24 /* 0 96px 192px rgba(0,0,0,0.55), 0 92px 88px rgba(0,0,0,0.22) */
```

### 🎭 Animaciones y Transiciones

#### Efectos de Elevación
```css
.animate-elevate    /* Eleva el elemento al hacer hover */
.animate-de-elevate /* Baja el elemento al quitar hover */
```

#### Efecto Ripple
```css
.ripple /* Efecto de onda al hacer click */
```

#### Transiciones Suaves
```css
.animate-fade-in    /* Fade in suave */
.animate-fade-out   /* Fade out suave */
.animate-slide-up   /* Slide up desde abajo */
.animate-slide-down /* Slide down hacia abajo */
.animate-scale-in   /* Scale in desde 0.9 */
.animate-scale-out  /* Scale out hacia 0.9 */
```

### 🔤 Tipografía Material Design

#### Jerarquía de Texto
```css
.text-material-h1    /* 4xl, font-light */
.text-material-h2    /* 3xl, font-light */
.text-material-h3    /* 2xl, font-normal */
.text-material-h4    /* xl, font-normal */
.text-material-h5    /* lg, font-medium */
.text-material-h6    /* base, font-medium */
.text-material-body  /* sm, font-normal */
.text-material-caption /* xs, font-normal */
```

### 🧩 Componentes Material Design

#### Botones
```html
<!-- Botón Primario -->
<x-primary-button>Crear</x-primary-button>

<!-- Botón Secundario -->
<x-secondary-button>Cancelar</x-secondary-button>

<!-- Botón de Peligro -->
<x-danger-button>Eliminar</x-danger-button>

<!-- Botón de Advertencia -->
<x-warning-button>Advertencia</x-warning-button>
```

#### Tarjetas
```html
<!-- Tarjeta Básica -->
<x-card>
    Contenido de la tarjeta
</x-card>

<!-- Tarjeta con Encabezado -->
<x-card header="Título de la Tarjeta">
    Contenido de la tarjeta
</x-card>

<!-- Tarjeta Elevada -->
<x-card elevated header="Tarjeta Elevada">
    Contenido de la tarjeta
</x-card>

<!-- Tarjeta con Pie -->
<x-card header="Título" footer="Pie de página">
    Contenido de la tarjeta
</x-card>
```

#### Formularios
```html
<!-- Input con Label -->
<x-input-label for="email">Email</x-input-label>
<x-text-input id="email" type="email" />

<!-- Input con Error -->
<x-input-error :messages="$errors->get('email')" />
```

#### Chips
```html
<span class="chip chip-primary">Primario</span>
<span class="chip chip-success">Éxito</span>
<span class="chip chip-warning">Advertencia</span>
<span class="chip chip-danger">Peligro</span>
<span class="chip chip-info">Información</span>
```

#### Tablas
```html
<table class="table-material">
    <thead>
        <tr>
            <th>Columna 1</th>
            <th>Columna 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Dato 1</td>
            <td>Dato 2</td>
        </tr>
    </tbody>
</table>
```

### 🎨 Utilidades de Color

#### Gradientes
```css
.text-gradient        /* Gradiente de texto primario */
.bg-gradient-primary  /* Gradiente de fondo primario */
.bg-gradient-secondary /* Gradiente de fondo secundario */
.bg-gradient-surface  /* Gradiente de fondo superficie */
```

#### Espaciado Material
```css
.space-material     /* space-y-2 */
.space-material-lg  /* space-y-4 */
.space-material-xl  /* space-y-6 */
```

### 📱 Responsive Design

El tema es completamente responsive y se adapta a diferentes tamaños de pantalla:

- **Mobile First**: Diseño optimizado para móviles
- **Breakpoints**: sm, md, lg, xl, 2xl
- **Navegación**: Menú hamburguesa en móviles
- **Cards**: Apilamiento automático en pantallas pequeñas

### 🎯 Mejoras de UX

#### Estados de Interacción
- **Hover**: Elevación y cambio de color
- **Focus**: Anillo de enfoque visible
- **Active**: Efecto de presión
- **Disabled**: Opacidad reducida

#### Feedback Visual
- **Loading States**: Indicadores de carga
- **Success/Error**: Mensajes con iconos
- **Transitions**: Animaciones suaves
- **Micro-interactions**: Efectos sutiles

### 🔧 Personalización

#### Variables CSS
```css
:root {
    --primary-color: #3f51b5;
    --secondary-color: #e91e63;
    --surface-color: #fafafa;
    --text-color: #212121;
}
```

#### Configuración Tailwind
```javascript
// tailwind.config.js
module.exports = {
    theme: {
        extend: {
            colors: {
                primary: { /* ... */ },
                secondary: { /* ... */ },
                surface: { /* ... */ }
            },
            boxShadow: {
                'elevation-1': '...',
                'elevation-2': '...',
                // ...
            }
        }
    }
}
```

### 📋 Checklist de Implementación

- [x] Configuración de Tailwind CSS
- [x] Paleta de colores Material Design
- [x] Sistema de elevación
- [x] Tipografía Roboto
- [x] Componentes base (botones, cards, inputs)
- [x] Animaciones y transiciones
- [x] Navegación responsive
- [x] Mensajes de estado (success, error, warning, info)
- [x] Utilidades CSS
- [x] Documentación

### 🚀 Próximas Mejoras

- [ ] Floating Action Button (FAB)
- [ ] Bottom Navigation
- [ ] Snackbar/Toast notifications
- [ ] Progress indicators
- [ ] Data tables avanzadas
- [ ] Formularios complejos
- [ ] Modales mejorados
- [ ] Tema oscuro
- [ ] Accesibilidad mejorada

### 📚 Recursos

- [Material Design Guidelines](https://material.io/design)
- [Material Design Colors](https://material.io/design/color/the-color-system.html)
- [Material Design Components](https://material.io/design/components/buttons.html)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Roboto Font](https://fonts.google.com/specimen/Roboto) 