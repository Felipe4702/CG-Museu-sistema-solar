# Museu 3D do Sistema Solar

Projeto de Computação Gráfica feito em C com OpenGL clássico, GLU e FreeGLUT. O visitante pode caminhar pela sala, ler as placas e observar os oito planetas e a Lua. Desde o início, o Sol gira no centro da sala e os planetas giram sobre seus pedestais. Os tamanhos, as distâncias e as velocidades são ilustrativos.

## Como rodar no Windows

Abra a raiz do repositório no VS Code. Use o PowerShell integrado com o GCC e o FreeGLUT do MSYS2 UCRT64 instalados e o diretório de binários do UCRT64 no `PATH`. Se o Conda estiver ativo, execute `conda deactivate` antes de compilar.

```powershell
gcc main.c camera.c scene.c -o museu.exe -lfreeglut -lopengl32 -lglu32 -lm
.\museu.exe
```

Execute na raiz para que o programa encontre a pasta `texturas/`. O museu abre em tela cheia, com o mouse capturado. Use `Alt+F4` para fechar.

## Controles

| Entrada | O que acontece |
|---|---|
| `W` / `S` e `A` / `D` | Andar para frente / trás e para a esquerda / direita. A diagonal mantém a velocidade da caminhada. |
| Mouse / setas | Girar o olhar. O mouse capturado gira 0,13° por pixel e cada toque na seta gira 3°. A inclinação vertical vai de −85° a +85°. |
| `V`, `Q` e `Z` | `V` alterna o voo. Durante o voo, segure `Q` para subir ou `Z` para descer. Desligar o voo devolve o visitante à altura de caminhada. |
| `P` / `O` | Reposicionar a câmera para a perspectiva do visitante / vista ortográfica frontal. |
| `I` | Ver a sala de cima. Um segundo toque restaura a posição, a direção do olhar, a projeção e o modo de voo anteriores. |
| `R` | Restaurar a câmera de entrada em perspectiva, com o voo desligado. |
| `T` | Recolher os pedestais e ativar as órbitas. Outro toque devolve os astros ao alinhamento inicial e faz os pedestais subirem. |
| `Espaço` | Pausar ou retomar o giro próprio e o avanço nas órbitas. A câmera e os pedestais continuam respondendo. |
| `E` | Abrir o painel do Sol ou do planeta mais próximo a menos de 5 unidades da superfície. Outro toque junto ao mesmo astro fecha o painel. A Lua fica fora dessa seleção. |
| `F` / `G` | Aplicar sombreamento uniforme por face (*flat*) / interpolado entre vértices (*smooth*). O museu inicia em *smooth*. |
| `L` | Desligar ou religar a iluminação, que começa ligada. |
| `Esc` / clique esquerdo | Soltar / recapturar o cursor. |
| `F11` | Alternar entre tela cheia e janela. |

## Câmera e projeções

As posições abaixo seguem a ordem `(X, Y, Z)`, com Y indicando a altura. Na caminhada, o visitante se desloca no plano XZ a 8 unidades por segundo, com Y = 4,5 e limites de −63 a +63 em X e Z. No voo, a altura varia de 1 a 16,5. A vista superior tem câmera fixa.

| Vista | Posição e direção | Projeção e cenário |
|---|---|---|
| Entrada / `R` | `(0, 4.5, 25)`, olhando na horizontal para −Z | Perspectiva com campo de visão vertical de 65° e planos de recorte a 0,5 e 200 unidades. A sala aparece completa. |
| `P` | `(0, 4.5, 55)`, olhando para −Z | Mesma perspectiva da entrada, com o visitante mais afastado. Objetos distantes aparecem menores. |
| `O` | Ao apertar a tecla, a câmera vai para `(0, 14, 95)`, olhando para −Z | Ortográfica frontal. A distância à câmera não muda o tamanho aparente. A meia-altura é 42 e a meia-largura é 42 × largura/altura da janela. Recorte de 0,5 a 300. As paredes ficam ocultas, o piso vai para Y = −50 e o teto para Y = 50. |
| `I` | `(0, 120, 0)`, olhando para a origem, com −Z no topo da tela | Ortográfica superior. A menor dimensão do quadro cobre 124 unidades e a outra acompanha a proporção da janela. Recorte de 0,5 a 250. Aparecem o piso, os astros e as linhas das órbitas, com teto, paredes e pedestais ocultos. |

Em `O`, a atualização de movimento continua aplicando os limites do visitante mesmo com as teclas soltas. Na atualização seguinte, Z passa de 95 para 63. Se o voo estiver desligado, Y também volta de 14 para 4,5. Isso explica o enquadramento que fica na tela depois de apertar a tecla.

## Como as animações funcionam

