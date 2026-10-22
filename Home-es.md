# specimen

*[English](Home) · Español*

**specimen** es una skill de Claude Code que dibuja anatomía como modelos didácticos isométricos e interactivos en SVG. Cada órgano se construye con campos de distancia con signo suaves (lóbulos, cavidades, vasos, surcos), que se trazan por rayos al generar la figura y se convierten en SVG sombreado en cuatro tonos, con colores de tejido sobrios, montado sobre una peana torneada y una varilla, como un modelo de aula. La figura puede girar entre unas pocas vistas generadas de antemano, abrirse por un plano anatómico real o mostrar el órgano a través de una membrana translúcida. Cada vista pasa una auditoría geométrica y un chequeo de terminaciones de línea antes de publicarse.

specimen es un fork de [Anatomy](https://github.com/wheresryan22/anatomy), de Ryan ([@wheresryan22](https://github.com/wheresryan22)), con licencia MIT. Anatomy explica ideas técnicas como máquinas isométricas; specimen conserva su cámara, su renderizador, la tarjeta, la auditoría y las piezas de máquina, y agrega una capa orgánica para el cuerpo. Ver [Credits and license](Credits-and-license) (en inglés).

- **Repositorio:** https://github.com/julianolarteramos/specimen
- **Demo en vivo:** https://julianolarteramos.github.io/specimen/
- **Licencia:** MIT (© 2026 Ryan, © 2026 Julián Olarte)

<p align="center"><a href="https://julianolarteramos.github.io/specimen/heart.html"><img src="https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart-card.webp" width="440" alt="Una tarjeta enmarcada, Fig 1, Heart: un modelo de corazón de aula sobre una peana torneada, con el arco aórtico y sus tres ramas, el tronco pulmonar, las venas cavas y las arterias coronarias en rojo. Debajo, los puntos de vista y la lectura 72 bpm, diastole."></a></p>

## Instalación rápida

Con la CLI [`skills`](https://github.com/vercel-labs/skills), en el proyecto donde la quieras:

```sh
npx skills add julianolarteramos/specimen
```

Agrega `-g` para instalarla para tu usuario en lugar del proyecto, y `-a claude-code` para saltarte la pregunta de qué agentes configurar. O clónala a mano, de modo que `SKILL.md` quede en `<carpeta de skills>/specimen/SKILL.md`:

```sh
git clone https://github.com/julianolarteramos/specimen.git .claude/skills/specimen     # este proyecto
git clone https://github.com/julianolarteramos/specimen.git ~/.claude/skills/specimen   # todos los proyectos
```

Después, en Claude Code:

```text
/specimen un modelo de corazón de aula para una clase de fisiología: late a 72 bpm, gira y se abre por el plano de cuatro cavidades. Una página HTML, tema claro.
```

Requisitos: Node.js 20.10 o posterior (sin `npm install`) y Chrome o Chromium para los chequeos. Los detalles están en [Primeros pasos](Getting-started-es).

## Galería

Todas las imágenes son las páginas claras de los ejemplos, capturadas con los scripts de la propia skill. Cada una abre la página en vivo.

| | |
|---|---|
| [![Corazón, exterior](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart.webp)](https://julianolarteramos.github.io/specimen/heart.html) | [![Corazón, corte de cuatro cavidades](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart-cut.webp)](https://julianolarteramos.github.io/specimen/heart.html) |
| **Corazón, exterior.** Cavidades, orejuelas, grandes vasos con sus cortes y arterias coronarias en un solo campo. | **Corazón, corte de cuatro cavidades.** Un plano que atraviesa todas las cavidades; la cara de corte tiene su propio tejido y un borde endocárdico. |
| [![Corazón, pericardio](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/heart-pericardium.webp)](https://julianolarteramos.github.io/specimen/heart.html) | [![Riñón, corte coronal](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/kidney-section.webp)](https://julianolarteramos.github.io/specimen/kidney.html) |
| **Corazón, pericardio.** El campo del órgano engrosado 3,5 unidades y dibujado al final como un velo. | **Riñón, corte coronal.** Corteza, pirámides, cálices y pelvis en la grasa del seno; la suprarrenal cortada muestra corteza y médula. |
| [![Cerebro, hemisferio izquierdo](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/brain.webp)](https://julianolarteramos.github.io/specimen/brain.html) | [![Hígado](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/liver.webp)](https://julianolarteramos.github.io/specimen/liver.html) |
| **Cerebro, hemisferio izquierdo.** Circunvoluciones talladas por un campo de banda limitada, la cisura lateral y el surco central, las folias del cerebelo. | **Hígado.** Lóbulos, ligamento falciforme, vesícula biliar, vasos del hilio y vena cava inferior. |
| [![Sistema endocrino](https://raw.githubusercontent.com/julianolarteramos/specimen/main/.github/assets/endocrine.webp)](https://julianolarteramos.github.io/specimen/endocrine-es.html) | |
| **Sistema endocrino.** Las glándulas, vasos y nervios de un medio torso cortado en el plano coronal, con la respuesta al estrés en bucle: adrenalina rápida, cortisol lento y el freno del cortisol. En [inglés](https://julianolarteramos.github.io/specimen/endocrine.html) y en español; ver [el ejemplo](Example-Endocrine). | |

## Qué trae

| Pieza | Qué es | Página |
|---|---|---|
| `kit/blob.mjs` | Primitivas y operadores de campos de distancia, trazado de rayos al generar, capas de tejido, cortes, velos, partición | [Kit reference: blob](Kit-reference-blob) |
| `kit/audit.mjs` | La auditoría geométrica, con el tipo de forma `field` y un modo orgánico | [Kit reference: audit in organic mode](Kit-reference-audit-organic-mode) |
| `B.split` | Parte un campo en piezas que se pueden ordenar en profundidad | [Field splitter](Field-splitter) |
| Cortes y velos | Planos de corte con tejido propio, núcleos (`cores`), membranas | [Sections and veils](Sections-and-veils) |
| Tokens de tejido, movimiento | Rampas `--tissue-*`, acentos, claro y oscuro, latido, fundido entre vistas | [Tissue palette and craft](Tissue-palette-and-craft) |
| `examples/` | Corazón, riñón, cerebro, hígado y las máquinas de Anatomy | [Ejemplos](Examples-es) |
| `scripts/` | Capturas con Chrome sin interfaz, chequeo de líneas, pruebas | [Verification](Verification) |

## Mapa de la wiki

Las páginas en español son estas cuatro: esta, [Primeros pasos](Getting-started-es), [Doctrina](Doctrine-es) y [Ejemplos](Examples-es). El resto está en inglés.

**Para empezar**
- [Primeros pasos](Getting-started-es): requisitos, instalación, un primer espécimen paso a paso y cómo generar los ejemplos.
- [Why specimen exists](Why-specimen-exists): qué empuja a Anatomy hacia las máquinas y por qué esto terminó en un fork.
- [Doctrina](Doctrine-es): el espécimen como modelo didáctico; qué cambió respecto a Anatomy; cuándo usar Anatomy.

**Referencia**
- [Kit reference: blob](Kit-reference-blob)
- [Kit reference: audit in organic mode](Kit-reference-audit-organic-mode)
- [Field splitter](Field-splitter)
- [Sections and veils](Sections-and-veils)
- [Tissue palette and craft](Tissue-palette-and-craft)

**Ejemplos**
- [Ejemplos](Examples-es): [Heart](Example-Heart), [Kidney](Example-Kidney), [Brain](Example-Brain), [Liver](Example-Liver), [Sistema endocrino](Example-Endocrine).
- [Case study: endocrine system talk](Case-study-endocrine-system-talk): una presentación de clase de 48 pasos dibujada con specimen.

**Calidad y operación**
- [Verification](Verification) · [Performance and page weight](Performance-and-page-weight)
- [Known limits](Known-limits) · [Roadmap](Roadmap)
- [FAQ and troubleshooting](FAQ-and-troubleshooting)

**Proyecto**
- [Contributing](Contributing) · [Credits and license](Credits-and-license)

## Lo que no es

- **No es un atlas.** Las superficies y los colores se simplifican a propósito; las figuras no son una referencia médica.
- **No es 3D libre.** El giro salta entre vistas generadas de antemano, con un fundido.
- **No es una librería de gráficos.** Los números aparecen como una lectura en vivo que sale de un modelo pequeño.
