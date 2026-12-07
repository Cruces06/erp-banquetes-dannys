# Sitio web — Banquetes Danny's

Página web pública de Banquetes Danny's (un solo archivo `index.html` + carpeta `img/`).

## Datos del negocio (ya llenos; para cambiarlos)
1. Abre `index.html` y busca `const CONFIG` (al final). Cambia:
   - `whatsapp`: número con código de país, sin espacios ni "+" (ej. `50255551234`)
   - `telefono`, `direccion`, `horario` (vacío = no se muestra), `facebook`, `instagram`, `tiktok`
2. Fotos: guárdalas en `img/galeria/` y agrégalas a `fotos` en `CONFIG`, por ejemplo
   `{ src: "img/galeria/boda1.jpg", texto: "Montaje de boda" }`.
   La sección Galería (y su enlace en el menú) aparece sola cuando hay al menos una foto.

## Paleta (la misma del ERP)
Beige `#F4EDE5` · Beige oscuro `#EAE0D5` · Tierra `#D9C2AD` / `#C4A98A` · Corinto `#842E2E` / `#6b2424` / `#a83535` · Texto `#2C2C2C` / `#5F5F5F`

## Publicar gratis
- **GitHub Pages**: Settings → Pages → rama `main`, carpeta `/sitio-web` (o mover a `/docs`).
- **Netlify / Vercel**: arrastra la carpeta `sitio-web`.
