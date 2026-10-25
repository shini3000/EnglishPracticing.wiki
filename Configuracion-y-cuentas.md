# Configuración, cuentas e idiomas

## Configuración de entorno

Hay **dos archivos independientes**; no se sincronizan automáticamente.

| Ubicación | Variables |
|---|---|
| Raíz: `.env` | LiveKit, Groq, Tavily, modelos, límites y tolerancia a pausas |
| Raíz: `.env`, opcionales | `PROGRESS_DATABASE_URL`, `BITHUMAN_API_SECRET` |
| Frontend: `web/.env.local` | LiveKit, `DATABASE_URL`, `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `CLERK_AUTHORIZED_PARTIES`, `AGENT_NAME` vacío |
| Frontend, opcionales | `AVATAR_PASSCODE` |

Usa [.env.example](https://github.com/shini3000/EnglishPracticing/blob/develop/.env.example) para el agente y
[web/.env.example](https://github.com/shini3000/EnglishPracticing/blob/develop/web/.env.example) para el sitio. El frontend también admite
`web/.env` si ya lo estás usando; evita crear valores contradictorios en otro
archivo de mayor prioridad.

Las tres credenciales LiveKit deben coincidir en ambos archivos.
`PROGRESS_DATABASE_URL` y `DATABASE_URL` apuntan a la misma base, con nombres
distintos. **No pongas `DATABASE_URL`, `CLERK_*` ni `AGENT_NAME` en el
`.env` de la raíz:** el agente rechaza campos desconocidos.

El acceso usa **cuentas individuales de Clerk**, no `APP_PASSCODE` (ya no se usa).
Cada identidad se vincula a un UUID interno; las prácticas, vocabulario,
correcciones y estadísticas se consultan solo para esa persona. La foto del
menú abre la gestión de cuenta de Clerk. Cualquier persona que complete el
registro e inicie sesión puede practicar, sin listas manuales de usuarios.
`AVATAR_PASSCODE` sigue protegiendo la carga de fotos opcional.
Mantén `AGENT_NAME` vacío para asignar automáticamente el agente a las salas.

Antes de arrancar esta versión, configura Clerk y aplica la ampliación del
esquema. **No se vincula el progreso anterior por nombre ni correo.** Consulta
[configuración y migración segura de cuentas](https://github.com/shini3000/EnglishPracticing/blob/develop/docs/authentication.md).

Los modelos y valores disponibles se documentan en los archivos de ejemplo. `VISION_MODEL` es una variable heredada sin uso; la voz del avatar se elige manualmente. No publiques archivos con secretos.

## Idiomas y perfil

En la **web**, desde **tu avatar de Clerk → Preferencias**, cada cuenta elige su idioma nativo: **Español** o
**English**. Esa preferencia cambia la interfaz, los mensajes de Clerk y el idioma
de las explicaciones del tutor. El idioma de aprendizaje permanece fijo en **inglés**;
no tiene selector. El formulario se abre dentro de la ventana de cuenta de Clerk,
sin una pestaña «Perfil» adicional en la navegación. Los apartados de cuenta y seguridad
siguen gestionados por Clerk. `/profile` se conserva para enlaces directos desde las
prácticas. Las preferencias se cargan al abrir su apartado, con esqueleto y reintento;
no al renderizar el avatar. Se guardan en Postgres por usuario, no en `localStorage` ni en una
variable global. Las nuevas llamadas y revisiones toman el idioma del perfil desde
el servidor; las respuestas, citas y correcciones anteriores no se traducen ni se
reescriben. El micrófono sigue transcribiendo exclusivamente en inglés.

En instalaciones existentes aplica una vez la migración aditiva (no borra progreso):

```powershell
.\.venv\Scripts\python.exe scripts/apply_schema.py --profile-preferences
```

En una base nueva, el esquema completo ya incluye esa tabla. La web usa `next-intl`
con catálogos locales ES/EN y las mismas rutas; solo se carga el catálogo del idioma
activo. No se usa IA ni una API de traducción para la interfaz. La lectura de las
preferencias se reutiliza dentro de cada petición, nunca entre cuentas. Para mantener
las traducciones, consulta [la guía de internacionalización](https://github.com/shini3000/EnglishPracticing/blob/develop/web/i18n/README.md).


## Registro y seguridad

Clerk gestiona el registro y las sesiones; la aplicación vincula cada cuenta a un UUID interno. Las consultas usan la identidad validada por el servidor, no un nombre ni un `learnerId` enviado por el navegador. No se requiere una lista manual de usuarios permitidos.

La guía técnica de [autenticación y migración](https://github.com/shini3000/EnglishPracticing/blob/develop/docs/authentication.md) conserva los pasos de configuración, enlace seguro de historiales antiguos y límites de revocación. La [guía de internacionalización](https://github.com/shini3000/EnglishPracticing/blob/develop/web/i18n/README.md) describe cómo mantener los catálogos.

## Perfil y preferencias en Android

En la app nativa abre **Mi perfil → Preferencias**. La cuenta, seguridad y datos
personales se gestionan con Clerk. El idioma nativo se guarda en el mismo perfil
de servidor que usa la web, pero **no cambia la interfaz Android**, que permanece
en español. Solo cambia las próximas explicaciones y correcciones. El inglés
sigue fijo como idioma de práctica.

El cliente carga las preferencias al abrirlas, permite reintentar y confirma el
guardado únicamente tras la respuesta del servidor. La app requiere Native API
en tu instancia Clerk. Consulta [la guía Android](Android) para configurar y
compilar tu cliente sin poner secretos del servidor en la APK.
