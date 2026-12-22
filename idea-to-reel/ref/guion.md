# Guion: la historia manda

La historia es el producto; los efectos la sirven. **Nada de HTML, voz, cuadros ni render antes de que la
persona apruebe `STORY.md`** (`ghosty video` lo rechaza sin la línea de aprobación). Un minuto cuenta una historia
completa; no es un demo de efectos.

## STORY.md (plantilla en `$SK/templates/STORY.md`)

1. **Flyer primero** si hay marca o evento: una pieza fija que decide paleta, objetos y tono; el video lo reusa.
2. `Estilo: <id>` (catálogo en `$SK/templates/estilos/ESTILOS.md`; ver `ref/estilo.md`).
3. **3 líneas:** frase con la que abre · frase con la que cierra · qué se lleva el espectador sobre la marca.
4. **Guion por beat** en tabla: beat · tiempo · lo que se ve (objeto concreto) · **imagen** (qué se genera con
   generada, o «—») · frase literal (voz y subtítulo). Columna opcional «Voz» por beat (`am_michael en-us`).
5. **Reparto** (`Personaje | Voz | Preset | Nota`) si hay más de una voz (`ref/voz.md`).
6. Con el sí: `Aprobado por la persona: <fecha> «<lo que respondió, literal>»` al inicio de una línea.

## Acuerdos del video

- Lleva `ACUERDOS.md` en la carpeta: una línea numerada por cada cosa que la persona aprobó, pidió o rechazó, con la fecha y sus palabras. Si
  algo cambia, anota qué número sustituye. **Léelo antes de tocar escena, cámara, voz o montaje.**
- **Mejorar no es rediseñar:** cambia sólo lo que se pidió. Para quitar o reemplazar algo acordado, pregunta antes, en una línea aparte.
- Lo que propones y nadie ha confirmado va marcado «propuesto», nunca como acuerdo.

## Reglas de guion

- **Abre con una pregunta directa al espectador sobre su situación real** (o con un objeto concreto en
  pantalla). Prohibido «Tu X ya hace Y. Ahora Z» y «¿Y si tu X…?».
- **Cierre circular**: la imagen de apertura vuelve transformada.
- **Frases concretas** que se entienden solas, sin pronombres que apunten a otra frase.
- **Clímax en el orden real** del proceso (p. ej. pago → «cerró una venta»).
- **Nunca cerrar contra la marca.**
- **CTA con verbo, URL y fecha** si aplica; por defecto «Crea tu propio Agente de IA en ghosty.studio».
- **Duración: 30–60 s**, ≥ 3 escenas y **máximo 6 beats en 30 s (8 en 45, 10 en 60)**; el dato más fuerte
  antes del segundo 3. Cada beat lleva «armado hasta» (entra su último elemento) y «quieta hasta» (entra su
  cortinilla): **≥ 2.5 s entre los dos**. Si no cabe, se recorta texto o beats, nunca el tiempo de lectura.
- **Cada escena con un objeto concreto protagonista**, grande; ninguna escena casi vacía.
- **URLs en la voz:** se escriben como se dicen («formmy punto app») o se evitan («en su propia dirección»);
  la URL completa va sólo en pantalla.
- **Voz `em_santa` es-419** siempre; otra sólo si la persona la pide, con la línea
  `Voz pedida por la persona: <lo que dijo>` en STORY.md (sin ella `ghosty video` la rechaza).

## Diálogo dictado o texto literal

«Que diga exactamente…» o un anuncio con su copy: la voz se respeta palabra por palabra, pero **no es permiso
para saltarse la estructura**. Igual propones, alrededor de su texto:
- una **pregunta de gancho** al espectador antes de su diálogo (o pide permiso para abrir con ella);
- un **cierre circular**;
- una **tarjeta final con marca y CTA dicho y escrito**: verbo + WhatsApp o URL (y logo si lo hay).

Sin esos datos (marca, logo, WhatsApp o URL) **no renderizas**: pregunta «¿Cuál es tu WhatsApp o tu página para
el cierre? ¿Tienes logo?». Un «sí» a «¿pongo marca?» significa pedir esos datos. **Nunca «sin marca» por
default**: sólo si la persona lo pide con esas palabras, y queda escrito en `STORY.md`.

Si piden algo de 10–15 s, es **excepción explícita aprobada** («queda de 12 s en vez de 30–60 s, ¿va?») y se
anota en `STORY.md`. Aun corto: nada de cola sin voz > 1.5 s, karaoke de color y CTA.
