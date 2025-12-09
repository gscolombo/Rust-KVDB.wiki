**Motivação da Escolha**
A decisão de utilizar Rust para este projeto surgiu de uma votação democrática realizada pela turma. Havia um interesse coletivo evidente em explorar essa tecnologia que tem ganhado espaço no mercado de programação de sistemas.

Apesar de ter sido uma escolha impulsionada pela popularidade da linguagem, a aplicação prática no projeto se mostrou tecnicamente valiosa. O Rust funcionou como uma excelente ferramenta de aprendizado, pois obriga o desenvolvedor a pensar sobre o gerenciamento de memória de uma forma que linguagens de alto nível escondem e linguagens antigas não protegem. Isso elevou a complexidade do trabalho, mas garantiu um produto final muito mais robusto.

**Histórico e Evolução**
A linguagem nasceu dentro da Mozilla Research, iniciada como um projeto pessoal de Graydon Hoare em 2006. O cenário era a necessidade de melhorar o motor de renderização do Firefox, que sofria com vulnerabilidades de segurança causadas pelo gerenciamento manual de memória exigido pelo C++.

O objetivo era criar algo que tivesse a performance do C++, mas com garantias de segurança que impedissem erros humanos comuns. A versão estável 1.0 foi lançada em maio de 2015, trazendo um compromisso forte com a retrocompatibilidade, o que significa que o código escrito naquela época ainda funciona nos compiladores atuais.

**Ferramentas e Ecossistema**
Neste projeto utilizamos a edição Rust 2021. Um dos maiores benefícios que sentimos durante o desenvolvimento em grupo foi o uso do Cargo.

Diferente da experiência comum em C, onde cada projeto exige a configuração manual de Makefiles e gestão complexa de bibliotecas, o Cargo atua como um gerenciador universal de dependências e sistema de build. Isso permitiu que qualquer membro da equipe baixasse o repositório e compilasse o projeto imediatamente, sem erros de ambiente. Também utilizamos o formatador automático Rustfmt, que foi essencial para manter o estilo de código consistente entre os quatro integrantes.

**Paradigmas de Programação no Projeto**
O Rust é uma linguagem que mistura diversos paradigmas e nós exploramos isso na arquitetura do Rust-KVDB.

Para a manipulação de baixo nível do arquivo e do Pager, adotamos um estilo imperativo clássico. Utilizamos loops e variáveis mutáveis para controlar o fluxo de leitura de bytes no disco, algo muito similar ao que faríamos em C.

Já na lógica de manipulação de dados, aproveitamos os recursos funcionais da linguagem. Em vez de escrevermos laços de repetição verbosos para filtrar ou transformar chaves, utilizamos Iteradores e Closures. Isso tornou o código mais declarativo e menos propenso a erros de índice. Além disso, a arquitetura do banco foi baseada em composição de dados com Structs e Traits, evitando a complexidade desnecessária de herança de classes.