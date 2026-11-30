# Arquitectura

## Componentes

- `index.html`: vistas y diálogos accesibles.
- `styles.css`: sistema visual responsivo mobile-first.
- `app.js`: navegación, interacción, lógica de sesión, persistencia y gráficos DOM.
- `sw.js`: precache del shell estático y fallback offline.
- `manifest.webmanifest`: metadatos instalables.
- `assets/`: iconografía vectorial local.

## Persistencia y límites de confianza

IndexedDB contiene sesiones y ejercicios en el dispositivo auxiliar. El recorrido vive solo en memoria por defecto; con el consentimiento separado del acompañante se guarda como secuencia de índices 0–8, sin coordenadas, y aparece en el detalle del historial. Quitar ese consentimiento borra los recorridos almacenados. No hay API remota. Exportar crea un archivo local JSON e incluye recorridos guardados. El service worker cachea recursos estáticos del mismo origen y nunca intercepta escrituras de IndexedDB.

## Decisiones

- JS vanilla para mantener el despliegue como archivos estáticos y facilitar la inspección.
- IndexedDB para registros estructurados; `localStorage` para consentimientos y el resultado opcional sin credencial.
- Gráficos en DOM nativo en la primera versión. Chart.js se posterga para no depender de CDN; puede incorporarse como archivo vendorizado si mejora la accesibilidad o legibilidad.
- UUID para IDs y fechas ISO 8601.
- PWA con `start_url` y `scope` relativos para soportar repositorios de GitHub Pages.

## Limitaciones conocidas

Los navegadores pueden limpiar almacenamiento local; el usuario debe exportar copias si necesita conservarlas. El modo privado puede deshabilitar IndexedDB. El MVP no ofrece bloqueo del panel de acompañante ni cifrado de datos. GitHub Pages requiere HTTPS para PWA fuera de localhost. El icono SVG es compatible con navegadores actuales; una validación de instalación en iOS/Android reales sigue pendiente.
