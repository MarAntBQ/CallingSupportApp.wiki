# Preguntas frecuentes

## ¿Puedo usarla en mi barrio?

El proyecto está pensado para una instalación por barrio o rama. Antes de usar recursos en línea para un llamamiento, sigue las pautas aplicables, incluida la aprobación previa del obispo, más de un administrador, un contacto visible y el aviso de que no es oficial. La producción de cada unidad está planeada; staging y demo son ambientes del proyecto.

## ¿Maneja dinero?

No. Puede mostrar costos estimados e instrucciones aprobadas, pero no maneja pagos, saldos, abonos ni donativos. Consulta el capítulo 34 del Manual General.

## ¿Es oficial de la Iglesia?

No. Es una herramienta comunitaria de CSATeam. No usa el nombre, logotipo ni identidad de una aplicación oficial.

## ¿Cómo pruebo mi cambio?

Instala Node.js 22, ejecuta `npm install`, levanta Postgres con `docker compose up -d`, copia `.env.example` a `.env`, ejecuta `npm run db:migrate` y luego `npm run dev`. Antes de abrir un PR, ejecuta `npm run typecheck`, `npm run lint`, `npm run test` y `npm run build`.

## ¿Por qué falla el build en Windows con `ERR_SWC_NATIVE_CACHE`?

El plugin de next-intl carga `@swc/core` 1.16, cuyo binario nativo revisa los permisos de **todas** las carpetas desde su caché (`%LOCALAPPDATA%swc`) hasta la raíz. Si alguna permite que **otra cuenta de Windows** la modifique, se niega a usarla y el build falla. Pasa en perfiles de Windows con cuentas extra o con SIDs huérfanos; en un perfil normal no ocurre.

Qué hacer:
- `npm run typecheck`, `npm run lint` y `npm run test` sí funcionan en esa máquina; solo `build` y `dev` fallan.
- Compila en Linux, en WSL o en la preview de Vercel, que usan los binarios de Linux incluidos en el lockfile.
- No le quites permisos a tu perfil de Windows solo por esto sin entender qué otra cuenta los usa.

Fuente: [PR #76](https://github.com/MarAntBQ/CallingSupportApp/pull/76), nota sobre el build en Windows.

## Fuentes

[CONTRIBUTING.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/CONTRIBUTING.md), [README.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/README.md), [issue #4](https://github.com/MarAntBQ/CallingSupportApp/issues/4), [issue #80](https://github.com/MarAntBQ/CallingSupportApp/issues/80), [Manual General, capítulo 34](https://www.churchofjesuschrist.org/study/manual/general-handbook/34-finances-and-audits?lang=spa) y [Manual General 38.8.21.2](https://www.churchofjesuschrist.org/study/manual/general-handbook/38-church-policies-and-guidelines?lang=spa#title_number158).
