# Changelog

## 0.1.0 — MVP inicial

- Estructura estática mobile-first en castellano con inicio, simulador, historial, estadísticas y panel del acompañante.
- Tablero táctil de nueve puntos, con borrado del trazo al terminar.
- Sesiones, registros descriptivos, filtros y observaciones en IndexedDB.
- Exportación/importación JSON, registro no sensible de resultado y eliminación total.
- Manifiesto PWA y caché offline inicial.
- Documentación de requerimientos, arquitectura, datos, UI, pruebas y publicación.
- Feedback opcional e intuitivo por ejercicio: pulgar arriba («Me resultó») o abajo («Me costó»), visible en historial y resumen.
- Rediseño UX inspirado en Stitch: menos texto, paleta verde, controles mayores, cuatro accesos y tablero sin navegación distractora.
- Saludo personalizado «Hola, Jorge» en Inicio.
- Inicio prioriza «Iniciar actividad»; Acompañante pasa al encabezado como acceso secundario y sale de la navegación principal.
- Si hace falta aceptar el guardado local, Acompañante ofrece «Volver e iniciar actividad» al marcar el consentimiento.
- Se conserva el regreso pendiente si se recarga la página durante la aceptación del consentimiento.
- Guardado opcional de recorridos con consentimiento separado, aviso de privacidad, vista en el detalle del historial y borrado al retirar el consentimiento.
- Corrección de la carga inicial sin fragmento de ruta, visibilidad del botón para terminar sesión y limpieza del trazo al salir del ejercicio.
- El borrado total también retira la preferencia de guardado de recorridos.
- El detalle del historial numera la secuencia y resalta el punto de inicio.
- Acompañante organiza los permisos bajo «Qué guardar», explica cada permiso y agrupa copias y acciones sensibles en una sección secundaria.
- Los gráficos de ejercicios por día y sesión requieren 5 ejercicios; el resumen de recorridos requiere 10 pruebas con recorrido guardado. La pantalla indica cuántas faltan y presenta los datos como descriptivos.
- El detalle del historial abre en lectura y separa cerrar, editar/cancelar/guardar y eliminar.
- El historial permite marcar si un recorrido abrió el teléfono o falló; el estado se muestra junto a cada registro y se guarda con permiso separado.
