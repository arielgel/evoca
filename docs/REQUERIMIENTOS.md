# Requerimientos

## Alcance del MVP

Evoca es una actividad de acompañamiento local que imita únicamente la disposición visual de nueve puntos. No intenta desbloquear un dispositivo, sugerir patrones, comprobar credenciales ni reemplazar el tratamiento del equipo médico. Su interfaz distingue la actividad de la persona de las herramientas del acompañante.

## Requisitos funcionales

| ID | Requisito | Estado MVP |
|---|---|---|
| RF01 | Dibujar con deslizamiento, seleccionar puntos, limpiar y finalizar sin feedback de acierto/error | Implementado; selección individual y Pointer Events |
| RF02 | Registrar ejercicio/sesión, fecha, duración, modalidad, feedback opcional y notas; guardar recorrido solo con consentimiento separado | Implementado |
| RF09 | Marcar manualmente si un recorrido guardado abrió el teléfono o falló, y mostrarlo en el historial con permiso separado | Implementado |
| RF10 | Resumir recorridos repetidos, puntos frecuentes y resultados informados con gráficos accesibles y datos locales | Implementado |
| RF03 | Iniciar/finalizar sesiones, ver sesiones anteriores y notas | Parcial: sesión, conteos y nota de cierre; lista de sesiones independiente pendiente |
| RF04 | Historial cronológico, filtros, detalle, edición y borrado | Implementado para ejercicios; filtro por fecha/sesión |
| RF05 | Indicadores y cuatro visualizaciones descriptivas | Indicadores y visualizaciones DOM; se prioriza independencia sin Chart.js externo |
| RF06 | Registrar recuperación de acceso sin guardar credencial | Implementado en almacenamiento local |
| RF07 | Consentimiento, JSON, importación, borrado total | Implementado |
| RF08 | PWA, publicación Pages, enlace, offline | Shell PWA implementado; publicar y validar en dispositivos pendiente |

## Feedback del ejercicio

Al finalizar, se puede registrar con un toque «Me resultó» (👍), «Me costó» (👎) o «Sin respuesta». El feedback es subjetivo y descriptivo; no indica si un recorrido coincide con la credencial. Es independiente del resultado manual de prueba del teléfono («Funcionó» o «No funcionó»).

## Privacidad

No enviar información al exterior. Por defecto no se guarda el recorrido. Si el acompañante habilita «Guardar recorridos», se guarda la secuencia de puntos para verla en el historial, con aviso de que podría representar un patrón de acceso. Un permiso separado permite guardar el resultado manual de las pruebas y asociarlo a la secuencia. Al retirar el permiso de recorridos se borran secuencias y resultados; al retirar solo el permiso de resultados se borran los resultados. Las observaciones son texto libre; la interfaz aconseja no escribir credenciales ni información clínica sensible. La exportación produce una copia que puede incluir recorridos y resultados y que el usuario podría compartir fuera de la aplicación.

## Inconsistencias/resoluciones

- Se pide Chart.js, pero también cero servicios externos y operación offline. Para el MVP se usan barras nativas en DOM, evitando cargar una biblioteca por CDN; si se incorpora Chart.js luego, debe mantenerse local y versionado.
- El requisito solicita sesiones consultables, pero las pantallas definidas no incluyen una vista de sesiones. El MVP expone sesiones como filtro y conteo; una lista detallada queda para la siguiente iteración.
- La seguridad subjetiva debe registrarla el acompañante a partir de lo expresado espontáneamente; no pedir al paciente que evalúe cada trazo de forma insistente.
- Un único nivel de consentimiento se conserva como estado de la pantalla mientras se usa; no constituye consentimiento médico formal.
