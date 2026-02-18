# 📚 POS System CSS Library - Documentación

Una librería CSS modular y bien organizada para sistemas Point of Sale.

## 📦 Tabla de Contenidos

1. [Variables CSS](#variables-css)
2. [Clases Utilitarias](#clases-utilitarias)
3. [Componentes Reutilizables](#componentes-reutilizables)
4. [Componentes Específicos POS](#componentes-específicos-pos)
5. [Responsive y Mobile](#responsive-y-mobile)
6. [Técnicas Avanzadas](#técnicas-avanzadas)

---

## 🎨 Variables CSS

Todas las variables están definidas en `:root` y pueden ser personalizadas fácilmente.

### Colores Principales

```css
--color-primary: #10b981;           /* Verde principal - Botones y acentos */
--color-primary-hover: #059669;     /* Verde hover - Estado hover */
--color-primary-light: #34d399;     /* Verde claro - Variantes */
```

### Colores de Fondo

```css
--color-bg-dark: #0a0c0f;           /* Fondo principal de la app */
--color-bg-darker: #07080a;         /* Fondo más oscuro */
--color-bg-card: #141619;           /* Fondo de tarjetas y paneles */
--color-bg-card-hover: #1c1f24;     /* Fondo de tarjetas en hover */
--color-bg-sidebar: #0d0f12;        /* Fondo del sidebar */
--color-bg-input: #1a1d22;          /* Fondo de inputs */
--color-bg-product: #1e2128;        /* Fondo de productos */
```

### Colores de Texto

```css
--color-text-primary: #ffffff;      /* Texto principal - Títulos */
--color-text-secondary: #a1a1aa;    /* Texto secundario - Subtítulos */
--color-text-muted: #71717a;        /* Texto atenuado - Metadatos */
```

### Colores de Estado

```css
--color-success: #10b981;           /* Verde - Éxito */
--color-danger: #ef4444;            /* Rojo - Error/Peligro */
--color-warning: #f59e0b;           /* Naranja - Advertencia */
--color-info: #3b82f6;              /* Azul - Información */
```

### Espaciado

```css
--space-xs: 0.25rem;    /* 4px  - Espaciado extra pequeño */
--space-sm: 0.5rem;     /* 8px  - Espaciado pequeño */
--space-md: 0.75rem;    /* 12px - Espaciado medio */
--space-lg: 1rem;       /* 16px - Espaciado grande */
--space-xl: 1.5rem;     /* 24px - Espaciado extra grande */
--space-2xl: 2rem;      /* 32px - Espaciado muy grande */
```

### Bordes Redondeados

```css
--radius-sm: 0.375rem;  /* 6px  - Radio pequeño */
--radius-md: 0.5rem;    /* 8px  - Radio medio */
--radius-lg: 0.75rem;   /* 12px - Radio grande */
--radius-xl: 1rem;      /* 16px - Radio extra grande */
--radius-2xl: 1.25rem;  /* 20px - Radio muy grande */
```

### Tipografía

```css
--text-xs: 0.75rem;     /* 12px */
--text-sm: 0.875rem;    /* 14px */
--text-base: 1rem;      /* 16px */
--text-lg: 1.125rem;    /* 18px */
--text-xl: 1.25rem;     /* 20px */
--text-2xl: 1.5rem;     /* 24px */

--font-medium: 500;     /* Peso medio */
--font-semibold: 600;   /* Peso semibold */
--font-bold: 700;       /* Peso bold */
```

### Transiciones

```css
--transition-fast: 150ms ease;      /* Transición rápida */
--transition-normal: 200ms ease;    /* Transición normal */
```

---

## 🛠️ Clases Utilitarias

Clases pequeñas y reutilizables para aplicar estilos rápidamente.

### Layout - Flexbox

```html
<div class="flex">                  <!-- display: flex -->
<div class="flex-col">              <!-- flex-direction: column -->
<div class="items-center">          <!-- align-items: center -->
<div class="justify-between">       <!-- justify-content: space-between -->
<div class="flex-1">                <!-- flex: 1 -->
```

### Espaciado - Gap

```html
<div class="gap-sm">                <!-- gap: 8px -->
<div class="gap-md">                <!-- gap: 12px -->
<div class="gap-lg">                <!-- gap: 16px -->
```

### Espaciado - Padding

```html
<div class="p-lg">                  <!-- padding: 16px -->
<div class="p-xl">                  <!-- padding: 24px -->
```

### Tipografía - Tamaños

```html
<p class="text-xs">                 <!-- 12px -->
<p class="text-sm">                 <!-- 14px -->
<p class="text-lg">                 <!-- 18px -->
<p class="text-xl">                 <!-- 20px -->
<p class="text-2xl">                <!-- 24px -->
```

### Tipografía - Pesos

```html
<p class="font-medium">             <!-- font-weight: 500 -->
<p class="font-semibold">           <!-- font-weight: 600 -->
<p class="font-bold">               <!-- font-weight: 700 -->
```

### Colores de Texto

```html
<p class="text-primary">            <!-- Blanco -->
<p class="text-secondary">          <!-- Gris claro -->
<p class="text-muted">              <!-- Gris oscuro -->
```

### Overflow

```html
<div class="overflow-hidden">       <!-- overflow: hidden -->
<div class="overflow-y-auto">       <!-- overflow-y: auto -->
```

---

## 🧩 Componentes Reutilizables

Componentes de UI listos para usar en cualquier proyecto.

### 🔘 Botones

#### Botón Primario
```html
<button class="btn btn-primary">
  Checkout
</button>
```

#### Botón con Icono
```html
<button class="btn btn-primary">
  <i data-lucide="credit-card"></i>
  Checkout
</button>
```

### 📝 Inputs

#### Input Normal
```html
<input type="text" class="input" placeholder="Escribe...">
```

#### Input de Búsqueda
```html
<div class="search-wrapper">
  <i data-lucide="search"></i>
  <input type="text" class="input input-search" placeholder="Buscar...">
</div>
```

### 👤 Avatars

```html
<img src="user.jpg" class="avatar" alt="Usuario">
```

### 🏷️ Badges

```html
<!-- Badge normal -->
<span class="badge">3</span>

<!-- Badge del cart -->
<span class="cart-badge">5</span>

<!-- Badge móvil -->
<span class="cart-badge-mobile">3</span>
```

---

## 🏗️ Componentes Específicos POS

Componentes diseñados específicamente para el sistema POS.

### 📂 Sidebar Navigation

```html
<nav class="nav-sidebar">
  <!-- Logo -->
  <div class="logo-box">
    <i data-lucide="layout-grid"></i>
  </div>
  
  <!-- Nav Items -->
  <div class="nav-item active">
    <i data-lucide="layout-grid"></i>
  </div>
  <div class="nav-item">
    <i data-lucide="users"></i>
  </div>
</nav>
```

**Clases:**
- `.nav-sidebar` - Contenedor del sidebar (64px de ancho)
- `.logo-box` - Caja del logo (40x40px, fondo verde)
- `.nav-item` - Item de navegación (44x44px)
- `.nav-item.active` - Item activo (fondo verde claro)

### 🔝 Header

```html
<header class="pos-header">
  <div>
    <div class="breadcrumb">POS / Point of Sale</div>
    <h1 class="page-title">New Sale</h1>
  </div>
  
  <div class="user-profile">
    <div class="user-info">
      <div class="user-name">Alex Thompson</div>
      <div class="user-role">Register #04</div>
    </div>
    <img src="user.jpg" class="avatar" alt="Usuario">
  </div>
</header>
```

**Clases:**
- `.pos-header` - Contenedor del header
- `.breadcrumb` - Ruta de navegación (12px, uppercase)
- `.page-title` - Título de la página (24px, bold)
- `.user-profile` - Contenedor del perfil de usuario
- `.user-info` - Información del usuario
- `.user-name` - Nombre del usuario (14px, medium)
- `.user-role` - Rol del usuario (12px, muted)

### 🏷️ Category Tabs

```html
<div class="category-tabs">
  <button class="category-tab active">All Items</button>
  <button class="category-tab">Beverages</button>
  <button class="category-tab">Food</button>
</div>
```

**Clases:**
- `.category-tabs` - Contenedor de tabs (scroll horizontal)
- `.category-tab` - Tab individual
- `.category-tab.active` - Tab activo (fondo verde)

### 🛍️ Product Card

```html
<div class="product-card">
  <img src="product.jpg" class="product-image" alt="Product">
  <div class="product-info">
    <div class="product-code">SKU-0001</div>
    <div class="product-name">Product Name</div>
    <div>
      <span class="product-price">$12.90</span>
      <span class="product-original-price">$15.90</span>
    </div>
  </div>
</div>
```

**Clases:**
- `.product-card` - Contenedor del producto (hover: eleva y sombra)
- `.product-image` - Imagen del producto (aspect-ratio: 1)
- `.product-info` - Información del producto
- `.product-code` - Código SKU (10px, uppercase, muted)
- `.product-name` - Nombre del producto (14px, truncado)
- `.product-price` - Precio (16px, bold, verde)
- `.product-original-price` - Precio original (12px, tachado)

### 🛒 Cart Item

```html
<div class="cart-item">
  <img src="product.jpg" class="cart-item-image" alt="Product">
  <div class="cart-item-info">
    <div class="cart-item-name">Product Name</div>
    <div class="cart-item-original-price">$15.90</div>
    <div class="cart-item-controls">
      <button class="cart-item-btn">
        <i data-lucide="minus"></i>
      </button>
      <span class="cart-item-qty">2</span>
      <button class="cart-item-btn">
        <i data-lucide="plus"></i>
      </button>
    </div>
  </div>
  <div class="cart-item-price">$25.80</div>
</div>
```

**Clases:**
- `.cart-item` - Contenedor del item
- `.cart-item-image` - Imagen (48x48px)
- `.cart-item-info` - Información del item
- `.cart-item-name` - Nombre (14px, truncado)
- `.cart-item-original-price` - Precio original (12px, tachado)
- `.cart-item-controls` - Controles de cantidad
- `.cart-item-btn` - Botón +/- (24x24px)
- `.cart-item-qty` - Cantidad (14px, centrado)
- `.cart-item-price` - Precio total (14px, semibold)

### 💰 Cart Summary

```html
<div class="cart-summary">
  <div class="summary-row">
    <span class="summary-label">Subtotal</span>
    <span class="summary-value">$23.90</span>
  </div>
  <div class="summary-row">
    <span class="summary-label">Tax (8.5%)</span>
    <span class="summary-value">$2.03</span>
  </div>
  <div class="summary-total">
    <span class="summary-total-label">Total</span>
    <span class="summary-total-value">$25.93</span>
  </div>
  
  <div class="cart-actions">
    <button class="cart-action-btn">
      <i data-lucide="tag"></i>
      Discount
    </button>
    <button class="cart-action-btn">
      <i data-lucide="receipt"></i>
      Receipt
    </button>
  </div>
  
  <button class="checkout-btn">
    <i data-lucide="credit-card"></i>
    CHECKOUT
  </button>
</div>
```

**Clases:**
- `.cart-summary` - Contenedor del resumen
- `.summary-row` - Fila de resumen (subtotal, tax)
- `.summary-label` - Etiqueta (14px, secondary)
- `.summary-value` - Valor (14px, primary)
- `.summary-total` - Fila del total
- `.summary-total-label` - Etiqueta del total (16px, semibold)
- `.summary-total-value` - Valor del total (20px, bold, verde)
- `.cart-actions` - Contenedor de acciones
- `.cart-action-btn` - Botón de acción (Discount, Receipt)
- `.checkout-btn` - Botón de checkout (verde, grande)

---

## 📱 Responsive y Mobile

### Breakpoints

- **Desktop**: > 1200px (4 columnas de productos)
- **Tablet Grande**: 992px - 1200px (3 columnas)
- **Tablet**: 768px - 992px (2 columnas)
- **Mobile**: < 768px (2 columnas, menús desplegables)
- **Mobile Pequeño**: < 480px (1 columna)

### Funcionalidad Móvil (CSS Puro)

En dispositivos móviles (< 768px):

1. **Botón Hamburguesa** - Abre/cierra el sidebar
2. **Botón Cart** - Abre/cierra el panel del carrito
3. **Sidebar Desplegable** - Se desliza desde la izquierda
4. **Cart Desplegable** - Se desliza desde la derecha
5. **Overlay Oscuro** - Aparece detrás de los menús
6. **Cierre Automático** - Click en overlay cierra el menú

### Clases Móviles

```css
.btn-hamburger          /* Botón hamburguesa (☰) */
.btn-cart-mobile        /* Botón cart (🛒) */
.cart-badge-mobile      /* Badge del cart móvil */
.overlay                /* Overlay oscuro */
.sidebar-overlay        /* Overlay para sidebar */
.cart-overlay           /* Overlay para cart */
```

---

## 🎓 Técnicas Avanzadas

### Checkbox Hack (Menús Móviles sin JavaScript)

Los menús móviles funcionan con CSS puro usando la técnica "checkbox hack":

#### HTML

```html
<!-- Checkbox oculto para controlar el estado -->
<input type="checkbox" id="sidebar-toggle" class="sidebar-toggle-input">

<!-- Label que actúa como botón -->
<label for="sidebar-toggle" class="btn-hamburger">
  <i data-lucide="menu"></i>
</label>

<!-- Overlay para cerrar (label también) -->
<label for="sidebar-toggle" class="overlay sidebar-overlay"></label>

<!-- Sidebar que se muestra cuando checkbox está marcado -->
<nav class="nav-sidebar">
  <!-- Contenido del sidebar -->
</nav>
```

#### CSS

```css
/* Ocultar el checkbox */
.sidebar-toggle-input {
  display: none;
}

/* Sidebar oculto por defecto */
.nav-sidebar {
  transform: translateX(-100%);
  transition: transform 0.3s ease;
}

/* Sidebar visible cuando checkbox está marcado */
.sidebar-toggle-input:checked ~ .pos-app .nav-sidebar {
  transform: translateX(0);
}

/* Overlay visible cuando checkbox está marcado */
.sidebar-toggle-input:checked ~ .pos-app .sidebar-overlay {
  display: block;
}
```

#### Cómo Funciona

1. El `<input type="checkbox">` está oculto pero funcional
2. El `<label for="sidebar-toggle">` actúa como botón
3. Al hacer click en el label, el checkbox cambia de estado
4. El selector CSS `:checked` detecta el estado
5. El selector `~` (hermano general) aplica estilos al sidebar
6. El overlay también es un `<label>` que desmarca el checkbox

#### Ventajas

- ✅ Sin JavaScript necesario
- ✅ Accesible (usa elementos nativos)
- ✅ Performante (solo CSS)
- ✅ Compatible con todos los navegadores modernos

---

## 🎨 Personalización

### Cambiar el Color Principal

```css
:root {
  --color-primary: #3b82f6;        /* Azul en lugar de verde */
  --color-primary-hover: #2563eb;
}
```

### Cambiar el Espaciado

```css
:root {
  --space-lg: 1.25rem;    /* 20px en lugar de 16px */
  --space-xl: 2rem;       /* 32px en lugar de 24px */
}
```

### Cambiar los Bordes Redondeados

```css
:root {
  --radius-md: 0.25rem;   /* Bordes más cuadrados */
  --radius-lg: 0.5rem;
}
```

### Tema Claro

Para crear un tema claro, cambia los colores de fondo y texto:

```css
:root {
  --color-bg-dark: #ffffff;
  --color-bg-card: #f9fafb;
  --color-text-primary: #111827;
  --color-text-secondary: #6b7280;
  --color-border: #e5e7eb;
}
```

---

## 💡 Consejos de Uso

1. **Usa variables CSS** para mantener consistencia en todo el proyecto
2. **Combina clases utilitarias** para crear layouts rápidos sin CSS custom
3. **Personaliza las variables** en lugar de sobrescribir clases
4. **Mantén la estructura HTML** de los componentes para que funcionen correctamente
5. **Los iconos requieren Lucide** (cargado desde CDN en el HTML)
6. **El checkbox hack** es perfecto para menús móviles sin JavaScript

---

## 🔗 Recursos

- [Lucide Icons](https://lucide.dev/) - Librería de iconos
- [CSS Variables](https://developer.mozilla.org/es/docs/Web/CSS/Using_CSS_custom_properties) - Documentación MDN
- [Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - Guía completa
- [Checkbox Hack](https://css-tricks.com/the-checkbox-hack/) - Técnica explicada

---

**¡Disfruta creando interfaces increíbles con esta librería CSS! 🎉**
