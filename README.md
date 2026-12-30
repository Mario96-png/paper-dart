# Paper Dart

Arcade de navegador: lanzas un avión de papel desde una colina y planeas por un valle lo más lejos posible.

## Cómo abrirlo

Abre `index.html` en el navegador (doble clic) o sube la carpeta tal cual a cualquier alojamiento estático.
No necesita servidor, instalación ni conexión: todas las rutas son relativas y `three.min.js` va incluido.

## Cómo se juega

1. **Toca o pulsa una tecla** para empezar.
2. **Mantén pulsado** para cargar el lanzamiento y **suelta** para lanzar. Si sueltas con la barra arriba del todo, sale más rápido («¡Perfecto!»).
3. En el aire, **arrastra** (ratón o dedo) o usa **flechas / WASD**: izquierda y derecha giran, arriba sube el morro, abajo lo baja.
4. Bajar el morro da velocidad; subirlo la gasta. Si vas demasiado lento el avión se hunde: baja el morro y se recupera.
5. Si tocas el suelo, el agua, un árbol, una casa, el molino o el puente, el vuelo termina. **Otro toque** vuelve a la carga.

Teclas extra: `M` silencio, `L` idioma.

## Qué incluye

- **Dos mundos sin fin**: el Valle (colinas, árboles, casas, río, lago, molino y puente) y el Cañón (desierto de paredes rojas, agujas de roca, cactus, casas de adobe, oasis y arco de piedra; más estrecho). El Cañón se abre al llegar a 300 m y tiene récord y fantasma propios. El reto diario alterna de mundo según el día.
- **Estrellas como moneda y mejoras**: cada estrella que coges vale 1 ★ y cada dorada 5 ★. En «Mejoras» se gastan en cinco mejoras permanentes de cinco niveles: Lanzamiento, Planeo, Térmicas, Imán y Empuje.
- **Misiones con premio**: siempre hay tres activas. Se ven al cargar el lanzamiento, con lo que pagan, y también durante el vuelo, con el progreso en vivo y un aviso al cumplirlas. Al cumplirse se cambian por otras. Cada misión paga estrellas y cada tres subes un nivel de piloto, que da 50 ★ y hace que las siguientes paguen más.
- **Estrellas y combo**: las blancas dan un empujón; las **doradas** están en sitios difíciles (entre dos casas, bajo el puente, entre las aspas, pegadas a un árbol) y dan mucho más. Cogerlas seguidas sube el combo.
- **Casi-choque**: rozar un árbol o una casa sin chocar da puntos, velocidad y un destello. Cruzar entre dos casas, bajo el puente o entre las aspas da un premio mayor.
- **Corrientes ascendentes**: columnas con hojas girando y flechas hacia arriba. Entrar te eleva; si subes el morro dentro, te eleva más.
- **Rachas de viento lateral**: líneas blancas cruzando el valle y flechas en el borde de la pantalla. Hay que corregir.
- **Hitos** a 50, 100, 200 y 400 m (y siguen), puerta dorada en la distancia de tu récord y aviso al batirlo.
- **Final de vuelo**: distancia, estrellas, mejor combo, puntos y récord. Si no lo bates, te dice cuántos metros te han faltado.
- **Fantasma** semitransparente de tu mejor vuelo.
- **Reto diario**: mismo recorrido para todo el día, con marca y fantasma propios.
- **Desbloqueos por distancia**: 11 colores y 6 plegados, de 50 m a 1500 m (el último color es arcoíris animado).
- **Cada plegado vuela distinto**: Planeador planea más lejos, Aguja corre más y aguanta el viento, Delta gira mejor y saca más de las térmicas, Halcón mejora todo un poco y Cometa es el que más planea. Lo que desbloqueas te ayuda a llegar más lejos.
- **Estelas por logros**, cada una con una ayuda: Dorada (100 estrellas: imán de estrellas), Fuego (25 casi-choques: empujan el doble), Hielo (reto diario 3 días: el combo dura 8 s), Chispas (20 doradas: empujan un 50 % más), Arcoíris (combo x10: puntos x1,5) y Acróbata (entre casas, bajo el puente y entre aspas: piruetas dobles). En «Avión», tocar cualquier cosa explica qué hace y cómo se consigue.
- **Truco para llegar lejos**: hay una térmica en cada tramo de 100 m. Pásala por el centro y sube el morro dentro; cuanto más despacio la cruces, más te eleva.
- **Español e inglés** (según el idioma del navegador, con botón para cambiar) y **botón de silencio**.
- **Sonido** sintetizado en el navegador: carga, lanzamiento, viento, estrella, casi-choque, térmica, hito, récord y caída.
- Se guarda en el navegador (`localStorage`): récord, marca del reto diario, fantasmas, desbloqueos, totales de logros, estrellas y mejoras, misiones y nivel, avión y estela elegidos, idioma y silencio.

Un solo jugador. Sin cuentas, anuncios, pagos, enlaces externos ni descargas.

## Archivos

| Archivo | Qué es |
| --- | --- |
| `index.html` | El juego completo (HTML, CSS y JavaScript). |
| `three.min.js` | Three.js r160 (licencia MIT), copia local. |
| `README.md` | Este archivo. |

Para borrar el progreso, elimina la clave `paperdart.v1` del almacenamiento local del navegador.
