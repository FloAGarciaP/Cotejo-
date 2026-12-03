# COTEJO · Bitácora de referentes

Bitácora digital de la metodología COTEJO (Ética del Diseño UC, 2026). Cada tablero es una colección y cada referente queda registrado con su fecha, su fuente, su autoría, lo que se toma de él y sus fotos.

## Archivos

- `index.html`: la página.
- `datos.json`: tableros y referentes.
- `fotos/`: imágenes de los referentes. Cada ficha apunta a su foto por nombre, por ejemplo `fotos/otono2027-r-06-1.jpg`.

## Publicar en GitHub Pages

1. Sube estos archivos a un repositorio, con las carpetas `fotos` y `lib` incluidas.
2. En el repositorio ve a **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
4. En uno o dos minutos la bitácora queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

La página debe abrirse desde esa dirección: si abres `index.html` con doble clic, el navegador no deja leer `datos.json`.

## Mesa de Cotejo (pestaña Mesa)

Para el taller con panelistas. Cada par se trabaja en cuatro tiempos:

1. **Tarjetas (análogo):** ronda en voz alta con las tarjetas 1–16 frente a las prendas A y B. Se describe, no se puntúa.
2. **Voto (celu):** las panelistas escanean el QR que proyecta la facilitadora y votan en silencio: coincidencia 0/1/2 y distintividad C/T/D por criterio, más la ruta que proponen. Al terminar, el celu muestra un QR con el voto.
3. **Cruce (pantalla):** la facilitadora pulsa **Recibir votos con la cámara** y escanea cada QR. La web calcula el índice de la Mesa (mediana), el semáforo, los vetos y las tarjetas sin acuerdo.
4. **Vuelta (análogo):** esas tarjetas vuelven al centro de la mesa. Se decide el veredicto y se guarda en la web; queda en la ficha del referente y en el acta.

Los votos no pasan por ningún servidor: viajan del celu a la pantalla como QR (o como código pegado, si no hay cámara). Las panelistas no ven qué referente o marca hay detrás de cada par.

Al exportar, puedes dejar fuera las Mesas si el repositorio es público y la colección aún no se lanza.

La carpeta `lib` trae los lectores y generadores de QR (qrcode-generator, MIT; jsQR, Apache-2.0). Súbela junto con lo demás.

## Editar y subir cambios

1. En la página publicada, crea tableros, registra referentes o arrastra fotos a una ficha. Los cambios quedan guardados en tu navegador.
2. Arriba aparece **Cambios sin publicar · Exportar**. Ábrelo.
3. Descarga `datos.json` y las fotos nuevas.
4. En GitHub, sube las fotos a la carpeta `fotos` sin cambiarles el nombre, y sube `datos.json` a la raíz para reemplazar el anterior. Usa **Add file → Upload files** y luego **Commit changes**.
5. Cuando la página se actualice, usa **Borrar borrador local** en el mismo panel.

Si varias personas editan, conviene que una sola junte los cambios y los suba, para no pisar el `datos.json` de otra.
