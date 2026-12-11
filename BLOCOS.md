# Blocos adicionados

Esta página documenta os tipos de bloco incluídos no commit `6d9ea51` (`feat: adiciona blocos autorais e atlas expandido`). Os tipos estão definidos em `mine.c` e suas texturas ficam no arquivo `atlas.ppm`.

## Novos tipos

| Tipo no código | Nome exibido | Célula do atlas | Como aparece no jogo |
|---|---|---:|---|
| `MADEIRA_TABUA` | Madeira em tabuas | 12 | Bloco opaco com textura de tábuas. |
| `TIJOLO` | Tijolo | 13 | Bloco opaco com textura de tijolos. |
| `OBSIDIANA` | Obsidiana | 14 | Bloco opaco; material com brilho especular. |
| `CRISTAL` | Cristal | 15 | Bloco semitransparente, desenhado na passada translúcida. |
| `MESA_CRIACAO` | Mesa de criacao | 16 | Bloco opaco com textura própria. |
| `MESA_REPARO` | Mesa de reparo | 17 | Bloco opaco com textura própria. |
| `LANTERNA` | Lanterna | 18 | Bloco opaco com textura própria e material destacado. |
| `ARBUSTO_SECO` | Arbusto seco | 19 | Planta em dois planos cruzados, com recorte transparente. |
| `LAVA` | Lava | 20 | Bloco opaco com textura própria e material destacado. |
| `TNT` | TNT | 21 | Bloco opaco com textura própria. |
| `PEDRA_VULCANICA` | Pedra vulcanica | 22 | Bloco opaco com textura própria. |

## Atlas

O atlas mede 128 × 64 pixels e é dividido em 8 colunas por 4 linhas, com células de 16 × 16 pixels. As células dos novos blocos ocupam os índices 12 a 22. O índice é contado a partir de zero, da esquerda para a direita e de cima para baixo. Cada bloco usa a mesma célula nas seis faces.

## Uso atual

Os nove tipos da barra de itens são Madeira em tabuas, Tijolo, Pedra vulcanica, Obsidiana, Cristal, Mesa de criacao, Mesa de reparo, Lanterna e TNT. Arbusto seco e Lava têm tipo e textura próprios, mas não estão nessa barra.

No código atual, esses tipos compartilham o comportamento geral de colocação, seleção e colisão dos blocos. As exceções visuais são o Cristal, que é semitransparente, e o Arbusto seco, que é desenhado como planta cruzada. A Lava ainda é desenhada como bloco opaco: dano, animação, emissão de luz, explosão da TNT e funções de bancada não são implementados por esta adição de tipos e texturas.

## Referências no código

- Identificadores: `mine.c`, seção `Tipos de bloco` (`#define` de 24 a 34).
- Texturas do atlas: constantes `CEL_*` e função `celulaDaFace`.
- Transparência e passadas de desenho: funções `converteRGBA` e `passadaDoBloco`.
- Barra de itens: vetor `tiposItens`.
