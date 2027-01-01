---
name: idea-to-reel
description: Turn one sentence into a finished vertical reel (1080x1920, voice, word-by-word captions, sound effects, music, optional 3D scenes) where your coding agent writes the script, the HTML scenes and the Blender scene.py, and the Ghosty cloud does the heavy rendering through the `ghosty video` CLI. Use when the user asks for a reel, a short, a TikTok, a vertical video or "un video con IA", or a chart that races over time (a brand's sales or users by year, a historical ranking, GDP, exchange rate), or mentions ghosty video or the Ghosty video hackathon.
license: MIT
compatibility: Node 22+ and the Ghosty CLI (npm i -g @ghostystudio/cli@latest). A Ghosty Studio account with video rendering enabled. No ffmpeg, Chrome, Blender or GPU needed on the machine.
metadata:
  author: ghosty-studio
  version: "1.0"
---

# De una frase a un reel (render en la nube de Ghosty)

La persona escribe una frase («hazme un reel de por qué los rayos van en zigzag») y recibe **el video**
(1080×1920, voz, subtítulos, efectos y música), **la portada** y **el texto del post**. Tú (su agente de
código) escribes el guion, el HTML de las escenas y, si hay 3D, el `scene.py`. Todo lo pesado corre en la
nube de Ghosty con `ghosty video`. Nada se publica sin la persona.

> **Regla del carril.** Todo lo que no sea escribir archivos pasa por `ghosty video`. No uses
> `npx hyperframes render`, ffmpeg ni Blender local, ni armes otro camino si un comando falla: lee su
> mensaje, corrige y repite. Siempre con `--json` si vas a leer el resultado.

> **⏱ Tiempo de lectura (la regla que más se rompe):** cada escena queda **completa y quieta ≥ 2.5 s** después
> de que entra su último elemento, antes de su cortinilla (y la última, antes del final). La cortinilla dura
> 0.6–0.9 s. Si el guion no cabe, se recortan texto o beats, **nunca** el tiempo de lectura. Por eso: máximo
> **6 beats en 30 s** (8 en 45, 10 en 60). `ghosty video frames` lo mide en la línea de tiempo y sin ✓ no hay
> `preview` ni `render` («Escena N: sólo X s quieta antes de la cortinilla (mínimo 2.5)»).

`$SK` es la carpeta de esta skill (donde está este SKILL.md). Los comandos se corren **dentro de la carpeta
del reel**. El detalle vive en `$SK/ref/`; lee sólo el que toque:

- `ref/guion.md`: público, idea y sus pruebas, clonar un video, **acuerdos con la persona (`ACUERDOS.md`, se lee antes de cada cambio)**, texto dictado y duración (pasos 2 y 3)
- `ref/estilo.md`: estilos, reglas visuales, adornos, colocación, zonas seguras, cortinillas y cruce por una letra (paso 5)
- `ref/voz.md`: voces, plática de dos, subtítulos, música, efectos y mezcla (pasos 4, 6 y 7)
- `ref/interfaz.md`: **mostrar una app, sitio o sistema**: pantallas reales, tarjetas que nacen del clic, resortes, manita y luz (paso 5)
- `ref/3d.md`: escenas 3D con `scene.py` (Blender 5.3) o three.js: modelos con licencia, letras, golpes, mensajes, ropa y tela, cámara, pruebas baratas, logo y sombras
- `tools/parpadeo.py`: busca cuadros sueltos (parpadeos de un cuadro) en el video final
- `ref/datos.md`: **carrera de datos** (line/bar chart race: ventas, usuarios, PIB o rankings que corren en el
  tiempo) con `templates/datos/`. Sólo datos reales con fuente en pantalla; sin datos verificables, díselo a la persona

## Cómo se usa `ghosty video` (léelo una vez)

| Comando | Qué hace | Consume |
|---|---|---|
| `ghosty video new <carpeta>` | la carpeta del reel lista para editar; nunca sobrescribe (`--no-ghosty` si no es contenido de Ghosty) | nada |
| `ghosty video doctor` | sesión, acceso, cuota y comprobaciones del proyecto | nada |
| `ghosty video voice` | `voice/voz.wav`, `voice/voz.json` y `score.gen.js` desde `STORY.md` | frases de voz |
| `ghosty video music . --style warm --hits 4.2,9.8` | música instrumental original de la duración del reel → `music/bed.mp3` | nada |
| `ghosty video catalog ls` · `catalog add <nombre> .` | piezas de la casa ya probadas en los tres formatos (cortinillas, entradas, fondos); `add` la deja en `updates/<nombre>@<versión>/` y fija esa versión en `updates.lock.json` | nada |
| `ghosty video catalog models <texto>` · `catalog add <fuente>:<modelo> .` · `catalog lighten <archivo.glb> .` | objetos 3D con licencia clara (busca en inglés), ya ligeros en `assets/` y con su crédito en `FUENTES.md` | nada |
| `ghosty video frames . 0,4.2,9.8` | PNG de esos segundos en `frames/` con la comprobación de colocación y cortinillas (≈10 s) | nada |
| `ghosty video preview . 3` | los primeros 3 s con voz y música → `renders/arranque.mp4` | 1 vista previa |
| `ghosty video farm 3d/intro scene.py --from 1 --to 150` | escena 3D → `renders/intro.mp4` | cuadros 3D |
| `ghosty video farm 3d/intro scene.py --at 1,45,90` | esos cuadros sueltos en PNG, para revisar antes de la toma completa | cuadros 3D |
| `ghosty video render . "qué es"` | el video final con la mezcla de la casa → `renders/final.mp4` | 1 video final |
| `ghosty video quick .` | atajo: renderiza un video ya armado, sin `STORY.md` ni comprobaciones → `renders/quick.mp4`. Para pruebas o videos que no nacieron con esta skill; un reel nuevo sigue el flujo completo | 1 video final |
| `ghosty video quick . --from 12.5 --to 14.9` | sólo ese tramo, con su audio: para revisar un arreglo sin rendir todo | 1 vista previa (más de 15 s: 1 video final) |
| `ghosty video quick . --split 6 --light --max-wait 3600` | el video completo en 6 tramos a la vez, unidos en `renders/quick.mp4` (necesita ffmpeg); si se corta, repetir el comando lo retoma. Sirve en cuentas con varios trabajos a la vez | cada tramo, como `--from/--to` |
| `ghosty video quick . --gpu --light` | el video completo dibujado con GPU, para composiciones con three.js o WebGL; por ahora sólo en cuentas del equipo de Ghosty | 1 video final |
| `ghosty video frames . 0,4.2 --clean` | los mismos cuadros sin marcas, para enseñarlos; no cuenta como comprobación | nada |
| `ghosty video render . "…" --light` | además del video, una copia de menos de 10 MB (`-ligero.mp4`) para WhatsApp o correo. De un archivo que ya existe: `ghosty video light final.mp4` |
| `ghosty video sheet renders/final.mp4` | una imagen con cuadros rotulados del video ya hecho (portada, cambios de escena, reparto y último; o `--at 0,1.1,8.7`) y sus medidas: duración, LUFS, pico, tramos negros o congelados. **Mírala antes de entregar** y atiende los avisos. Necesita ffmpeg en la computadora; si no está, sigue sin ella | nada |
| `ghosty video publish renders/final.mp4 --to youtube --title "…" --text-file POST.md` | qué saldría en las redes de la persona y el comando que lo confirma. **Nunca agregues `--yes` sin que la persona haya visto esa vista previa y diga que sí** |
| `ghosty video remix final.mp4 --bed music/otra.mp3 --voice voice/voz.wav --sfx sfx/pop.mp3@1.2` | otra música, voz o efectos sobre un video ya rendido, sin volver a rendir la imagen → `final-remix.mp4` (en tu computadora, con ffmpeg). Reemplaza todo el sonido: pasa también las pistas que quieras conservar. `--bed-from 42.5` arranca la canción en ese segundo | nada |
| `ghosty video wait <jobId>` · `resume` · `status <jobId>` · `cancel <jobId>` | seguir, retomar, ver o cancelar un trabajo | nada |
| `ghosty video quota` · `ls` | lo que queda del proyecto · los trabajos | nada |

- **Cada comando regresa en menos de 100 s.** Si el trabajo sigue, sale con código **75** y dice
  `Sigue: ghosty video wait <id>`: corre ese comando (las veces que haga falta). Nunca uses `sleep` ni un bucle propio.
  Con `--notify` (staff), la persona recibe además un aviso en su teléfono al terminar.
- **Códigos de salida**: `0` listo · `2` uso · `3` sin sesión (`ghosty login`) · `10` el proyecto no pasa las
  comprobaciones (corrige y repite) · `11` los cuadros no pasan o cambió el proyecto (corre `frames`) · `12` cuota o
  cuenta sin acceso (**avisa a la persona y detente**) · `13` el trabajo falló (no consumió; si es de la escena,
  corrígela) · `14` cancelado · `15` el video salió pero la verificación encontró problemas · `16` ya hay otro trabajo tuyo en curso, el
  tuyo hizo fila hasta `--max-wait` y NO salió (`busyJob` es de otro video: no lo bajes; repite el comando) · `75` sigue corriendo.
- **`--dry-run`** en `frames`, `preview`, `render`, `farm` y `voice` dice qué subiría y qué consumiría, sin gastar.
- Repetir el mismo comando sin cambiar el proyecto **no lanza otro trabajo** (devuelve el mismo); `--force` sí.
- Un trabajo fallido o cancelado **no consume cuota**. La cuota es por proyecto de reel (una carpeta = un proyecto).
- Sesión sin persona enfrente: `ghosty login --no-wait --json` te da una liga y un código; pásaselos a la persona y
  sigue con `ghosty login --wait`.

## Avisos a la persona (siempre)

- Al cerrar cada etapa, **un renglón** sin que te pregunten: «Voz lista», «3D enviado», «Cuadros listos»,
  «Arranque renderizando», «Video final renderizando». El campo `notice` del JSON te sugiere el texto.
- Si una etapa pasa de 5 min, otro renglón con qué estás haciendo.

## Las 3 aprobaciones

1. **Guion** (paso 3): primero la idea en 2–4 renglones (paso 2); con su sí, `STORY.md` + `FUENTES.md`. Sin el sí al
   guion no hay voz, HTML, cuadros ni render. Con el sí, agrega
   arriba `Aprobado por la persona: <fecha> «<lo que respondió, literal>»` (`ghosty video` lo exige).
2. **Arranque** (paso 5): antes de pedirla, revisa tú los cuadros con la **lista del 10/10** y corrige. Luego manda:
   «Esto es el arranque: los primeros 3 s con voz y música. La hoja son N cuadros del video completo. ¿Va así?»,
   con `renders/arranque.mp4` y los PNG.
3. **Video final** (paso 7): se enseña con su verificación. No se publica sin su sí.

## Lista del 10/10 (en los cuadros, antes de las aprobaciones 2 y 3)

- El protagonista grande (≥ 260 px de ancho) y separado de la orilla.
- Contenido centrado en la zona segura; nada de media pantalla vacía.
- Texto legible (≥ 80 px de alto si es 3D) y con contraste.
- Cada cortinilla tapa las 4 esquinas (`frames` lo mide en su punto medio) y cada escena queda quieta ≥ 2.5 s
  antes de ella (también lo mide).
- El glifo que sella la cortinilla es el logo de la marca del reel o el objeto protagonista de la escena que entra;
  nunca la mascota si ya sale en las escenas.
- Ninguna escena casi vacía: cada una tiene su objeto concreto protagonista, grande.
- Cuadro 0 completo (es la miniatura), cada escena con un objeto concreto, nada tapado ni en las zonas de TikTok.

## 0. Preparar

```sh
npm i -g @ghostystudio/cli@latest
ghosty video init --yes --json     # deja esta skill en el repo y las reglas en AGENTS.md
ghosty video doctor --json         # sesión, acceso y cuota; exit 3 = ghosty login, exit 12 = avisa y detente
```

## 1. La frase → carpeta del reel

`ghosty video new ~/reels/<slug>` deja `STORY.md`, `FUENTES.md`, `POST.md`, la composición y la capa de Ghosty
montada; para otra marca agrega `--no-ghosty` (`index.html` con GSAP y fuentes **locales** en `assets/`: nunca un CDN, el render no tiene internet). Elige el
estilo con la persona (`$SK/templates/estilos/ESTILOS.md`, `ref/estilo.md`).

## 2. Público, evidencia e idea → **el sí a la idea**

Antes de la tabla decide **para quién es, qué debe pensar o hacer al terminar y por qué le importa**. Busca en la web
qué está haciendo ya la gente (casos reales con liga) y saca la idea de ahí. Mándala en 2–4 renglones y espera el sí;
sus pruebas, y qué hacer si piden **clonar un video**, están en `ref/guion.md`.
Cada número o afirmación va con su fila en `FUENTES.md`. Lo que no tenga fuente no entra al guion. Nunca de memoria.

## 3. Guion → **aprobación 1**

Con la idea aprobada: `STORY.md` con la idea, las 3 líneas (abre · cierra · se lleva) y la tabla de beats (beat · tiempo `0–3 s` · lo que se ve ·
«armado hasta» · «quieta hasta» · frase literal en la última columna). Reglas en `ref/guion.md`. **30–60 s, máximo
6 beats en 30 s (8 en 45, 10 en 60)**, ≥ 2.5 s entre «armado hasta» y «quieta hasta», el dato más fuerte antes del
segundo 3. Voz `em_santa` es-419 salvo que la persona pida otra (`Voz pedida por la persona: …`). En la frase
hablada las URLs se escriben como se dicen («formmy punto app») o se evitan; la URL completa va sólo en pantalla.
Enseña `STORY.md` + `FUENTES.md` y espera el sí.

## 4. Voz y tiempos

`ghosty video voice` dice cada frase literal de la tabla en el segundo de su beat (voz de la casa, español de
México) y escribe `voice/voz.wav`, `voice/voz.json` (inicio y fin reales de cada frase) y `score.gen.js`
(`window.SCORE`: escenas, subtítulos y un cue por palabra `T["<beat>_<palabra>"]`, estimados a partir de la voz).
Si avisa que una frase no cabe en su beat, recorta texto o alarga el beat y repite. Si platican **dos personas**, agrega la
columna «Quién» y todo sale en una sola toma (`ref/voz.md`, «Plática de dos»).

## 5. Escenas, cuadros y arranque → **aprobación 2**

Edita `index.html` (y `compositions/*.html`): una escena por beat con un **objeto concreto** animado, el
protagonista con `data-role="hero"`, el fondo con `data-role="bg"` y cada cortinilla con
`data-role="wipe" data-wipe-at="<segundo de su mitad>"` (`ref/estilo.md`). Assets en `assets/` **plano**.
La línea de tiempo es GSAP en pausa registrada en `window.__timelines` (contrato de HyperFrames); nada de
`Math.random()`, relojes ni `repeat: -1`.

```sh
ghosty video frames . 0,<t1>,<t2>,… --json   # mira los PNG de frames/ y frames/cortinillas/
ghosty video preview . 3 --json              # renders/arranque.mp4
```

`frames` falla (exit 11) con una franja magenta (algo tapado o en zona de TikTok; el texto rojo dice qué), cian
(cortinilla que no cubre) o «tiempo de lectura» (escena quieta < 2.5 s antes de su cortinilla). En `--json`, `reasons` trae el motivo de cada cuadro.
Corrige y repite los mismos segundos con `ghosty video frames . --last`. Pide un cuadro de cada escena y de cada momento en que algo entra. `preview` y `render`
exigen el último ✓ de `frames` sobre el proyecto tal como está. Revisa la lista del 10/10 y pide la aprobación 2.

## 6. Música y efectos

Música instrumental en `music/bed.mp3`: lo más directo es `ghosty video music` (original, sin crédito ni cuota); también sirve una
pista con licencia (CC BY con crédito). Si la historia va de un problema a su solución, `--drop <segundo de la solución>`
contiene la música hasta ahí y la suelta con su golpe (`ref/voz.md`). Efectos en `sfx/`. Cama calma,
un efecto por animación, sin repetir el mismo dos veces seguidas (`ref/voz.md`). La cama **nunca** va como
`<audio>` en el HTML: la mezcla la hace el render.

## 7. Render y verificación → **aprobación 3**

```sh
ghosty video render . "<qué es>" --sfx sfx/pop.mp3@1.2 --sfx sfx/whoosh.mp3@4.5 --json
```

Volumen de un efecto: `--sfx sfx/pop.mp3@1.2:-6dB`. Con muchos, `--sfx-file sfx/lista.txt` (uno por renglón).
Toma solos `voice/voz.wav` y `music/bed.mp3` (o `--voice archivo@segundo`, `--bed archivo@segundo`). Mezcla con los
niveles de la casa y verifica el archivo (cuadro 0, negros, duración, volumen). Exit 15 = `verify.problems` trae
qué corregir: corrige y renderiza otra vez. Entrega `renders/final.mp4`.

3D en cualquier paso: `ghosty video farm <carpeta> scene.py --from <desde> --to <hasta> [--fps 30]` (`ref/3d.md`);
el MP4 que baja va a `assets/` y entra a la composición como `<video>`.

## 8. Portada y texto del post

La portada es un cuadro: `ghosty video frames . <segundo>` y entregas ese PNG. Llena `POST.md` (Reels/TikTok y
YouTube) con las fuentes y el crédito de la música.

## Lo que no se hace

- Publicar sin el sí de la persona, o sin el crédito de la música CC BY.
- Inventar datos o citar fuentes que no se leyeron.
- Copiar la marca, personajes o el look de otro creador; el reel es de quien lo pide.
- Quitar o rediseñar algo ya acordado sin preguntar antes.
- Renderizar, mezclar o instalar fuera de `ghosty video`.
