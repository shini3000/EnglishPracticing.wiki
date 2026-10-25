# Arquitectura e interfaz

## Arquitectura

El navegador se conecta a una sala LiveKit. El sitio Next.js valida el acceso y
firma el token; el agente Python escucha y conduce la práctica.

```text
Micrófono → Silero VAD → Whisper en Groq → LLM configurado → Edge TTS → Altavoces
                                              ↓
                                  Tarjetas escritas y cronómetro
                                              ↓
                                  Registro acumulativo en Postgres
```

Ahmad y Sara son avatares dibujados en el navegador. Una foto animada mediante
bitHuman es opcional y puede requerir un plan de pago y créditos adicionales.
La web requiere base de datos para identificar alumnos y guardar progreso; sin ella
no crea llamadas autenticadas. El agente utilizado por separado puede conversar sin persistencia. Sin bitHuman, funcionan los personajes
incluidos.

## Uso necesario de modelos y ahorro

### Navegación y carga del progreso

Prácticas muestra las opciones después de verificar la cuenta y el perfil;
no espera al análisis completo del historial. Sus cuatro indicadores se cargan
por separado mediante una sola consulta de cuatro columnas sobre las últimas
200 sesiones, con las mismas reglas de nivel y racha que Mi progreso. Si ese
resumen falla, las prácticas permanecen disponibles y no se muestran ceros falsos.

Al navegar entre Prácticas y Mi progreso aparecen esqueletos que respetan el
diseño de destino, con anuncios accesibles y sin animación si se solicita reducir
movimiento. En Mi progreso, aprendizaje, historial y estadísticas se cargan
independientemente y las consultas independientes se ejecutan en paralelo.
No se comparte una caché de datos personales entre usuarios ni se omite la
verificación de sesión. Estas cargas no llaman a modelos de IA. El modo de
desarrollo aún puede tardar más en compilar la primera visita que una imagen
de producción ya construida.

El paso de Gimnasia temporal al bloque 2 muestra un aviso de navegación en el
enlace y un esqueleto de la preparación de llamada mientras carga `/call`.
La carga no inicia llamadas ni abre el micrófono; conserva `practice=fluency`
y `start=anchors` para continuar en el bloque previsto.

La web usa `next/dynamic` (incluido en Next.js, sin librerías adicionales) para
cargar la interfaz de llamada cuando hay conexión, el diálogo de foto al abrirlo
y los visualizadores aura/grid/radial/wave solo cuando se renderiza esa variante.
Hay avisos de carga y se puede terminar la llamada mientras carga su interfaz.
La preparación, el proveedor de sesión y la recepción de progreso permanecen
disponibles desde el inicio. Esto difiere código del navegador, no reduce por sí
solo el consumo de API ni acelera las consultas a la base de datos.


Consulta [Práctica B](Practica-B) para navegación de bloques e [Historial de correcciones](Historial-de-correcciones) para el espacio de revisión.

## Cliente Android nativo

```mermaid
flowchart LR
    A[Android] -->|Sesión Clerk y HTTPS| API[API Next.js]
    API -->|Token de sala| A
    A <-->|Audio| LK[LiveKit]
    LK <--> AG[Agente Python]
    API --> DB[(PostgreSQL)]
    AG --> DB
    AG --> IA[Proveedores de IA y voz]
```

`movil/android` utiliza Kotlin y Jetpack Compose, sin WebView. Clerk gestiona la
sesión en el teléfono; el cliente envía su token Bearer por HTTPS a las rutas
móviles explícitas de Next.js. La API valida la identidad y entrega el acceso
LiveKit. El worker Python y las claves de proveedores permanecen en el servidor.

La misma API conserva preferencias y revisiones por cuenta para web y Android.
El despliegue móvil puede publicar únicamente `/api/*` con Caddy y mantener
internas las páginas web. La interfaz Android está fija en español; su idioma de
recursos es independiente de la preferencia de explicaciones. Consulta
[Android](Android) para el despliegue y la compilación de cada APK personal.
