# CLAUDE.md — Memoria de totis-web

Contexto para asistentes de código. Detalle exhaustivo en `README.md` (plan
maestro), `BITACORA.md` (historial) y `context.md` (SEO).

## Qué es

`totis-web` es la landing pública de **www.totis.cl** — página de presentación
de **Víctor Manuel Garcés Borje** (Systems Developer, Chile) y punto de entrada
a sus apps industriales (generadores, HVAC, UPS, calderas).

## Stack

- **Frontend:** `index.html` single-file, HTML/CSS/JS vanilla, sin frameworks.
- **Hosting:** GitHub Pages (repo `vgarcesb-cpu/totis-web`), dominio `totis.cl` vía Cloudflare.
- **Fondo propio:** `fondo.webp` (respaldo `fondo.png`). Diseño oscuro, acento dorado (`--gold #d4af37`) y rosa.
- **Backend del ecosistema:** Cloudflare Pages + Workers + D1. APIs en `totis-api.totis.cl` y `mail-api.totis.cl`.
- **Contador de visitas:** REAL, vía Cloudflare Worker + D1 (NO usar localStorage — ya existe uno mejor).
- **Correo:** Worker propio (`mail-api.totis.cl`), Resend por detrás. EmailJS eliminado del ecosistema.

## Seguridad (fuerte — ver `_headers`)

- HSTS con `preload`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`.
- CSP estricta, `Permissions-Policy` restrictiva, Cloudflare Turnstile anti-bot.
- WAF Cloudflare (bloqueo geográfico a Chile), Bot Fight Mode.

## Reglas de trabajo

- **No alterar el diseño visual** salvo que Víctor lo pida — solo mejoras "invisibles" (a11y, SEO, seguridad, rendimiento).
- Víctor **no trabaja en terminal** ni conoce git a fondo — explicar en español simple, sin jerga.
- Rama de desarrollo asignada por sesión; merge a `main` publica en el sitio (GitHub Pages tarda 1-2 min).
- Mantener `README.md` y `BITACORA.md` al día tras cambios relevantes.

## Historial de mejoras asistidas (2026-07)

- ♿ Desbloqueado el zoom (quitado `maximum-scale=1.0` del viewport).
- 🔒 `window.open(..., '_blank', 'noopener')` en las redirecciones a redes.
- 🏷️ Logo convertido a `<h1>` (jerarquía semántica para SEO).
- 🔝 Botón "volver arriba" flotante (izquierda, para no chocar con el chat de la derecha).
- 📝 Sección "Servicios" (4 tarjetas elegantes, títulos en Cormorant serif dorado):
  Sistemas Industriales · Desarrollo Web Full Stack · Troubleshooting & Soporte ·
  Informes & Automatización. Ubicada entre Proyectos y Contacto.
- 🖼️ Imagen social OG `og-totis.jpg` (1200×630, ~60 KB, dorada; original `og-totis.png`
  generada con Chromium desde HTML). Meta tags `og:image` + `twitter:card=summary_large_image` actualizadas.
- Nota: JSON-LD y contador Worker+D1 ya existían previamente.

## Roadmap — próximas mejoras (elaborar con calma)

Ideas acordadas con Víctor para futuras sesiones (priorizar elegancia, no alterar
el diseño base):

1. **Sección "Sobre mí"** — historia profesional breve y elegante.
2. **Métricas de visitantes** — Google Analytics o panel propio (ya hay contador Worker+D1).
3. **[HECHO 25-dic-2026] Optimizar `fondo.png` → WebP** — de 7,5 MB a 380 KB, misma
   resolución. Se sirve con `image-set()` en CSS y respaldo PNG.
4. **Testimonios / casos de éxito** — de clientes, con estilo dorado coherente.
5. **Mejorar el modal de contacto** — pulir UX del formulario.
6. **[HECHO 05-nov-2026] Vista previa en redes sociales** — regla WAF
   "Permitir vista previa en redes sociales" (Skip, orden 1, antes de "Bloquear
   fuera de Chile"): solo hosts `totis.cl` y `www.totis.cl`, y solo
   `cf.verified_bot_category eq "Page Preview"` o user-agent con `WhatsApp`.
   Las apps siguen bloqueadas fuera de Chile. Imagen social ahora `og-totis.jpg`
   (1200×630, ~60 KB): WhatsApp descarta imágenes de más de ~300 KB y la PNG
   pesaba 645 KB. Facebook Debug: 200 OK con imagen.

Regla: mostrar preview (screenshot con Chromium) ANTES de publicar cambios visibles;
publicar solo con OK explícito de Víctor.
