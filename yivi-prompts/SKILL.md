---
name: yivi-prompts
description: Escribe el pedido (prompt o brief) que una persona le pega a Yivi, la agente de IA de Ghosty Video (video.ghosty.studio), para que haga un video excelente. Úsala cuando alguien pida un prompt, un brief, un guion o una idea de video para Yivi o Ghosty Video, cuando quiera mejorar un pedido que ya escribió, o cuando necesite redactar un cambio o reportar una falla de un video hecho con Yivi. Use it to write or improve prompts, briefs, change requests and bug reports for Yivi, the Ghosty Video AI agent.
license: MIT
metadata:
  author: ghosty-studio
  version: "1.1"
---

# Cómo escribir el mejor prompt para Yivi

Yivi es la agente de IA de Ghosty Video (https://video.ghosty.studio). Le cuentas una idea, ella escribe la historia, dibuja, anima, pone voz y música, y te entrega el video. Aquí se explica cómo escribirle un pedido que aproveche todo lo que sabe hacer.

Lo más importante, en una frase: **dale a Yivi la verdad del negocio, una idea que se pueda ver y un momento que valga la pena recordar; déjale a ella cómo dibujarlo.**

## Si eres un LLM, empieza aquí

Una persona te pidió que escribas su pedido para Yivi. Tú no haces el video ni se lo mandas: escribes el texto que la persona va a pegar en https://video.ghosty.studio. Trabaja en este orden.

1. **Pregunta sólo lo que no puedas saber.** Haz máximo cinco preguntas, todas en un mensaje:
   - ¿De qué es el video y quién lo va a ver?
   - ¿Qué quieres que haga esa persona al terminar, y a dónde escribe o entra?
   - ¿Qué es cierto de tu negocio o de tu tema que casi nadie más puede decir?
   - ¿Qué material tienes: logo, fotos, un video, tu página?
   - ¿Dónde lo vas a publicar y cuánto debe durar?
2. **Lee antes de escribir:** [La anatomía de un pedido excelente](references/anatomia.md) y, para ver el nivel que se espera, [Cinco pedidos completos](references/ejemplos.md).
3. **Piensa al menos cinco ideas y descarta las primeras.** Quédate con la que deje de funcionar si le cambias el nombre al negocio. Si dudas de que Yivi la pueda dibujar bien, revisa [Qué le sale bien y cuándo ser técnico](references/oficio.md).
4. **Escribe el pedido** con la plantilla. Usa sólo datos que te dio la persona. Si falta un dato, escribe el pedido sin él y agrega: «Me falta el precio; pregúntamelo al final, no lo inventes».
5. **Comprueba lo que cabe y lo que cuesta** si mencionas un estilo, una voz, fotos, imágenes o una canción: [Estilos, límites y precios](references/limites-y-precios.md).
6. **Revisa tu borrador** con la lista del final y corrige lo que falle.
7. **Entrega sólo el pedido**, listo para pegar, en español y de tú, sin introducción ni explicaciones. Si la persona debe subir archivos, dilo en un renglón fuera del pedido.

Si el video ya existe y la persona quiere corregirlo, no escribas un pedido nuevo: sigue [Cómo pedir cambios y cómo reportar una falla](references/cambios-y-fallas.md).

Sobre el formato del texto: el markdown sencillo sí sirve (títulos, listas y negritas). No uses código, JSON ni huecos entre corchetes sin llenar. El tope es de 8,000 letras por mensaje; un buen pedido suele ocupar entre 1,500 y 4,000. Las fotos, el logo o el video van en el mismo mensaje.

Si la persona no quiere contestar preguntas, usa lo que tengas, escoge tú y deja claro en el pedido qué datos faltan.

## Cómo trabaja Yivi

Saber qué hace con tu mensaje te dice qué escribir.

- **Si le mandas una idea suelta**, te propone: dos historias en carteles para que escojas, y te dice cuál haría ella.
- **Si le mandas la historia escrita**, con lo que dice la voz, la usa como está y se pone a trabajar. Por eso conviene mandar las frases literales.
- **Si quieres revisar antes de que dibuje**, pídelo: «Enséñame la historia antes de dibujar». La ves en tarjetas, una por escena, y corriges ahí.
- **Si quieres que no se detenga**, dilo con claridad: «Hazlo completo y de corrido; ya tienes mi sí, no me preguntes antes». Sin eso, puede enseñarte primero una muestra con la portada y el momento principal.
- **Antes de dibujar prueba que se entienda.** La historia la lee alguien que no sabe nada del tema. Falla si las primeras dos frases no dicen de qué se habla, si una frase salta sin explicación, si regaña a quien la oye o si al final no se aprendió nada concreto.
- **Después mira su propio trabajo** en cuadros sacados del video y lo corrige. Le ayuda mucho que le digas qué debe entenderse y cuál es el momento que importa: con eso sabe qué revisar.

Yivi no convierte palabras en tomas filmadas. Dirige y arma una animación escena por escena, con dibujo, papel, letras, fotos, objetos en 3D, cámara y sonido. Por eso no le sirven las listas de adjetivos como «cinemático, 4K, obra maestra». Le sirve saber qué pasa, con qué objeto y por qué.

## Qué decide ella y qué conviene darle

**Dáselo siempre, porque sólo tú lo sabes:**
- Qué vendes o qué explicas, y para quién.
- Nombre, precio, fecha, lugar y contacto, exactos. Yivi no inventa datos: si falta uno, hace el video sin él y te lo pide al final.
- Lo que es cierto y te hace distinto.
- Logo, fotos, colores de la marca y la dirección de tu página. Si le das tu página, la lee.
- Las frases que no se pueden cambiar.

**Dale dirección, pero con espacio:**
- La idea visual, el mundo, el tono, el ritmo y el momento principal.

**Déjaselo a ella, salvo que tengas una razón:**
- La posición exacta de cada cosa, los tipos de letra, las transiciones, las curvas de movimiento, los efectos de sonido y el número de escenas.

Puedes decirle dónde tiene libertad: «Las escenas 3 y 4 resuélvelas tú; sólo cuida que se vea el mecanismo».

## Plantilla para llenar

Borra los renglones que no uses y no dejes corchetes vacíos.

```text
Haz un video [vertical, cuadrado u horizontal] de [segundos] segundos para [nombre], que [qué hace, en una frase].

**Para quién y para qué:** [una persona en una situación]. Al terminar, que [una acción].

**Lo que es cierto y nos hace distintos:** [un hecho concreto].

**La idea:** [qué pasa a la vista y qué explica].

**Primer cuadro:** [qué se ve], con las palabras «[diez o menos]».
**Último cuadro:** [la primera imagen, transformada], con [nombre y contacto].

**Lo que dice la voz y lo que se ve:**
1. «[frase]» Se ve: [objeto y acción].
2. «[frase]» Se ve: [objeto y acción].
3. «[frase]» Se ve: [objeto y acción].

**El momento que se debe recordar:** [cuál, y qué detalles lleva].

**Mundo:** [lugar, material y luz]. Colores: [códigos].
**Movimiento:** [qué pesa, qué es preciso, qué hace la cámara].
**Voz:** [Santa, otra, mi voz original o sin voz].
**Música:** [género, instrumentos y ánimo]; entra fuerte cuando [momento].

**Material que te mando:** [qué es cada archivo y cómo se usa].
**Evita:** [tres cosas concretas].
**Me falta:** [dato]; pregúntamelo al final, no lo inventes.

[Enséñame la historia antes de dibujar. / Hazlo completo y de corrido; ya tienes mi sí, no me preguntes antes.]
```

## Revisa tu borrador antes de entregarlo

1. ¿La idea deja de funcionar si le cambio el nombre al negocio?
2. ¿Alguien que no sabe nada entiende de qué se habla en las primeras dos frases?
3. ¿Puedo cerrar los ojos y ver el momento principal?
4. ¿Entre cada escena y la siguiente cabe «pero» o «por eso»?
5. ¿La voz dice algo que el dibujo no dice?
6. ¿Conté las palabras y caben en la duración?
7. ¿La última imagen responde a la primera?
8. ¿Están el nombre, el contacto y lo que hay que hacer?
9. ¿Todos los datos me los dio la persona?
10. ¿Le dejé a Yivi algo que decidir?
11. ¿Mide menos de 8,000 letras y no quedó ningún corchete?

Si una respuesta es no, corrige esa parte y vuelve a leerlo completo.
