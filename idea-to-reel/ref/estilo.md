# Estilo, escenas y colocación

## El estilo lo elige la persona

Propón o pregunta el estilo del catálogo `$SK/templates/estilos/ESTILOS.md` (muro de celulares, pasos con voz,
sello de cómic, palabra a palabra…) y anótalo en `STORY.md` como `Estilo: <id>`. **El estilo `casa` es sólo
para contenido de FixterGeek o Ghosty**: a nadie más le impongas nuestra paleta, el fondo animado, la
ilustración plana ni a Ghosty. Lo marcado «(casa)» vale sólo con `Estilo: casa`; lo demás es calidad y vale
siempre. Composición distinta en cada reel.

## Reglas visuales

- **(casa) Fondo animado todo el video**: deriva lenta, patrón o formas suaves con GSAP dentro de la timeline
  (seek-safe), en bucle **finito**: nunca `repeat: -1` ni `requestAnimationFrame`. Nunca fondo negro plano.
- **(casa) Ilustración plana**: rellenos sólidos, formas redondeadas, borde fino y sombra suave. Sin gradiente
  ni grano; glow sólo como acento. Nada de neo-brutalismo (contorno negro grueso, sombra dura desplazada).
  **Ilustración plana NO significa sólo vectores**: el objeto protagonista puede ir como imagen generada en estilo
  plano.
- **(casa) Paleta exacta.** FixterGeek: fondo `#0E1317` (nunca `#0E1420`), menta `#85DDCB`, verde `#8DCF6E`,
  tinta `#F2F5F4`, gris `#7C8A8E`. EasyBits: `#0b0b0f`, `#7c3aed`, `#fbbf24`. No se cruzan.
- **(casa) Ghosty con el rig oficial** (`$SK/templates/ghosty/ghosty.html` + `rig.js`, que copias a `assets/`): nunca quieto más de 1.2 s (idle + parpadeos y miradas) y **2–3 acciones por escena** amarradas a la
  palabra de la voz (`sad` en el problema, `celebrate`+`coin` en la venta, `wave` en el CTA). Muévelo con
  `rig.moveTo` en cada corte. **Grande: ≥ 260 px de ancho**, separado de la orilla. Es el asset oficial
  (`https://formmy.app/logo.png` o su vector del rig): sin repintar, **sin boca**, sin placa de fondo. Habla
  con el cuerpo. Usa `rig.cues` para los SFX.
- **Cada escena lleva un objeto concreto** (no un diagrama, nunca una tarjeta de puro texto). GSAP dentro de
  `<svg>`: `svgOrigin`, no `transformOrigin`.
- **Todo local**: GSAP, fuentes e imágenes en `assets/` (plano, nombrado `assets/<archivo>`). `ghosty video`
  rechaza `<script src="https://…">`, Google Fonts o cualquier `url(https://…)`: la caja de video no tiene CDN.
  La plantilla ya trae `assets/gsap.min.js`, Poppins 600/700 e Inter (variable) con su `@font-face`.

## Nada tapado (error, no aviso)

Marca al protagonista de cada escena con `data-role="hero"` y el fondo y la decoración con `data-role="bg"`.
`ghosty video frames` falla con franja magenta y texto rojo si:
cualquier elemento se cruza con el hero, Ghosty queda cortado por el borde, o algo cae en las zonas que tapa
TikTok (y 0–240, y 1400–1920, x 930–1080 entre y 880–1400). Un cursor o anillo de toque que va a propósito
sobre el hero lleva `data-role="overlay"` (hasta 25 % de su tamaño). Centra el contenido en la zona segura: ni la
mitad de abajo vacía ni todo apretado arriba.

## Escenas que se ven y cortinillas

- Cada escena queda **completa y quieta ≥ 2.5 s** después de que entra su último elemento, antes de su
  cortinilla (y la última, antes del final). SFX en cada animación. **`frames` lo mide** en la línea de tiempo de
  GSAP (`window.__timelines`): «armado» = el último tween de la escena que termina antes de la cortinilla. No
  cuentan el fondo (`data-role="bg"`), la mascota (`#gh-layer`, `data-role="ghosty"`), el karaoke (`#kara`,
  `.cap`, `data-role="captions"`), los bucles de vida (`repeat`) ni derivas de más de 4 s.
- **Cortinilla de 0.6–0.9 s** con mecánica de la piel (rebanadas sesgadas con `back.out`, máscara
  tipográfica, zoom-punch, glitch de slices) y un glifo enorme que sella el corte. Nunca corte seco ni crossfade.
- **El glifo es el logo de la marca del reel** (sin repintar) **o el objeto protagonista de la escena que
  entra**, nunca la mascota si ya sale en las escenas. La plantilla ya trae la cortinilla con el logo
  (`assets/avatar.png`) y `data-wipe-at="score"` (sus tiempos salen de `score.gen.js`).
- **Tapa las 4 esquinas.** Marca el elemento que tapa con `data-role="wipe"` y el segundo de su mitad con
  `data-wipe-at="7.45"` (si el tiempo sale del score en JS, pásalo con `ghosty video frames … --wipes 7.45,15.2`).
  `frames` saca un cuadro en cada mitad (`frames/cortinillas/`) y falla con franja cian si una esquina queda al
  aire. Sólo cuenta lo que pinta (fondo, imagen o forma SVG con relleno): un contenedor transparente no tapa.
  Las franjas sesgadas se pasan del cuadro (más largas que 1920 y más allá de los bordes).
