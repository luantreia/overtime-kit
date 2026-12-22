# Changelog de overtime-kit

Fechas tomadas de la fecha del commit de cada tag (`git log --format=%ad --date=short <tag>`).
Los tags se instalan por git (`github:<usuario>/overtime-kit#vX.Y.Z`); no hay registry.

## v0.15.0 — 2026-12-21
- Inputs de 16px y de 44px (ajuste para móvil).
- Toasts que se muestran sobre la barra de navegación inferior.
- `Overlay` con `presentacion="sheet"`.
- Botón de autenticación de 44px de alto.

## v0.14.0 — 2026-12-21
- `MobileTabBar`: número de pendientes sobre la pestaña "Más".

## v0.13.0 — 2026-11-25
- Nuevos: `AuthLayout`, `LoginForm`, `ForgotPasswordForm`, `ResetPasswordForm` y `MobileTabBar`.
- Son solo UI: cada app pasa su `login()` y el `Link` de su router.

## v0.12.0 — 2026-11-25
- `DataTable` con posicionamiento relativo (encabezado fijo).
- Incluye, desde v0.8.1, los cambios de captura de partido: tiempo del partido como eje
  (inicio/fin en vivo o diferido), vista de partido completo, marcas en vivo alineables al video,
  editor en línea del tiempo del set, reloj de juego configurable, ganador de set sugerido,
  y videos propios en la planilla.
- Nota: no hubo tags v0.9.0, v0.10.0 ni v0.11.0.

## v0.8.1 — 2026-11-23
- Captura con video y en vivo en Manager, Organizaciones y Partido.

## v0.8.0 — 2026-11-23
- Captura de sets con video: tiempos, alineación, outs y vivos.
