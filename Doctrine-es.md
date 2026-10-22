# Doctrina

*[English](Doctrine) · Español*

La doctrina es la parte de la skill que decide qué debe ser una figura antes de escribir código. Vive en `SKILL.md` («The one idea that matters», el flujo de trabajo y las reglas cortas de oficio) y en `references/craft.md`, parte I («Specimens»). La parte II de `craft.md` es el oficio de máquinas de Anatomy, que se conserva para soportes e instrumentos. Esta página resume ambas y dice qué cambió respecto a Anatomy.

## La idea central: el espécimen es la explicación

No se dibuja un diagrama de libro con flechas y rótulos. Se construye lo que un profesor pondría sobre la mesa: un modelo del órgano, en proporciones reales, con las partes que el estudiante tiene que nombrar, montado como se montan esos modelos. El concepto lo llevan la anatomía misma y lo que hace la figura.

| Idea que enseñar | Espécimen |
|---|---|
| Dos circuitos, una bomba | Un corazón con la aorta y el tronco pulmonar saliendo de él, arterias y venas cada una en su color de tejido |
| Por qué el ventrículo izquierdo trabaja más | El mismo corazón abierto por el plano de cuatro cavidades: la pared izquierda gruesa junto a la derecha delgada |
| Filtrar la sangre en orina | Un riñón abierto por su plano coronal: corteza, pirámides medulares, cálices, pelvis, uréter, arteria y vena renales |
| Una respuesta al estrés | La glándula suprarrenal sobre el polo del riñón, cortada para mostrar corteza y médula |
| Superficie plegada dentro de un cráneo | Un hemisferio cerebral con surcos profundos, el surco central y la cisura lateral |

### Dos maneras de fallar

Las dos aparecieron mientras se construía el fork.

- **Una máquina con nombres de órganos.** Prismas, cilindros y tubos con bridas, pegados, se leen como plomería. Los órganos salen de campos suaves fundidos (`kit/blob.mjs`), nunca de las piezas de torno y de tubo.
- **Una masa.** Una forma suave con un color y un rótulo no enseña nada. Cada órgano se arma con sus partes reales (lóbulos, cavidades, surcos, hilios, vasos con su corte), cada una en su sitio.

### Detallado y verdadero

A 1×, el espécimen se reconoce de inmediato por su silueta y unos pocos puntos de referencia. A 4×, cada región sigue teniendo algo verdadero: un surco con su vaso, un corte con su luz, una cisura, la costura donde se encuentran dos tejidos. Las proporciones y posiciones salen de la anatomía (tamaños en mm como unidades del mundo, el ápex donde va el ápex), nunca de lo que era fácil de modelar. Lo que el modelo simplifica se dice en el pie de figura.

## Qué es un buen espécimen

De `craft.md` I.1:

1. **Es ese órgano a primera vista.** Su silueta y dos o tres puntos de referencia (un ápex, un arco con tres ramas, un hilio, una cisura lateral) lo nombran antes de leer nada.
2. **Proporciones y relaciones reales.** Tamaños en mm; qué parte va delante, por dónde entra cada vaso, qué grosor tiene cada pared. Un modelo didáctico simplifica superficies y colores, nunca posiciones.
3. **Las partes que el estudiante debe nombrar.** Cada lóbulo, cavidad, surco y vaso está modelado donde va, con su propio tejido; nada está pintado encima.
4. **Un soporte real.** Una peana torneada con una varilla que entra por la cara posterior o inferior, un plato, una cuna: piezas del kit, auditadas, con la varilla declarada como `blend` dentro del órgano.
5. **Movimiento tranquilo y verdadero.** Lo que se mueve sigue un modelo (frecuencia, tiempos), a unas pocas unidades porcentuales de escala.

## Vocabulario de partes del órgano

`craft.md` I.2 relaciona cada parte anatómica con la manera de construirla:

