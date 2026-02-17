# Blueprint: Astro Web App

## Propósito y Capacidades

Esta es una aplicación web construida con Astro.js, diseñada para ser rápida, optimizada para SEO y fácil de mantener. El objetivo es crear una experiencia de usuario moderna y atractiva, siguiendo las mejores prácticas de desarrollo web.

## Diseño y Características Actuales

*   **Framework**: Astro.js
*   **Estilo**: CSS global en `src/styles/global.css`.
*   **Página principal**: `src/pages/index.astro` que da la bienvenida al usuario.
*   **Layout**: Un layout base en `src/layouts/Layout.astro`.
*   **Despliegue**: Configuración de GitHub Actions para despliegue continuo a través de FTP en la rama `main`.

## Plan de Cambios Actual

El objetivo es rediseñar la página principal para que tenga un aspecto minimalista y enfocado en un fondo degradado con efecto neón.

1.  **Limpiar Contenido**: Eliminar todo el contenido visible de la página principal (`src/pages/index.astro`).
2.  **Ajustar Fondo**: Modificar el CSS global (`src/styles/global.css`) para aplicar un fondo con un degradado de negro a un morado neón.
3.  **Verificar Resultado**: Asegurarse de que la página se muestre vacía y con el nuevo fondo correctamente aplicado.
