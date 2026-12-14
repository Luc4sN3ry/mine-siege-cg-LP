# Mine Siege - CG / LP

Versão autoral de sobrevivência em blocos construída em C, OpenGL, FreeGLUT,
GLEW, GLSL e Miniaudio. O projeto preserva a base didática das Semanas 1 a 12
de Computação Gráfica e adiciona uma proposta apocalíptica em estilo 8-bit,
sobrevivência por ondas e construção tática.

**Curso:** Ciência da Computação - UNIFAP  
**Integrantes:** Lucas Eduardo e Paula  
**Entrega / Defesa:** 17/12/2026

## Como compilar e rodar

**Linux**

```bash
gcc mine.c -o mine -lGLEW -lGL -lGLU -lglut -lm -lpthread -ldl
./mine
```

**Windows (MinGW)**; o `windres` embute o ícone de `assets/minecraft.ico`:

```bash
windres mine.rc -O coff -o mine.res.o
gcc mine.c mine.res.o -o mine.exe -lglew32 -lfreeglut -lopengl32 -lglu32 -lwinmm -lole32 -luuid -lm
mine.exe
```

**macOS**

```bash
clang mine.c -o mine -framework OpenGL -framework GLUT -framework ApplicationServices -lpthread -lm
./mine
```

Rode o jogo **de dentro da pasta do projeto**: ele lê da pasta atual o
`atlas.ppm`, o `sol.ppm`, o `lua.ppm`, as imagens do menu em `assets/ui/` e os
sons em `sons/`.

- **Semente**: o primeiro argumento escolhe o mundo (`./mine 42`); sem ele, a
  semente é 35.
- **Sem áudio**: `-DS11_SEM_AUDIO` compila sem a miniaudio; as partículas
  continuam.
- **Terreno**: `-DFREQUENCIA=0.06`, `-DOITAVAS=1`, `-DRAIO_PEDACOS=3` mudam o
  relevo e quantos pedaços ficam em volta; `-DUSA_LISTAS=0` desliga as display
  lists, para comparar o FPS.

## Controles

| Controle | Acao |
|---|---|
| `W`, `A`, `S`, `D` | Movimentacao |
| `R` | Correr |
| Setas ou mouse | Girar o olhar |
| `Espaco` | Pular |
| Botao esquerdo | Quebrar bloco ou atacar |
| Botao direito | Colocar o bloco selecionado |
| `1` a `9` ou roda do mouse | Selecionar item |
| `E` | Abrir ou fechar o inventario |
| `+` / `-` | Aproximar / afastar o campo de visao |
| `Tab` | Liberar / capturar o cursor |
| `F5` ou `V` | Ciclar primeira pessoa / terceira traseira / terceira frontal (Steve de frente) |
| `P` | Alternar perspectiva / ortografica |
| `N` / `T` | Avancar para noite / dia |
| `O` | Alternar luz direcional / lampada pontual |
| `X` | Alternar atlas / texturas procedurais |
| `I` | Demonstracao de iluminacao |
| `ESC` | Abrir / fechar a pausa |
| `Q` | Sair de um menu |

O personagem comeca com 10 blocos de terra, 10 de madeira em tabuas e 10 de
pedra vulcanica; colocar um bloco consome uma unidade. Blocos novos coletados
ocupam os espacos livres da barra rapida; quando ela enche, os tipos mais
antigos ficam no inventario. Com o inventario aberto, selecione um espaco com
`1` a `9` e clique em um bloco para coloca-lo na barra.

Para usar a Lampada portatil, abra o inventario com `E`, selecione-a para a
barra rapida e mantenha-a selecionada: o modelo aparece na mao e ilumina o
entorno enquanto estiver carregada, em primeira e terceira pessoa. Ela nao
pode ser colocada. A Lanterna e a Tocha sao colocadas no mundo com o botao
direito e continuam iluminando no local.

## Arquitetura do projeto

O projeto principal esta concentrado em `mine.c`, organizado em modulos internos
por responsabilidades:

- **Tipos e constantes:** blocos, chunks, camera, colisao, itens e inimigos.
- **Carregamento de texturas:** leitura PPM, atlas, filtros, recorte alfa e
  transparencia.
- **Iluminacao:** luz ambiente, difusa, especular, luz direcional e pontual.
- **Shaders GLSL:** efeitos especiais, agua, fogo e lava com ondulacao e brilho pulsante.
- **Geracao do mundo:** ruido de valor com oitavas, chunks `16 x 16`,
  arvores, vegetacao, agua, areia e neve. Regioes vulcanicas tambem surgem
  por uma mascara procedural deterministica, com pedra vulcanica de textura
  rochosa vermelha propria, distinta do Tijolo, alem de lava,
  obsidiana e arbustos secos.
- **Geracao dinamica:** os chunks sao criados e descartados ao redor do jogador.
- **Colisao e camera:** caixa AABB, movimento por tempo de quadro, gravidade,
  pulo e visual em primeira pessoa ou terceira pessoa traseira/frontal.
- **Selecao e construcao:** percurso da mira, contorno, quebra e colocacao
  limitada a areas construiveis, com barra rapida de itens recentes e
  inventario para os blocos restantes.
