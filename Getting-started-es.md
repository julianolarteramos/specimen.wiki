# Primeros pasos

*[English](Getting-started) · Español*

Esta página cubre qué necesitas, cómo instalar la skill, qué pasa cuando pides un primer espécimen y cómo generar los ejemplos que trae. La versión en inglés incluye además un script de construcción mínimo, completo y comentado.

## Requisitos

| | Para qué | Notas |
|---|---|---|
| **Claude Code** | usar la skill | La skill sigue el formato abierto de Agent Skills, así que Antigravity, OpenCode, Codex y MiniMax Code también pueden cargarla desde sus carpetas de skills. Está escrita y probada para Claude Code. |
| **Node.js 20.10 o posterior** | generar las figuras, el kit, los chequeos | Solo módulos incluidos en Node: no hay nada que instalar con `npm`. En versiones de Node sin `WebSocket` global, `capture.mjs` y `drive.mjs` se reinician solos con `--experimental-websocket`. |
| **Chrome o Chromium** | `capture.mjs`, `drive.mjs`, `lines.mjs` | Los scripts buscan en las rutas habituales de macOS, Linux y Windows, y en la caché de Playwright (`~/Library/Caches/ms-playwright`, `~/.cache/ms-playwright`, `AppData/Local/ms-playwright`). Con `CHROME_PATH` usas cualquier otro binario. |
| **React 18+** | solo para salida en React | `kit/react/`, `examples/test-rig/`, `examples/spot-plate/`. |

En Linux los scripts arrancan Chrome con `--no-sandbox`, y en Windows con `--do-not-de-elevate`, para que Chrome sin interfaz funcione dentro de un contenedor o desde una terminal elevada.

> **Distribuciones de Linux que Playwright no soporta.** Si `npx playwright install chromium` rechaza tu distribución, no lo necesitas: apunta `CHROME_PATH` a cualquier Chrome o Chromium que ya tengas (por ejemplo una descarga anterior de Playwright en `~/.cache/ms-playwright/chromium-*/chrome-linux64/chrome`), o no definas nada si el binario está en una de las rutas estándar que revisan los scripts.

## Instalación

