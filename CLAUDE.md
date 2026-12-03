# Remitee · guía para agentes

Remitee es una app web para cartearse por correo postal con desconocidos («Mensajería a fuego lento»).
Web publicada: https://iyanrojo.github.io/remitee/ (GitHub Pages, rama `main`, se publica sola al hacer push).
Propietario: Iyán Rojo. Idioma de trabajo: español.

## Estructura

- `index.html`: toda la app (HTML + CSS + JS en un solo archivo). Es la única fuente de verdad.
- `firebase-config.js`: configuración real de Firebase (proyecto `remitee-c36cf`). **No tocar.**
- `firestore.rules`: reglas de seguridad. Si las cambias, avisa en el registro: el propietario tiene que publicarlas a mano en Firebase.
- `emails/welcome.js`: email de bienvenida «¿Y ahora qué?».
- `favicon.svg`: icono. La portada ya no usa vídeo: lleva un collage hecho con CSS (carta, sobre, sello, lacre y copias de fotos).
- `tests/fonts/`: fuentes (licencia OFL) que las pruebas sirven en local para que las capturas se vean como la web.
- `tests/smoke.py`: pruebas automáticas con Firebase simulado (`tests/fbmock.js`). Capturas en `tests/out/` (no se suben).
- `REVIEW_LOG.md`: registro de cada ronda de revisión.
- Panel de administración (`#admin`, funciones `admin()`, `loadAdmin()`, `admUser()`): solo para el email de `ADMIN_EMAILS` o cuentas con documento `admins/{uid}`. Muestra datos personales (email y dirección): no lo enseñes en capturas públicas ni relajes sus reglas.

## Convenciones del código

- Textos siempre bilingües con `L("español","English")`. Nada de texto visible sin traducir.
- Colores solo con las variables de `:root` (`--accent`, `--ink`, `--muted`, `--surface`, `--bg`, `--line`, `--ok`, `--warm`, `--bad`, `--sky`…), que se redefinen para modo oscuro. Nunca colores fijos que solo funcionen en un tema.
- Tipografías: Patrick Hand SC (`--head`, titulares y etiquetas a mano), Nothing You Could Do (`--hand`, cursiva de carta), Special Elite (`--type`, códigos, sellos y fechas a máquina) e Inter (`--body`, texto de lectura).
- Estética artesanal (decidida por Iyán el 3 dic 2026): papel, tinta, sellos y notas a mano, inspirada en cartas antiguas y en fotolibros con anotaciones a rotulador. Papel con grano (`--grain`), hojas con borde fino y esquinas casi rectas, libreta de rayas (`.ruled`, `--rule`, `--margin`), cinta adhesiva (`--tape`), botones con trazo irregular (`--sketch`), estados como sellos de tampón, lacre rojo (`--wax`) para Descubrir, notas amarillas (`--note`) para los avisos y fotos como copias con marco blanco y tono analógico. Ligeras inclinaciones (±1°) sí; nada de gradientes brillantes, píldoras redondeadas ni sombras de app. Lo nuevo tiene que parecer hecho a mano.
- Diseño pensado primero para móvil (400 px de ancho). En escritorio (≥ 820 px) la navegación va arriba.
- Sin librerías nuevas: solo Firebase compat por CDN.
- Los perfiles de ejemplo (bots) llevan la etiqueta «Perfil de ejemplo». Los reales salen siempre antes.
- No usar fotos ni retratos de personas reales (tampoco de personajes ilustres).
- Respetar `prefers-reduced-motion` en cualquier animación.

## Reglas de producto que no se cambian sin permiso del propietario

Match mutuo por intereses e idiomas · escribe primero quien completa el match · doble sobre y dos sellos con reenvío por la oficina de Remitee · plazos (7 días la primera carta, 14 para responder) y suspensión de 3 días · 5 perfiles al día; Remitee Plus (suscripción mensual) da perfiles ilimitados y tick azul de perfil verificado, y solo lo activa administración (campo `plus`, protegido en las reglas) · valoración de 0 a 5 sobres · solo mayores de 25 · foto, biografía extensa, galería y mapa solo tras el match · verificación del email obligatoria · eslogan «Mensajería a fuego lento».

## Cómo trabajar en cada ronda

1. `python3 tests/smoke.py` antes de tocar nada. Mira las capturas de `tests/out/` (Read sobre los PNG).
2. Revisa la web como usuario exigente y como diseñador: errores, cosas confusas, textos, jerarquía visual, espaciados, coherencia claro/oscuro, móvil/escritorio, español/inglés, accesibilidad.
3. Elige como mucho 3–5 mejoras concretas y de alto impacto. Nada de rediseños completos ni de cambiar reglas de producto.
4. Aplica los cambios en `index.html`.
5. `python3 tests/smoke.py` otra vez. **Si falla algo, arréglalo o deshaz el cambio. Nunca subas con pruebas en rojo.**
6. Añade la ronda al principio de `REVIEW_LOG.md`: fecha, qué viste, qué cambiaste y qué queda pendiente.
7. Commit en español describiendo los cambios y `git push origin main`.
