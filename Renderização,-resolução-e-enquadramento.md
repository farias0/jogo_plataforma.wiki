No momento (04/05/2024), funções de desenhar (Draw()) apontam para coordenadas na tela ao chamarem a API do Raylib para desenhar os sprites e outras coisas. O jogo é renderizado em 1920x1080, e em circunstâncias normais essa é a área dentro da cena do jogo que é exibida ao jogador (ou seja, 1:1 entre a cena e a tela). 

# Camera

O módulo Camera é o responsável por decidir como e onde os sprites e outros elementos serão desenhados usando as funções PosInSceneToScreen() e ScaleInSceneToScreen(), que são chamados pelas funções de Draw() antes de chamar as funções de desenho do Raylib.

O módulo Camera compensa pela câmera em si, aplica outros efeitos como zoom do editor, aplica uma distorção escalar em ambos os eixos para compensar a resolução da janela diferente da interna (que atualmente é fixa) quando em tela cheia borderless, e também nesse modo, recebe um possível offset no eixo Y para compensar monitores ultrawides (que recebem faixas pretas nas laterais durante gameplay).

Esses parâmetros da Camera são configurados pelo módulo Render em FullscreenToggle(), e somente são calculados (valores não-padrão) quando em tela cheia.

# Borderless

Para tela cheia optou-se pelo modo borderless. Nele, a janela do jogo muda para a resolução do desktop, ao invés de alterar a resolução do desktop em si. Isso permite o uso de ultrawide para o editor, e que a interface do editor faça uso da resolução extra disponível. Porém ele exige que o jogo reajuste a escala e o posicionamento dos sprites e outro elementos ao desenhá-lo, que são feitos pela Camera.

# Ubuntu e WindowSizeCallback()

Ao ativar o modo tela cheia borderless, a resolução como mostrada pelo Raylib em GetScreenWidth/Height() é alterada imediatamente. Porém no Ubuntu, por alguma razão, isso leva um frame a mais (WindowSizeCallback() é a função que recebe atraso ao ser chamada no Ubuntu). Esses parâmetros são atributos da câmera (ou seja, não são dinâmicos), por isso o módulo Render possui uma gambiarra tem FullscreenToogle() para atrasar a configuração deles.

_Considerar usar esses parâmetros dinâmicos, lembrando que essas funções são chamadas inúmeras vezes por frame._

# Situação atual no Switch

Em 04/05/2024, no Switch, ao colocar a tela cheia, o _viewport_ do jogo diminui, mantendo a escala de desenho 1:1. Ao debugar, vi que ao ligar a tela cheia a escala de resolução da Camera estava em 1. Isso é porque ao chamar CameraAdjustForFullscreen() a resolução lida pela API do Raylib ainda mostrava como a nativa do jogo. E ao desligar a tela cheia, mostrava a resolução da janela borderless. Aparentemente existe um atraso ainda maior que 1 frame para chamar WindowSizeCallback() -- ou é um problema diferente.

# Notas

- Fora da tela cheia, GetScreenWidth/Height() retorna a resolução interna do jogo no Linux, e o tamanho efetivo da janela no Windows. Ou seja, se por algum motivo a janela tem um tamanho diferente da resolução interna (por exemplo, se a resolução do desktop for menor que ela), no Windows esse valor vai diferir da resolução interna.

- No Ubuntu, no modo tela cheia borderless as barras de tarefa continuam aparecendo. No Switch vai ficar feio.

- Dado que às vezes a janela (em modo janela) não corresponde a resolução interna do jogo, será que seria interessante sempre aplicar escala de fullscreen na câmera? 