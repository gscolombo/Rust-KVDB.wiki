**Implementação Técnica e Construtores**
A arquitetura do Rust-KVDB foi desenhada para contornar as limitações físicas da memória volátil. Nesta seção, detalhamos como utilizamos os recursos primários da linguagem para construir um sistema de persistência robusto e como traduzimos conceitos de gerenciamento de memória para gerenciamento de disco.

**Uso Estrutural dos Construtores da Linguagem**
A base da nossa modelagem de dados reside no uso de Estruturas para definir o esquema dos objetos persistentes, como o cabeçalho do arquivo e os nós da árvore B. Diferente da abordagem orientada a objetos tradicional que acopla dados e métodos em classes, utilizamos blocos de implementação separados para encapsular a lógica de comportamento. Isso permitiu uma separação clara entre a definição do formato dos dados em disco e a lógica que os manipula em memória.

Para o controle de fluxo e tratamento de estados, o uso de Enumerações foi fundamental. Em vez de utilizar valores nulos para representar a ausência de dados, o que é uma fonte comum de erros críticos em sistemas de banco de dados escritos em C ou Java, utilizamos o sistema de tipos do Rust para expressar a opcionalidade e o resultado de operações de forma explícita. A estrutura de controle match é utilizada extensivamente para tratar os retornos de buscas e erros de disco, garantindo que todos os estados possíveis da árvore sejam tratados pelo programador.

**O Desafio dos Ponteiros e a Solução via Offsets**
O maior desafio de engenharia ao migrar uma estrutura de dados da memória RAM para o disco é a invalidação dos ponteiros. Em uma implementação tradicional em C, um nó pai apontaria para o endereço de memória física de seus filhos. No entanto, esses endereços deixam de fazer sentido assim que o processo é encerrado.

Para solucionar este problema, implementamos um sistema de referência por deslocamento. Em vez de apontar para um endereço de memória volátil, nossos nós armazenam um número inteiro sem sinal de 64 bits que representa a posição exata do byte no arquivo onde o nó filho começa.

Isso alterou fundamentalmente a estrutura dos nossos nós. Veja abaixo como a definição da estrutura reflete essa decisão de design, substituindo referências diretas por vetores de identificadores numéricos:

```rust

#[derive(Serialize, Deserialize, Debug)]
pub struct Node {
    pub keys: Vec<String>,
    pub values: Vec<String>,
    pub children: Vec<u64>,
    pub is_leaf: bool,
}

```

Quando a árvore precisa navegar para um nível inferior, o sistema lê esse deslocamento armazenado no nó pai, move o cursor de leitura do arquivo para a posição indicada e reconstrói o objeto na memória.

**O Pager e a Arquitetura Append-Only**
Para gerenciar o arquivo binário de forma eficiente, criamos o módulo Pager. Ele abstrai o arquivo como um vetor contínuo de páginas de tamanho fixo. Padronizamos o tamanho da página em 4096 bytes para alinhar com o tamanho padrão de bloco da maioria dos sistemas de arquivos e hardwares modernos, otimizando as operações de entrada e saída.

Uma decisão arquitetural crítica foi a adoção de uma estratégia de escrita baseada em anexo, conhecida como Append-Only. Em sistemas de banco de dados, sobrescrever informações no mesmo local físico é uma operação arriscada, pois uma falha de energia durante a escrita resultaria em um estado inconsistente e corrupção de dados.

Nossa implementação garante a integridade atômica das transações. Quando um nó da árvore precisa ser modificado, nós nunca alteramos os bytes originais. Em vez disso, gravamos uma nova versão do nó no final do arquivo e propagamos a atualização do novo endereço para o nó pai. Isso assegura que a versão anterior dos dados permaneça intacta e válida até que a nova operação seja concluída com sucesso.