# Leyes y Normas

Sitio estático para consultar la Constitución, los códigos y las leyes de Chile, y los proyectos de ley en trámite. Se publica con GitHub Pages desde la rama `main`.

Los textos provienen de Ley Chile (Biblioteca del Congreso Nacional) y del Senado. Los proyectos de ley se actualizan todos los días. La página es informativa y no reemplaza la publicación oficial.

## Páginas para buscadores

Cada ley y cada artículo tienen su propia dirección (por ejemplo, `/codigo-civil/articulo-1545/`), con `sitemap.xml` y `robots.txt`. Las genera `paginas.py` a partir de `leyes.json` y los `texto-*.json`. Hay que volver a correrlo cada vez que cambien esos datos: no se editan a mano.
