Aparentemente trabalhar com múltiplas janelas com o raylib exige modificar o código fonte dele.
https://github.com/raysan5/raylib/issues/1989
https://github.com/raysan5/raylib/wiki/Use-multiple-windows

Solução: Dividir a tela entre PLAYSPACE e EDITOR_BAR, o último sendo uma barra lateral. Ele exige que o render seja modificado para entender esses conceitos.
	Essa estratégia é interessante porque mantém a base de código do editor acoplada com o próprio jogo. É possível que essa seja uma arquitetura viável e conveniente, mas é necessário entender suas desvantagens.
	Seguindo essa estratégia, o raygui é necessário? Quais vantagens ele traz? Estudar isso.
