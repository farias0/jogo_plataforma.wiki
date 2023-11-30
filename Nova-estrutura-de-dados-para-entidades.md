* As checagens críticas do jogo, que acontecem todo frame, geralmente são para colisões entre hitboxes. Logo é extremamente conveniente uma estrutura de dados para as entidades cujo tempo de acesso seja baseado na posição da entidade na cena.

# Array 2D de listas encadeadas

Um array bidimensional representando uma grade, cujas células possuem uma lista encadeada de entidades, é baseado na posição da entidade, e permite múltiplas entidades por célula da grade.

### Considerações

**Movimentação de entidades envolveria a constante adição e remoção dessas entidades das listas presentes em cada célula. Em um jogo dinâmico como esse, isso não é um preço alto a se pagar?**

Esses array bidimensionais ficariam alocados durante toda a vida do programa. É necessário estimar o tamanho na memória p/ certas dimensões, para comparar o tradeoff velocidade/memória.

Em um primeiro momento esses arrays podem ter tamanhos fixos, mas para muitas das listas de entidades que o jogo usa (OW, fase, seleção de entidades...) é importante que o tamanho seja dinâmico. Isso envolve implementações de realocações dinâmicas que podem ficar um pouco complexas.