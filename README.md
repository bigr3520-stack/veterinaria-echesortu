# Veterinaria Echesortu — Sitio web

Landing page de una sola página (`index.html`), sin dependencias ni build. Se abre directo en cualquier navegador y se publica en cualquier hosting estático.

## Estructura
```
veterinaria-rosario/
├── index.html        ← el sitio completo (HTML + CSS + JS en un archivo)
├── img/
│   └── productos/    ← fotos de los productos de la tienda
└── README.md
```

## Datos reales cargados
- Nombre: Veterinaria Echesortu
- Dirección: 3 de Febrero 3389, Rosario, Santa Fe
- WhatsApp / tel: +54 9 341 371-8992 (`5493413718992`)
- Horarios: Lun–Vie 9:30–12:30 y 16:30–19:30 · Sáb 9:30–13 · Dom cerrado
- Rating: 4.7★ / 182 reseñas (Google)
- Instagram: @veterinariaechesortu
- Tienda: 33 productos del catálogo de WhatsApp, en 6 categorías

## A confirmar / completar antes de publicar
1. **Horario tarde**: las fuentes daban 19:30 vs 20:00 — confirmar el cierre real (en `index.html`, sección Horarios y el JSON-LD del `<head>`).
2. **Precios**: los de la tienda son de EJEMPLO. Reemplazar por los reales en la lista `PRODUCTOS` dentro de `<script>` (campo `p`).
3. **Fotos de productos**: ver `img/productos/LEEME.txt`. Sin foto, queda el tile de color.
4. **Foto para compartir** (`og-image.jpg`): subir una foto del local; va referenciada en las meta `og:image` del `<head>`.
5. **Dominio**: hoy el `<head>` usa `veterinariaechesortu.com.ar` como placeholder en `canonical` y `og:url`. Cambiar por el dominio real cuando se contrate.

## Cómo publicarlo (gratis, sin servidor)
Cualquiera de estas:

- **Netlify Drop** — entrar a https://app.netlify.com/drop y arrastrar la carpeta `veterinaria-rosario`. Queda online en segundos con una URL gratis. Después se le puede conectar un dominio propio.
- **Vercel** — https://vercel.com → importar la carpeta. Igual de simple.
- **GitHub Pages** — subir la carpeta a un repo y activar Pages.
- **Hosting propio** — subir los archivos por FTP a `public_html`.

> Para que las fotos y el mapa carguen bien, publicarlo en un hosting (http/https). Abrir el archivo con doble clic (`file://`) funciona para ver el diseño, pero algunos navegadores limitan ciertos recursos.

## Editar contenido
Todo está en `index.html`. Lo que más se toca:
- **Productos / precios / fotos**: lista `PRODUCTOS` dentro de `<script>` al final.
- **Número de WhatsApp**: constante `WA` y `num` en `<script>`, más los links `wa.me/5493413718992` y `tel:+5493413718992` en el HTML.
- **Horarios / dirección / datos**: sección de contacto y el bloque JSON-LD del `<head>`.
