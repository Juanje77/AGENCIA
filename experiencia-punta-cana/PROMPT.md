# PROMPT · Punta Cana

Esta página ya está adaptada a Punta Cana y a la marca de Esplora (textos,
colores, tipografías, botones). Lo único que falta son las imágenes reales:
hoy tiene placeholders (bloques de color con una etiqueta) en su lugar.

Este documento trae los prompts para generarlas con una IA de imágenes.
Todos comparten el mismo estilo para que la película se vea consistente.

## Estilo común (repetir en cada prompt)

```
Fotografía real de alta calidad, estilo editorial de turismo, luz natural
cálida, colores vívidos del Caribe (turquesa, blanco, dorado), sin texto ni
marcas de agua ni logos, sin personas reconocibles en primer plano (preferir
planos generales, gente de espaldas o fuera de foco), horizontal.
```

**Importante:** no es pintura ni ilustración (a diferencia de la plantilla
original "Ambrosía", que usaba pinturas al óleo). Acá el estilo es
fotografía real, para que combine con el resto del sitio de Esplora.

## Las 6 escenas (2400×1339 px cada una)

1. **`img/s1.webp` — "Empieza en Santa Rosa."**
   > Interior de una casa en un pueblo del interior de Argentina, de mañana
   > temprano: una valija de viaje lista junto a la puerta de calle, luz
   > cálida entrando por una ventana. Si aparece una persona, que esté de
   > espaldas o fuera de foco, tomando la valija.

2. **`img/s2.webp` — "Un vuelo directo al Caribe."**
   > Vista desde la ventanilla de un avión comercial, con el ala visible,
   > sobrevolando el mar Caribe: el agua pasa de azul profundo a turquesa
   > cerca de la costa, algunas nubes dispersas.

3. **`img/s3.webp` — "Un resort frente al mar."**
   > Lobby o recepción de un resort todo incluido frente al mar en Punta
   > Cana, con un mostrador de bienvenida y un par de copas de bienvenida
   > (cóctel tropical) sobre una bandeja, luz cálida, vista al mar de fondo.

4. **`img/s4.webp` — "Arena blanca, agua turquesa."`**
   > Playa de Punta Cana, arena blanca muy fina, agua turquesa transparente,
   > palmeras inclinadas típicas del Caribe, un par de reposeras vacías, luz
   > de media tarde.

5. **`img/s6.webp` — "La cena está frente al mar." (escena de cierre)**
   > Mesa larga puesta para la cena en la playa o la terraza de un resort en
   > Punta Cana, al atardecer, con velas o luces cálidas, vista al mar con
   > el sol bajo en el horizonte.

6. **`img/gal.webp` — el "recuerdo enmarcado" (fondo del cierre)**
   > Una pared lisa y prolija de un living o una sala, de un tono neutro
   > cálido, con un marco vacío colgado. El hueco del marco tiene que ocupar,
   > dentro de la imagen completa, aproximadamente: desde 35,5% hasta 65,5%
   > del ancho, y desde 31,9% hasta 65,3% del alto (son los valores `HOLE`
   > del `index.html`: no hace falta ser exacto, pero sí parecido). Dentro
   > de ese hueco va a encastrarse la escena 6 (la cena frente al mar), como
   > si fuera la foto puesta en el marco.

## Las "experiencias" del hero (2560×1429 px cada una)

Son **la misma composición exacta**, repetida en 6 variantes. Generá
primero la de día, y pedile a la IA que mantenga encuadre, cámara y
elementos idénticos en las demás (o edítala si tu herramienta lo permite,
en vez de generar cada una de cero).

**Base (`img/sab_dia.webp`):**
> Vista panorámica de un resort todo incluido en Punta Cana, de día, desde
> un punto elevado que muestre en una sola imagen, de izquierda a derecha:
> una playa de arena blanca con reposeras (zona 1, aprox. a 24% del ancho),
> un muelle con catamaranes saliendo hacia el mar (zona 2, a 41%), una zona
> de arrecife o buceo con boyas de colores (zona 3, a 59%) y una terraza de
> resort con mesas para la cena (zona 4, a 76%). Luz de mediodía, cielo
> despejado, mar turquesa.

**Noche (`img/sab_noche.webp`):**
> La misma composición exacta de la imagen anterior, de noche, con las
> luces del resort, el muelle y la terraza encendidas.

**Iluminadas, una por experiencia (misma composición, solo cambia dónde
cae la luz):**
- `img/sab_l0.webp` — Playa Bávaro: "...con un haz de luz cálido
  iluminando solo la zona de la playa (zona 1), el resto en penumbra."
- `img/sab_l1.webp` — Isla Saona: "...iluminando solo el muelle y los
  catamaranes (zona 2), el resto en penumbra."
- `img/sab_l2.webp` — Buceo y snorkel: "...iluminando solo la zona de
  arrecife (zona 3), el resto en penumbra."
- `img/sab_l3.webp` — Noche de resort: "...iluminando solo la terraza de
  cena (zona 4), el resto en penumbra."

## Los 13 íconos de "incluye" (112×112 px, fondo transparente)

Estilo plano y minimalista, un solo trazo o silueta, en un color cálido
(tierra/dorado), sin texto, fondo transparente:

| Archivo | Qué representa |
|---|---|
| `img/ing/sombrilla.webp` | Sombrilla y reposera de playa |
| `img/ing/toalla.webp` | Toalla de playa doblada |
| `img/ing/bebidas.webp` | Copa de trago tropical |
| `img/ing/traslado.webp` | Van o combi de traslado turístico |
| `img/ing/catamaran.webp` | Catamarán navegando |
| `img/ing/almuerzo.webp` | Plato de almuerzo |
| `img/ing/guia.webp` | Guía turístico (persona con bandera) |
| `img/ing/equipo.webp` | Máscara y tubo de buceo/snorkel |
| `img/ing/instructor.webp` | Instructor de buceo (pulgar arriba) |
| `img/ing/inmersiones.webp` | Burbujas de buceo |
| `img/ing/cena.webp` | Plato de cena elegante |
| `img/ing/show.webp` | Máscaras de teatro o micrófono |
| `img/ing/bar.webp` | Botella y copa (barra libre) |

## Sobre los videos (opcional)

Como en la plantilla original, esta página funciona sin videos: las escenas
se funden entre sí. Si querés los 6 videos de transición (3 a 5 segundos,
sin audio, cada uno empieza en una escena y termina en la siguiente),
guardalos en `video/` con los nombres `t0.mp4` a `t5.mp4` — la página ya los
busca ahí. `t0` va de "Experiencias" a "Santa Rosa", ... `t5` vuelve de "La
mesa" a "Experiencias" (el cierre del bucle).

Para generarlos con una IA de video, usá como primer y último cuadro las
imágenes de las dos escenas que conecta cada tramo (por ejemplo, `t0.mp4`
entre `sab_*` y `s1.webp`).

## Si querés adaptarla a otro destino

Esta misma página se puede volver a adaptar (otro destino, otras 4
experiencias) siguiendo el mismo patrón: cambiá el array `FL` y los textos
de `.cap` en `index.html`, el `CH` de capítulos, y generá imágenes nuevas
con prompts como los de arriba, cambiando el destino y las 4 experiencias.
