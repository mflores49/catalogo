# ROMA — Pulseras de Piedras Naturales

Catálogo web estático listo para almacenar en GitHub. Incluye 10 fotografías de pulseras, 16 fichas de piedras en bruto con imágenes de referencia generadas, imágenes optimizadas, filtros, buscador, galería ampliable y contacto por WhatsApp.

## Estructura

- `index.html`: contenido de la página.
- `assets/css/estilos.css`: diseño adaptable.
- `assets/js/catalogo.js`: buscador, filtros y ampliación de fotografías.
- `assets/imagenes/`: imágenes WebP, con nombres descriptivos.
- `.nojekyll`: permite servir los archivos estáticos sin procesamiento Jekyll.

## Abrir o editar

1. Extrae todo el ZIP en una carpeta.
2. Abre la carpeta en Visual Studio Code.
3. Abre `index.html` en Chrome o usa Live Server desde VS Code.
4. Mantén las carpetas tal como están para que las imágenes y los estilos se carguen correctamente.

## Subir el proyecto a GitHub

1. Crea un repositorio llamado `roma-pulseras`.
2. En el repositorio, usa **Add file → Upload files**.
3. Sube el contenido extraído (no el ZIP): `index.html`, `assets/`, `README.md` y `.nojekyll`.
4. Confirma los cambios en la rama `main`.

También puedes utilizar Git desde la terminal:

```bash
git init
git add .
git commit -m "Catálogo ROMA"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/roma-pulseras.git
git push -u origin main
```

Reemplaza TU-USUARIO por tu cuenta de GitHub.

## Publicación web

La página está preparada para cualquier alojamiento estático. Para sitios permitidos por GitHub Pages, se puede configurar una publicación desde la rama main y la raíz del repositorio en Settings → Pages. Revisa las condiciones de GitHub Pages: el servicio restringe el alojamiento de páginas cuyo objetivo principal es generar transacciones comerciales. Si este catálogo se usará para vender las pulseras, conserva el código en GitHub pero elige un alojamiento autorizado para uso comercial.

Documentación oficial:
- https://docs.github.com/es/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/es/pages/getting-started-with-github-pages/github-pages-limits

El sitio no está publicado todavía. Revisa las identificaciones provisionales de las piedras antes de publicar; no se han incluido precios ni inventario sin datos confirmados.
