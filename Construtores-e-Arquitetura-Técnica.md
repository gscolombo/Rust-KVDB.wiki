Principais Construtores Utilizados
No desenvolvimento do Rust-KVDB, utilizamos os seguintes construtores da linguagem:

Declarações de Variáveis: let (imutável por padrão) e let mut (para estruturas que sofrem alteração, como o Pager durante a escrita).

Estruturas de Dados:

* struct: Para definir o Node (nó da árvore) e o Header do arquivo.

* enum: Fundamental para o tratamento de Result (Ok/Err) e Option (Some/None).

Controle de Fluxo:

* match: Utilizado extensivamente para tratar o retorno de buscas e erros de disco.

* loop / while: Para a lógica de navegação na árvore.

Funções e Métodos: Blocos impl para associar lógica aos dados (ex: impl Node).

Arquitetura Técnica 
O diferencial do projeto é a implementação manual de gerenciamento de memória secundária.

O Pager 

* O arquivo é tratado como um vetor de páginas de tamanho fixo (4096 bytes).

* O Pager abstrai as chamadas de sistema (seek, read, write) para ler blocos específicos baseados em um ID (offset).

Serialização
Utilizamos a biblioteca bincode para transformar as structs em arrays de bytes (Vec<u8>) compactos, otimizando o espaço em disco e a velocidade de I/O.