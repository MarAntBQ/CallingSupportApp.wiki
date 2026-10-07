# Decisiones

## Sesiones opacas en cookie

**Contexto:** se necesita revocar sesiones y leer permisos vigentes.

**Decisión:** usar una sesión opaca en cookie `httpOnly`, con el hash del token en la base. No usar JWT para la sesión.

**Alternativa descartada:** JWT con permisos dentro del token, porque un token emitido conservaría datos antiguos y sería más difícil de revocar. Implementado en [#8](https://github.com/MarAntBQ/CallingSupportApp/issues/8) (PR [#83](https://github.com/MarAntBQ/CallingSupportApp/pull/83)). La protección por defecto de todas las rutas está planeada en [#79](https://github.com/MarAntBQ/CallingSupportApp/issues/79).

## Idioma sin prefijo

**Decisión:** usar `next-intl`, tres idiomas y URLs sin prefijo de idioma. No se detecta el idioma del navegador. Se resuelve por usuario, cookie y configuración predeterminada.

**Alternativa descartada:** URLs como `/es/admin`, porque el proyecto decidió rutas únicas sin prefijo.

Fuente: [issue #5](https://github.com/MarAntBQ/CallingSupportApp/issues/5).

## Pooler para aplicación y migraciones

**Decisión:** la aplicación usa el **Transaction pooler** de Supabase (puerto 6543) con `prepare: false` y una sola conexión por instancia (`max: 1`), lo recomendado para funciones serverless. Las migraciones (`drizzle-kit migrate` dentro de `vercel-build`) usan el **Session pooler** (puerto 5432), porque necesitan una sesión normal de Postgres.

**Alternativa descartada:** la conexión directa de Supabase. Es solo IPv6, y la compilación de Vercel corre por IPv4, así que las migraciones fallarían al desplegar.

Fuente: [issue #4](https://github.com/MarAntBQ/CallingSupportApp/issues/4).

## Driver `pg` con `attachDatabasePool`, no postgres.js

**Contexto:** en la preview de Vercel, `/login` y `/setup` se colgaban con una sesión iniciada. Con `prepare: false` (necesario para el Transaction pooler), postgres.js hace cada consulta con parámetros en dos viajes (`Parse+Describe+Flush` y luego `Bind+Execute+Sync`). Si una página respondía con una redirección mientras otra consulta seguía en curso, Vercel congelaba la función entre los dos viajes. El servidor quedaba esperando con la transacción abierta, y todo lo que seguía se colgaba.

**Decisión:** node-postgres (`pg`), que manda cada consulta completa en un solo envío, con `attachDatabasePool(pool)`, que mantiene viva la función hasta cerrar las conexiones inactivas antes de pausarla. Pool de 3 conexiones, 5 s de inactividad y 10 s para conectar.

**Alternativas descartadas:** postgres.js con `max_pipeline: 1` (seguía colgándose) y prepared statements (el Transaction pooler no los soporta).

Fuente: PR [#83](https://github.com/MarAntBQ/CallingSupportApp/pull/83) y [`src/server/db/index.ts`](https://github.com/MarAntBQ/CallingSupportApp/blob/main/src/server/db/index.ts).

## Una instalación por barrio

**Decisión:** cada unidad despliega su propia instalación. No existe una producción central con datos de varias unidades.

**Motivo:** limitar el alcance de los datos y respetar las reglas del Manual General sobre registros de miembros.

Fuente: [README.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/README.md) y [AGENTS.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/AGENTS.md).

## Sistema de diseño propio

**Decisión:** usar la paleta de TeamSync con patrones administrativos familiares, contraste AA y una identidad que no parezca una herramienta oficial.

**Alternativa descartada:** copiar la identidad visual de sitios o aplicaciones de la Iglesia.

Fuente: [DESIGN.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/DESIGN.md), [issue #77](https://github.com/MarAntBQ/CallingSupportApp/issues/77) y [Manual General 38.8.21.2](https://www.churchofjesuschrist.org/study/manual/general-handbook/38-church-policies-and-guidelines?lang=spa#title_number158).

## Versiones del stack

**Decisión:** Next.js 16, TypeScript 5.9 y ESLint 9.

**Por qué no TypeScript 7:** Next.js usa la API de TypeScript para revisar los tipos, y la versión 7 es la reescritura nativa, todavía no compatible con esa API.

**Por qué no ESLint 10:** los plugins de `eslint-config-next` (import, jsx-a11y, react) declaran compatibilidad solo hasta la 9, y con la 10 `npm ls` marca la instalación como inválida. Se sube cuando Next la acepte.

Fuente: [issue #4](https://github.com/MarAntBQ/CallingSupportApp/issues/4) y [package.json](https://github.com/MarAntBQ/CallingSupportApp/blob/main/package.json).
