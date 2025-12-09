O Rust possui uma sintaxe expressiva, embora verbosa em certos pontos.

* Pontos Fortes: O uso de Pattern Matching (match) torna a leitura de fluxos complexos (como a navegação nos nós da B-Tree) muito mais clara do que cadeias de if/else. A tipagem estática explicita exatamente o que entra e sai de cada função.

* Desafios: A sintaxe de lifetimes ('a) e generics pode poluir visualmente o código, dificultando a leitura para iniciantes. No projeto, evitamos lifetimes complexos usando offsets (u64) em vez de referências diretas.

Capacidade de Escrita

* Curva de Aprendizado: O Rust possui baixa capacidade de escrita inicial devido à rigidez do Borrow Checker. É comum "brigar com o compilador" ao tentar escrever estruturas de dados interconectadas.

* Abstrações: Uma vez superada a barreira inicial, a capacidade de escrita aumenta devido às abstrações de "Custo Zero". Ferramentas como serde permitiram escrever lógica complexa de conversão binária com poucas linhas de código.

Confiabilidade é o ponto mais forte do Rust e o principal motivo de sua escolha.

* Memory Safety: O sistema de Ownership garante, em tempo de compilação, que não haverá Data Races ou Dangling Pointers. No nosso projeto, isso eliminou a classe de erros de Segmentation Fault comuns em C.

* Tratamento de Erros: O Rust não usa exceções. O uso de Result<T, E> obriga o programador a tratar falhas de I/O explicitamente. Isso aumentou drasticamente a robustez do nosso banco de dados.

Custo

* Custo de Treinamento: Alto. A equipe precisou de tempo significativo para entender conceitos exclusivos como Ownership e Borrowing.

* Custo de Execução: Baixíssimo. O código compila para binário nativo otimizado (baseado em LLVM), com performance comparável a C/C++.

* Custo de Manutenção: Reduzido. A tipagem forte e o compilador rigoroso garantem que, "se compila, provavelmente funciona", reduzindo o tempo gasto em debugging de erros de memória em produção.