| Parte | Cómo se construye | Dónde se ve |
|---|---|---|
| Lóbulo, cavidad, cuerpo | `B.ellipsoid` y `B.ball` según los ejes del órgano, mezclados con `k` grande (10–18 en las cavidades del corazón) | Cavidades del corazón; lóbulos del hígado |
| Ápex, polo, punta | Una bola mezclada en el lóbulo con un `k` mayor, para que el lóbulo se afine en vez de terminar | `LV_TIP` del corazón |
| Borde, margen | El aplanamiento del lóbulo y una mezcla sin pliegues; un margen agudo es un `B.intersect` con un elipsoide grande o un plano | Borde inferior del hígado (dos semiespacios) |
| Surco, cisura | Un `B.carve` con una cadena fina de cápsulas que sigue la superficie, hundida la mitad de su radio | Cisura lateral y surco central del cerebro |
| Apéndice (orejuela, lobulillo) | Un lóbulo aplanado que se apoya en la superficie: una cadena de vaso proyectada sobre el órgano con radio grande y poca elevación | Orejuelas del corazón |
| Hilio | Una talla poco profunda por donde entran los vasos, que empiezan dentro de ella | `HILUM` del riñón |
| Vaso de superficie | Una cadena sobre la superficie, elevada su radio, que se afina de forma monótona y se hunde en el último décimo | Coronarias |
| Gran vaso que sale del espécimen | `B.vessel` a lo largo de una spline, cortado plano con `B.clip` y perforado con una cápsula de luz | `cutVessel` (corazón, riñón, hígado) |
| Cavidad | Un elipsoide que talla el interior del órgano | Corte de cuatro cavidades |
| Tabique | Lo que dejan dos cavidades entre ellas: se talla una cavidad con la superficie de la vecina | `RV_CAVITY` tallada por el ventrículo izquierdo |
| Valva | Un elipsoide fino y aplanado en el tejido valvular, articulado en el orificio, con `cores` para que su cara de corte conserve el color | Valvas mitral y tricúspide |
| Músculo papilar, cuerda | Una cápsula que se afina desde la pared y una cápsula fina hasta la valva | `valveSet` del corazón |
| Corteza y médula | Un campo exterior con `cores` que colorean la cara de corte por regiones | Corte del riñón |
| Membrana | `B.grow(órgano, d)` recortado donde salen los vasos, dibujado como velo | Pericardio |

## Reglas de oficio para órganos (versión corta)

De `SKILL.md`:

- **Campos, no piezas.** Un órgano es un solo campo de primitivas fundidas; sólidos separados hundidos unos en otros nunca son un órgano.
- **Las proporciones son anatomía.** Tamaños en mm, puntos de referencia donde van; el modelo puede simplificar, nunca reubicar.
- **Tejidos sobrios, un acento.** Cada tejido es una rampa de cinco tokens (`--tissue-<nombre>-0..4`). Un acento (la estructura que el lector debe seguir) conserva sus propios tonos (`banded`), saturado en ambos temas.
- **Las uniones se gradúan.** Donde se funden dos tejidos, `mix` los gradúa en una banda de distancia; una línea dura en la raíz de un vaso se lee como una unión de tubería.
- **Los vasos son tubos con muestreo denso.** Unir conos consecutivos sin suavizar; muestrear un vaso grande cada 0,4 unidades. Los vasos de superficie van sobre la superficie, se afinan y se hunden al terminar; su origen queda escondido bajo un lóbulo o sale de su vaso padre.
- **Los cortes de los vasos tienen luz.**
- **Los cortes atraviesan todas las cavidades**, con paredes en su grosor relativo real, tejido propio en la cara de corte, un borde endocárdico más oscuro con `cores` y un filo claro.
- **Las membranas son velos**: un tejido, un brillo, un contorno, opacidad entre 0,08 y 0,55, dibujados al final.
- **Los contornos internos se desvanecen.** Los saltos de profundidad de pocas unidades no dibujan línea; los demás se unen al contorno o se desvanecen donde terminan.

El oficio de soportes e instrumentos es el de Anatomy, sin cambios: sólidos y no alambres, la jerarquía de tonos del kit, detalle pequeño y preciso, líneas que terminan en algo, nada que atraviese nada, cada cruce en su orden de profundidad real, sombreado suave en superficies curvas.

## Tamaños de un pedido

| Tamaño | Alcance | Esfuerzo aproximado según `SKILL.md` |
|---|---|---|
| **Figure** | Un órgano en una o dos vistas | Una o dos horas de construcción y chequeo |
| **Hero** | Un órgano con varias vistas, un corte y una membrana, o dos órganos juntos | 3–6 horas |
| **Epic** | Un sistema entero (un torso, la circulación) | La skill da el estimado, propone un Hero y espera |

## Qué cambió respecto a la doctrina de Anatomy

