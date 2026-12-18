# AGENTS.md — dotbin-web

Sitio web de Dotbin. Next.js con App Router, Tailwind y Radix UI. Este archivo es un índice: cada tema está en un solo documento.

## Reglas

Este proyecto todavía no tiene reglas propias. Seguir los patrones del código existente. Las que se definan van en `rules/` y se listan acá.

## Documentación

- [`SEO_IMPLEMENTATION.md`](SEO_IMPLEMENTATION.md): metadatos, datos estructurados y palabras clave.
- `README.md` es la plantilla de Next.js: no describe el proyecto.

## Dónde está cada cosa

| Carpeta | Contenido |
| --- | --- |
| `src/app/` | Página, layout, sitemap y endpoint de contacto en `api/contact/` |
| `src/components/` | Secciones de la página |
| `src/components/showcase/` | Pantallas de muestra del producto |
| `src/components/ui/` | Componentes base |
| `src/lib/seo.ts` | Configuración de SEO |

## Comandos

- `npm run dev`: servidor local.
- `npm run build`: compilación.
- `npm run lint`: análisis del código.
- No hay tests configurados.
