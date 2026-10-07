# Ambientes y despliegue

## Ambientes

| Ambiente | Uso | Estado documentado |
|---|---|---|
| Documentación | Sitio `callingsupportapp.org` | Publicado por el workflow del sitio |
| Previews | Una preview por pull request | Funciona: Vercel crea una preview protegida en cada PR |
| Staging | `staging.callingsupportapp.org`, lo último de `main` | Funciona: cada merge a `main` lo despliega solo. Faltan la semilla de datos inventados, el aviso de pruebas y el `noindex` (#50) |
| Demo | `demo.callingsupportapp.org`, versión estable | Existe, con su propio proyecto de Vercel y su propia base, pero se publicó a mano una sola vez. El despliegue por etiqueta `v*` y el reinicio nocturno están planeados en #51 |
| Producción | Una instalación independiente por barrio | Planeado para cada unidad |

Staging y demo usan únicamente datos inventados, y cada uno tiene **su propia base de datos en Supabase**: nunca comparten datos. #50 y #51 siguen abiertos, así que la semilla, el aviso y el reinicio diario todavía no existen.

El sitio de documentación se publica con [`deploy-site.yml`](https://github.com/MarAntBQ/CallingSupportApp/blob/main/.github/workflows/deploy-site.yml) cuando cambia el contenido relevante en `main`.

## Base de datos

La aplicación usa Postgres. En producción se prevé Supabase. La aplicación se conecta con node-postgres (`pg`) por el **Transaction pooler** (puerto 6543, variable `DATABASE_URL`) y las migraciones por el **Session pooler** (puerto 5432, variable `DIRECT_DATABASE_URL`). La conexión directa de Supabase no se usa porque es solo IPv6, y Vercel compila por IPv4. Los valores concretos viven en las variables de entorno de cada proyecto y nunca en el repositorio.

## Fuentes

[Issue #4](https://github.com/MarAntBQ/CallingSupportApp/issues/4), [issue #50](https://github.com/MarAntBQ/CallingSupportApp/issues/50), [issue #51](https://github.com/MarAntBQ/CallingSupportApp/issues/51), [AGENTS.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/AGENTS.md) y [deploy-site.yml](https://github.com/MarAntBQ/CallingSupportApp/blob/main/.github/workflows/deploy-site.yml).
