# Android: configurar y compilar tu APK personal

English Practicing tiene un cliente **nativo en Kotlin y Jetpack Compose**, sin
WebView. El teléfono muestra la interfaz y gestiona el audio; los agentes Python,
la API Next.js y las credenciales de los proveedores permanecen en tu servidor.

Cada persona administra su propia infraestructura y compila su propia APK.
**No hay una APK pública, un servidor compartido ni un horario del autor.** Los
nombres de dominio de esta guía son ejemplos que debes reemplazar por los tuyos.

## 1. Qué está disponible

| Función | Android |
|---|---|
| Cuentas | Crear cuenta, iniciar sesión y cerrar sesión con Clerk |
| Perfil | Datos personales, gestión de cuenta, seguridad y preferencias |
| Llamadas | LiveKit, micrófono, silenciar, finalizar, transcripción y correcciones |
| Práctica B | Cinco bloques con pasos, cronómetros y accesos independientes |
| Ejercicios orales B | Grabación o texto escrito y revisión solicitada explícitamente |
| Práctica A y diagnóstico | Acceso a la llamada de cada modalidad |
| Mi progreso | Resumen, aprendizaje, m�tricas con gr�ficas, sesiones y actividad |
| Interfaz | Fija en español; elegir otro idioma nativo no cambia los menús Android |

Las preferencias y las revisiones guardadas utilizan la misma cuenta y base de
datos que la web. La app todavía no reproduce todas las pantallas de estadísticas,
consulta de historial diario, avatares y administración de la web.

La versión del cliente Android es **0.5.0**; no es un anuncio de publicación de
una APK ni una versión nueva de las imágenes Docker.

## 2. Preparar tus servicios

Necesitas un backend propio accesible por **HTTPS**, una instancia Clerk con
Native API habilitada, un proyecto LiveKit y una base de datos compatible con el
acceso del proyecto. Configura también los proveedores de IA que vayas a utilizar.
Consulta [Instalación](Instalacion), [Cuentas y configuración](Configuracion-y-cuentas)
y [Proveedores y cuotas](Proveedores-y-cuotas).

La API y el agente deben usar el mismo proyecto LiveKit y la misma base de datos.
Las claves privadas van en sus entornos de servidor. La app solo necesita la URL
HTTPS del backend y la clave **publicable** de Clerk; no necesita la clave secreta
de Clerk, las claves de IA ni el secreto LiveKit.

Los agentes no se ejecutan en el teléfono. Para practicar, tu servidor debe estar
encendido y el worker debe estar conectado a LiveKit. Si programas encendido o
apagado, elige tus propias horas y zona horaria; no existe un horario predefinido.

## 3. Obtener una revisión compatible

En el equipo de desarrollo:

```powershell
git clone https://github.com/shini3000/EnglishPracticing.git
cd EnglishPracticing
git switch develop
```

Usa el backend y el agente de una revisión compatible con el cliente. No asumas
que una imagen de una versión anterior ya contiene los endpoints o los cambios
de autenticación nativa. La opción siguiente construye los dos componentes desde
el mismo checkout, sin publicar imágenes ni incluir credenciales.

Si ya tienes un backend compatible, puedes ir al paso 5.

## 4. Backend Docker propio para Android

