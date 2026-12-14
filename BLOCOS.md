# Blocos adicionados

Esta página documenta os tipos de bloco incluídos no commit `6d9ea51` (`feat: adiciona blocos autorais e atlas expandido`). Os tipos estão definidos em `mine.c` e suas texturas ficam no arquivo `atlas.ppm`.

## Novos tipos

| Tipo no código | Nome exibido | Célula do atlas | Como aparece no jogo |
|---|---|---:|---|
| `MADEIRA_TABUA` | Madeira em tabuas | 12 | Bloco opaco com textura de tábuas. |
| `TIJOLO` | Tijolo | 13 | Bloco opaco com textura de tijolos. |
| `OBSIDIANA` | Obsidiana | 14 | Bloco opaco; material com brilho especular. |
| `CRISTAL` | Cristal | 15 | Bloco semitransparente, desenhado na passada translúcida. |
| `LANTERNA` | Lanterna | 18 | Bloco opaco com textura própria e material destacado. |
| `ARBUSTO_SECO` | Arbusto seco | 19 | Planta em dois planos cruzados, com recorte transparente. |
| `LAVA` | Lava | 20 | Bloco opaco com textura própria e material destacado. |
| `TNT` | TNT | 21 | Bloco opaco com textura própria. |
| `PEDRA_VULCANICA` | Pedra vulcanica | 22 | Chao vulcanico com textura propria de rocha vermelha irregular, inspirada no Nether. |

## Atlas

O atlas mede 128 × 64 pixels e é dividido em 8 colunas por 4 linhas, com células de 16 × 16 pixels. O índice é contado a partir de zero, da esquerda para a direita e de cima para baixo. Tijolo usa a célula 13 e a pedra vulcânica tem sua própria textura irregular na célula 22.

## Uso atual

O chão vulcânico usa a textura rochosa vermelha da célula 22, distinta do Tijolo. A superfície da lava é animada por shader. Lanterna e lâmpada portátil ainda compartilham a textura da célula 18, mas têm usos diferentes: a lanterna é colocada no mundo e ilumina naquele ponto; a lâmpada portátil não é colocável, fica visível na mão e ilumina o jogador enquanto estiver selecionada na barra.

Flor Vermelha e Cogumelo são plantas coloridas em planos cruzados, geradas proceduralmente junto da vegetação. O Arbusto Seco também usa planos cruzados no bioma vulcânico. O Cristal é semitransparente; a lanterna e a lava emitem luz no mundo, e a lâmpada portátil ilumina apenas quando carregada.

## Referências no código

- Identificadores: `mine.c`, seção `Tipos de bloco` (`#define` de 24 a 34).
- Texturas do atlas: constantes `CEL_*` e função `celulaDaFace`.
- Transparência e passadas de desenho: funções `converteRGBA` e `passadaDoBloco`.
- Barra de itens: vetor `tiposItens`.