specimen es una [Agent Skill](https://agentskills.io): una carpeta con `SKILL.md` en la raíz. El repositorio es esa carpeta.

### Como plugin de Claude Code

El repositorio también es un marketplace de plugins llamado `specimen`, con un plugin, `specimen`. En una sesión de Claude Code:

```text
/plugin marketplace add julianolarteramos/specimen
/plugin install specimen@specimen
```

O en un solo paso desde la terminal (Claude Code 2.1.275 o posterior):

```sh
claude plugin install specimen --marketplace julianolarteramos/specimen
```

Claude Code antepone el nombre del plugin a sus skills, así que la skill se ejecuta como `/specimen:specimen`; Claude también la carga solo cuando pides una figura anatómica. Para actualizar, ejecuta `/plugin marketplace update specimen` y luego `/plugin update specimen@specimen`: el plugin no tiene una versión fija, así que cada actualización trae el último commit. El plugin copia el repositorio completo, ejemplos incluidos, en la caché de plugins de Claude Code.

El repositorio no tiene `plugin.json`, a propósito: un clon en una carpeta de skills (abajo) sigue cargando como la skill simple `/specimen`.

### Con la CLI de skills

```sh
npx skills add julianolarteramos/specimen                  # en el proyecto actual
npx skills add -g julianolarteramos/specimen               # para tu usuario, en todos los proyectos
npx skills add julianolarteramos/specimen -a claude-code   # sin la pregunta de qué agentes configurar
```

La CLI copia el repositorio completo, ejemplos incluidos.

### A mano

Clónala de modo que `SKILL.md` quede en `<carpeta de skills>/specimen/SKILL.md`:

```sh
# un proyecto
git clone https://github.com/julianolarteramos/specimen.git .claude/skills/specimen

# todos los proyectos
git clone https://github.com/julianolarteramos/specimen.git ~/.claude/skills/specimen
```

Para actualizar, `git pull` dentro de esa carpeta. Claude Code detecta skills nuevas en una sesión abierta; si la carpeta `skills` no existía al empezar la sesión, ejecuta `/reload-skills`.

### ¿Por proyecto o por usuario?

| | Proyecto (`.claude/skills/specimen`) | Usuario (`~/.claude/skills/specimen`) | Plugin |
|---|---|---|---|
| Quién la ve | Todos los que abren ese proyecto | Tú, en todos tus proyectos | Tú, en todos tus proyectos (o el proyecto, con `--scope project`) |
| Nombre de la skill | `/specimen` | `/specimen` | `/specimen:specimen` |
| Importar el kit desde una figura | Ruta relativa corta, p. ej. `../../.claude/skills/specimen/kit/blob.mjs` | Ruta absoluta, o copiar `kit/` junto a la figura | Copiar `kit/` junto a la figura: el plugin vive en una carpeta de caché cuya ruta cambia con cada actualización |
| Sirve para | Un curso o un repositorio de figuras que debe construirse en cualquier máquina | Probar la skill, figuras sueltas | Probar la skill, actualizarla con un comando |

Las figuras importan el kit por ruta; con la instalación por proyecto, el script de una figura sigue funcionando para cualquiera que clone el proyecto. La charla del [caso de estudio](Case-study-endocrine-system-talk) usa instalación por proyecto e importa `../../.claude/skills/specimen/kit/*.mjs`.

### Otros agentes

`CONTRIBUTING.md` indica las carpetas personales de los otros agentes: `~/.gemini/antigravity/skills/` (Antigravity), `~/.config/opencode/skills/` (OpenCode), `~/.agents/skills/` (Codex) y `~/.minimax/skills/` (MiniMax Code). En Codex, los chequeos arrancan Chrome sin interfaz y su sandbox puede bloquearlo; permite esos comandos o corre los chequeos tú en una terminal.

## Tu primer espécimen

### 1. Pídelo

Escribe `/specimen` y di qué debe enseñar la figura:

```text
/specimen un modelo de corazón de aula para una clase de fisiología: late a 72 bpm, gira y se abre por el plano de cuatro cavidades. Una página HTML, tema claro.
```

```text
/specimen un riñón izquierdo abierto por su plano coronal, con la suprarrenal cortada para mostrar corteza y médula, para una diapositiva sobre la respuesta al estrés
```

```text
/specimen la mitad izquierda de un cerebro sobre una peana, con el surco central y la cisura lateral bien visibles, como un SVG suelto para un artículo
```

No hace falta nombrar la skill: también se carga cuando pides una ilustración anatómica, un diagrama de un órgano para una clase o una diapositiva, o una figura interactiva de fisiología. Lo que más ayuda:

1. **Di qué debe enseñar.** Qué estructuras se tienen que ver, qué corte o membrana, y los números reales (tamaños en mm, frecuencias).
2. **Di dónde va a vivir.** Una página HTML, un SVG suelto o un componente de React/Next.js; claro u oscuro.
3. **Da el texto exacto.** Títulos, pie de figura, leyenda, y el idioma. Las páginas de ejemplo están en inglés porque sus textos viven en cada script de construcción; si quieres la figura en español, pide también los textos en español.
4. **Cuenta con una sesión larga.** La skill genera, audita y captura cada vista, y revisa los acercamientos antes de dar la figura por terminada.

### 2. Qué hace la skill

`SKILL.md` define un flujo de diez pasos:

| Paso | Qué pasa |
|---|---|
| Dimensionar | **Figure**: un órgano en una o dos vistas. **Hero**: un órgano con varias vistas, un corte y una membrana, o dos órganos. **Epic**: un sistema entero (un torso, la circulación); la skill propone un Hero y espera. |
| Primero la verdad | Dimensiones y relaciones reales en mm, grosores de pared, qué estructura va delante, por dónde entran los vasos, la frecuencia que mostrará la lectura. El comportamiento va en un módulo puro pequeño (como `examples/heart/model.mjs`). |
| Espécimen y soporte | Una peana torneada con varilla, un plato o una cuna; el marco anatómico y la vista que más enseña. |
| Lista de partes | Lóbulos, cavidades, bordes, surcos, hilios, cada vaso y dónde entra, cortes, partes internas para una sección; cada una con su primitiva y su tejido. |
| Construir el campo | Un campo por órgano (`B.field`), lóbulos mezclados con `k` grande, vasos como cadenas densas de `B.vessel` con su corte y su luz, surcos tallados, uniones de tejido graduadas con `mix`. |
| Pintar y registrar | `B.paint` y `B.fieldSvg`; `A.field` para el órgano, formas del kit para el soporte; `A.settle`; auditoría con `{ organic: true }`. |
| Cortes, membranas, piezas | Tallas por semiespacios con tejido de corte y `cores`; velos con `B.grow`; `B.split` cuando un campo debe pasar delante de una parte y detrás de otra. |
| Enmarcar | La tarjeta: `Fig n`, un título corto, la indicación de uso y la lectura en vivo; leyenda y pie verdaderos; nada de rótulos dentro del dibujo. |
| Darle vida, con calma | Movimiento que sale del modelo, vistas con fundido, quieto con movimiento reducido, detenido fuera de pantalla. |
| Verificar como un crítico | `--audit` pasa en todas las vistas, `lines.mjs` imprime `line ends: 0` en todas las vistas y en ambos temas, capturas a 1920, 1280 y 390 px y acercamientos a 4×, y se mira cada PNG. |

### 3. Qué archivos aparecen

La figura llega como código tuyo. La estructura habitual, como en los ejemplos:

```text
figures/rinon/
├── build.mjs         genera las páginas; --light para el tema claro, --audit para auditar
├── model.mjs         el modelo puro detrás del movimiento o la lectura (si se mueve)
├── live.js           el comportamiento de la página: vistas, teclas, lectura (va incrustado)
├── rinon.css         tokens de tejido y estilos (o generados con tissueCss)
├── rinon.html        tema oscuro, autocontenido
├── rinon-light.html  tema claro, autocontenido (el que se diseña primero)
└── shots/            capturas y anillos del chequeo de líneas (fuera de git)
```

Las páginas son archivos HTML únicos y autocontenidos: el runtime del kit va incrustado con `kitScript()`, así que abren desde el disco o desde cualquier hosting estático.

### 4. Generar, auditar, chequear, capturar

Desde la carpeta de la figura (rutas para una instalación por proyecto):

```sh
node build.mjs                 # página oscura
node build.mjs --light         # página clara
node build.mjs --audit         # además corre la auditoría; debe terminar en "audit passed"

S=../../.claude/skills/specimen/scripts
node $S/lines.mjs rinon-light.html --out shots/lines-light.png   # debe imprimir "line ends: 0"
node $S/lines.mjs rinon.html --out shots/lines.png
node $S/capture.mjs rinon-light.html --out shots/escritorio.png --width 1920
node $S/capture.mjs rinon-light.html --out shots/portatil.png --width 1280
node $S/capture.mjs rinon-light.html --out shots/telefono.png --width 390
node $S/capture.mjs rinon-light.html --out shots/hilio-4x.png --zoom 200,180,120,100   # acercamiento a 4×, en px de la tarjeta
```

`lines.mjs` revisa la vista que se ve al cargar la página (las vistas ocultas tienen opacidad 0 y se saltan). Para revisar las demás, lleva la página a cada vista con `drive.mjs` (ver [Verification](Verification#line-ends)):

```sh
node $S/drive.mjs rinon-light.html '[["key","ArrowRight"],["wait",1200],["lines",null],["key","ArrowRight"],["wait",1200],["lines",null]]'
```

## Generar los ejemplos que trae

Desde la raíz de la carpeta de la skill (o un clon del repositorio):

```sh
node examples/heart/build.mjs            # varios minutos por tema
node examples/heart/build.mjs --light
for organ in kidney brain liver; do
  node examples/$organ/build.mjs
  node examples/$organ/build.mjs --light
done

node examples/kidney/build.mjs --audit   # audita cada vista en modo orgánico
```

Opciones útiles en las construcciones de órganos:

| Opción | Efecto |
|---|---|
| `--light` | Escribe `<nombre>-light.html` en lugar de `<nombre>.html`. |
| `--audit` | Audita cada vista en su propio proceso (`{ organic: true }`), imprime un reporte por vista y al final `audit passed` o `audit failed: N problems`. |
| `--quick` | Pinta con `cell: 0.7` y `coarse: 3` en lugar de `0.4` y `2`: más rápido y más tosco, para iterar. |
| `--view=<clave>` | Genera una sola vista y escribe `<nombre>-view.html` (o `-view-light.html`). Claves: corazón `15`, `45`, `75`, `105`, `cut`, `veil`; riñón `front`, `side`, `cut`; cerebro `lateral`, `front`, `back`; hígado `front`, `right`, `back`. |

Cada vista se genera en su propio proceso de Node, en paralelo, y el proceso padre escribe la página. Las páginas generadas están en el repositorio, así que también puedes abrir directamente cualquier `.html` de `examples/`, o usar la [demo en vivo](https://julianolarteramos.github.io/specimen/).

Después de regenerar, `git status --short` no debe mostrar nada salvo que quisieras cambiar una figura: la integración continua regenera todos los ejemplos y falla ante cualquier diferencia.

## Siguiente

- [Doctrina](Doctrine-es): qué es un buen espécimen.
- [Kit reference: blob](Kit-reference-blob): todas las primitivas y operadores (en inglés).
- [Ejemplos](Examples-es): cómo se construyeron los cuatro órganos.
- [FAQ and troubleshooting](FAQ-and-troubleshooting): Chrome no encontrado, construcciones lentas, chequeos que fallan (en inglés).
