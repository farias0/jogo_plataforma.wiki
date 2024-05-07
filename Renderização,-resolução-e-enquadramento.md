No momento (04/05/2024), funções de desenhar (Draw()) apontam para coordenadas na tela ao chamarem a API do Raylib para desenhar os sprites e outras coisas. O jogo é renderizado em 1920x1080, e em circunstâncias normais essa é a área dentro da cena do jogo que é exibida ao jogador (ou seja, 1:1 entre a cena e a tela). 

# Camera

O módulo Camera é o responsável por decidir como e onde os sprites e outros elementos serão desenhados usando as funções PosInSceneToScreen() e ScaleInSceneToScreen(), que são chamados pelas funções de Draw() antes de chamar as funções de desenho do Raylib.

O módulo Camera compensa pela câmera em si, aplica outros efeitos como zoom do editor, aplica uma distorção escalar em ambos os eixos para compensar a resolução da janela diferente da interna (que atualmente é fixa) quando em tela cheia borderless, e também nesse modo, recebe um possível offset no eixo Y para compensar monitores ultrawides (que recebem faixas pretas nas laterais durante gameplay).

Esses parâmetros da Camera são configurados pelo módulo Render em FullscreenToggle(), e somente são calculados (valores não-padrão) quando em tela cheia.

# Borderless

Para tela cheia optou-se pelo modo borderless. Nele, a janela do jogo muda para a resolução do desktop, ao invés de alterar a resolução do desktop em si. Isso permite o uso de ultrawide para o editor, e que a interface do editor faça uso da resolução extra disponível. Porém ele exige que o jogo reajuste a escala e o posicionamento dos sprites e outro elementos ao desenhá-lo, que são feitos pela Camera.

# Windows cortando a janela

Por algum motivo o Windows insiste em dimensionar a janela na vertical para um pouco menor do que 1080p no meu monitor 1080p, quando em modo janela.

Após entrar e sair do modo janela a imagem só fica cortada um pouco em baixo, o que é aceitável, e dá pra consertar usando SetWindowMinSize(), caso queira.

Porém o problema real é quando o jogo é iniciado em modo janela, antes de ter feito qualquer toggle: Por algum motivo a renderização é deslocada pra cima, dessincronizando ela da lógica interna do jogo, quebrando assim as interações com o mouse.

Isso foi remediado combinando um SetWindowMinSize() com um SetWindowSize() durante a criação da janela.

# Linux

Em 05/05/2024 foi decidido pausar o suporte ao Linux, dado os inúmeros problemas com telas, janelas e resoluções. Vale a pena ver como o jogo se comporta com o Wine.

## WindowSizeCallback() atrasado

Ao ativar o modo tela cheia borderless, a resolução como mostrada pelo Raylib em GetScreenWidth/Height() é alterada imediatamente. Porém no Ubuntu, por alguma razão, isso leva um frame a mais (WindowSizeCallback() é a função que recebe atraso ao ser chamada no Ubuntu). Esses parâmetros são atributos da câmera (ou seja, não são dinâmicos), por isso o módulo Render possui uma gambiarra tem FullscreenToogle() para atrasar a configuração deles.

_Considerar usar esses parâmetros dinâmicos, lembrando que essas funções são chamadas inúmeras vezes por frame._

## SetWindowSize()

Adicionar o SetWindowSize() na inicialização, para consertar o problema do Windows, causou alguns problemas no Ubuntu:
- Com a tela em 1080p após togglar tela cheia precisa dar 2 alt+tabs para recuperar o foco da janela. SetWindowFocused() não adianta.
- Em resoluções menores que a nativa do jogo, ao togglar várias vezes a tela cheia, a renderização quebra feio.

Remover essa chamada talvez resolva esse problema (faltou testes), mas faz com que as barras de tarefa continuem aparecendo até em tela cheia.

## Situação atual no Switch

Em 04/05/2024, no Switch, ao colocar a tela cheia, o _viewport_ do jogo diminui, mantendo a escala de desenho 1:1. Ao debugar, vi que ao ligar a tela cheia a escala de resolução da Camera estava em 1. Isso é porque ao chamar CameraAdjustForFullscreen() a resolução lida pela API do Raylib ainda mostrava como a nativa do jogo. E ao desligar a tela cheia, mostrava a resolução da janela borderless. Aparentemente existe um atraso ainda maior que 1 frame para chamar WindowSizeCallback() -- ou é um problema diferente.

# Raylib 5 e SDL

[Raylib 5 adicionou suporte a SDL](https://github.com/raysan5/raylib/releases), talvez trocar o backend por um mais padrão de indústria resolva muitos dos problemas. 