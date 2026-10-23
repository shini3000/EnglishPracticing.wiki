# Logs y solución de problemas

## Logs del agente

Se utiliza `logging` de Python con `python-json-logger`, `QueueHandler` /
`QueueListener` para escritura en segundo plano y `RotatingFileHandler`.
Arranca el agente normalmente: los registros se guardan automaticamente en
`logs/agent-<PID>.jsonl`, ademas de la consola administrada por LiveKit.
Cada linea es JSON, con fecha UTC, nivel, logger y campos de contexto.

Las llamadas al modelo registran `request_id`, proveedor, modelo, duracion,
consumo reportado, estado HTTP, esperas de cuota y reintentos. Las sesiones
tienen `session_id` y sala. No se registran prompts ni transcripciones en estos
eventos; los SDK HTTP se limitan a WARNING para evitar volcados de peticiones.
Las claves del entorno, Bearer y conexiones Postgres se ocultan como defensa
adicional, no como garantia de anonimizar cualquier dato arbitrario.

Para diagnosticar la demora, `llm.request.completed` separa `first_response_ms`
(primer contenido del proveedor) de `first_delivery_ms` (primera entrega al
flujo de voz/herramientas); ambos se miden desde el comienzo de la petición e
incluyen una eventual espera local de cuota. `tts.audio.first_byte` mide la
llegada del primer audio comprimido, no su reproducción. `voice.turn.metrics`
registra las métricas disponibles de LiveKit por mensaje: transcripción,
fin de turno, primer texto, primer audio y `e2e_latency_ms`. Esta última llega
hasta la salida de audio del agente; no garantiza el instante de escucha en
el navegador. No se registran frases ni respuestas en estos eventos.

La voz se decodifica progresivamente con el decodificador de LiveKit, sin
descargar primero todo el MP3. Se mantienen los 3 segundos de pausa para pensar.
El texto solo se entrega inmediatamente cuando no hay herramientas habilitadas
o están desactivadas con `tool_choice=none`. Si pueden llegar correcciones,
la narración espera a confirmar la respuesta completa para no leerlas en voz;
las llamadas de corrección ya recibidas se entregan sin esperar al final del
stream. No hay peticiones adicionales al modelo para conseguirlo.

Configuracion opcional en `.env`: `LOG_LEVEL=INFO`, `LOG_DIR=logs`,
`LOG_MAX_BYTES=5242880`, `LOG_BACKUP_COUNT=5`. La rotacion conserva un archivo
actual y cinco anteriores **por proceso**; archivos de procesos antiguos no
se eliminan automaticamente. No se comparte un archivo rotativo entre procesos.
En despliegues duraderos gestiona la retencion global con el recolector de logs
o una politica externa y protege el acceso a la carpeta. Los archivos se excluyen
de Git y Docker. Esto cubre el agente Python; no sustituye los logs de Next.js.

Para ver el archivo mas reciente en PowerShell:

```powershell
$latestLog = Get-ChildItem .\logs\agent-*.jsonl | Sort-Object LastWriteTime -Descending | Select-Object -First 1
Get-Content -LiteralPath $latestLog.FullName -Tail 50 -Wait
```

La configuracion no corrige por si sola los fallos del proveedor: permite
identificarlos y medir las esperas. Los JSONL pueden enviarse despues a Loki,
Elastic u otro recolector; no se ha configurado ningun servicio externo.

## Pausas al hablar

El agente espera aproximadamente **3 segundos de silencio detectado** antes de
responder. Una pausa corta puede generar un segmento de transcripción separado,
pero no debería cerrar tu turno. Retomar la voz reinicia la detección del final.

Puedes ampliar el margen en el `.env` de la raíz:

```env
TURN_END_SILENCE_SECONDS=4.0
```

Reinicia el agente después de cambiarlo. Un margen mayor permite pensar, pero
también hace más lenta la respuesta cuando realmente terminaste.

## Resolución de problemas

| Síntoma | Qué revisar |
|---|---|
| Error `extra_forbidden: database_url` | En la raíz debe llamarse `PROGRESS_DATABASE_URL` |
| La llamada conecta y nadie habla | Agente registrado, mismas credenciales LiveKit y `AGENT_NAME` vacío |
| Error de modelo no disponible | Selecciones de modelos en el ejemplo de la raíz y acceso de tu cuenta |
| Groq devuelve 413 o 429 | Tamaño de petición, límites y uso restante; el panel muestra la espera |
| No se guarda progreso | Ambas conexiones a la misma base y esquema aplicado |
| Tutor responde durante una pausa | Aumentar `TURN_END_SILENCE_SECONDS` y reiniciar el agente |
| No aparece la foto animada | Clave, plan y créditos de bitHuman; usar Ahmad o Sara como alternativa |
