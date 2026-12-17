# surprise 🪷

<p align="center"><img src="preview.gif" alt="Buquê de flores de lótus feito de pontos de luz" width="280"></p>

Um buquê de flores de lótus feito só com código: centenas de milhares de pontos de luz, desenhados com matemática e WebGL. Os caules crescem, as pétalas se abrem camada por camada e o buquê gira devagar. Flores que nunca murcham.

**Ver online:** https://evfernandes-dev.github.io/surprise/

## Como abrir

Com o OpenCode, cole o link deste repositório e peça:

> baixe esse repositório e abra ele

Sem OpenCode: baixe o projeto e dê dois cliques no `index.html`. Não precisa instalar nada.

## Como usar

- Toque ou clique para abrir.
- Arraste para girar.
- Use o trackpad, a roda do mouse ou dois dedos para dar zoom.

## Como funciona

- Cada pétala é uma superfície paramétrica (oval, mais larga no meio, com ponta fina e côncava como uma colher), preenchida com pontos.
- Cada ponto guarda duas posições, a da pétala fechada e a da pétala aberta. O shader mistura as duas com o tempo, e é isso que faz a flor abrir.
- Tudo é desenhado em WebGL 2 com luz somada (HDR), bloom em três níveis, tonemapping ACES, vinheta e grão de filme.
- Sem bibliotecas: um único `index.html`.

Feito por [@evfernandes-dev](https://github.com/evfernandes-dev).
