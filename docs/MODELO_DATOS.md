# Modelo de datos

## IndexedDB `evoca-local`, versión 1

### `sessions`

`id` (UUID), `startedAt` (ISO), `endedAt` (ISO o null), `notes` (texto de acompañante).

### `exercises`

`id` (UUID), `sessionId` (UUID), `createdAt` (ISO), `durationSeconds` (número), `mode` (`tactil`), `feedback` (`positive`, `negative` o null), `notes` (texto), `pattern` (opcional: secuencia de índices enteros del 0 al 8), `accessResult` (opcional: `worked` o `failed`).

La escala numérica de confianza se reemplazó por una respuesta opcional de un toque, más sencilla para el uso previsto. Los archivos exportados de versiones anteriores siguen importándose; el valor numérico legado se descarta y no se conserva en el nuevo registro.

Índices: `sessions.startedAt`; `exercises.sessionId`; `exercises.createdAt`.

## Resultado opcional

`localStorage[evoca-outcome]`: `recoveredAt` (ISO) y `notes`. No contiene credencial.

## Exclusiones

Por defecto, el trazo se mantiene en memoria y se borra al terminar. En «Acompañante», «Guardar el recorrido» permite guardar la secuencia de índices 0–8. «Guardar el resultado» es un permiso opcional aparte para asociar a ese recorrido si abrió (`worked`) o no abrió (`failed`) el teléfono; sin resultado significa que todavía no se probó. Ambos se guardan solo en el teléfono. Nunca se guardan coordenadas ni contraseña o credencial. Al quitar el consentimiento de recorridos se borran los recorridos y sus resultados; al quitar solo el permiso de resultado se borran los resultados y se conservan los recorridos.

Los gráficos de ejercicios por día y por sesión aparecen al reunir 5 ejercicios; antes muestran cuántos faltan. El resumen visual de recorridos aparece al reunir 10 pruebas con recorrido guardado. Son mínimos para mostrar resúmenes descriptivos, no criterios clínicos ni evidencia de una tendencia terapéutica.

## Exportación

JSON con `schema: evoca-export-v1`, `exportedAt`, `sessions`, `exercises` y `outcome`. Si se habilitó guardar recorridos, la copia los incluye. La importación valida las secuencias y requiere que la opción esté habilitada para importarlas.