- **Inimigos e gameplay:** perseguicao, ataques, vida, drops e estados do jogo.
- **Audio:** eventos sonoros, variantes por tipo de bloco, passos posicionais
  e ambiente por meio de `miniaudio.h`.
- **Particulas:** fumaca, fragmentos, faiscas, respingos e efeitos planejados
  de brasas e reparo/explosao.
- **Interface:** splash, menu principal, pausa, instrucoes, barra de itens,
  minimapa e menus 2D.
- **Entrada e loop principal:** callbacks da FreeGLUT, atualizacao por `dt`,
  desenho em buffer duplo e despacho da cena.

### Estrutura de arquivos

```text
.
|-- mine.c              Codigo principal e arquitetura modular em um arquivo
|-- miniaudio.h         Biblioteca de audio de um unico arquivo
|-- atlas.ppm           Atlas atual de texturas
|-- sol.ppm             Textura do sol
|-- lua.ppm             Textura da lua
|-- assets/ui/          Artes PPM da splash screen e interface
|-- sons/               Efeitos sonoros .wav
|-- mine                Executavel Linux compilado
`-- README.md           Documentacao do projeto
```

## Especificacao de gameplay

### Identidade visual e narrativa

- Estetica quadrado/pixelada com `GL_NEAREST`, inspirada em DOOM e Minecraft.
- Splash com logotipos da UNIFAP e de Ciencia da Computacao.
- Menu principal apocaliptico em vermelho-carmesim e metal escuro.
- Novos jogos e arquivos `.sav` com nome personalizado ou nome automatico no
  formato `YYYY-MM-DD_HH-MM-SS.sav`.
- Vila inicial com casas simples, cercas e itens basicos de loot.
- Radio tutorial para movimentacao, coleta e combate.

### Modo sobrevivencia

- Durante o dia, o jogador explora, coleta drops e fortifica a base.
- Durante a noite, hordas progressivas atacam a zona e os blocos.
- A fortificacao pode usar diferentes materiais com HP proprio.
- A Picareta remove blocos colocados na area construtivel.
- O Martelo de Reparo restaura blocos danificados.
- Armas brancas e escudos sofrem desgaste e podem quebrar.
- Armas de fogo usam municao finita, exceto a Pistola Glock inicial.
- O objetivo final e sobreviver a 5 ondas ate o resgate.

### Arsenal

**Armas brancas:** Faca Tatica, Espada Medieval, Porrete, Lanca Espartana e
variacoes tematicas.

**Armas de fogo:** Pistola Glock, Fuzil PARAFAL, Escopeta, Sniper e
Lanca-Granada. Cada equipamento pode possuir skins, buffers e debuffs.

**Protecao:** armaduras e escudos, incluindo variacoes com maior durabilidade
ou mobilidade.

**Utilitarios:** Lamparina, Relogio e Mapa/minimapa.

## 10 requisitos obrigatorios

| Status | Requisito | O que existe / o que falta |
|---|---|---|
| [~] | Novos blocos no atlas | Madeira em tabua, Tijolo, Obsidiana e Cristal transparente estao disponiveis. Mesas de criacao e reparo foram removidas. |
| [x] | Luz pontual | `GL_LIGHT1` acompanha a lanterna, a tocha ou a lava no mundo; `GL_LIGHT2` ilumina a partir da Lampada portatil selecionada na mao. |
| [ ] | 2 novos inimigos | O jogo tem zumbis; Vampetas voadores e Esqueletos Atiradores ainda nao foram implementados. |
| [~] | 1 novo bioma | O bioma arido/vulcanico e gerado proceduralmente pela semente e usa pedra vermelha irregular propria, distinta do Tijolo. Desbloqueio por ondas depende do sistema de hordas, que ainda nao existe. |
| [x] | 3 novas plantas | Flor Vermelha e Cogumelo têm tipos e modelos cruzados próprios; Arbusto Seco também aparece em planos cruzados no bioma vulcanico. |
| [~] | Vida e dano de queda | HUD de vida com coracoes, dano por contato e renascimento automatico estao implementados. Dano de queda e estado/tela de morte ainda faltam. |
| [~] | 2 ferramentas ou armas na mao | A Lampada portatil tem modelo na mao em primeira e terceira pessoa; ferramentas e armas ainda nao aparecem nas maos. |
| [ ] | Condicao de vitoria | Nao ha sistema de cinco ondas nem condicao de vitoria. |
| [x] | Novo efeito GLSL | A superficie da lava tem ondulacao no vertex shader e brilho pulsante no fragment shader. |
| [~] | Particulas e sons | Ha faiscas/brasas, poeira, fragmentos e sons de passos, blocos, pulo, dano, coleta e ambiente. Sons de armas, granada, lanca, Vampetas, sirene e rock ainda faltam. |

## Divisao sugerida

**Paula**

- Atlas expandido e mapeamento dos novos blocos e plantas.
- Luz pontual, bioma vulcanico e shader de lava.
- Splash screen e interface em estilo 8-bit.

**Lucas Eduardo**

- Vila inicial, helicoptero, radio tutorial e loop das ondas.
- Construcoes, desgaste, reparo, vida dos blocos e saves.
- Arsenal, inventario, inimigos, HUD, morte e vitoria.
