Portabilidade
O Rust possui excelente portabilidade. O gerenciador Cargo compila todas as dependências localmente. O nosso projeto roda consistentemente em Windows, Linux e macOS sem necessidade de alteração no código fonte ou instalação de bibliotecas externas no sistema operacional.

Qualidade da Definição
A linguagem possui uma definição clara e padronizada, mantida pela Rust Foundation. A documentação oficial é vasta, o que facilitou a implementação de recursos complexos como a manipulação de arquivos binários.

Desafios Enfrentados
* Persistência de Ponteiros: O maior desafio técnico foi adaptar a lógica de B-Tree (que normalmente usa ponteiros de memória) para usar offsets de arquivo. Tivemos que implementar um sistema de atualização de referências onde, ao modificar um nó filho (Split/Insert), o pai precisa ser notificado do novo endereço em disco.

* Bug do Rebalanceamento: Durante o desenvolvimento, enfrentamos um problema crítico onde a árvore perdia a referência de nós após o split. Solucionamos alterando a assinatura das funções de inserção para propagar os novos IDs (u64) recursivamente até a raiz.