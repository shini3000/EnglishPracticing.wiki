# Instalación y ejecución local

Para la app nativa, consulta [Android: configurar y compilar tu APK personal](Android).
Los pasos de esta página preparan la web y el agente.

## Requisitos

- Python 3.13.
- Node.js 20 o posterior y pnpm; el proyecto declara pnpm 9.15.9.
- Un proyecto de [LiveKit](https://cloud.livekit.io/).
- Claves de [Groq](https://console.groq.com/keys) y [Tavily](https://app.tavily.com/).
- PostgreSQL para las cuentas y el progreso; el frontend utiliza el driver de [Neon](https://neon.com/).
- Opcional: API de bitHuman para el avatar con foto.

Los servicios tienen cuotas independientes. Una sesión de 150 minutos no está
garantizada por sus planes gratuitos ni implica que se pueda practicar esa duración
todos los días del mes sin agotar algún servicio.

## Ejecutar localmente en Windows

Desde la raíz del proyecto, crea el entorno si todavía no existe:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

if (-not (Test-Path .env)) { Copy-Item .env.example .env }
if (-not (Test-Path web/.env.local) -and -not (Test-Path web/.env)) {
    Copy-Item web/.env.example web/.env.local
}
```

Edita los archivos de entorno y sustituye los placeholders antes de iniciar.
Si no utilizas una opción, déjala comentada o elimina su línea; no dejes una
conexión de ejemplo como si fuera real.

Si configuraste la base de datos, aplica el esquema idempotente:

```powershell
.\.venv\Scripts\python.exe scripts\apply_schema.py
```

**Terminal 1 — agente**, desde la raíz:

```powershell
.\.venv\Scripts\python.exe main.py download-files
.\.venv\Scripts\python.exe main.py dev
```

Espera a que aparezca `registered worker`. La instalación y descarga se hacen
al preparar el entorno; los siguientes arranques solo necesitan `main.py dev`.

**Terminal 2 — sitio**:

```powershell
cd web
pnpm install
pnpm dev
```

Abre [http://localhost:3000](http://localhost:3000), entra con tu cuenta de Clerk
verificada, selecciona idioma nativo, modo y personaje, y permite el micrófono.
La misma cuenta recupera su historial en otro dispositivo; el nombre no es la
identidad. Detén cada proceso con `Ctrl+C`.

`main.py console` sirve para probar audio en la terminal; no sustituye al agente
en modo `dev` que atiende las llamadas del sitio.


Continúa con [Configuración y cuentas](Configuracion-y-cuentas). La web autenticada requiere PostgreSQL; el agente por sí solo admite conversación sin persistencia.
