# Memorias de Peón (MdP)

Un cuaderno y entrenador personal de ajedrez, de Manuel Esteve. En español, gratis y sin anuncios.

- Fichas de conceptos con ejemplos en el tablero, repertorio de aperturas y repaso espaciado.
- Tus partidas de Lichess, con sus errores convertidos en ejercicios.
- Stockfish 19 dentro de la app, también sin conexión.
- Todo se guarda **en tu dispositivo**: no hay cuentas ni servidor.

## Usarla

Se abre en el navegador y se puede instalar en la pantalla de inicio. Para verla en tu ordenador, descarga el repositorio y, desde su carpeta, escribe `python3 -m http.server`; después abre `http://localhost:8000`.

Es JavaScript sin *framework* ni compilación: lo que ves en `js/` es lo que se ejecuta.

## Pruebas

`python3 pruebas/probar.py` recorre la app entera con datos de muestra. Más en [pruebas/LEEME.md](pruebas/LEEME.md).

## Licencia

GPL-3.0 (archivo `LICENSE`). Usa Stockfish y su versión para navegador de nmrugg/stockfish.js, el tablero chessground y las piezas cburnett de Lichess, y chess.js.
