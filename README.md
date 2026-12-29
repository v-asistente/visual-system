# V-SYSTEM — Portada del catálogo

Propuesta inicial de página principal estática. No necesita instalación, programación del servidor ni servicios externos para ejecutarse.

## Ver y subir el sitio
1. Descomprime el ZIP en una carpeta.
2. Abre `index.html` con Chrome, Edge o Firefox.
3. En el repositorio de GitHub, sube **el contenido** del ZIP, no el ZIP. Mantén las carpetas `assets` y `categorias` en la raíz junto a `index.html` y `estilos.css`. Si hay un archivo con el mismo nombre, reemplázalo.
4. Las URLs relativas también funcionan si el repositorio se publica bajo una subruta.

## Sustituir las fotografías de referencia
Las imágenes de `assets/` son ilustraciones fotográficas generadas para la propuesta. Sustituye cada archivo .webp por la foto real correspondiente, manteniendo su nombre y extensión. Si prefieres .jpg o .png, cambia también la ruta `src` en el archivo HTML correspondiente. Las imágenes de las categorías se reutilizan en sus respectivas páginas.

## Incorporar productos
Cada tarjeta principal lleva al archivo HTML de su categoría dentro de `categorias/`. Estos archivos son una portada provisional de la categoría sin productos inventados. Cuando el catálogo esté listo, añade las fichas y fotografías de los productos en el archivo de su categoría o reemplázalo conservando el nombre; así el enlace de la página principal seguirá funcionando.

## Personalizar el negocio
Cambia el nombre o logotipo provisional, y completa teléfono/WhatsApp, correo, dirección y horario de atención en `index.html`. Los colores y el diseño adaptable a celular se definen en `estilos.css`. No se han añadido precios, carrito, formularios, datos de contacto ficticios ni medios de pago.
