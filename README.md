# Evoca

Evoca es una aplicación web móvil, local y de código estático para acompañar ejercicios de evocación de memoria. Está pensada para ejecutarse en el teléfono de un acompañante. No se conecta al dispositivo original ni es una herramienta de rehabilitación clínicamente validada.

## Ejecutar localmente

Serví la carpeta con cualquier servidor HTTP estático (por ejemplo, `python -m http.server 8080`) y abrí `http://localhost:8080`. IndexedDB y el service worker requieren un contexto seguro; `localhost` funciona como origen de desarrollo. No se necesita compilación ni instalación de paquetes.

## Funciones del MVP

- Cuatro áreas sencillas: inicio, ejercicio táctil, historial y actividad; herramientas del acompañante.
- Sesiones y ejercicios en IndexedDB, con consentimiento antes de guardar.
- Tablero de nueve puntos con controles grandes. Por defecto, el recorrido vive solo en memoria y se borra al terminar.
- Opción separada para que el acompañante guarde recorridos y los consulte en el historial.
- Feedback opcional de un toque: “Me resultó”, “Me costó” o “Sin respuesta”.
- Filtros, edición de observaciones, eliminación, importación y exportación JSON.
- Indicadores y gráficos descriptivos generados con DOM nativo.
- Manifiesto PWA y caché offline con service worker.

## Privacidad y límites

Los datos persisten en el almacenamiento del navegador del teléfono auxiliar, sujetos a sus políticas. No hay backend ni transmisión de registros. Guardar recorridos requiere activar una opción separada: un recorrido podría ser un patrón de acceso y se guarda solo en este teléfono. Al desactivar la opción se borran los recorridos ya guardados. Las copias JSON incluyen los recorridos guardados y quedan bajo control de quien las guarde y comparta. Evitar escribir credenciales o datos clínicos sensibles en notas.

El panel de acompañante incluye consentimiento y registro del resultado (sin credencial). El prototipo no valida clínicamente la actividad, no determina si un patrón es correcto y no infiere probabilidades de recuperación.

## Publicar

Ver [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) para GitHub Pages y pruebas de instalación/offline.

## Documentación

- [Requerimientos](docs/REQUERIMIENTOS.md)
- [Arquitectura](docs/ARQUITECTURA.md)
- [Modelo de datos](docs/MODELO_DATOS.md)
- [Diseño UI](docs/DISEÑO_UI.md)
- [Plan de pruebas](docs/PLAN_PRUEBAS.md)
- [Deployment](docs/DEPLOYMENT.md)
- [Changelog](CHANGELOG.md)