La [plantilla VPS](https://github.com/shini3000/EnglishPracticing/tree/develop/deploy/vps)
publica solo `/api/*` por HTTPS mediante Caddy. El agente no publica puertos de
entrada. Next.js continúa atendiendo la API internamente, aunque sus páginas web
no sean públicas en este despliegue.

### 4.1. Entornos y esquema

Sigue [Instalación](Instalacion) para crear los archivos de entorno y aplicar el
esquema. En particular:

- `.env` del agente: LiveKit, proveedores, Groq para transcribir, Tavily y
  `PROGRESS_DATABASE_URL`.
- `web/.env.local` o `web/.env`: LiveKit, Clerk, `DATABASE_URL` y el proveedor de
  corrección escrita. No pongas los campos exclusivos de la web en el entorno del agente.
- Usa tu propio DNS y configura HTTPS. Nunca publiques los archivos de entorno.

La plantilla incluye un preparador de archivos privados. Requiere las dependencias
Python del proyecto y que esos entornos estén completos. Desde la raíz, reemplaza
el dominio de ejemplo por tu DNS:

```powershell
.\.venv\Scripts\python.exe deploy/vps/prepare-env.py --domain backend.example.com --image-tag local
```

Genera `deploy/vps/.env`, `agent.env` y `web.env`, ignorados por Git. No sobrescribe
archivos existentes: si ya los tienes, revisa y actualiza sus valores privados.
Verifica también el proveedor seleccionado en cada entorno.

### 4.2. Construir imágenes desde el código actual

Con Docker usando contenedores Linux y desde la raíz del repositorio:

```powershell
docker build -t english-practicing-agent:local .
docker build -t english-practicing-web:local -f web/Dockerfile .
```

Compila en un equipo con memoria suficiente, separado de las sesiones de voz.
Si el VPS es pequeño, construye en otro equipo para la arquitectura de tu servidor
y transfiere las imágenes con `docker save` / `docker load`. No copies los entornos
privados dentro de las imágenes. Consulta [Docker, CI y versiones](Docker-CI-y-versiones).

### 4.3. Iniciar los contenedores

En tu servidor, coloca las imágenes construidas y los archivos `compose.yaml`,
`Caddyfile`, `.env`, `agent.env` y `web.env` de la plantilla en una carpeta privada.
En `.env`, `IMAGE_TAG=local` satisface la configuración base; `DOMAIN` debe ser tu DNS.

Crea en esa carpeta `compose.local.yaml` con este contenido:

```yaml
services:
  agent:
    image: english-practicing-agent:local
    pull_policy: never
  web:
    image: english-practicing-web:local
    pull_policy: never
```

En Linux, desde esa carpeta:

```bash
chmod 600 .env agent.env web.env
docker compose -f compose.yaml -f compose.local.yaml config --quiet
docker compose -f compose.yaml -f compose.local.yaml up -d --wait
docker compose -f compose.yaml -f compose.local.yaml ps
```

No necesitas ejecutar `docker compose pull` para las dos imágenes locales. El
proxy sí necesita descargar su imagen si aún no está disponible. Conserva ambos
archivos Compose al actualizar este despliegue.

Abre TCP 80 y 443 para Caddy y limita SSH a tus administradores. Comprueba el TLS,
el estado saludable de la API y el mensaje `registered worker` del agente.
En esta variante, `/` y `/login` públicos devuelven 404; `/api/profile` y
`/api/token` sin autenticación devuelven 401. No expongas el puerto interno 3000.
La [guía VPS](https://github.com/shini3000/EnglishPracticing/blob/develop/deploy/vps/README.md)
detalla los entornos y verificaciones. Elige tú el proveedor y la programación de la VM.

## 5. Habilitar el acceso nativo en Clerk

En el Dashboard de **tu aplicación Clerk**:

1. Abre la configuración y localiza **Native applications / Native API**.
2. Habilita Native API y permite el registro de usuarios según tu configuración.
3. Copia la **Publishable key** de esa misma instancia para el cliente Android.
4. Mantén su Secret key únicamente en el backend.

No mezcles instancias de desarrollo y producción. Puedes probar primero el acceso
por correo. Si habilitas Google u otro proveedor social, completa también los
requisitos de Android/OAuth de ese proveedor y del SDK Clerk.

La API valida las sesiones Bearer de Android. Las rutas móviles permitidas y sus
métodos se declaran explícitamente; las solicitudes con cookies u Origin conservan
las comprobaciones de navegador. No desactives globalmente esa validación.

## 6. Instalar las herramientas Android

En el ordenador donde compilarás:

1. Instala **JDK 17** y comprueba `java -version`.
2. Instala Android Studio o las herramientas oficiales de línea de comandos.
3. En SDK Manager instala **Android SDK Platform 36**, **Build Tools 35.0.0** y
   **Android SDK Platform-Tools**. Para el emulador instala también Emulator y una imagen Android.
4. Abre la carpeta `movil/android` en Android Studio y selecciona JDK 17 para Gradle.
5. Deja que Android Studio genere `local.properties` con la ruta del SDK. Desde
   terminal puedes configurar `ANDROID_HOME` o `sdk.dir` en ese archivo privado.

El SDK se instala en tu ordenador, no en el teléfono ni en el VPS. El teléfono
solo recibe la APK. No necesitas instalar Gradle globalmente: el proyecto trae
su Wrapper. La primera sincronización necesita Internet para las dependencias.

El mínimo del teléfono es **Android 8.0 / API 26**. El proyecto compila contra API 36.

## 7. Configurar tu cliente Android

Desde la raíz del repositorio:

```powershell
cd movil/android
if (-not (Test-Path mobile.properties)) {
    Copy-Item mobile.properties.example mobile.properties
}
```

Edita ese archivo local:

```properties
API_BASE_URL=https://backend.example.com
CLERK_PUBLISHABLE_KEY=
```

Reemplaza el dominio y pega tu clave publicable en la segunda línea. La URL debe
ser un origen HTTPS, sin `/api`, parámetros, credenciales ni fragmentos.
`mobile.properties` está ignorado por Git. Sin URL y clave configuradas, la app
muestra acceso sin configurar; no se conecta a un servicio del autor.

La URL y la clave publicable quedan incluidas en tu APK personal. Las contraseñas
y los tokens de sesión no se escriben en el código: inicias sesión dentro de la
app. Nunca pongas aquí secretos del servidor ni claves de firma.

## 8. Compilar y comprobar

Desde `movil/android`, en PowerShell:

```powershell
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

En macOS/Linux usa `sh ./gradlew`. El resultado instalable para uso personal es:

```text
movil/android/app/build/outputs/apk/debug/app-debug.apk
```

La APK debug está firmada para desarrollo. `assembleRelease` activa R8 y reducción
de recursos, pero la salida release no tiene una firma de distribución configurada.
No necesitas publicar la app en una tienda para instalar la APK debug en tu equipo.
Las APK y los archivos de firma están ignorados por Git.

## 9. Instalar y probar

### Emulador

Crea y arranca un dispositivo virtual desde Android Studio. Una imagen Android 11
sirve para comprobar la interfaz; un emulador no reproduce el procesador ni las
restricciones de batería de tu teléfono. Usa `:app:installDebug` o arrastra la APK
a la ventana del emulador.

### Teléfono

Activa las opciones de desarrollador y depuración USB, conecta el dispositivo y
autoriza el ordenador. Desde la carpeta Android:

```powershell
adb devices
.\gradlew.bat :app:installDebug
```

Si `adb` no está en PATH, usa el ejecutable de Platform-Tools de tu SDK. También
puedes transferir la APK e instalarla permitiendo instalaciones desde esa aplicación.
Si hay varios dispositivos conectados, selecciona uno para la instalación.

Abre la app, crea tu cuenta o inicia sesión, permite el micrófono y prueba una
llamada con tu backend encendido. Verifica que escuchas al tutor y que responde;
una compilación correcta o un contenedor Running no sustituyen esa prueba.

## 10. Utilizar práctica B, perfil y preferencias

En **Práctica B → Ver los cinco bloques**:

| Bloque | Tiempo orientativo | Funcionamiento |
|---|---|---|
| Gimnasia temporal | 7 min | Misma rutina en presente, pasado y present perfect; después una segunda rutina. Grabación o texto y revisión escrita. |
| Monólogo con anclajes | 10 min | Llamada directa al bloque con tutor. Espera la devolución antes de continuar al input. |
| Input activo con réplica | 15 min | Escucha, síntesis, postura y PREP. Puedes abrir material HTTPS externo y volver al cronómetro. Sin grabación ni evaluación del clip. |
| Agilidad y síntesis | 15 min | Preparación, rondas 4–3–2 con las mismas ideas y dos descansos de 30 segundos. Revisión escrita solicitada por el usuario. |
| Microauditoría | 8 min | Llamada directa al bloque final para priorizar errores y transferir correcciones a otro contexto. |

En los ejercicios grabados el audio se envía al servidor solo al pulsar
**Revisar respuesta**. También puedes escribir la respuesta. El cronómetro avisa,
pero no corta una idea al llegar a cero. Al ocultar la app o bloquear la pantalla,
la grabación autónoma se cierra. El audio se mantiene para reintentar durante esa
sesión; se elimina al avanzar, reiniciar el bloque, cerrar sesión o iniciar otro proceso.

El recorrido local no sobrevive al cierre del proceso. Las revisiones guardadas
persisten en la base de datos y pertenecen a esa cuenta. Recorrer los pasos o
repetir una respuesta no certifica aprendizaje o dominio.

**Mi perfil** abre cuenta, datos personales, seguridad y **Preferencias**. El idioma
nativo puede ser español o inglés; se comparte con la web y se aplica a las
próximas explicaciones y correcciones. **La interfaz Android siempre permanece en
español**, incluso al seleccionar English. El inglés sigue fijo como idioma de práctica.

## 11. Solución de problemas y límites

| Problema | Qué comprobar |
|---|---|
| Acceso sin configurar | URL y clave publicable en `mobile.properties`; recompilar tras cambiarlas. |
| Clerk no carga o no permite registro | Native API, registro habilitado, conexión y misma instancia que el backend. |
| No conecta o aparece 401/403 | Backend HTTPS encendido, certificado válido, sesión, revisión compatible y reglas Bearer explícitas. No resuelvas el fallo abriendo todas las rutas sin autenticación. |
| El tutor se desconecta | Logs del agente, registro del worker, credenciales de sus proveedores y versión de código. |
| No abre el micrófono | Permiso Android, otra app usando audio, dispositivo/emulador y app visible para grabación autónoma. |
| No guarda preferencias | Conectividad, base de datos/esquema y sesión. Un error no se presenta como guardado. |
| No se revisa el ejercicio | Servidor y proveedor de corrección configurados, tamaño del audio/texto y cuotas. Conserva la respuesta para reintentar. |
| Instalar una actualización falla por firma | Usa la misma firma de desarrollo. Desinstalar una APK anterior puede borrar datos locales y la sesión. |

Se han comprobado compilación debug/release, lint, nueve pruebas unitarias y
pantallas en un emulador Android 11, además de acceso y guardado autenticado de
preferencias. Siguen pendientes pruebas completas de voz, grabación/revisión,
reconexión, batería y rendimiento en un teléfono físico. No se garantiza ausencia
de bloqueos en un modelo concreto por cumplir el Android mínimo.

No publiques tus entornos, APK personal, direcciones privadas, claves, cookies,
audios o transcripciones. Para detalles de diagnóstico consulta
[Logs y solución de problemas](Logs-y-solucion-de-problemas).

[Volver al inicio](Home) · [Código Android](https://github.com/shini3000/EnglishPracticing/tree/develop/movil/android)

## Mi progreso

Desde el inicio pulsa **Ver mi progreso**. Encontrar�s cinco pesta�as:

- **Resumen:** nivel estimado, totales, racha, fortalezas, prioridades y correcciones.
- **Aprendizaje:** vocabulario y estructuras, evidencias, repasos y evoluci�n por d�a.
- **M�tricas:** valores, cambios y gr�ficas; expande una m�trica para ver sus mediciones.
- **Sesiones:** llamadas con sus m�tricas, devoluci�n y correcciones.
- **Actividad:** llamadas y ejercicios independientes, con transcripci�n y revisi�n guardadas.

M�tricas y Sesiones permiten filtrar todas las llamadas, las �ltimas 5 o 10,
o los �ltimos 7 o 30 d�as. Los totales, el nivel y la trayectoria global conservan
su c�lculo general. Las mediciones ausentes no se convierten en cero ni se unen
con una l�nea a trav�s del hueco. Los ejercicios independientes aparecen en
Actividad y no se cuentan como llamadas.

El cliente solicita `GET /api/mobile-progress?window=all` (tambi�n `last-5`,
`last-10`, `week` o `month`) con la sesi�n Clerk. El servidor determina la cuenta,
consulta los mismos m�dulos que la web y devuelve los datos en espa�ol. La
petici�n no llama a proveedores de IA ni cambia registros. Requiere un backend
con esta ruta: actualizar solo la APK no basta.

No hay sondeo continuo: **Actualizar** vuelve a consultar. Si falla la conexi�n
se conservan los �ltimos datos cargados y se muestra el error. Aprendizaje y
Actividad avisan cuando su consulta no est� disponible. Cambiar de cuenta borra
el progreso cargado de la anterior.
