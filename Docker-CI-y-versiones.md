# Docker, CI y versiones

## Versiones publicadas

La versión **1.3.0** añade interfaz en español e inglés, preferencias por alumno
desde Clerk, historial de correcciones por día y mejoras de voz y práctica.
Consulta [las notas de versión](https://github.com/shini3000/EnglishPracticing/blob/develop/CHANGELOG.md#130---2026-10-23), incluido el
esquema adicional de preferencias para instalaciones existentes.

La primera versión estable fue **1.0.0**. Las versiones estables se publican
solo por decisión manual; subir un commit no aumenta el número. En GitHub,
**Actions → Release → Run workflow**, elige `patch` (corrección), `minor`
(funcionalidad compatible) o `major` (cambio incompatible). El pipeline calcula
el siguiente número, valida el proyecto y publica ambas imágenes con la misma
versión, además de una Release con notas. El workflow debe existir en la rama
predeterminada para que aparezca el botón. También se puede lanzar subiendo
una etiqueta Git `v1.0.0`, `v1.0.1`, etc.

```text
ghcr.io/shini3000/english-practicing-agent:1.3.0
ghcr.io/shini3000/english-practicing-web:1.3.0
```

`develop` sigue siendo una etiqueta móvil para pruebas. Las versiones numeradas
no se sobrescriben mediante el pipeline. Las claves privadas se proporcionan
al ejecutar el contenedor, nunca al construirlo.
Consulta [lanzamientos y recuperación ante fallos](https://github.com/shini3000/EnglishPracticing/blob/develop/docs/ci-cd.md#versiones-estables-manuales).

## Despliegue y procedencia

### GitHub Actions e imágenes Docker

El workflow de GitHub Actions ejecuta las pruebas de Python y web, comprueba la
compilación y después construye imágenes separadas para el agente y la web.
En pushes a `develop`, `main` o `master` de este fork publica ambas imágenes en
GHCR, después de probarlas, usando el token temporal de GitHub. Los pull requests
no publican. No despliega ni necesita tus claves reales de LiveKit o de IA.

Imágenes: `ghcr.io/shini3000/english-practicing-agent:develop` y
`ghcr.io/shini3000/english-practicing-web:develop`. También hay etiquetas por SHA
para fijar una versión. Tus credenciales se proporcionan solo al ejecutar los
contenedores, mediante `--env-file` u otro mecanismo de secretos del servidor;
no forman parte de la imagen publicada.

En una ejecución manual puedes activar `export_images` para descargarlas como
artefactos con un día de retención. No se guardan imágenes en cada push.
Consulta [CI e imágenes Docker](https://github.com/shini3000/EnglishPracticing/blob/develop/docs/ci-cd.md) para ver las etapas, comandos
locales, el check obligatorio y los límites de las pruebas.

El frontend y el agente se despliegan por separado; sus variables también deben
configurarse por separado en el alojamiento. No reutilices sin revisar las referencias
de despliegue del autor original en `livekit.toml` o en los documentos históricos.

Fork de [Asad-Mhmood/EnglishTutor](https://github.com/Asad-Mhmood/EnglishTutor).
La documentación histórica adicional se conserva en [ARCHITECTURE.md](https://github.com/shini3000/EnglishPracticing/blob/develop/ARCHITECTURE.md)
y [DEPLOY.md](https://github.com/shini3000/EnglishPracticing/blob/develop/DEPLOY.md); algunos ejemplos reflejan la instalación original.
Este README describe la metodología y configuración de esta versión.


## Guía operativa

La [guía versionada de CI/CD](https://github.com/shini3000/EnglishPracticing/blob/develop/docs/ci-cd.md) es la referencia para comandos Docker, permisos GHCR, ejecución del pipeline, protección de ramas y recuperación ante publicaciones parciales. Los workflows y scripts permanecen junto al código para revisar sus cambios en el mismo commit.

La Wiki documenta el funcionamiento: editarla no ejecuta CI del repositorio principal ni publica imágenes. Las versiones de producto se lanzan desde el repositorio del código.
