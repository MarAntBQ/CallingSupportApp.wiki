# Seguridad

## Estado

La política pública de seguridad está en [SECURITY.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/SECURITY.md). Si encuentras una vulnerabilidad, usa el canal privado indicado allí; no publiques detalles en un issue.

La seguridad base de la aplicación está especificada en [#79](https://github.com/MarAntBQ/CallingSupportApp/issues/79), que sigue abierto. Por tanto, lo siguiente es el diseño planeado, no una afirmación de que ya esté implementado.

## Controles planeados en #79

- Protección por defecto para Route Handlers y Server Actions.
- Lista explícita de rutas públicas.
- Validación de cuerpos, parámetros y consultas con Zod.
- Comprobación de sesión y permisos en el servidor.
- Protección CSRF mediante `Origin` y cookies `sameSite`.
- Límites de intentos para login, OTP, setup e inscripciones.
- Cabeceras de seguridad, CSP y errores genéricos sin trazas.
- Dependabot, auditoría de npm y CodeQL.

## Ya implementado

- Sesiones opacas revocables ([#8](https://github.com/MarAntBQ/CallingSupportApp/issues/8)): token de 32 bytes en una cookie `httpOnly`, `secure` en producción y `sameSite=lax`; en la base, solo su SHA-256. Se valida en cada petición que no esté revocada ni vencida y que el usuario esté activo.
- Contraseñas con bcrypt de costo 12, y la misma respuesta (y tiempo parecido) para "correo inexistente" y "contraseña incorrecta".
- `/setup` solo con la base vacía, en una transacción que bloquea la tabla de usuarios.
- `/api/auth/me` nunca devuelve el hash de la contraseña ni el del token.

 No se incluyen secretos, credenciales, tokens ni datos reales en este repositorio.

## Fuentes

[SECURITY.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/SECURITY.md), [issue #79](https://github.com/MarAntBQ/CallingSupportApp/issues/79), [issue #8](https://github.com/MarAntBQ/CallingSupportApp/issues/8) y [AGENTS.md](https://github.com/MarAntBQ/CallingSupportApp/blob/main/AGENTS.md).
