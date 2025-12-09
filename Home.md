**# Visão Geral do Projeto**

O Rust-KVDB é um Sistema Gerenciador de Banco de Dados (SGBD) do tipo Chave-Valor, com persistência em disco baseada em uma estrutura de B-Tree paginada.

Premissas e Domínio de Aplicação
* Domínio: Sistemas de Gerenciamento de Dados e Engenharia de Software de Baixo Nível (Systems Programming).

* Premissa Principal: Desenvolver uma solução que não dependa da memória RAM para armazenar a totalidade dos dados, utilizando alocação direta em arquivo binário (paginação).

* Público-alvo/Usuários: Desenvolvedores que necessitam de uma engine de armazenamento leve, embarcada e livre de dependências externas complexas (como servidores SQL dedicados).

Equipe
* Gabriel de Souza Colombo - 222014062
* Henrique Luz Martins - 200061691
* Marina Pimentel Moreno - 222014071
* Pedro Vale de Souza - 231038733