* As checagens críticas do jogo, que acontecem todo frame, geralmente são para colisões entre hitboxes. Logo é extremamente conveniente uma estrutura de dados para as entidades cujo tempo de acesso seja baseado na posição da entidade na cena.

**IMPORTANTE:** Essa ED só deve ser implementada quando a performance começar a se tornar um problema. Estruturas de dados são otimizações, e otimização prematura existe.

# Array 2D de listas encadeadas

Um array bidimensional representando uma grade, cujas células possuem uma lista encadeada de entidades, é baseado na posição da entidade, e permite múltiplas entidades por célula da grade.

A busca por entidades que colidem com um dado hitbox podem acontecer dentro de um raio da sua posição. Se o raio for grande o suficiente é garantido ele cobrir todas as colisões possíveis. (Esse raio pode ser dinâmico, baseado nas dimensões da própria entidade.)

Podem existir listas encadeadas em paralelo guardando todas as entidades, justamente como ela existe hoje, só para os casos em que se quer percorrer o conjunto de todas as entidades. Ela adicionaria recursos extras para manter (adicionar, remover, buscar).

### Considerações

Movimentação de entidades envolveria a constante adição e remoção dessas entidades das listas presentes em cada célula. Em um jogo dinâmico como esse, isso não é um preço alto a se pagar, tanto em termos de performance quanto de complexidade de código?

Esses array bidimensionais ficariam alocados durante toda a vida do programa. É necessário estimar o tamanho na memória p/ certas dimensões, para comparar o tradeoff velocidade/memória.

Em um primeiro momento esses arrays podem ter tamanhos fixos, mas para muitas das listas de entidades que o jogo usa (OW, fase, seleção de entidades...) é importante que o tamanho seja dinâmico. Isso envolve implementações de realocações dinâmicas que podem ficar um pouco complexas.