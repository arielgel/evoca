# Publicación en GitHub Pages

1. Crear un repositorio GitHub y subir estos archivos a la rama publicada.
2. En Settings → Pages, elegir despliegue desde rama y la carpeta raíz.
3. Esperar el HTTPS de Pages; abrir la URL generada en el teléfono del acompañante.
4. Cargar la app una vez con conexión. En Android usar el menú “Instalar aplicación”/“Añadir a pantalla de inicio”; en iOS Safari, compartir → “Añadir a pantalla de inicio”.
5. Verificar carga inicial, IndexedDB, service worker y recarga en modo avión.
6. Compartir el enlace de Pages por WhatsApp. No compartir exportaciones con información sensible.

El manifiesto y el service worker usan rutas relativas, por lo que contemplan la publicación en `usuario.github.io/repositorio/`. Al modificar el shell, incrementar el sufijo de `CACHE` en `sw.js`. El hosting sirve archivos estáticos y no recibe los datos de actividad.

## Verificación local

Servir por HTTP en `localhost` (no abrir directamente el archivo `index.html`): `python -m http.server 8080`. Abrir `http://localhost:8080`. DevTools permite revisar Application → IndexedDB y Service Workers. La validación final debe repetirse en Android y Safari iOS publicados bajo HTTPS.
