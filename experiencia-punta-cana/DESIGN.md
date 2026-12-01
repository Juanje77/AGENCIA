# DESIGN · Punta Cana

## La idea
Un viaje a Punta Cana contado como una película. El scroll es el proyector.
Todo vive dentro de un marco con esquinas redondeadas sobre un fondo cálido,
como una ventana.

Adaptado de la plantilla "Ambrosía" de [capazero.app](https://capazero.app):
misma mecánica de scroll, mismo marco, misma ficha que sigue al cursor. Lo que
cambia es el contenido (Punta Cana en vez de un gelato de Mykonos) y la marca
(los colores y tipografías de Esplora en vez de los propios de la plantilla).

## Colores
Son los mismos tokens que ya usa el resto del sitio de Esplora
(`src/agencia/web/estatico/publico.css`), no una paleta nueva:

| Nombre en este archivo | Valor | Token de Esplora | Uso |
|---|---|---|---|
| `--navy` | `#823513` | `--ember-rust` / `--fondo` | Fondo de la página, alrededor del marco |
| `--marble` | `#FFFCE9` | `--buttercream` / `--texto` | Texto sobre las fotos, botón píldora |
| `--ink` | `#281006` | `--charred-clove` / `--acento-texto` | Texto sobre el botón píldora |
| `--gold` | `#e8a23f` | — (dorado cálido, elegido para este microsite) | Acentos: línea del capítulo activo, segunda línea de cada titular, precio en la ficha |

El color fuerte lo ponen las fotos del Caribe. La interfaz se queda en
buttercream y dorado para no competir.

## Tipografías
- **Bebas Neue**: titulares, logo, nombre y precio en la ficha. Todo en
  mayúscula (como en el resto del sitio). La plantilla original usaba
  itálica para la segunda línea de cada titular (recurso propio de una
  serif editorial); como Bebas Neue no tiene itálica real, esa segunda
  línea se destaca con el color dorado en vez de cursiva.
- **Inter**: textos, menú y botones.

Las dos se cargan por Google Fonts (`<link>` en el `<head>`), igual que el
resto de las páginas de Esplora. A diferencia de la plantilla original —que
las traía incrustadas en el archivo para funcionar sin internet—, esta
versión necesita conexión para verse con la tipografía correcta; sin
internet cae a la fuente del sistema, sigue siendo legible.

## Medidas
Intactas respecto a la plantilla original:
- Marco: separado del borde con `clamp(8px, .9vw, 16px)` y radio
  `clamp(16px, 1.6vw, 28px)`.
- Margen interior: `clamp(22px, 3.6vw, 64px)`.
- Botones: píldora de 36 px de alto, radio total.
- Curva de movimiento: `cubic-bezier(.16, 1, .3, 1)`.

## Reglas
1. Una imagen por pantalla, a sangre. Nada de tarjetas ni rejillas.
2. Texto siempre sobre un degradado oscuro en los bordes de la imagen, para
   que se lea.
3. Titulares cortos, de dos líneas, abajo a la izquierda. El párrafo,
   pequeño, abajo a la derecha.
4. Un solo momento estrella por escena. En la primera es el paso de día a
   noche sobre las 4 experiencias; en la última, la foto que se enmarca.
5. El movimiento lo conduce el scroll. Nada se anima solo, salvo el fundido
   día/noche.
6. **Fotografía real, no pintura.** A diferencia de "Ambrosía" (pinturas al
   óleo generadas con IA), acá el estilo es fotografía de turismo real: luz
   natural, colores vívidos del Caribe, sin ilustración ni filtro pictórico.
   Esto es intencional: el resto del sitio de Esplora usa fotos reales, y
   esta landing tiene que sentirse parte del mismo sitio, no una pieza de
   campaña aislada.

## Imágenes
- Escenas (`s1`, `s2`, `s3`, `s4`, `s6`, `gal`): horizontales, 2400×1339 px,
  en WebP.
- Experiencias (`sab_dia`, `sab_noche`, `sab_l0`–`sab_l3`): la misma toma
  panorámica en 6 versiones (día, noche y una por experiencia iluminada),
  2560×1429 px, para poder superponerlas.
- Iconos de "incluye" (`img/ing/*.webp`): miniaturas cuadradas de 112×112 px
  con fondo transparente.

Las 19 imágenes de este reparto son **placeholders** (bloques de color de la
paleta de Esplora con una etiqueta) generados para que la página se pueda
abrir y probar el mecanismo hoy mismo. Los prompts para reemplazarlas por
fotos reales (o generadas con IA) están en `PROMPT.md`.
