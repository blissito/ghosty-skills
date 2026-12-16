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

Pasó en un video real: tres frases grabadas aparte, con la misma voz, sonaban a otra persona.

- **Se regenera toda la narración, no la frase suelta**: cambia el texto y vuelve a correr `ghosty video voice` completo.
- Con voces que interpretan (Gemini, ElevenLabs): **una sola toma de todo el guion**, con el mismo modelo, la misma voz y la
  misma instrucción de estilo, y luego se corta por frases. Dos tomas aparte cambian de tono y ritmo aunque la voz se llame igual.
- La pronunciación se corrige en **cómo se escribe la palabra**, nunca en la instrucción de estilo: eso cambia la interpretación.
- Si sólo se puede una frase suelta (voz cara), compárala con las vecinas en tono, ritmo y timbre. Igualar el volumen no basta.
- Si cambian los tiempos, se reajustan las escenas y se renderiza de nuevo.

**Marcas y consonantes finales**: revisa que se oiga la última letra («Deník» salía «deni»). Un transcriptor normal lo esconde
porque adivina la palabra: usa uno que escriba lo que suena y revisa también la mezcla final, con la música encima.

## Personajes

- **Nunca la misma voz en dos personajes**: reparto en `STORY.md` (`Personaje | Voz | Nota`).
- **Ghosty no tiene voz ni boca**: habla con el rig (gestos), nunca «mueve la boca».

## Karaoke

Una sola línea a la vez, 72 px, partida en puntuación o pausas > 0.6 s; palabra actual en color, dichas en tinta,
por decir en gris. Los tiempos salen de `window.SCORE.caps` (`score.gen.js`), que `ghosty video voice` estima
repartiendo cada frase entre sus palabras. Si tienes una transcripción palabra por palabra de `voice/voz.wav`,
escribe tú el `score.gen.js` (sin la primera línea de comentario, para que `voice` no lo pise).

## Música y efectos

- Música **instrumental** con licencia clara (CC BY con crédito en `music/bed.credit.txt`, CC0 o propia) en
  `music/bed.mp3`, tan larga como el reel. Cama **calma** para voz que explica; nada de covers ni remixes.
- Efectos (CC0 o propios) en `sfx/`. Un efecto por animación, nunca el mismo dos veces seguidas (`pop` / `pop-2`);
  con `back.out(s)` el golpe va en `1/(s+1)` del tween. Cada efecto va como `--sfx sfx/<archivo>@<segundo>`.

## Mezcla y verificación

La mezcla la hace el render con las reglas de la casa: voz −15 LUFS, cama −26 LUFS que baja cuando entra la voz,
efectos al 0.7 y limitador al final. **La cama nunca va como `<audio>` en la composición.**

`ghosty video render --json` devuelve `verify` (cuadro 0, negros, duración, volumen, `problems[]`). Si `problems`
no viene vacío (exit 15), corrige y vuelve a renderizar. No puedes oír: mide. En la entrega di «medido, no oído»
y los números.