| | Anatomy | specimen |
|---|---|---|
| La idea central | «El objeto es la explicación»: una máquina real (un banco de pruebas, un comparador, un mueble de cajones, un plotter, una cerradura) | «El espécimen es la explicación»: un modelo didáctico del órgano sobre un soporte real |
| Primitivas para el sujeto | Prismas extruidos, sólidos de revolución, tubos | Campos de distancia con signo: bolas, elipsoides, conos redondeados, vasos, mezclas, tallas, recortes (`kit/blob.mjs`) |
| Primitivas para el soporte | Las mismas | Las mismas (el kit de Anatomy, sin cambios) |
| Color | Jerarquía de tonos monocroma; color solo cuando el color es el tema | Rampas sobrias por tejido, rojo arterial y azul venoso, un acento saturado |
| Contactos | Bridas, puertos, sillas, tes de bola; nada hundido | Vasos y varillas pueden hundirse en un campo según su normal, y las mezclas declaradas se excusan (modo orgánico) |
| Cortes y membranas | Vistas explotadas, cortes de máquinas | Tallas por planos anatómicos con tejido de corte y `cores`; velos translúcidos |
| Giro | Modo 3D `turn` (beta, solo piezas convexas) | Eliminado; unas pocas vistas de acimut auditadas con fundido |
| `references/craft.md` | Oficio de máquinas | Parte I: doctrina del espécimen; parte II: oficio de máquinas para soportes e instrumentos |

Lo que se mantuvo: la tarjeta (`Fig n`, título, indicación, lectura en vivo, leyenda y pie), la cámara y el renderizador, el tema claro diseñado primero, «cada número es verdadero», la auditoría y el chequeo de líneas como requisitos, y mirar cada captura a 4×.

## Cuándo usar Anatomy

Usa [Anatomy](https://github.com/wheresryan22/anatomy) cuando el tema es una máquina o una idea técnica que se explica mejor como una: un limitador de tasa como un cubo con fichas, un comparador, un motor, un instrumento de laboratorio. specimen todavía contiene el kit y los ejemplos de máquinas de Anatomy, y sus cinco evaluaciones (`evals/evals.json`) siguen siendo las de máquinas de Anatomy, pero su doctrina, sus ejemplos y su mantenimiento apuntan a los órganos. Anatomy conserva además lo que specimen eliminó: el modo 3D `turn` y la publicación en la galería comunitaria de Anatomy.

Usa specimen cuando el tema es el cuerpo: un órgano, un corte, una membrana, un proceso fisiológico mostrado sobre el órgano que lo realiza.

## Errores encontrados en este fork

De `craft.md` I.10:

| Falla vista | Causa y arreglo |
|---|---|
| Ventrículos como conos de lados planos con doble punta | Los lóbulos son elipsoides mezclados con `k` grande, con una sola bola de ápex |
| Escalones de tono en la aorta, rayas en la cava | Uniones de conos demasiado separadas y mezcla entre conos consecutivos: muestrear cada 0,4 unidades y unir sin mezclar |
| Una mancha gris de color de vaso en el ventrículo | La base enterrada del vaso era la primitiva más cercana: empezar los vasos en la superficie y sesgar la unión |
| Cortes rectos donde se juntaban el gris y el rosa | Tejidos sin `mix` |
| Un tronco pulmonar como un codo de tubería de radio constante | Grueso en la base, corto, dividiéndose bajo el arco |
| Coronarias como cintas planas y dentadas, una cuña en la rama, un bulbo en el origen | Trayectos fuera de la superficie, una rama al lado de su padre, una mezcla grande con la aorta, elevación en lugar de afinamiento al final |
| Una orejuela como punta de cono o lente pálida | Lóbulos apoyados, no cápsulas separadas de la superficie |
| Un acento desteñido y rayado; un brillo gris sobre el rojo | Los tejidos de acento van en `banded` y conservan sus tonos |
| Un corte de cuatro cavidades con huecos pequeños sueltos, valvas invisibles, puntos rojos | Cavidades grandes sobre el plano, tabique tallado por la vecina, valvas con `cores`, borde endocárdico, sin vasos de superficie en el corte |
| Líneas finas entre capas de tejido contiguas | Un tejido base que llena todo el contorno debajo de los demás |
| Páginas de 750 KB | Bandas de tono por tejido y polilíneas sin comprimir: ver [Performance and page weight](Performance-and-page-weight) |
