# Modelo de datos

## IndexedDB `evoca-local`, versión 1

### `sessions`

`id` (UUID), `startedAt` (ISO), `endedAt` (ISO o null), `notes` (texto de acompañante).

### `exercises`

`id` (UUID), `sessionId` (UUID), `createdAt` (ISO), `durationSeconds` (número), `mode` (`tactil`), `feedback` (`positive`, `negative` o null), `notes` (texto), `pattern` (opcional: secuencia de índices enteros del 0 al 8).

La escala numérica de confianza se reemplazó por una respuesta opcional de un toque, más sencilla para el uso previsto. Los archivos exportados de versiones anteriores siguen importándose; el valor numérico legado se descarta y no se conserva en el nuevo registro.

Índices: `sessions.startedAt`; `exercises.sessionId`; `exercises.createdAt`.

## Resultado opcional

`localStorage[evoca-outcome]`: `recoveredAt` (ISO) y `notes`. No contiene credencial.

## Exclusiones

Por defecto, el trazo se mantiene en memoria y se borra al terminar. Solo con el consentimiento separado «Guardar recorridos» se guarda la secuencia de índices 0–8 y se muestra en el detalle del historial. Nunca se guardan coordenadas ni contraseña o credencial. Al quitar el consentimiento se eliminan las secuencias guardadas; los demás registros quedan intactos.

## Exportación

JSON con `schema: evoca-export-v1`, `exportedAt`, `sessions`, `exercises` y `outcome`. Si se habilitó guardar recorridos, la copia los incluye. La importación valida las secuencias y requiere que la opción esté habilitada para importarlas.
