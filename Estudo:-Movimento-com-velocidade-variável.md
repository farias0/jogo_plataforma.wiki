Esse vídeo do [NesHacker](https://www.youtube.com/watch?v=ZuKIUjw_tNU) tenta reproduzir o sistema de movimento do Super Mario Bros. 3. Nele são usadas variáveis para a velocidade, tanto de movimento quanto de pulo, e elas vão atualizando a cada tick, o que significa que as entidades poderão ter aceleração.

Na implementação dele, ele guarda além da velocidade atual uma variável para a velocidade desejada, que é atualizada a cada tick baseado no estado do input. Se a velocidade for menor que a desejada ela é aumentada em um valor constante. Isso gera uma aceleração simples.

Um pulo é um impulso de velocidade súbito no eixo Y; quando a velocidade chegar a zero inverte a direção que cresce exponencialmente até atingir o chão.

O vídeo também menciona a importância do cálculo usando subpixel – algo que pode ser atingido usando float para esses cálculos.
