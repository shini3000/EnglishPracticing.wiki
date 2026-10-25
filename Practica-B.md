# Práctica B: fluidez y resistencia

Los 55 minutos corresponden al plan completo; saltar preparación o bloques reduce su duración. Consulta también el [historial de correcciones](Historial-de-correcciones).

## Modalidad: Fluidez y resistencia (55 minutos)

En el selector previo a la llamada puedes elegir **Practica tipo A** (la practica
integral anterior, 145 minutos) o **Practica tipo B** (este plan de fluidez y
resistencia, 55 minutos). El diagnostico inicial permanece como opcion separada.

Selecciona **Practica tipo B** antes de llamar. Es una alternativa a la
practica diaria de 145 minutos y al diagnostico, no su reemplazo. Adapta el
[plan de referencia](https://github.com/shini3000/EnglishPracticing/blob/develop/prompts/curriculum/fluidez-real.md) en cinco bloques:

1. Gimnasia temporal, 7 min: misma rutina en presente, pasado y present perfect,
   seguida de un segundo contexto cotidiano.
2. Monologo con anclajes temporales, 10 min: circunloquio y ritmo comodo.
3. Input y replica, 15 min: escucha real, sintesis, contraste y ejemplo PREP.
4. Metodo 4–3–2, 15 min: 5 min de preparacion/reflexion, rondas de 4, 3 y 2 min,
   con dos descansos de 30 segundos. El panel distingue cada ronda y descanso.
5. Microauditoria, 8 min: produccion de 60–90 segundos, lectura de la transcripcion,
   hasta dos correcciones escritas, ensayo y transferencia a un contexto nuevo.

El horario suma 55 minutos, incluyendo 1 minuto de descanso; no equivale a 55
minutos hablando. El reloj no avanza de paso sin evidencia y confirmacion.
PREP ayuda a opiniones y STAR a narraciones. La progresion semanal se basa en
evidencia, no en alcanzar automaticamente la meta de enero del documento.
Repetir tres veces no demuestra dominio ni sustituye los repasos entre dias.
Las explicaciones mantienen el idioma nativo seleccionado; se practica en ingles.
La modalidad usa transcripcion, no activa grabacion de audio ni certifica
pronunciacion o cadencia. Las afirmaciones neurocientificas del archivo son
contexto del autor, no garantias del producto. Las pausas de STT siguen sujetas
a la deteccion de turnos configurada; la guia pide no interrumpir los monologos.

## Practica B: bloque 1 con llamada y transcripcion automatica

En Inicio o en la preparacion de la practica B abre **Gimnasia temporal**
(`/drill`). Ejecuta el agente Python y el frontend, escribe tu rutina, elige el
idioma de las explicaciones y pulsa **Empezar práctica**. Ese único botón
conecta la llamada, espera al agente y abre el micrófono. El cronómetro arranca
cuando la captura está lista, no mientras conecta; puedes cancelar la preparación.
Cuatro pasos: presente 1 min, pasado 2 min, present perfect 2 min y segundo
ejemplo 2 min. El texto aparece automaticamente por fragmentos, tras las pausas
y el procesamiento de Whisper; no es dictado palabra por palabra. Las pausas y
el fin del cronometro NO terminan el paso. Pulsa **Terminar y ver correcciones** para
cerrar el microfono, esperar la transcripcion final y solicitar revision escrita.
No hay respuestas habladas ni correcciones durante la captura.
Después de la revisión, **Continuar** inicia directamente el siguiente tiempo
sin reconectar manualmente. La cuarta ronda pide otra rutina antes de empezar.
Si falla la revisión se conserva el texto y se puede reintentar sin grabar de nuevo.

Next.js necesita las claves privadas `DEEPSEEK_API_KEY`,
`DEEPSEEK_LLM_MODEL=deepseek-flash` en `web/.env.local` o
`web/.env`; el entorno del agente en la raiz NO se carga automaticamente en la
web. Nunca uses prefijos `NEXT_PUBLIC_` para estas claves. Reinicia el frontend.
Requiere `DATABASE_URL` y la tabla `practice_journal` ya instalada.

El agente usa `GROQ_API_KEY` y `STT_MODEL` de la raiz para transcribir la llamada.
El endpoint web conserva la opcion de audio para clientes anteriores, que si
requiere `GROQ_API_KEY` en el entorno web. La pantalla nueva envia solo texto.
El audio se envia a Groq/Whisper y se descarta en la aplicacion; DeepSeek revisa
la transcripcion y devuelve tarjetas, sin TTS. El proveedor puede aplicar su
propia politica de retencion. Se guardan texto y revision del alumno autenticado
en el diario como `drill_review` (y `drill_attempt` por peticion nueva), no como evidencia independiente de dominio.
No modifica las estadisticas de llamadas ni certifica minutos de habla. Este
endpoint tiene limites independientes de los presupuestos del agente: 3 intentos
por minuto y 60 por 24h/alumno, incluidos fallos. La exclusión de peticiones
simultaneas es por proceso; en despliegues multirreplica usa un limitador
distribuido. No es un limite monetario garantizado y consume saldo de las APIs
y minutos de LiveKit. La sesion de captura no crea un LLM, TTS, avatar ni una
segunda evaluacion al colgar. Un fallo de STT impide revisar una captura incompleta.

Tras el cuarto paso puedes abrir la preparacion de llamada directamente en
el bloque 2, sin marcar artificialmente el bloque 1 como completado por voz.
Al recargar el ejercicio se reinicia su estado local; los envios guardados
permanecen en el diario. El texto no enviado se pierde al salir; si se corta la
conexion, lo ya recibido permanece en pantalla mientras no cierres la pagina.

## Navegación y bloques autónomos

Al abrir la práctica B, `/practice-b` muestra sus cinco bloques y permite entrar
directamente a cualquiera. Gimnasia temporal y la preparación de llamada también
muestran el selector. Durante la llamada, «Ir a este bloque» cambia al comienzo
del bloque elegido tras confirmarlo; no completa los pasos omitidos ni recupera
el minuto exacto de una sesión anterior. El cambio queda registrado como navegación,
no como evidencia de aprendizaje. Confirma el tema para iniciar el nuevo cronómetro.

La entrada `/practice-b` muestra tarjetas visibles en dos columnas (una en móvil)
con los cinco bloques, su duración y acceso directo. Durante la práctica,
la navegación de bloques está en el borde izquierdo como una guía de rayas:
el bloque actual tiene una marca más larga. Al pasar el mouse o enfocar con Tab
se muestran el nombre y la duración o el paso actual. En móvil se usa el menú
«Bloques», sin depender de hover. Se mantienen las confirmaciones de cambio.

El bloque 3, Input activo con réplica inmediata, abre `/practice-b/input`, **sin
llamada**. Elige un video o podcast real en otra pestaña y sigue las instrucciones:
escucha (5 min), síntesis (3), postura (3) y PREP (4). El cronómetro se inicia,
pausa, reinicia y avanza manualmente; llegar a cero no corta la respuesta.
No abre micrófono, no transcribe, no usa LLM y no certifica aprendizaje ni guarda
evidencia evaluada. Desde una llamada, «Abrir bloque 3 sin llamada» termina la
conexión antes de navegar; el bloque 4 continúa con transcripción y corrección escrita.

El bloque 4 ahora abre `/practice-b/agility`: cinco minutos opcionales de preparación,
rondas de 4/3/2 minutos sobre la misma pregunta y dos descansos de 30 segundos.
La preparación sirve para elegir una postura y anotar palabras clave: todavía
no activa el micrófono ni la transcripción. Puedes pasar directamente a la primera
ronda sin esperar a que termine; la captura comienza al iniciar esa ronda.
Como el bloque 1, usa una conexión LiveKit **solo para transcripción en inglés**;
no hay conversación, TTS ni evaluación adicional al colgar. Cada ronda se cierra
explícitamente y se revisa por escrito mediante el mismo servicio de correcciones,
con caché separada por ejercicio y límites compartidos. El descanso comienza al
cerrar el micrófono, sin esperar la respuesta del modelo. Al terminar la última
ronda se desconecta la captura. Las revisiones se guardan por alumno como ensayos
del bloque 4 y se distinguen de Gimnasia temporal en Progreso; no certifican dominio,
pronunciación ni cadencia. Los enlaces antiguos de llamada se redirigen al ejercicio.

El reconocimiento de voz está fijado a inglés, sin detección automática, tanto en
el tutor como en Gimnasia temporal. Para preguntar en otro idioma, usa el chat de
texto de la llamada con el tutor. El idioma nativo de las explicaciones no cambia.
Esto orienta el reconocimiento a inglés; no detecta ni rechaza de forma infalible
el audio hablado en otro idioma.

## Recorrido en la app Android

En **Práctica B → Ver los cinco bloques** están los mismos cinco bloques y tiempos.
Gimnasia temporal y agilidad admiten grabación o texto con revisión escrita; el
input es autoguiado y los otros dos bloques abren una llamada con el tutor.
La interfaz Android es nativa y no utiliza las rutas del navegador descritas arriba.
Consulta [Android](Android#10-utilizar-práctica-b-perfil-y-preferencias) para los pasos,
los permisos y el comportamiento del audio al ocultar la app.
