# Proveedores, contexto y cuotas

Los identificadores siguientes reflejan la configuración del proyecto, no un catálogo actualizado ni una garantía de disponibilidad. Comprueba el acceso de tu cuenta antes de cambiar de modelo.

## Selección independiente por función

La compatibilidad depende de la función, no solo del proveedor seleccionado:

| Función | Implementación disponible | Configuración |
|---|---|---|
| Conversación del tutor | Groq, Google Gemini o DeepSeek | `LLM_PROVIDER=groq`, `google` o `deepseek` en el agente |
| Evaluación final de la llamada | Groq, Google Gemini o DeepSeek | `GRADING_PROVIDER=groq`, `google` o `deepseek` en el agente |
| Transcripción en inglés | Whisper mediante Groq | `GROQ_API_KEY` y `STT_MODEL` en el agente |
| Correcciones durante la llamada | Groq, Google Gemini o DeepSeek | `CORRECTION_PROVIDER` y, opcionalmente, `CORRECTION_MODEL` en el agente |
| Revisión escrita de bloques 1 y 4 de práctica B | Groq, Google Gemini o DeepSeek desde Next.js | `CORRECTION_PROVIDER` y, opcionalmente, `CORRECTION_MODEL` en el entorno web |
| Síntesis de voz del tutor | Edge TTS | Voces configuradas en el agente; sin clave adicional |
| Búsqueda web | Tavily | `TAVILY_API_KEY` en el agente |
| Transporte de audio | LiveKit Cloud o servidor propio | Las mismas credenciales LiveKit en agente y web |

Cada función se selecciona por separado. Por ejemplo:

```dotenv
# .env del agente
LLM_PROVIDER=deepseek
CORRECTION_PROVIDER=groq
CORRECTION_MODEL=openai/gpt-oss-20b
GRADING_PROVIDER=google
GOOGLE_GRADING_MODEL=gemini-3-flash-preview
```

```dotenv
# web/.env.local: corrector de ejercicios independientes
CORRECTION_PROVIDER=groq
CORRECTION_MODEL=openai/gpt-oss-20b
GROQ_API_KEY=tu_clave_privada
```

Configura la clave de cada proveedor seleccionado en el proceso que lo utiliza.
Para conversar se usa `LLM_MODEL`, `GOOGLE_LLM_MODEL` o `DEEPSEEK_LLM_MODEL`;
para evaluar, `GRADING_MODEL`, `GOOGLE_GRADING_MODEL` o `DEEPSEEK_GRADING_MODEL`.
Reinicia agente y web tras modificar su entorno. No hay cambios de base de datos.

En instalaciones anteriores, omitir `CORRECTION_PROVIDER` mantiene el corrector web
en DeepSeek y las tarjetas de llamada en el modelo de conversación. Defínelo
explícitamente en ambos entornos para separar las funciones. El corrector de llamada
solo recibe una respuesta al solicitar revisión; no analiza cada fragmento de voz.

Cambiar un proveedor no cambia los demás. No existe fallback automático entre
proveedores. Un fallo deja la revisión pendiente, no una nota perfecta; el texto
del ejercicio se conserva para reintentar. El caché distingue proveedor y modelo.
Los presupuestos locales limitan el tamaño enviado sin recortar silenciosamente
tu respuesta. No garantizan cuota ni acceso a todos los modelos de cada proveedor.

