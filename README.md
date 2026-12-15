# Tipos móviles de EB Garamond para impresión en resina

`generar-tipos.mjs` convierte una fuente en **tipos móviles** (como los de plomo) en STL, colocados en planchas listas para la impresora de resina.

```bash
npm install
node generar-tipos.mjs             # 24 pt, polizón español → salida/
node generar-tipos.mjs --sueltos   # además, un STL por carácter
node generar-tipos.mjs --ayuda
```

## Qué genera

En `salida/`:

| archivo | contenido |
|---|---|
| `garamond-24pt-cuerpo28-platoN.stl` | plancha N con las piezas apoyadas por el pie, con el ojo hacia arriba |
| `…-platoN-mapa.svg` | mapa de la plancha: qué carácter es cada pieza (sin espejo) |
| `…-contenido.txt` | cuerpo, línea base, cantidades y ancho de cada tipo |
| `sueltos/NNN-glifo.stl` | (con `--sueltos`) una pieza de cada carácter, para reimprimir sueltas |

## Cómo se respeta la estructura de la fuente

Todos los tipos comparten **cuerpo, línea base y altura**, y el ancho de cada uno es el **avance** del glifo en la fuente. Así, al juntarlos en el componedor, el espaciado entre letras es exactamente el de EB Garamond.

- **Ancho (X)** = avance del glifo × tamaño. Los blancos son fracciones de cuadratín (1/10, 1/4, 1/3, 1/2, 1, 2, 3) y además el espacio propio de la fuente («fuente», 1/5 de cuadratín).
- **Cuerpo (Y)**: el mismo para todo el juego. Con `--cuerpo auto` es el mínimo que contiene todos los glifos. En EB Garamond las tildes de las mayúsculas (Á) suben hasta 838/1000, así que el ojo de 24 pt va sobre un **cuerpo de 28 pt** («24 sobre 28»). Con `--cuerpo 24` el cuerpo es justo y se recortan las tildes de Á É Í Ó Ú Ü Ñ y la parte alta de `$`.
- **Altura (Z)** = 23,317 mm (0,918″). El ojo sobresale 1 mm del hombro, está **en espejo** y lleva un talud escalonado que refuerza los remates finos.
- **Cran**: es la muesca de la cara delantera, la del pie de la letra. Al componer, todos los crans van hacia el mismo lado.
- **Kerns** (f, Q, J…): como en el plomo, la parte del ojo que pasa del ancho queda volada sobre el tipo vecino (`--kern colgar`). Para evitar choques de f + l, f + f, etc., el juego incluye las ligaduras **fi fl ff ffi ffl**. Con `--kern recortar` todo queda dentro del cuerpo.

## Ampliar o cambiar el tamaño

**No escales el STL en el laminador**: la altura tipográfica y el relieve no deben crecer con la letra. Vuelve a generar con otro tamaño:

```bash
node generar-tipos.mjs --pt 36
node generar-tipos.mjs --pt 48 --punto didot --altura 23.566   # punto y altura europeos
```

## Ajustes de la resina

Imprime una prueba (`--una-de-cada`), compón una línea y mídela:

- Si las líneas salen largas (la pata de elefante o la sobreexposición ensanchan el cuerpo), usa `--holgura 0.02` (mm por lado).
- Si el ojo engorda, usa `--compensacion -0.02`; si los trazos finos no salen, usa `+0.02`.
- Si el plato es de otra impresora, usa `--plato 153x77` (por ejemplo, Mars 5 Ultra), o `--separacion` y `--margen`.

## Polizón

`polizon-es.json` fija cuántas piezas de cada carácter se imprimen: 435 en total, en dos planchas de 218×122 mm. Las minúsculas siguen la frecuencia de letras del castellano, con 24 «e» de referencia. Puedes editar las entradas `["carácter", cantidad]` o multiplicarlo todo con `--escala 2`. Un texto de más de una letra se busca como ligadura de la fuente.

La fuente EB Garamond se distribuye bajo la licencia SIL Open Font License (ver `EB_Garamond/OFL.txt`).
# font-to-typo-stl
# font-to-typo-stl
# font-to-typo-stl
