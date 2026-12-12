# Punta Cana · experiencia cinematográfica

Landing de una sola página para la salida grupal a Punta Cana, con scroll
cinematográfico: una experiencia distinta a `/salidas-grupales/punta-cana`
(el itinerario día por día de siempre), pensada para compartir como pieza
de campaña o pegar en redes/WhatsApp.

Está adaptada de **"Ambrosía"**, una plantilla gratuita de
[capazero.app](https://capazero.app) (una gelatería de Mykonos), a la marca
de Esplora y al contenido real de la salida a Punta Cana.

## Cómo abrirla
Doble clic en `index.html`. Se abre en el navegador. Necesita internet la
primera vez para cargar las tipografías (Bebas Neue e Inter, las mismas que
el resto del sitio) — sin conexión, igual funciona, solo que con la fuente
del sistema.

## Qué está listo
- Las 6 escenas, los capítulos, el header, el cierre y los botones: todo el
  texto es real (la salida a Punta Cana, 6 al 13 de enero, U$S 1.350 por
  persona, igual que en `/salidas-grupales/punta-cana`).
- Las 4 "experiencias" del hero (Playa Bávaro, Isla Saona, Buceo y snorkel,
  Noche de resort), con sus "incluye" y notas — tomadas del `itinerario-
  punta-cana.html` real del sitio (catamarán, Isla Saona, buceo ya estaban
  mencionados ahí como excursiones opcionales de ejemplo).
- Los botones de reserva van a WhatsApp de verdad
  (+54 9 2954 44-7929, con el mismo mensaje que usa el resto del sitio), y
  "Ver itinerario" lleva a la página real de la salida.
- Colores y tipografías: los mismos tokens que usa
  `src/agencia/web/estatico/publico.css` (ver `DESIGN.md`).
- El mecanismo de scroll, el efecto de noche al pasar el cursor sobre una
  experiencia, el cierre en el "cuadro enmarcado" y el bucle infinito:
  intactos, tal cual los trae la plantilla original.

## Qué falta
- **Las imágenes son placeholders.** Las 19 (6 escenas + 6 variantes del
  hero + 13 íconos) son bloques de color de la paleta de Esplora con una
  etiqueta, para poder abrir la página y probar que todo funciona. Los
  prompts para generar las reales están en `PROMPT.md`.
- Los precios de "Isla Saona" y "Buceo y snorkel" dicen "Consultar": no hay
  un precio de addon confirmado por el mayorista (Ola) para esas
  excursiones opcionales. Reemplazar cuando se tenga.
- Los 6 videos de transición son opcionales (ver `PROMPT.md`): sin ellos,
  las escenas se funden entre sí, no rompe nada.
- Los links de Instagram/Facebook del pie son los mismos placeholder ("#")
  que ya tiene el resto del sitio — completar cuando estén las cuentas
  reales.

## Dónde está publicada
Ya está en vivo en el sitio real, en
`/salidas-grupales/punta-cana/experiencia` (la registra
`PAGINAS_PUBLICAS` en `src/agencia/web/rutas.py`). Esta carpeta
(`experiencia-punta-cana/`) es la **fuente de trabajo**: se edita acá, y la
copia que de verdad se sirve es otra, dentro de `src/agencia/web/estatico/`:

- `src/agencia/web/estatico/punta-cana-experiencia.html` — copia de
  `index.html` con las rutas de imagen reescritas de `img/...` a
  `/estatico/punta-cana/img/...` (así las resuelve el despachador de rutas,
  igual que cualquier otra imagen del sitio).
- `src/agencia/web/estatico/punta-cana/img/` — copia de la carpeta `img/`
  de aquí.

Después de cualquier cambio en `index.html` o en `img/` (por ejemplo, al
reemplazar los placeholders por las imágenes reales), hay que repetir ese
mismo paso para que se vea en el sitio real:

```bash
cp experiencia-punta-cana/index.html src/agencia/web/estatico/punta-cana-experiencia.html
sed -i 's#img/#/estatico/punta-cana/img/#g' src/agencia/web/estatico/punta-cana-experiencia.html
cp -r experiencia-punta-cana/img/* src/agencia/web/estatico/punta-cana/img/
```

Esta carpeta (`experiencia-punta-cana/`) también sigue funcionando sola
-con doble clic, sin depender del sitio- si alguna vez hace falta
compartirla como archivo suelto o subirla a otro lado (Cloudflare Pages,
etc.).

## Créditos
Plantilla base "Ambrosía" de [capazero.app](https://capazero.app), gratuita
y de uso libre (incluso comercial). Las imágenes placeholder de esta
adaptación están generadas con ImageMagick, no con IA.