Consulta la [guía técnica de proveedores](https://github.com/shini3000/EnglishPracticing/blob/develop/docs/ai-providers.md) para los valores
predeterminados, límites y comportamiento de las correcciones en llamada.

## Conversación con DeepSeek V4.1 Flash

La API oficial sirve V4.1 Flash mediante el identificador `deepseek-flash`.
En el `.env` de la raiz configura:

```dotenv
LLM_PROVIDER=deepseek
DEEPSEEK_API_KEY=tu_clave_privada
DEEPSEEK_LLM_MODEL=deepseek-flash
GRADING_PROVIDER=deepseek
DEEPSEEK_GRADING_MODEL=deepseek-flash
```

Reinicia el agente. Con esa configuracion DeepSeek lleva conversacion y evaluacion
final, usando la misma clave y presupuestos compartidos cuando el modelo coincide.
Conserva `GROQ_API_KEY`: Whisper sigue utilizando Groq. La voz del avatar se elige manualmente.
LiveKit Cloud, las tarjetas y el progreso no cambian.
No hay fallback automatico ni llamadas a Gemini al elegir DeepSeek.
Si falta la clave se informa explicitamente; no se usa otro proveedor a escondidas.

Se usa el plugin OpenAI-compatible oficial de LiveKit y la API de DeepSeek,
sin intermediarios. El razonamiento esta desactivado para la conversacion por
voz. El presupuesto local es 32.000 tokens por solicitud (incluyendo herramientas
y reserva de salida de 1.024), hasta 48 turnos anteriores y 10 segundos maximos
de espera por cuota local. Estos valores no garantizan latencia del proveedor.

**La API de DeepSeek es de pago**, aunque su aplicacion de chat permita uso
gratuito. Revisa saldo y [precios oficiales](https://api-docs.deepseek.com/quick_start/pricing/).
Los limites `DEEPSEEK_*` son salvaguardas locales, no una cuota gratuita ni un
tope monetario garantizado. No actives recargas ni hagas pruebas reales si no
quieres consumir saldo. Para regresar usa `LLM_PROVIDER=groq` o `google`.

## Conversación con Gemini o Groq

El agente admite ambos proveedores sin cambiar las herramientas de práctica,
las correcciones escritas ni el progreso. Groq sigue encargado de Whisper: conserva su clave. La evaluación final se elige
por separado mediante `GRADING_PROVIDER`; no hay visión para elegir la voz del avatar.
No hay cambio automático de proveedor ni consumo de Google cuando eliges Groq.

Para usar Google AI Studio, instala `requirements.txt` y agrega en el `.env`
de la raíz (nunca en las variables públicas del frontend):

```dotenv
LLM_PROVIDER=google
GOOGLE_API_KEY=tu_clave_nueva
GOOGLE_LLM_MODEL=gemini-3-flash-preview
GOOGLE_HISTORY_TURNS=48
GOOGLE_MAX_REQUEST_TOKENS=32000
GOOGLE_MAX_COMPLETION_TOKENS=2048
```

Reinicia el agente. Para volver al modelo existente, usa `LLM_PROVIDER=groq`;
`LLM_MODEL` conserva el modelo de Groq y `GOOGLE_LLM_MODEL` el de Gemini.
Gemini conserva hasta 48 turnos anteriores dentro del presupuesto, frente a 3
con Groq; el diario persistente sigue guardando las evidencias completas.
El presupuesto local de 32.000 tokens incluye entrada, herramientas y reserva
de salida; no utiliza automaticamente toda la ventana del modelo. Cambiar de
Flash Lite a Flash no implica por si solo una ventana mayor ni mas cuota gratis.
Las cuotas mostradas para Flash Lite no son las de Gemini 3 Flash: verifica el
modelo exacto en AI Studio antes de planificar sesiones de 150 minutos.

Los presupuestos `GOOGLE_*` del ejemplo son límites locales ilustrativos, no
una promesa de cuota gratis. Ajusta RPM, RPD y TPM a lo mostrado en
[AI Studio](https://aistudio.google.com/). El contexto del modelo y la cuota por
minuto/día son distintos. La estimación local usa un tokenizador aproximado;
Google determina el consumo real. No se garantiza una práctica larga con el
plan gratuito. Si eliges Groq para evaluar, se aplica su presupuesto correspondiente.
Consulta los [modelos actuales](https://ai.google.dev/gemini-api/docs/models)
y [límites de cuota](https://ai.google.dev/gemini-api/docs/rate-limits).
Si compartiste una clave, revócala y genera otra antes de usarla.

## Ahorro de cuota de Groq

Cada petición incluye las reglas esenciales, el paso actual, evidencias breves y
hasta tres turnos anteriores. La respuesta actual y sus pares de herramientas se
conservan. No se consume otra petición para resumir todo el historial.

Se cuenta el tamaño localmente, se limita la salida y se ajusta la reserva con
el uso real informado por Groq. El contador se comparte entre procesos locales
de la misma clave/modelo mediante SQLite temporal. No puede conocer el consumo
desde otras computadoras o instancias.

Los límites conservadores incluidos en el ejemplo son:

```env
GROQ_TPM_BUDGET=7200
GROQ_TPD_BUDGET=180000
GROQ_RPM_BUDGET=24
GROQ_RPD_BUDGET=900
GROQ_MAX_REQUEST_TOKENS=3600
GROQ_MAX_COMPLETION_TOKENS=640
GROQ_MAX_WAIT_SECONDS=60
```

Estos valores **no aumentan la cuota del proveedor**. La generación especulativa
está desactivada; hay un único responsable de los reintentos, y no se repite una
respuesta que ya empezó. Si hace falta esperar, el cronómetro se pausa y el panel
lo indica. Una corrección escrita utiliza una invitación oral fija, sin otra
petición para narrar la tarjeta.

Una respuesta demasiado grande se trabaja en partes, sin recortarla silenciosamente.
La evaluación automática de toda una sesión puede quedar pendiente si su
transcripción o la cuota restante no caben: se conservan las métricas disponibles
y las evidencias del registro. No se presenta una muestra como evaluación completa.
El límite de audio de Whisper es independiente de los tokens del modelo.

### Uso de IA durante las prácticas

- El reloj tiene controles directos en pantalla (iniciar, pausar, continuar,
  terminar paso y finalizar) y guias fijas por etapa. No llaman al LLM. El avance
  requiere confirmacion del alumno; no certifica aprendizaje ni verifica por si
  solo que se haya realizado la tarea. Los comandos se aceptan solo del
  participante de la sesion, con deduplicacion y rechazo de pasos obsoletos.
- Gimnasia temporal reutiliza revisiones identicas del mismo alumno durante
  7 dias. La clave incluye modelo, version del corrector, idioma, rutina, paso,
  referencia y texto exacto o hash del audio. Reutilizar el mismo audio evita
  tambien transcribirlo otra vez. Cambiar esos datos requiere revision nueva.
  El reuso se guarda con fecha/hora nuevas, pero no es una evaluacion nueva
  ni evidencia independiente de dominio. El ID de modelo puede ser un alias:
  si cambia su version real, invalida el cache cambiando la version del corrector.
- La voz de la foto se elige explicitamente (Ahmad/Sara). Se elimino la llamada
  visual; `VISION_MODEL` queda como variable heredada sin uso. La animacion
  opcional bitHuman sigue siendo un servicio separado y puede consumir creditos.
- La busqueda pide fuentes sin sintesis de Tavily; el tutor prepara la respuesta.
  No se hacen busquedas por contar dias, guardar avances o calcular metricas.
- La evaluacion final sigue siendo una llamada necesaria para juicio global y
  errores no observados. Reutiliza citas/correcciones/explicaciones ya guardadas
  que realmente aparecen en la transcripcion: el evaluador solo referencia y
  clasifica las validas, sin volver a redactarlas. Si una es incorrecta o ambigua
  puede descartarla. No se reemplaza la evaluacion completa por un simple conteo.

La conversacion libre, la correccion contextual y la transcripcion de audio
siguen utilizando modelos. Texto pegado no llama a Whisper. Estadisticas,
fechas, persistencia y reglas de consolidacion permanecen en codigo.
El ahorro exacto depende del uso; no se garantiza un porcentaje ni cuota extra.
