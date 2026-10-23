# Progreso y aprendizaje acumulativo

## Fechas y dias de practica

Se conservan instantes reales en UTC y se muestran fecha y hora en
`America/Bogota` (Colombia), tanto en servidor como navegador. Dos llamadas o
ejercicios el mismo dia se guardan por separado, pero no son dos dias de practica.
El historial de `/progress` agrupa llamadas y revisiones sin llamada por fecha,
con sus horas y correcciones desplegables. Las graficas por sesion siguen siendo
por sesion, no por dia; varias mediciones diarias no prueban retencion entre dias.
Las evidencias nuevas usan el timestamp del servidor para calcular la fecha;
las antiguas sin timestamp conservan su fecha registrada. Los ejercicios sin
llamada usan `created_at` de Postgres para el historial, incluso los anteriores
al cambio. No se reescriben ni inventan fechas de practicas pasadas.

### 4. Vocabulario acumulativo

Primero se escucha producción espontánea. Luego se seleccionan **2–4 palabras,
colocaciones o expresiones** que ayuden a comunicar esas mismas ideas; no hay una
cuota de términos arbitrarios.

Cada ficha incluye necesidad observada, significado, patrón, pronunciación de
referencia, restricciones, colocaciones, dos ejemplos y una tarea de transferencia.
La pronunciación de referencia no es una evaluación de cómo habló el estudiante.

- Un elemento nuevo comienza **EN PRÁCTICA**.
- Se reutiliza hoy y se programa revisión a **+1, +3, +7 y +14 días**.
- Cada intento registra resultado: sin ayuda, con ayuda o falló.
- Pasa a **EN CONSOLIDACIÓN** al demostrar recuperación correcta en dos días.
- Se considera **CONSOLIDADA** con al menos tres días correctos sin ayuda,
  un intervalo mínimo de siete días y dos contextos diferentes.
- Repetir el modelo, leer una frase o usarla una sola vez no demuestra dominio.
- Tras 14 días sin recuperación independiente, pasa a **REPASO PENDIENTE**.
- Si vuelve a fallar, regresa a **EN PRÁCTICA**; se conserva su evidencia anterior.

El tutor recibe un conjunto breve de repasos vencidos y evidencias recientes,
no todo el historial dentro de cada petición.

### Estadísticas de aprendizaje

En **Progreso** (`/progress`) puedes ver vocabulario y estructuras por separado:
elementos trabajados, en consolidación, consolidados y repasos vencidos; días de
recuperación; usos sin ayuda, con ayuda y fallidos; porcentaje de éxito y una
gráfica diaria. Cada elemento muestra sus evidencias, días correctos, variedad de
contextos e intervalo entre prácticas.

Las palabras contadas en una transcripción se muestran como **palabras usadas**,
no como vocabulario aprendido. Los intentos antiguos sin contexto o sin evidencia
verificada se conservan, pero no acreditan consolidación. La valoración del tutor
sigue dependiendo de la transcripción: estas estadísticas no certifican dominio.

Después de esta actualización, desde la raíz:

```powershell
.\.venv\Scripts\python.exe scripts\apply_schema.py
.\.venv\Scripts\python.exe scripts\rebuild_learning.py
```

El segundo comando recalcula la tabla derivada `learner_learning_items` sin
reescribir ni borrar el diario original. Los nuevos intentos se validan contra
la intervención actual; se identifican como repetición, revisión o transferencia.

Si Postgres falla, la evidencia se conserva en una cola local
`.data/practice-pending.sqlite3` y se reintenta al guardar o iniciar otra práctica
desde el mismo equipo. La cola no se sube a Git ni se incorpora a la imagen Docker.
En un alojamiento efímero necesitas un volumen persistente para conservarla tras
reinicios del contenedor; el guardado remoto solo se confirma cuando se sincroniza.

Para Neon, el agente utiliza Postgres a través de un túnel WebSocket TLS (puerto
443), manteniendo las transacciones. Esto evita depender de que tu red permita
conexiones Postgres directas. Las otras bases Postgres siguen usando conexión
directa. El sitio conserva su driver HTTPS. No se requieren nuevas credenciales.

## Registro y comprobaciones

Postgres conserva sesiones, métricas y el diario `practice_journal`. Las nuevas
evidencias se añaden; no se reemplazan las sesiones anteriores. El alumno puede
consultar el diario de la llamada y sus tarjetas. Si el guardado no está disponible,
la aplicación lo indica y las notas de esa llamada deben conservarse antes de salir.

```powershell
# Pruebas sin llamadas de pago o consumo a Groq.
.\.venv\Scripts\python.exe -m unittest discover -s tests -v

# Comprobación real: sí consume algunas peticiones de Groq.
.\.venv\Scripts\python.exe scripts\check_voice.py

# Desde web/
pnpm exec tsc --noEmit
pnpm build
```
