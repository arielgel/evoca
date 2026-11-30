# Plan de pruebas

## Comprobaciones funcionales manuales

1. Abrir inicio: confirmar ceros y navegación por Inicio, Historial, Actividad y Acompañante.
2. Intentar iniciar sesión sin consentimiento: debe dirigir al panel y no registrar sesión.
3. Aceptar consentimiento e iniciar; trazar con arrastre, seleccionar puntos individuales, limpiar y finalizar.
4. Con «Guardar recorridos» apagado, comprobar que el trazo desaparece y no se incluye en IndexedDB ni en la copia JSON.
5. Activar «Guardar recorridos», registrar un ejercicio, abrirlo desde Historial y confirmar que el punto inicial se marca con 1 y los demás puntos indican el orden. Exportar e importar la copia; confirmar que el recorrido se conserva solo con la opción activada. Desactivar la opción y comprobar que se borran las secuencias ya guardadas.
6. Guardar un ejercicio con cada opción de feedback, y sin respuesta; cerrar y reabrir; confirmar persistencia.
7. Filtrar por fechas y sesión; abrir detalle y leerlo sin modificar datos; cerrar; volver a abrir, entrar en «Editar observaciones», cancelar y comprobar que no se guardó el borrador; editar, guardar y confirmar; borrar un registro.
8. Finalizar sesión con nota y comprobar indicadores/gráficos.
9. Exportar; limpiar datos; importar el archivo; confirmar reconstrucción sin duplicación por IDs.
10. Importar JSON inválido o con secuencia de índices fuera de rango; se debe rechazar.
11. Registrar resultado del objetivo; comprobar que solo guarda fecha y observación.
12. Eliminar todos los datos; comprobar stores y resultado vacíos.
13. Tras carga inicial en HTTPS/localhost, activar modo avión y recargar shell.

## Matriz de dispositivos

- Android actual: Chrome, orientación vertical, gesto con una mano, instalación PWA.
- iPhone actual: Safari, safe areas, navegación por VoiceOver y “Añadir a pantalla de inicio”.
- Escritorio: ancho reducido y ampliado.

## Privacidad

Inspeccionar IndexedDB, localStorage, solicitudes de red y exportación. Confirmar que sin consentimiento separado no se guarde recorrido, que con consentimiento solo se guarde la secuencia de índices, y que al retirarlo se borre. Confirmar ausencia de coordenadas, telemetría y servicios externos. Revisar que el service worker solo cachee recursos del shell.

## Estado

La estructura se implementa en el MVP; estas pruebas requieren ejecución en navegador/dispositivo real y no se consideran aprobadas hasta documentar resultado, navegador y fecha.
