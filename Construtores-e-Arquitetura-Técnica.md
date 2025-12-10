**Implementação Técnica e Construtores**
A arquitetura do Rust-KVDB foi desenhada para contornar as limitações físicas da memória volátil e oferecer uma garantia de durabilidade que transcende o ciclo de vida do processo. Nesta seção, detalhamos como utilizamos os recursos primários da linguagem para construir um sistema de persistência robusto e comparamos, em nível de instrução e memória, nossas escolhas arquiteturais com as práticas tradicionais da linguagem C.

**Uso Estrutural dos Construtores da Linguagem**
A base da nossa modelagem de dados reside no uso de Estruturas para definir o esquema dos objetos persistentes. Diferente da linguagem C, onde structs são apenas aglomerados de bytes na memória sujeitos a problemas de alinhamento e preenchimento oculto dependentes da arquitetura do processador, o Rust nos oferece garantias mais fortes sobre a composição dos dados. Enquanto em C dados e comportamentos são entidades dissociadas que exigem a passagem manual de ponteiros de contexto para funções globais, no Rust utilizamos blocos de implementação separados. Isso nos permitiu encapsular a lógica de comportamento estritamente junto aos dados, garantindo uma organização coesa e prevenindo a poluição do escopo global, um problema crônico em grandes projetos em C.

Para o controle de fluxo e tratamento de estados, o uso de Enumerações algébricas foi fundamental. Em uma implementação típica de banco de dados em C, a ausência de um valor, um nó folha vazio ou um erro de operação seriam representados por ponteiros nulos perigosos ou códigos de retorno inteiros arbitrários. Essa abordagem do C exige que o programador mantenha um mapa mental constante do significado de cada número, constituindo uma fonte crônica de falhas de segmentação e erros de lógica. Em contrapartida, utilizamos o sistema de tipos do Rust para expressar a opcionalidade e o resultado de operações de forma explícita na assinatura das funções. A estrutura de controle match substitui as cadeias complexas e frágeis de condicionais do C, obrigando o tratamento exaustivo de todos os estados possíveis da árvore em tempo de compilação e impedindo que casos de borda sejam esquecidos.

**O Desafio dos Ponteiros e a Solução via Offsets**
O maior desafio de engenharia ao migrar uma estrutura de dados da memória RAM para o disco é a invalidação dos ponteiros. Em uma implementação tradicional em C, a alocação de memória dinâmica retorna endereços físicos virtuais diretos. Tentar persistir esses endereços brutos no disco é um erro fatal, pois eles perdem o significado assim que o processo é encerrado e a memória é devolvida ao sistema operacional. Além disso, em C, a largura de um ponteiro varia entre arquiteturas de 32 e 64 bits, o que tornaria o arquivo do banco de dados incompatível entre diferentes computadores.

Para solucionar este problema de portabilidade e persistência, substituímos a aritmética de ponteiros do C por um sistema de referência por deslocamento relativo padronizado. Em vez de apontar para um endereço de memória efêmero, nossos nós armazenam um número inteiro sem sinal de 64 bits que representa a posição exata do byte no arquivo onde o nó filho começa. Essa abordagem emula manualmente o comportamento de ponteiros, mas com persistência garantida e independência de plataforma.

Isso alterou fundamentalmente a estrutura dos nossos nós em comparação a uma struct clássica de C. Não utilizamos ponteiros void ou referências de memória direta na estrutura persistente. Veja abaixo como a definição reflete essa decisão de design, utilizando vetores proprietários que gerenciam sua própria memória automaticamente:

``` rust

#[derive(Serialize, Deserialize, Debug)]
pub struct Node {
    pub keys: Vec<String>,
    pub values: Vec<String>,
    pub children: Vec<u64>,
    pub is_leaf: bool,
}

```

Quando a árvore precisa navegar para um nível inferior, o sistema lê esse deslocamento armazenado no nó pai, move o cursor de leitura do arquivo para a posição indicada e reconstrói o objeto na memória. Isso realiza uma operação segura equivalente à desreferenciação de ponteiros em C, mas elimina completamente o risco de dangling pointers ou acesso a regiões de memória não inicializadas.

**Abstração de Serialização e Segurança de Tipos**
Um ponto crítico onde nossa implementação diverge drasticamente do C é na serialização dos dados. Em C, é comum tentar escrever uma struct diretamente no disco copiando seus bytes crus da memória. Essa prática é extremamente perigosa devido a diferenças na ordem dos bytes (endianness) e no preenchimento de memória (padding) que o compilador insere entre os campos.

No Rust, contornamos esses problemas de baixo nível utilizando o sistema de Traits e a biblioteca Serde. Isso nos permitiu definir um formato binário compacto e previsível, independente da arquitetura da CPU onde o código está rodando. Onde um programador C precisaria escrever centenas de linhas de código defensivo para converter inteiros para o formato de rede e garantir o alinhamento de bytes, nós utilizamos a metaprogramação do Rust para gerar esse código de forma otimizada e segura durante a compilação.

**O Pager e a Arquitetura Append-Only**
Para gerenciar o arquivo binário de forma eficiente, criamos o módulo Pager, que atua como uma camada de abstração sobre o sistema de arquivos. Ele trata o banco de dados como um vetor contínuo de páginas de tamanho fixo. Padronizamos o tamanho da página em 4096 bytes para alinhar com o tamanho padrão de bloco da maioria dos sistemas de arquivos modernos e memória virtual. Em C, garantir que os buffers de leitura estejam corretamente alinhados na memória para evitar penalidades de performance exigiria o uso de alocadores específicos e manipulação direta de ponteiros void, enquanto o Rust gerencia o alinhamento dos vetores de bytes automaticamente.

Uma decisão arquitetural crítica foi a adoção de uma estratégia de escrita baseada em anexo, conhecida como Append-Only. Em implementações ingênuas de bancos de dados em C, é comum utilizar funções como fseek para sobrescrever informações no mesmo local físico do arquivo. Essa é uma operação inerentemente arriscada, pois uma falha de energia ou travamento do sistema durante a escrita resultaria em um estado inconsistente onde os dados antigos foram parcialmente sobrescritos e perdidos.

Nossa implementação garante a integridade atômica das transações sem a necessidade de complexos mecanismos de journaling ou locks de sistema operacional. Quando um nó da árvore precisa ser modificado, nós nunca utilizamos a técnica destrutiva de sobrescrita comum em C. Em vez disso, gravamos uma nova versão completa do nó no final do arquivo e propagamos a atualização do novo endereço para o nó pai. Isso assegura que a versão anterior dos dados permaneça intacta e válida no disco até que a nova operação seja concluída com sucesso. Essa técnica oferece uma garantia de consistência de dados (Crash Safety) que exigiria o uso de bibliotecas externas pesadas para ser replicada com a mesma segurança em C.