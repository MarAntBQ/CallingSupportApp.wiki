# Ramas y versiones

## Flujo

`main` es la única rama permanente. Las ramas de trabajo salen de `main`, y sus pull requests generan previews. Un merge a `main` despliega solo el staging (`staging.callingsupportapp.org`), con sus migraciones; la semilla de datos inventados y el aviso de pruebas están planeados en [#50](https://github.com/MarAntBQ/CallingSupportApp/issues/50).

Las etiquetas `v*` representan releases SemVer. La demo debe publicar solo una etiqueta que apunte a `main`, según #51. No existe una rama `demo`: la versión de demo se identifica por la etiqueta y por el despliegue correspondiente.

## Publicar una versión

1. Termina el cambio en una rama de trabajo.
2. Abre un pull request y espera la revisión.
3. Verifica el cambio en la preview y en staging.
4. Integra a `main` mediante el flujo del repositorio.
5. Cuando la versión esté probada, crea una etiqueta `v0.1.0`, `v0.2.0`, etc.; el despliegue de demo por etiqueta sigue planeado en #51.

La colaboración detallada está en [CONTRIBUTING.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/CONTRIBUTING.md). La versión reescrita parte de `main`; la versión anterior se conserva en `legacy` como referencia.

## Fuentes

[AGENTS.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/AGENTS.md), [CONTRIBUTING.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/CONTRIBUTING.md), [issue #4](https://github.com/MarAntBQ/CallingSupportApp/issues/4), [issue #50](https://github.com/MarAntBQ/CallingSupportApp/issues/50) y [issue #51](https://github.com/MarAntBQ/CallingSupportApp/issues/51).
