# Blueprint: Landing Page de "Lavel"

## 1. Visión General del Proyecto

Este documento detalla la arquitectura de diseño y las características de la landing page para la aplicación "Lavel". El objetivo es crear una página de presentación moderna, visualmente atractiva y responsive, que destaque las imágenes de la aplicación e invite a los usuarios a descargarla desde las tiendas de aplicaciones.

## 2. Esquema y Estilo del Proyecto

A continuación se documentan todos los estilos, diseños y características implementadas en la aplicación.

### 2.1. Estructura General (Layout)

- **Tecnología Principal**: Astro.js.
- **Layout Base**: `src/layouts/Layout.astro` proporciona la estructura HTML base (`<html>`, `<head>`, `<body>`).
- **Estructura Vertical**: La página principal (`index.astro`) utiliza un contenedor `div` principal con Flexbox (`flex flex-col`) y una altura mínima que ocupa toda la pantalla (`min-h-screen`) para asegurar que el footer se mantenga al final, incluso en páginas con poco contenido.

### 2.2. Header

- **Contenedor**: Un `header` con altura fija (`h-48`), posicionamiento relativo (`relative`) y `overflow-hidden` para controlar el desbordamiento del logo.
- **Logo (`Label.png`)**:
  - **Posicionamiento**: Absoluto (`absolute`), centrado verticalmente (`top-1/2 -translate-y-1/2`).
  - **Anclaje y Desbordamiento**: Anclado a la izquierda (`left-0`) y desplazado fuera de la pantalla en `1/6` de su propio ancho (`-translate-x-1/6`), creando un efecto de diseño asimétrico.
  - **Tamaño**: Ancho fijo de `w-80` (320px) y altura automática (`h-auto`) para mantener la proporción.

### 2.3. Contenido Principal (Main)

- **Contenedor**: Un `main` que utiliza CSS Grid (`grid`) para el layout.
- **Responsive Grid**:
  - **Móvil**: Por defecto, los elementos se apilan en una sola columna.
  - **Escritorio (`md` y superior)**: Cambia a un grid de 12 columnas (`md:grid-cols-12`).
- **Espaciado**: Se aplica un padding general de `p-4` y un espacio (`gap-4`) entre las columnas del grid.
- **Columna Izquierda (Imagen Principal)**:
  - **Proporción**: Ocupa 9 de las 12 columnas en escritorio (`md:col-span-9`).
  - **Altura**: El contenedor tiene una altura fija de `h-[32rem]` (512px) que define la altura de toda la sección.
  - **Efecto Hover**: 
    - Se utilizan dos imágenes (`LogoHero.png` y `LogoHeroHover.png`) superpuestas.
    - La imagen `LogoHeroHover.png` es invisible por defecto (`opacity-0`) y se revela al pasar el ratón sobre el contenedor padre (`group-hover:opacity-100`), creando un efecto de fundido suave.
- **Columna Derecha (Imagen Móvil)**:
  - **Proporción**: Ocupa 3 de las 12 columnas en escritorio (`md:col-span-3`).
  - **Contenido**: Muestra la imagen `Movile.jpg`.
  - **Ajuste de Imagen**: La imagen utiliza `h-full`, `w-auto` y `object-contain` para asegurar que ocupe la altura de la columna manteniendo su proporción sin deformarse.

### 2.4. Footer

- **Alineación**: Centrado horizontal y verticalmente usando Flexbox.
- **Botones de Descarga**:
  - Muestra las imágenes `AppStore.png` y `PlayStore.png`.
  - **Layout Responsive**: Los botones están en columna en pantallas pequeñas (`flex-col`) y cambian a fila en pantallas `sm` y superiores (`sm:flex-row`).
  - **Interactividad**: Se aplica un sutil efecto de escala (`hover:scale-105`) al pasar el ratón sobre los enlaces de descarga.

## 3. Plan de Cambios Actual (Completado)

Esta sección se utiliza para delinear los pasos para la solicitud de cambio actual. Como la solicitud se ha completado, esta sección está vacía.
