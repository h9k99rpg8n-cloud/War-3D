# War 3D 2.0 — War Buildy 03

Versión técnica: `2.0.0-buildy.3`

## Objetivo

Rehacer el arreglo de agua de la PR #3 sobre el main actual (Buildy 02),
sin fusionar la PR #3 vieja: GitHub la marcaba como `dirty` (conflictos con
el menú vivo 3D y con la versión 2.0.0-buildy.2). Solo se trae el arreglo de
agua y las texturas nítidas; el sonido y el menú vivo de la Buildy 02 no se
tocan.

## Agua (`src/mundo/terrenoContainer.js`)

- `obtenerColumnaAgua`: la columna se corta en el primer bloque sólido
  (`break` en vez de `continue`) y empieza desde `nivelesActuales` en vez
  de `nivelEn`, así el agua no une celdas separadas por un sólido.
- `distanciasAgua`: nueva tabla por columna con la distancia al agua natural
  más cercana; 255 es una celda seca. Los lagos nacen con distancia 0.
- `encolarAguaAlrededor`: también se encolan las columnas secas vecinas, así
  una rotura puede abrir una salida para que el agua alcance una depresión
  contigua.
- `procesarActualizacionesAgua`: flujo lateral acotado por
  `configuracion.agua.expansionMaxima` (7). El agua solo entra si la primera
  celda sobre el terreno está libre. Si un sólido queda justo en la
  superficie líquida, el nivel baja o la columna se descarta, nunca se
  conserva agua atravesando el bloque.
- Se quita el uso de `resolverVecindadAgua` en este archivo (su llamada no
  hacía nada con el resultado). La función sigue exportada en
  `src/fisica/interaccionAgua.js`.

## Texturas nítidas (`src/renderizado/texturasBloques.js`)

- `crearTextura` usa siempre 16x16, con `magFilter` y `minFilter` en
  `NearestFilter` y `generateMipmaps` en `false`. El pixel art ya no se ve
  borroso. En el estilo Pixelar la textura pasa de 8x8 a 16x16 cuantizada.

## Dejado fuera de la PR #3, a propósito

- Panorama voxel en `style.css`: era para el lanzador viejo. El menú vivo 3D
  de la Buildy 02 ya es la portada, con su propio `.launcher-cover` en grid y
  el canvas de vista previa. El panorama pondría montañas y un fondo
  translúcido encima del menú vivo, así que no se aplica.
- Cambios de `index.html` de la PR #3: su descripción, su `?v=2.0.0-buildy.2`
  y su texto de versión habrían revertido la portada de la Buildy 02. En su
  lugar solo se actualizan la descripción, los `?v=` (a `2.0.0-b3`, mismo
  patrón corto de la Buildy 02) y el texto de versión a buildy.3.
- Subida de versión a buildy.2 de la PR #3: ya estaba en main. Esta Buildy
  sube a buildy.3 de forma atómica (package, lockfile, configuracion,
  test de versión).

## Verificación

Pendiente: `npm run check` (typecheck + tests + build) no se pudo correr en
esta preparación porque el clon quedó bloqueado por el chequeo de riesgo de
ejecución del runtime. Hay que correrlo con aprobación explícita antes de
fusionar, y luego probar en el iPhone el agua al romper terreno junto a un
lago y los FPS mientras el agua se propaga.
