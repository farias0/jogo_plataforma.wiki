Esse vídeo do [Cherno](https://www.youtube.com/watch?v=Z-CILn2w9K0) explica a importância de um Entity Component System que é Orientada a Dados. Ele defende uma ECS em que Componentes similares (Hitboxes, Meshes, AudioSources…) estão alocados contiguamente, e Componentes de diferentes tipos se relacionam através do ID da Entidade.

A ideia é que, geralmente, Componentes são processados por tipo; ou seja, cada Sistema irá querer checar cada um dos Componentes instanciados que sejam relevantes para ele. Se os Componentes do mesmo tipo ficam contíguos na memória, a tendência é eles serem transferidos juntos para o cache da CPU.

Hoje (24/08/23), no jogo, Entidades são structs compostas dos diferentes Componentes possíveis, e um sistema de tags que informa quais Componentes são relevantes para cada operação. Isso ajuda a ter as informações contíguas em memória, porém a struct aloca memória para Componentes mesmo quando a Entidade não o possui, e isso 1) aumenta o uso de memória, 2) diminui a efetividade da estratégia do cache, 3) faz os Sistemas checarem Entidades ao invés dos Componentes diretamente.

Nota: Não conserte o que não é problema!