- **Rotação própria.** O Sol, os oito planetas e a Lua giram em torno de seus próprios eixos verticais (Y). O ângulo-base avança 20°/s. O Sol usa 0,6 vezes esse ângulo, o que dá 12°/s entre reinícios do ângulo-base. Seu centro permanece na mesma posição. Cada planeta usa esse ângulo multiplicado por `0,72 + 0,045 × índice` (Mercúrio = 0, Netuno = 7). A Lua usa o fator 0,4.
- **Início das órbitas.** Ao apertar `T`, aparecem as trajetórias circulares e os pedestais descem 4 unidades a 4 unidades/s. Os ângulos orbitais começam a avançar depois que os pedestais terminam de descer, se a animação estiver ligada.
- **Translação.** Seno e cosseno dão as posições dos planetas no plano XZ. Os raios das órbitas vão de 16 a 52,4 unidades, em passos de 5,2. De Mercúrio a Netuno, as velocidades são 13, 10,5, 8,5, 7, 5, 4, 3 e 2,4 graus/s. A Lua acompanha a posição da Terra e orbita ao redor dela a 3,2 unidades do centro, a 45°/s.
- **Pausa e retorno.** `Espaço` congela os astros onde estão e outro toque retoma dali. Já ao desligar a translação com `T`, os ângulos orbitais são zerados na hora, inclusive o da Lua. Os planetas voltam imediatamente às posições de exposição e os pedestais sobem aos poucos, mesmo durante a pausa.

## Detalhes para a apresentação

| Recurso | Onde aparece no museu |
|---|---|
| Dimensões | A sala mede 130 × 130 unidades, com paredes de altura 18. O Sol tem raio 6,4 e centro em Y = 6,5. Cada planeta tem raio 1,6 e a Lua tem raio 0,8, todos com centro em Y = 4,5. Na exposição, Mercúrio começa à direita e Vênus à esquerda. Os demais alternam de lado em ordem de distância ao Sol. |
| Modelagem | As esferas texturizadas usam `gluSphere()`, os pedestais usam cubos e as superfícies da sala usam `GL_QUADS`. O anel de Saturno é uma faixa de 80 segmentos, feita com `GL_QUAD_STRIP` e inclinada 24°. |
| Transformações | `glTranslatef()` posiciona o planeta, `glRotatef()` aplica o giro e `glScalef()` ajusta o tamanho. `glPushMatrix()` e `glPopMatrix()` isolam essas operações para que o desenho do próximo astro comece com a matriz anterior. |
| Luz e materiais | A luz pontual `GL_LIGHT0` fica no centro do Sol, em `(0, 6.5, 0)`. A luz auxiliar `GL_LIGHT1` fica em `(0, 16, 34)`. O Sol também usa `GL_EMISSION` para parecer luminoso. Cada material controla a intensidade e a concentração do reflexo. |
| Texturas | Os dez BMPs de 24 bits são enviados por `glTexImage2D()`. A esfera recebe coordenadas de textura com `gluQuadricTexture()` e um giro fixo de −90° em X alinha os polos. `GL_MODULATE` combina a textura com a iluminação. Se faltar uma imagem, a esfera correspondente usa sua cor de reserva. |
| Desenho e tempo | O FreeGLUT agenda a atualização a cada 16 ms. Movimento e animação usam o tempo decorrido, limitado a 0,05 s por atualização. O teste de profundidade resolve qual superfície aparece na frente, e o buffer duplo permite exibir o quadro depois que o desenho termina. |

**Roteiro curto.** Aproxime-se de um planeta, pressione `E` para ler o painel e compare `F` e `G` na superfície iluminada. Alterne entre `P` e `O` para mostrar a diferença de projeção. Em `P`, aperte `T` para mostrar os pedestais descendo. Use `I` para acompanhar de cima a Terra e a Lua. Pause com `Espaço`, volte à vista anterior com `I` e desligue as órbitas com `T` para mostrar o retorno à exposição.

## Estrutura dos arquivos

```text
CG-Museu-sistema-solar/
|-- main.c           # Janela, teclado, mouse, timer e entrada do programa
|-- camera.c         # Posicao/orientacao da camera, movimento e projecoes
|-- camera.h         # Declaracoes das funcoes da camera
|-- scene.c          # Astros, sala, luzes, materiais, placas e animacoes
|-- scene.h          # Declaracoes das funcoes da cena
|-- texturas/        # Dez imagens BMP: Sol, 8 planetas e Lua
|-- README.md
`-- .gitignore
```

## Materiais estudados e uso de IA

O codigo foi desenvolvido a partir do **codigo-base fornecido na disciplina** e dos slides de Computacao Grafica:

- **Aulas 04 e 07:** primitivas, transformacoes, matrizes e funcoes de visualizacao do OpenGL.
- **Aulas 05 e 06:** projecoes e sistema de coordenadas da camera.
- **Aulas 09 e 9b:** iluminacao, luzes e materiais.
- **Aula 12:** teste de profundidade e superficies escondidas.
- **Aula 13:** conceitos de mapeamento de texturas e parametros de textura.

**Uso de inteligencia artificial:** as implementacoes relacionadas a **texturas**, **animacao de translacao orbital** (incluindo o movimento dos pedestais durante a transicao) e **movimentacao do visitante e da camera** foram desenvolvidas com auxilio do ChatGPT. Esses trechos estao identificados com `IA` nos comentarios. Os demais trechos possuem comentarios tecnicos explicando seu funcionamento, sem essa etiqueta. Essa marcacao nao afirma que o restante foi escrito sem ferramentas de IA.

As imagens BMP iniciais sao **texturas ilustrativas geradas para teste**, nao mapas oficiais da NASA. Se forem substituidas por imagens de outro site, e importante registrar a fonte e a licenca no relatorio.

**Encontro 3 (25/11/2026):** pre-entrega da aplicacao praticamente completa. **Entrega final (02/12/2026):** codigo-fonte e relatorio em PDF. O relatorio deve explicar os objetos, as transformacoes, camera, projecoes, iluminacao, materiais, animacao, dificuldades, participacao da dupla, uso de IA e referencias.
