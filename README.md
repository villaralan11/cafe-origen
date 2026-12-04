# Café Origen — Landing Page

> **Cafetería artesanal de especialidad en Madrid** — Café de especialidad tostado en origen, pastelería casera y un lugar para quedarte.

[![Demo](https://img.shields.io/badge/Demo-Live-brightgreen)](https://villaralan11.github.io/cafe-origen/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📸 Vista Previa (Capturas reales del navegador)

### Página Completa
![Café Origen - Página completa](screenshot-full.jpg)

### Hero Section
![Café Origen - Hero](screenshot-menu.jpg)

### Menú Destacado
![Café Origen - Menú](screenshot-gallery.jpg)

### Testimonios
![Café Origen - Testimonios](screenshot-testimonios.jpg)

## 🚀 Características

- **Diseño responsive** — Mobile-first, funciona en cualquier dispositivo
- **Animaciones suaves** — Scroll reveal con IntersectionObserver y CSS scroll-driven animations
- **Accesibilidad** — Semántica HTML5, ARIA labels, skip links, reduced motion support
- **Performance** — Sin dependencias externas, CSS y JS embebidos, carga instantánea
- **SEO Ready** — Meta tags Open Graph, descripción, estructura semántica

## 🛠️ Stack Tecnológico

- **HTML5** semántico
- **CSS3** con Custom Properties (CSS Variables)
- **Vanilla JavaScript** (ES6+)
- **Fuentes**: Inter + Playfair Display (Google Fonts)
- **Iconos**: SVG inline

## 📁 Estructura del Proyecto

```
cafe-origen/
├── index.html                    # Landing page completa (HTML + CSS + JS)
├── screenshot-full.jpg           # Captura real - Página completa
├── screenshot-menu.jpg           # Captura real - Hero/Menu
├── screenshot-gallery.jpg        # Captura real - Galería
├── screenshot-testimonios.jpg    # Captura real - Testimonios
└── README.md
```

## 🌐 Deploy

### Vercel (Recomendado)
1. Arrastra la carpeta `cafe-origen` a [vercel.com/drop](https://vercel.com/drop)
2. ¡Listo! Obtienes URL tipo `https://cafe-origen-xxxx.vercel.app`

### GitHub Pages
1. Settings → Pages → Source: "Deploy from a branch"
2. Branch: `master` / `main`, folder: `/ (root)`
3. Tu sitio en `https://villaralan11.github.io/cafe-origen/`

### Netlify
1. Arrastra la carpeta a [app.netlify.com/drop](https://app.netlify.com/drop)

## 📝 Secciones Incluidas

| Sección | ID | Descripción |
|---------|-----|-------------|
| Hero | `#inicio` | Headline, CTA, badges de confianza |
| Nosotros | `#nosotros` | Historia, fotos, estadísticas |
| Menú | `#menu` | 6 productos destacados con precios |
| Galería | `#galeria` | 4 imágenes con captions |
| Testimonios | `#testimonios` | 3 reseñas con avatares |
| Visítanos | `#visitanos` | Horarios, contacto, mapa embed |

## 🎨 Paleta de Colores

```css
--coffee: #6F4E37;        /* Café principal */
--coffee-dark: #523A28;   /* Café oscuro */
--coffee-deepest: #3A291B;/* Café profundo */
--cream: #F5E6D3;         /* Crema */
--olive: #8A9A5B;         /* Oliva (acento) */
--olive-dark: #6F7D45;    /* Oliva oscuro */
--olive-light: #B6C48F;   /* Oliva claro */
--off-white: #FAF7F2;     /* Blanco roto */
--ink: #2F261C;           /* Tinta (texto) */
--muted: #6E6257;         /* Apagado */
--gold: #C89B5A;          /* Dorado (estrellas) */
```

## 📱 Responsive Breakpoints

- **Desktop**: ≥ 900px
- **Tablet**: 560px – 900px
- **Mobile**: < 560px

## 🔧 Personalización

### Cambiar colores
Edita las variables CSS en `:root` (líneas 18-33 en `index.html`)

### Cambiar textos
Modifica el contenido HTML directamente en `index.html`

### Cambiar imágenes
Reemplaza las URLs de Unsplash por tus propias imágenes (mantén `w=800&q=80` para optimización)

### Añadir Google Analytics
Inserta tu `gtag` antes del `</head>`

## 📄 Licencia

MIT License — úsalo libremente para tu portafolio o proyectos comerciales.

---

**Hecho con ☕ en Madrid** — [Café Origen](https://github.com/villaralan11/cafe-origen)