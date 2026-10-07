# Arquitectura

## Stack

La aplicación usa Next.js 16 con App Router, TypeScript, React 19, Tailwind CSS v4, Drizzle ORM, Postgres y next-intl. En producción se prevé Vercel con Supabase. La aplicación y la API viven en un solo proyecto Next.js.

El acceso a datos ocurre solo en el servidor: Route Handlers, Server Components o Server Actions. El navegador no se conecta directamente a Postgres.

## Estructura prevista

```text
src/app/(public)/        páginas públicas
src/app/(admin)/         panel protegido
src/app/api/<módulo>/    Route Handlers
src/server/db/schema/    tablas de Drizzle
src/server/<módulo>/     lógica y permisos
src/lib/                 utilidades compartidas
src/components/          componentes compartidos
src/i18n/                configuración de idiomas
messages/                es.json, pt.json, en.json
drizzle/                 migraciones
```

## Recorrido de una petición

```mermaid
flowchart LR
    B[Navegador] --> V[Vercel / Next.js]
    V --> R[Route Handler o Server Component]
    R --> Z[Validación y permisos en el servidor]
    Z --> D[Drizzle ORM]
    D --> P[(Postgres / Supabase)]
    P --> D --> R --> V --> B
```

Las sesiones ya están implementadas ([#8](https://github.com/MarAntBQ/CallingSupportApp/issues/8), PR [#83](https://github.com/MarAntBQ/CallingSupportApp/pull/83)): token aleatorio en una cookie `httpOnly`, solo su SHA-256 en la base, y usuario, rol y estado leídos de la base en cada petición. La protección por defecto de todas las rutas y Server Actions está planeada en [#79](https://github.com/MarAntBQ/CallingSupportApp/issues/79).

El cliente de la base es **node-postgres (`pg`)** con `attachDatabasePool` de `@vercel/functions` (ver [[Decisiones|Decisiones]]).

## Fuentes

[AGENTS.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/AGENTS.md), [issue #4](https://github.com/MarAntBQ/CallingSupportApp/issues/4), [issue #5](https://github.com/MarAntBQ/CallingSupportApp/issues/5) y [issue #79](https://github.com/MarAntBQ/CallingSupportApp/issues/79).
