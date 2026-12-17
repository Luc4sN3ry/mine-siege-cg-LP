# Blocos adicionados

Esta página resume os blocos adicionados ao atlas e ao mundo. Os identificadores ficam em `mine.c`; as texturas ficam em `atlas.ppm` quando indicado.

## Novos tipos

| Tipo no código | Nome exibido | Célula do atlas | Como aparece no jogo |
|---|---|---:|---|
| `MADEIRA_TABUA` | Madeira em tabuas | 12 | Bloco opaco com textura de tábuas. |
| `TIJOLO` | Tijolo | 13 | Bloco opaco com textura de tijolos. |
| `OBSIDIANA` | Obsidiana | 14 | Bloco opaco; material com brilho especular. |
| `CRISTAL` | Cristal | 15 | Bloco semitransparente, desenhado na passada translúcida. |
| `ARBUSTO_SECO` | Arbusto seco | 19 | Planta em dois planos cruzados, com recorte transparente. |
| `LAVA` | Lava | 20 | Bloco opaco com textura própria e material destacado. |
| `PEDRA_VULCANICA` | Pedra vulcanica | 22 | Chao vulcanico com textura propria de rocha vermelha irregular, inspirada no Nether. |
| `BASALTO` | Basalto | — | Rocha escura, com cor sólida. |
| `METAL` | Metal | — | Bloco cinza, com cor sólida. |

## Atlas

O atlas mede 128 × 64 pixels e é dividido em 8 colunas por 4 linhas, com células de 16 × 16 pixels. O índice é contado a partir de zero, da esquerda para a direita e de cima para baixo. Tijolo usa a célula 13 e a pedra vulcânica tem sua própria textura irregular na célula 22.

## Uso atual

Regiões vulcânicas procedurais usam a textura rochosa vermelha da célula 22, distinta do Tijolo; o vulcão ao sul do início também permanece no mapa. As crateras, veios e lagoas têm lava; a superfície é animada por shader. O contato com lava tira 5 corações e toca som de fogo. A lâmpada portátil usa a textura da célula 18, não é colocável, fica visível na mão e ilumina o jogador enquanto estiver selecionada na barra. A TNT e a lanterna colocável não estão disponíveis no inventário.

Flor Vermelha e Cogumelo são plantas coloridas em planos cruzados, geradas proceduralmente junto da vegetação. O Arbusto Seco também usa planos cruzados no bioma vulcânico. O Cristal é semitransparente; a lava emite luz no mundo, e a lâmpada portátil ilumina apenas quando carregada.

## Referências no código

- Identificadores: `mine.c`, seção `Tipos de bloco` (`#define` de 24 a 45).
- Texturas do atlas: constantes `CEL_*` e função `celulaDaFace`.
- Transparência e passadas de desenho: funções `converteRGBA` e `passadaDoBloco`.
- Barra de itens: vetor `tiposItens`.
