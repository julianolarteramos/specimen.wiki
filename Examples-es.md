# Ejemplos

*[English](Examples) · Español*

specimen trae cuatro órganos de ejemplo y conserva los ejemplos de máquinas de Anatomy como referencia para soportes e instrumentos. Cada ejemplo es un script de Node que escribe páginas autocontenidas junto a él; las páginas generadas están en el repositorio, y las páginas claras de los órganos se copian al [sitio de demostración](https://julianolarteramos.github.io/specimen/). Las páginas de detalle de cada órgano están en inglés.

## Los órganos

| | Ejemplo | Vistas | Página (clara) | En vivo |
|---|---|---|---|---|
| ![Corazón](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart.webp) | **[Corazón](Example-Heart)**, Fig 1. La referencia: cavidades, orejuelas apoyadas, grandes vasos con su corte y su luz, arterias coronarias; un modelo que late y una lectura en bpm | 15°, 45°, 75°, 105°, corte de cuatro cavidades, pericardio (6) | 556 KB | [heart.html](https://julianolarteramos.github.io/specimen/heart.html) |
| ![Riñón](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/kidney-section.webp) | **[Riñón](Example-Kidney)**, Fig 2. Un riñón izquierdo con su glándula suprarrenal, entero y en corte coronal | frente, girado 50°, corte coronal (3) | 219 KB | [kidney.html](https://julianolarteramos.github.io/specimen/kidney.html) |
| ![Cerebro](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/brain.webp) | **[Cerebro](Example-Brain)**, Fig 3. La mitad izquierda de un cerebro: circunvoluciones y surcos, la cisura lateral y el surco central, el cerebelo y el tronco del encéfalo | lateral, desde delante, desde atrás (3) | 335 KB | [brain.html](https://julianolarteramos.github.io/specimen/brain.html) |
| ![Hígado](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/liver.webp) | **[Hígado](Example-Liver)**, Fig 4. Lóbulos, ligamento falciforme, vesícula biliar, los vasos del hilio y la vena cava inferior | frente, desde la derecha, desde atrás (3) | 171 KB | [liver.html](https://julianolarteramos.github.io/specimen/liver.html) |
| ![Sistema endocrino](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/endocrine.webp) | **[Sistema endocrino](Example-Endocrine)**, Fig 5. El sistema endocrino en un medio torso cortado en el plano coronal, con la respuesta al estrés en bucle: adrenalina rápida, cortisol lento y el freno del cortisol. Páginas en inglés y en español | 5 vistas giradas | unos 990 KB | [endocrine.html](https://julianolarteramos.github.io/specimen/endocrine.html) · [endocrine-es.html](https://julianolarteramos.github.io/specimen/endocrine-es.html) |
| ![Sistema nervioso central](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/nervous-system.webp) | **[Sistema nervioso central](Example-Nervous-System)**, Fig 6. Encéfalo y médula en 34 piezas que se ocultan, se atenúan, se aíslan, se separan, se pelan y se cortan. Vive en [su propio repositorio](https://github.com/julianolarteramos/sistema-nervioso-central) (la página del modelo está en español; la página de la wiki, en inglés) | 10 | [En vivo](https://julianolarteramos.github.io/sistema-nervioso-central/) |

Los tamaños son los que imprimen los scripts (1 KB = 1024 bytes) para las páginas claras del commit `19c9787`. Cada vista de cada órgano se audita en modo orgánico, y la integración continua regenera las páginas y las compara byte a byte.

### Generar

```sh
node examples/heart/build.mjs [--light] [--audit] [--quick] [--view=<clave>]
node examples/kidney/build.mjs [--light] [--audit] [--quick] [--view=<clave>]
node examples/brain/build.mjs  [--light] [--audit] [--quick] [--view=<clave>]
node examples/liver/build.mjs  [--light] [--audit] [--quick] [--view=<clave>]
```

El corazón tarda varios minutos por tema; los demás órganos, de segundos a un minuto. Las opciones se explican en [Primeros pasos](Getting-started-es#generar-los-ejemplos-que-trae).

### Cuál leer primero

- **Para aprender la API con el menor número de líneas:** [Riñón](Example-Kidney) (96 líneas): un campo, un corte, `cores` y el constructor compartido.
- **Para vasos de superficie, apéndices apoyados, un corte con válvulas y una membrana:** [Corazón](Example-Heart) (`geometry.mjs`, 175 líneas).
- **Para un campo escrito a mano (pliegues procedurales) y el ajuste del peso de la página:** [Cerebro](Example-Brain).
- **Para bordes agudos hechos con planos, ligamentos sobre la superficie y límites de tejido exactos:** [Hígado](Example-Liver) (`model.mjs`).

## Qué muestra cada uno

**Corazón.** Un solo campo con cuatro cavidades (elipsoides mezclados con `k` 18, 15 y 9 y una bola de ápex), dos orejuelas apoyadas sobre la superficie, trece vasos con su corte y su luz (el arco aórtico con sus tres ramas, el tronco pulmonar que se divide bajo el arco, las cavas y cuatro venas pulmonares) y cuatro coronarias que siguen la superficie. El corte de cuatro cavidades centra las cavidades sobre el plano, talla el tabique con el ventrículo izquierdo y muestra valvas, cuerdas y músculos papilares; el pericardio es el órgano engrosado 3,5 unidades, dibujado como velo con opacidad 0,32. Un modelo puro (`model.mjs`) mueve el latido: 72 bpm en reposo, entre 48 y 150, sístole de un tercio del ciclo, contracción de 1,4 %.

**Riñón.** Tres elipsoides mezclados con `k = 14` y un hilio tallado; arteria, vena y uréter con su corte; la suprarrenal como dos elipsoides aplanados sobre el polo superior. El corte coronal es un solo plano: pirámides, cálices, pelvis, grasa del seno y las dos capas de la suprarrenal salen todas de `cores`, que colorean la cara de corte sin cambiar la forma.

**Cerebro.** Cuatro lóbulos mezclados y recortados en el plano medial. Las circunvoluciones salen de un campo escrito a mano (siete ondas planas con semilla fija, limitado a una capa de 3,4 unidades bajo la superficie); la cisura lateral y el surco central son surcos colocados según la anatomía. Para mantener cada vista cerca de 95 KB, pinta con `toneSmooth: 2.5` y `lineSmooth: 0.2`.

**Hígado.** Un lóbulo derecho grueso, una cúpula y un lóbulo izquierdo que se afina, mezclados con `k = 22`; dos semiespacios forman el borde inferior agudo. El ligamento falciforme es un pliegue bajo trazado sobre la superficie que sigue como ligamento redondo por la escotadura. En el hilio, el colédoco va delante a la derecha, la arteria hepática delante a la izquierda y la vena porta detrás. Todo el hígado se envuelve como una sola hoja exacta (`custom`), para que los demás tejidos terminen donde sus superficies salen de la del hígado. El lóbulo derecho tiene unas 4,8 veces el volumen del izquierdo.

## El constructor compartido

El riñón, el cerebro y el hígado se construyen con una sola función, `run(spec)` de `examples/shared/specimen.mjs`; el corazón es anterior y tiene su propio `build.mjs`, que hace lo mismo. Por cada vista, en un proceso hijo: ajusta la cámara a la peana y a los límites del campo en el acimut de la vista, registra la peana, el collarín y la varilla (declarada como `blend` dentro del órgano), pinta el campo en modo `overlay`, lo registra con `A.field`, ordena, compacta el SVG y, con `--audit`, audita en modo orgánico. El proceso padre corre todas las vistas en paralelo y escribe la tarjeta con las vistas apiladas, los puntos de vista, la leyenda, el pie y el script de la página.

## Los ejemplos de máquinas

Se conservan de Anatomy como referencia para soportes, instrumentos y las demás piezas del kit: `dial-indicator`, `desk-computer`, `arcade-cabinet`, `push-button`, `raptor-engine` y `ripple-tank` (WebGL), y los componentes de React `test-rig` y `spot-plate`. Se generan igual (`node examples/dial-indicator/build.mjs [--light] [--audit]`) y la integración continua los regenera todos.

## En otra parte

- La [charla sobre el sistema endocrino](Case-study-endocrine-system-talk) (en inglés) es un espécimen más grande construido fuera del repositorio: medio torso con cerebro, glándulas, corazón, riñones, vasos y nervios, que reutiliza las piezas del corazón con `B.place`.
