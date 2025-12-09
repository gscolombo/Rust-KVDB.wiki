**Visão Geral do Projeto**
Este projeto consiste na implementação completa de um Sistema Gerenciador de Banco de Dados (SGBD) do tipo Chave-Valor. O diferencial desta implementação é o foco em persistência real em disco utilizando uma estrutura de B-Tree paginada, fugindo das abordagens acadêmicas mais simples que mantêm dados apenas na memória RAM (hashmaps).

**O Problema da RAM e a Nossa Solução**
O ponto de partida para o desenvolvimento foi a premissa de que a memória RAM é um recurso volátil e escasso. Sistemas de banco de dados robustos não podem depender dela para a integridade dos dados.

Por isso, o Rust-KVDB foi arquitetado assumindo que o volume de dados pode exceder a capacidade da memória principal. O sistema utiliza o disco como meio primário de armazenamento e a RAM apenas como um cache temporário para os nós que estão sendo manipulados no momento da execução. Essa abordagem aproxima nosso projeto de engines comerciais como SQLite e PostgreSQL.

**Organização do Sistema**
O sistema opera em três camadas de abstração distintas:

* Interface (TUI): A camada visual onde o usuário interage com o banco.
* Core (B-Tree): Onde residem os algoritmos lógicos de busca, inserção e balanceamento da árvore.
* Storage (Pager): A camada de baixo nível responsável por traduzir as requisições lógicas em operações físicas de leitura e escrita no arquivo binário.

**Equipe:**
* Gabriel de Souza Colombo - 222014062
* Henrique Luz Martins - 200061691
* Marina Pimentel Moreno - 222014071
* Pedro Vale de Souza - 231038733