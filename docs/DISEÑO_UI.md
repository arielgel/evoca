# Diseño UI

## Dirección visual

Mobile first, superficies claras para acompañante, tipografía de sistema, botones grandes, texto breve, contraste y espacio generoso. La vista del simulador usa fondo verde oscuro, puntos grandes y una línea clara. No ofrece feedback de acierto/error.

## Navegación

Barra inferior de tres destinos: Inicio, Historial y Actividad. El acceso de Acompañante queda como acción secundaria en el encabezado. El ejercicio se abre con el botón principal de Inicio y oculta la navegación para evitar distracciones.

## Pantallas

1. Inicio: estado de sesión, resumen y acceso al ejercicio.
2. Ejercicio: guía breve, tablero 3×3, limpiar y terminar.
3. Historial: filtros de fecha/sesión y detalle editable.
4. Actividad: indicadores y gráficos descriptivos con valores y rótulos ampliados. Los gráficos por día y por sesión aparecen desde 5 ejercicios y señalan cuántos faltan antes de alcanzar ese mínimo. Si está habilitado el permiso «Guardar el recorrido», el resumen de inicios, finales, repeticiones y puntos aparece desde 10 pruebas con recorrido guardado. No agrega diagnóstico ni predicciones; cuando el permiso para guardar resultados está apagado, distingue «Sin resultado guardado» de «Sin probar».
5. Acompañante: permisos agrupados en «Qué guardar», con explicaciones breves de cada dato, la privacidad en el teléfono y las acciones de copias y borrado detrás de «Copias y otras acciones».

En el detalle del historial se muestra el recorrido solo si se guardó con el consentimiento separado; el primer punto lleva el número 1 y se resalta como inicio, y los siguientes números indican el orden. Si no se guardó, se indica «No se guardó el recorrido». Con consentimiento adicional, el acompañante marca si el recorrido abrió el teléfono de Jorge o si falló. El resultado se guarda al tocar, aparece con texto e ícono en la lista y se puede quitar. No se infiere ni se comprueba automáticamente. El detalle abre en modo de lectura, con «Cerrar», «Editar observaciones» y «Eliminar ejercicio» como acciones separadas. La edición ofrece «Cancelar» y «Guardar cambios». El borrado de un ejercicio usa un diálogo propio que explica que se quitará del historial local y no se puede deshacer.

## Accesibilidad y siguientes ajustes

Botones y puntos son controles HTML; los puntos tienen etiquetas accesibles y el tablero usa Pointer Events. Validar VoiceOver/TalkBack, tamaño de objetivos táctiles con uso motor unilateral, escala de texto del sistema y contraste real en dispositivos. El prototipo no ofrece un control alternativo de un solo toque asistido configurable todavía.
