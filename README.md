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

- **Valle 3D sin fin**: colinas, árboles, casas, río, lago, molino y puente. Se genera por tramos mientras vuelas.
- **Estrellas y combo**: las blancas dan un empujón; las **doradas** están en sitios difíciles (entre dos casas, bajo el puente, entre las aspas, pegadas a un árbol) y dan mucho más. Cogerlas seguidas sube el combo.
- **Casi-choque**: rozar un árbol o una casa sin chocar da puntos, velocidad y un destello. Cruzar entre dos casas, bajo el puente o entre las aspas da un premio mayor.
- **Corrientes ascendentes**: columnas con hojas girando y flechas hacia arriba. Entrar te eleva; si subes el morro dentro, te eleva más.
- **Rachas de viento lateral**: líneas blancas cruzando el valle y flechas en el borde de la pantalla. Hay que corregir.
- **Hitos** a 50, 100, 200 y 400 m (y siguen), puerta dorada en la distancia de tu récord y aviso al batirlo.
- **Final de vuelo**: distancia, estrellas, mejor combo, puntos y récord. Si no lo bates, te dice cuántos metros te han faltado.
- **Fantasma** semitransparente de tu mejor vuelo.
- **Reto diario**: mismo recorrido para todo el día, con marca y fantasma propios.
- **Desbloqueos por distancia**: 10 colores y 6 plegados, de 50 m a 1200 m (el último color es arcoíris animado).
- **Estelas por logros**: 6 estelas que no dependen de los metros: 100 estrellas en total, 25 casi-choques, 20 doradas, combo x10, jugar el reto diario 3 días y hacer las tres piruetas (entre casas, bajo el puente, entre aspas). En «Avión», tocar un candado explica cómo se consigue y cuánto llevas.
- **Español e inglés** (según el idioma del navegador, con botón para cambiar) y **botón de silencio**.
- **Sonido** sintetizado en el navegador: carga, lanzamiento, viento, estrella, casi-choque, térmica, hito, récord y caída.
- Se guarda en el navegador (`localStorage`): récord, marca del reto diario, fantasmas, desbloqueos, totales de logros, avión y estela elegidos, idioma y silencio.

Un solo jugador. Sin cuentas, anuncios, pagos, enlaces externos ni descargas.

## Archivos

| Archivo | Qué es |
| --- | --- |
| `index.html` | El juego completo (HTML, CSS y JavaScript). |
| `three.min.js` | Three.js r160 (licencia MIT), copia local. |
| `README.md` | Este archivo. |

Para borrar el progreso, elimina la clave `paperdart.v1` del almacenamiento local del navegador.
