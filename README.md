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
| `+` / `-` | Aproximar / afastar o campo de visao |
| `Tab` | Liberar / capturar o cursor |
| `F5` ou `V` | Alternar primeira / terceira pessoa |
| `P` | Alternar perspectiva / ortografica |
| `N` / `T` | Avancar para noite / dia |
| `O` | Alternar luz direcional / lampada pontual |
| `X` | Alternar atlas / texturas procedurais |
| `I` | Demonstracao de iluminacao |
| `ESC` | Abrir / fechar a pausa |
| `Q` | Sair de um menu |

## Arquitetura do projeto

O projeto principal esta concentrado em `mine.c`, organizado em modulos internos
por responsabilidades:

- **Tipos e constantes:** blocos, chunks, camera, colisao, itens e inimigos.
- **Carregamento de texturas:** leitura PPM, atlas, filtros, recorte alfa e
  transparencia.
- **Iluminacao:** luz ambiente, difusa, especular, luz direcional e pontual.
- **Shaders GLSL:** efeitos especiais, agua, fogo e shader de lava planejado.
- **Geracao do mundo:** ruido de valor com oitavas, chunks `16 x 16`,
  arvores, vegetacao, agua, areia e neve.
- **Geracao dinamica:** os chunks sao criados e descartados ao redor do jogador.
- **Colisao e camera:** caixa AABB, movimento por tempo de quadro, gravidade,
  pulo e visual em primeira ou terceira pessoa.
- **Selecao e construcao:** percurso da mira, contorno, quebra e colocacao
  limitada a areas construiveis.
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
- Radio tutorial para movimentacao, coleta, bancada e combate.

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

### Bancadas e criacao

1. **Criacao do jogador:** Mesa de Criacao, Flechas, Espada Medieval e
   Bloco de Madeira.
2. **Mesa de Criacao:** adiciona blocos defensivos, escudos, armaduras e Mesa
   de Reparo.
3. **Mesa de Reparo:** seleciona armas ou escudos danificados, mostra os
   materiais necessarios e confirma o reparo.

## 10 requisitos obrigatorios

| Requisito | Especificacao |
|---|---|
| 6 novos blocos no atlas | Madeira em tabua, Tijolo, Obsidiana, Cristal transparente, Mesa de Criacao e Mesa de Reparo |
| Luz pontual | Lanterna e Lampada portatil ativando `GL_LIGHT1` |
| 2 novos inimigos | Vampetas voadores e Esqueletos Atiradores, alem dos zumbis |
| 1 novo bioma | Bioma arido/vulcanico, procedural e desbloqueado pelas ondas |
| 3 novas plantas | Flor Vermelha, Cogumelo e Arbusto Seco em planos cruzados |
| Vida e dano de queda | Barra visual de HP, coracoes e estado de morte/renascimento |
| 2 ferramentas ou armas na mao | Modelos 3D em primeira e terceira pessoa |
| Condicao de vitoria | Sobreviver a 5 Ondas de Horda |
| Novo efeito GLSL | Lava com ondulacao no Vertex Shader e brilho pulsante no Fragment Shader |
| Particulas e sons | Brasas, faiscas e sons de armas, granada, lanca, Vampetas, sirene e rock |

## Divisao sugerida

**Paula**

- Atlas expandido e mapeamento dos novos blocos e plantas.
- Luz pontual, bioma vulcanico e shader de lava.
- Splash screen e interface em estilo 8-bit.

**Lucas Eduardo**

- Vila inicial, helicoptero, radio tutorial e loop das ondas.
- Construcoes, desgaste, reparo, vida dos blocos e saves.
- Arsenal, inventario, inimigos, HUD, morte e vitoria.
