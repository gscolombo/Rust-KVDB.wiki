Principais Construtores Utilizados
No desenvolvimento do Rust-KVDB, utilizamos os seguintes construtores da linguagem:

* Declarações de Variáveis: let (imutável por padrão) e let mut (para estruturas que sofrem alteração, como o Pager durante a escrita).

* Estruturas de Dados:

* struct: Para definir o Node (nó da árvore) e o Header do arquivo.

* enum: Fundamental para o tratamento de Result (Ok/Err) e Option (Some/None).

* Controle de Fluxo:

* match: Utilizado extensivamente para tratar o retorno de buscas e erros de disco.

* loop / while: Para a lógica de navegação na árvore.

* Funções e Métodos: Blocos impl para associar lógica aos dados (ex: impl Node).

Arquitetura Técnica
O diferencial do projeto é a implementação manual de gerenciamento de memória secundária.

A versão anterior não cobria todos esses pontos acadêmicos específicos (Histórico, Legibilidade, Custo, etc.). O professor está pedindo uma análise formal baseada em critérios de avaliação de Linguagens de Programação (provavelmente baseados no livro do Sebesta).

Abaixo está a Wiki COMPLETA e REFORMULADA. Eu reorganizei o conteúdo para atacar exatamente os tópicos que o seu professor pediu, mantendo a profundidade técnica do projeto.

Você pode criar as páginas no GitHub e copiar o conteúdo abaixo de cada uma.

Página 1: Home (Visão Geral e Projeto)
Título: Visão Geral do Projeto

Projeto: Rust-KVDB
1. Descrição do Projeto
O Rust-KVDB é um Sistema Gerenciador de Banco de Dados (SGBD) do tipo Chave-Valor, com persistência em disco baseada em uma estrutura de B-Tree paginada.

2. Premissas e Domínio de Aplicação
Domínio: Sistemas de Gerenciamento de Dados e Engenharia de Software de Baixo Nível (Systems Programming).

Premissa Principal: Desenvolver uma solução que não dependa da memória RAM para armazenar a totalidade dos dados, utilizando alocação direta em arquivo binário (paginação).

Público-alvo/Usuários: Desenvolvedores que necessitam de uma engine de armazenamento leve, embarcada e livre de dependências externas complexas (como servidores SQL dedicados).

3. Equipe
Gabriel de Souza Colombo: Implementação da Interface (TUI) e integração.

Henrique Luz Martins: Arquitetura de persistência, Core da B-Tree e Pager.

Marina Pimentel Moreno: Design da Interface Visual e fluxos de usuário.

Pedro Vale de Souza: Lógica de remoção (Delete) e rebalanceamento da árvore.

Página 2: The Rust Language (Histórico e Versão)
Título: A Linguagem Rust

1. Histórico e Contexto
Origem: O Rust começou como um projeto pessoal de Graydon Hoare em 2006, sendo posteriormente patrocinado pela Mozilla em 2009.

Lançamento: A versão 1.0 estável foi lançada em maio de 2015.

Filosofia: A linguagem surgiu da necessidade de substituir o C++ no desenvolvimento do motor de renderização do Firefox (Servo), buscando resolver problemas crônicos de gerenciamento de memória (memory safety) sem sacrificar a performance.

2. Versão Utilizada
O projeto foi desenvolvido utilizando a edição Rust 2021 (a edição estável mais recente e recomendada), rodando sobre o gerenciador de pacotes e compilador Cargo na versão 1.80+.

3. Paradigma
Rust é uma linguagem multiparadigma que combina:

Imperativo/Estruturado: Controle de fluxo clássico e mutabilidade controlada.

Funcional: Iteradores, pattern matching, closures e imutabilidade por padrão.

Orientado a Dados: Foco em structs e enums e implementação de comportamentos via traits (sem herança de classes tradicional).

Página 3: Language Analysis (Critérios de Avaliação)
Título: Análise da Linguagem (Critérios LP)

Esta seção analisa o Rust segundo os critérios clássicos de avaliação de Linguagens de Programação aplicados ao contexto do nosso projeto.

1. Legibilidade (Readability)
Justificativa do uso: O Rust possui uma sintaxe expressiva, embora verbosa em certos pontos.

Pontos Fortes: O uso de Pattern Matching (match) torna a leitura de fluxos complexos (como a navegação nos nós da B-Tree) muito mais clara do que cadeias de if/else. A tipagem estática explicita exatamente o que entra e sai de cada função.

Desafios: A sintaxe de lifetimes ('a) e generics pode poluir visualmente o código, dificultando a leitura para iniciantes. No projeto, evitamos lifetimes complexos usando offsets (u64) em vez de referências diretas.

2. Capacidade de Escrita (Writability)
Curva de Aprendizado: O Rust possui baixa capacidade de escrita inicial devido à rigidez do Borrow Checker. É comum "brigar com o compilador" ao tentar escrever estruturas de dados interconectadas (como árvores).

Abstrações: Uma vez superada a barreira inicial, a capacidade de escrita aumenta devido às abstrações de "Custo Zero". Ferramentas como serde (para serialização) permitiram escrever lógica complexa de conversão binária com poucas linhas de código (usando derive).

3. Confiabilidade (Reliability)
Este é o ponto mais forte do Rust e o principal motivo de sua escolha.

Memory Safety: O sistema de Ownership garante, em tempo de compilação, que não haverá Data Races ou Dangling Pointers. No nosso projeto, isso eliminou a classe de erros de Segmentation Fault comuns em C.

Tratamento de Erros: O Rust não usa exceções. O uso de Result<T, E> obriga o programador a tratar falhas de I/O (disco cheio, arquivo corrompido) explicitamente. Isso aumentou drasticamente a robustez do nosso banco de dados.

4. Custo (Cost)
Custo de Treinamento: Alto. A equipe precisou de tempo significativo para entender conceitos exclusivos como Ownership e Borrowing.

Custo de Execução: Baixíssimo. O código compila para binário nativo otimizado (baseado em LLVM), com performance comparável a C/C++.

Custo de Manutenção: Reduzido. A tipagem forte e o compilador rigoroso garantem que, "se compila, provavelmente funciona", reduzindo o tempo gasto em debugging de erros de memória em produção.

Página 4: Constructors & Implementation (Construtores e Implementação)
Título: Construtores e Arquitetura Técnica

1. Principais Construtores Utilizados
No desenvolvimento do Rust-KVDB, utilizamos os seguintes construtores da linguagem:

Declarações de Variáveis: let (imutável por padrão) e let mut (para estruturas que sofrem alteração, como o Pager durante a escrita).

Estruturas de Dados:

struct: Para definir o Node (nó da árvore) e o Header do arquivo.

enum: Fundamental para o tratamento de Result (Ok/Err) e Option (Some/None).

Controle de Fluxo:

match: Utilizado extensivamente para tratar o retorno de buscas e erros de disco.

loop / while: Para a lógica de navegação na árvore.

Funções e Métodos: Blocos impl para associar lógica aos dados (ex: impl Node).

Arquitetura Técnica 
O diferencial do projeto é a implementação manual de gerenciamento de memória secundária.

O Pager 

* O arquivo é tratado como um vetor de páginas de tamanho fixo (4096 bytes).

* O Pager abstrai as chamadas de sistema (seek, read, write) para ler blocos específicos baseados em um ID (offset).

Serialização
Utilizamos a biblioteca bincode para transformar as structs em arrays de bytes (Vec<u8>) compactos, otimizando o espaço em disco e a velocidade de I/O.