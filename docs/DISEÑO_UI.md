# Diseño UI

## Dirección visual

Mobile first, superficies claras para acompañante, tipografía de sistema, botones grandes, texto breve, contraste y espacio generoso. La vista del simulador usa fondo verde oscuro, puntos grandes y una línea clara. No ofrece feedback de acierto/error.

## Navegación

Barra inferior de tres destinos: Inicio, Historial y Actividad. El acceso de Acompañante queda como acción secundaria en el encabezado. El ejercicio se abre con el botón principal de Inicio y oculta la navegación para evitar distracciones.

## Pantallas

1. Inicio: estado de sesión, resumen y acceso al ejercicio.
2. Ejercicio: guía breve, tablero 3×3, limpiar y terminar.
3. Historial: filtros de fecha/sesión y detalle editable.
4. Actividad: indicadores y cuatro gráficos descriptivos.
5. Acompañante: consentimiento para registros, consentimiento separado para guardar recorridos con aviso de privacidad, herramientas de datos y contexto de uso.

En el detalle del historial se muestra el recorrido solo si se guardó con el consentimiento separado; de lo contrario, se indica «No se guardó el recorrido».

## Accesibilidad y siguientes ajustes

Botones y puntos son controles HTML; los puntos tienen etiquetas accesibles y el tablero usa Pointer Events. Validar VoiceOver/TalkBack, tamaño de objetivos táctiles con uso motor unilateral, escala de texto del sistema y contraste real en dispositivos. El prototipo no ofrece un control alternativo de un solo toque asistido configurable todavía.
