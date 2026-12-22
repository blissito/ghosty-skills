# Voz, música y mezcla

## Narración

- Español: voz de la casa **`em_santa` en `es-419`** (español de México), velocidad natural (≈3.2 palabras/s):
  cuenta las palabras de cada frase contra los segundos de su beat.
- Voces: español `em_santa` (casa, por default siempre), `em_alex`, `ef_dora`. Otra voz sólo si la persona la pide:
  columna «Voz» en la tabla de `STORY.md` y la línea `Voz pedida por la persona: …`.
- **URLs**: en la frase hablada se escriben como se dicen («formmy punto app») o se evitan; la URL completa va
  sólo en pantalla.
- `ghosty video voice` dice cada frase literal de la tabla de `STORY.md` y la pone en el segundo de su beat en
  `voice/voz.wav`, con los tiempos reales en `voice/voz.json` y el `score.gen.js` estimado. Avisa si una frase no
  cabe en su beat: se recorta texto o se alarga el beat.
- Palabra mal leída (siglas, marcas, inglés) → `lexicon.json` en la carpeta del reel (`{"CFDI": "ce efe de i"}`);
  el texto de `STORY.md` nunca se cambia: es el subtítulo literal.

## Cambiar una frase sin que suene a otra persona

Pasó en un video real: se repitieron tres frases con la misma voz pero con otra instrucción de estilo, y parecían de otra persona.

- **Se repite sólo la frase que cambia, con la configuración idéntica**: mismo modelo, misma voz, misma velocidad y la misma
  instrucción de estilo, palabra por palabra. Guarda esa configuración junto a la voz (`voice/`) para poder repetirla.
- La pronunciación se corrige en **cómo se escribe la palabra**, nunca en la instrucción de estilo: eso cambia la interpretación.
- Las voces que interpretan (Gemini, ElevenLabs) varían entre tomas aun con todo igual: saca 3 o 4 y quédate con la más parecida a
  las frases vecinas en **tono, ritmo y timbre**, medido. Igualar el volumen no basta. Ayuda grabarla junto con la frase de al lado y cortarla.
- Sólo si ninguna toma empata se regenera la narración completa.

**Marcas y consonantes finales**: revisa que se oiga la última letra («Deník» salía «deni»). Un transcriptor normal lo esconde
porque adivina la palabra: usa uno que escriba lo que suena y revisa también la mezcla final, con la música encima.

## Personajes

- **Nunca la misma voz en dos personajes**: reparto en `STORY.md` (`Personaje | Voz | Nota`).
- **Ghosty no tiene voz ni boca**: habla con el rig (gestos), nunca «mueve la boca».

### Plática de dos

- **Sólo dos voces en todo el video**, y cada una suena igual de principio a fin: quienes platican son también quienes presentan y cierran.
- **Se graba en UNA sola toma con un modelo multihablante**: todos los turnos en una petición, cada uno con su hablante y **el mismo texto de
  estilo**. Frase por frase, cada una parece de otra persona. Luego se corta en los silencios, se empareja el volumen y cada turno va a su segundo.
- `ghosty video voice` graba frase por frase, así que no sirve para esto: díselo a la persona. Si te da la toma, déjala montada en
  `voice/voz.wav` (el render la usa sola) y escribe tú `score.gen.js`.
- **La frase clave lleva intención**: al estilo común se le suma sólo en ese turno («seguro, baja el ritmo y remata el nombre»), y se graba
  otra vez la plática entera con las mismas dos voces para sacar de ahí esa frase.
- **La marca se escribe como suena** en el texto que se graba (en `lexicon.json` si usas `voice`); en pantalla va bien escrita.

## Karaoke

Una sola línea a la vez, 72 px, partida en puntuación o pausas > 0.6 s; palabra actual en color, dichas en tinta,
por decir en gris. Los tiempos salen de `window.SCORE.caps` (`score.gen.js`), que `ghosty video voice` estima
repartiendo cada frase entre sus palabras. Si tienes una transcripción palabra por palabra de `voice/voz.wav`,
escribe tú el `score.gen.js` (sin la primera línea de comentario, para que `voice` no lo pise).

## Música y efectos

- **Hazla a la medida:** `ghosty video music . --style <estilo> --hits 4.2,9.8`. Estilos: `warm` (voz que explica), `lofi` (muy de
  fondo), `drive` (lanzamiento, tecnología), `cinematic` (historia, logo), `dark` (tensión), `playful` (humor). En `--hits` van
  los 1 a 4 segundos que importan (revelación, logo), no todas las animaciones. Corre después de fijar la duración; si la
  composición cambia de largo, córrelo otra vez. `--seed 2` da otra versión. No puedes oírla: entrega dos y que elija la persona.
- **Problema → solución: `--drop <segundo>`.** `ghosty video music . --style drive --drop 8.7` deja la misma canción contenida (lejana, sin
  resolver) hasta ese segundo y la suelta ahí con su golpe. Con una pista de la persona: `--bed cancion.mp3 --drop 8.7`; si avisa que no
  halla un golpe claro, dale el segundo de la canción con `--bed-hit 14.9`. Necesita ffmpeg en la computadora.
  - **Cuándo sí:** el guion tiene un solo giro claro. El segundo es el de la palabra clave o el producto, sacado de `voice/voz.json` ya
    final; si la voz cambia, córrelo otra vez. **Cuándo no:** listas, tutoriales o videos sin giro; ahí van `--hits` o nada.
  - **La duda se cuenta con la MISMA pieza, apagada y luego abierta.** No pongas otra música para el problema: un piano salteado sonó a
    suspenso de caricatura y se descartó. La tensión sale de lo que falta (agudos, bombo, resolución), no de notas «de misterio».
  - Mira en la respuesta `drop`: `measured` a menos de 0.04 s de lo pedido y `afterDb` unos 8 dB arriba de `beforeDb`.
- O busca una ya hecha: `ghosty media search "cálida, sin voz" --kind music` y úsala con `--bed media:<id>@0`.
- Si traes la tuya: **instrumental** con licencia clara (CC BY con crédito en `music/bed.credit.txt`, CC0 o propia) en
  `music/bed.mp3`, tan larga como el reel. Cama **calma** para voz que explica; nada de covers ni remixes.
- Efectos (CC0 o propios) en `sfx/`. Un efecto por animación, nunca el mismo dos veces seguidas (`pop` / `pop-2`);
  con `back.out(s)` el golpe va en `1/(s+1)` del tween. Cada efecto va como `--sfx sfx/<archivo>@<segundo>`.
- **Lo que cae en el contacto es el pico, no el inicio del archivo**: `@` = segundo del contacto − segundo del pico dentro del archivo. Mídelo;
  un golpe con cola o un aire largo llega tarde si no lo restas.
- **Jerarquía:** golpe principal fuerte, clics y entradas medios, aires y tics muy abajo (unos 10 dB menos que el golpe). En una serie de tics,
  cambia un poco el volumen en cada uno.
- **Nada tapa la voz:** un efecto fuerte no cae sobre una palabra; muévelo al hueco o bájalo (`:-6dB`). Si dudas entre música y voz, gana la voz.

## Mezcla y verificación

La mezcla la hace el render con las reglas de la casa: voz −15 LUFS, cama −26 LUFS que baja cuando entra la voz,
efectos al 0.7 y limitador al final. **La cama nunca va como `<audio>` en la composición.**

`ghosty video render --json` devuelve `verify` (cuadro 0, negros, duración, volumen, `problems[]`). Si `problems`
no viene vacío (exit 15), corrige y vuelve a renderizar. No puedes oír: mide. En la entrega di «medido, no oído»
y los números.
