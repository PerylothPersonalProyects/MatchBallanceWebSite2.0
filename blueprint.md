# Blueprint: Astro.js Landing Page

## 1. Visión General

Este proyecto es una landing page moderna y visualmente atractiva construida con Astro.js. El objetivo es crear un sitio web rápido, con un diseño limpio, interactivo y centrado en el contenido, siguiendo las mejores prácticas de la arquitectura de "islas" de Astro para un rendimiento óptimo.

## 2. Diseño y Funcionalidades Finales

Esta sección documenta el estado final del diseño y las características implementadas en la aplicación.

### 2.1. Estilo Global

- **Fondo:** Se utiliza un degradado radial en todo el cuerpo de la página (`<body>`), que va desde un morado oscuro en el centro hacia negro en los bordes.
- **Texto:** El color del texto por defecto es blanco (`text-white`).

### 2.2. Estructura de la Página (`index.astro`)

La página está organizada en una estructura de 3 partes (cabecera, contenido principal, pie de página) que ocupa toda la altura de la pantalla (`min-h-screen`).

- **Sección Superior (`<header>`):
  - **Contenido:** Muestra el logo de la marca (`public/images/Label.png`).
  - **Diseño:** Fondo semitransparente con un borde inferior fucsia. El logo está alineado a la izquierda y se desplaza parcialmente fuera de la pantalla para un efecto dinámico.

- **Sección Intermedia (`<main>`):
  - **Contenido:** Dividido en dos columnas con imágenes de producto.
    - **Columna 1:** Muestra la imagen `LogoHero.png` con un efecto de `hover` que la cambia por `LogoHeroHover.png`.
    - **Columna 2:** Muestra la imagen `Movile.jpg`.
  - **Diseño:**
    - **Grid Flexible (12 Columnas):** La sección utiliza un sistema de grid de 12 columnas (`md:grid-cols-12`). El ancho de cada columna se puede ajustar manualmente cambiando las clases `md:col-span-*`.
    - **Distribución Actual:** Ambas columnas ocupan 6 de las 12 columnas (`md:col-span-6`), creando una división 50/50.
    - **Contenedores:** Cada columna tiene un fondo semitransparente y bordes redondeados.
    - **Control de Altura:** Las imágenes tienen una altura controlada (`h-96`) para mantener un layout estable y predecible.

- **Sección Inferior (`<footer>`):
  - **Contenido:** Muestra los botones de descarga de la App Store y Google Play.
  - **Diseño:** Fondo semitransparente con un borde superior fucsia. Las imágenes están centradas, espaciadas y tienen un ligero efecto de zoom al pasar el ratón (`hover:scale-105`).
  - **Funcionalidad:** Los botones son enlaces, actualmente con un `href="#"` de marcador de posición.

## 3. Tarea Actual: Limpieza Final del Diseño

El objetivo de esta tarea era eliminar los artefactos visuales de depuración para dejar el diseño listo para producción.

**Plan de Acción:**

1.  **Identificar Elementos de Depuración:** Localizar las clases `border` y `border-sky-500` en los contenedores de la sección `main`.
2.  **Eliminar Clases:** Quitar las clases de borde de los archivos correspondientes.
3.  **Verificar Diseño:** Asegurarse de que la eliminación de los bordes no afecte negativamente al layout.
4.  **Actualizar Blueprint:** Documentar la limpieza final y actualizar la descripción del proyecto al estado de "Diseño Final".
