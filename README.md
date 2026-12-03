# COTEJO · Bitácora de referentes

Bitácora digital de la metodología COTEJO (Ética del Diseño UC, 2026). Cada tablero es una colección y cada referente queda registrado con su fecha, su fuente, su autoría, lo que se toma de él y sus fotos.

## Archivos

- `index.html`: la página.
- `datos.json`: tableros y referentes.
- `fotos/`: imágenes de los referentes. Cada ficha apunta a su foto por nombre, por ejemplo `fotos/otono2027-r-06-1.jpg`.

## Publicar en GitHub Pages

1. Sube estos archivos a un repositorio, con la carpeta `fotos` incluida.
2. En el repositorio ve a **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
4. En uno o dos minutos la bitácora queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

La página debe abrirse desde esa dirección: si abres `index.html` con doble clic, el navegador no deja leer `datos.json`.

## Editar y subir cambios

1. En la página publicada, crea tableros, registra referentes o arrastra fotos a una ficha. Los cambios quedan guardados en tu navegador.
2. Arriba aparece **Cambios sin publicar · Exportar**. Ábrelo.
3. Descarga `datos.json` y las fotos nuevas.
4. En GitHub, sube las fotos a la carpeta `fotos` sin cambiarles el nombre, y sube `datos.json` a la raíz para reemplazar el anterior. Usa **Add file → Upload files** y luego **Commit changes**.
5. Cuando la página se actualice, usa **Borrar borrador local** en el mismo panel.

Si varias personas editan, conviene que una sola junte los cambios y los suba, para no pisar el `datos.json` de otra.
