**Desafios de Engenharia e Considerações Finais**
O desenvolvimento de um Sistema Gerenciador de Banco de Dados envolve superar barreiras que vão além da simples codificação de algoritmos. Nesta seção, discutimos a portabilidade da solução comparada aos padrões de mercado e detalhamos os obstáculos técnicos mais significativos enfrentados pela equipe.

**Qualidade da Definição e Portabilidade**
O Fim do "Comportamento Indefinido"
Um dos maiores problemas da linguagem C é a vasta quantidade de "Undefined Behaviors" (Comportamentos Indefinidos) em sua especificação. Em C, operações comuns como overflow de inteiros com sinal ou deslocamento de bits incorreto podem fazer o programa agir de forma aleatória, variando drasticamente de compilador para compilador.

No Rust, a qualidade da definição da linguagem é rigorosa. O comportamento é padronizado e previsível. O que é erro em uma máquina, será erro em todas. Isso eliminou a necessidade de diretivas de pré-processador complexas (#ifdef), comuns em projetos C para tratar idiossincrasias de diferentes sistemas operacionais. O gerenciador Cargo garante que a compilação em Windows e Linux produza resultados funcionalmente idênticos, garantindo uma portabilidade real que em C exige esforço manual significativo.

**Desafios Técnicos do Projeto**
**A Adaptação para o Modelo de Disco**
O obstáculo técnico mais complexo do projeto foi a adaptação dos algoritmos clássicos de Árvore B para o paradigma de armazenamento secundário. Estruturas de dados recursivas são trivialmente implementadas em memória RAM, onde referências diretas podem ser passadas livremente entre funções. No entanto, o modelo de disco impõe uma barreira física onde os dados não estão imediatamente disponíveis.

Tivemos que reformular a lógica de recursão para operar com identificadores de página em vez de referências de memória. Isso exigiu uma mudança mental significativa, pois cada passo de navegação na árvore passou a envolver operações explícitas de carregamento e deserialização de estado. A gestão do ciclo de vida desses objetos temporários, respeitando as regras estritas de posse de memória do Rust, foi um desafio de arquitetura que exigiu diversas iterações até atingir a estabilidade.

**O Caso do Rebalanceamento em Arquitetura Incremental**
Durante a fase final de validação do sistema, identificamos e solucionamos um defeito crítico na lógica de persistência que ocorria apenas sob carga intensa de inserções. O problema manifestava-se como a perda silenciosa de dados após o crescimento da árvore.

A investigação revelou uma falha sutil na interação entre o algoritmo de divisão de nós e a nossa arquitetura de escrita incremental (Append-Only). Como o sistema nunca sobrescreve dados antigos para garantir a segurança contra falhas, sempre que um nó filho sofria uma divisão, as novas metades eram salvas em novos endereços físicos no final do arquivo. A falha residia no fato de que a função recursiva de inserção não estava propagando esse novo endereço de volta para o nó pai na hierarquia. Consequentemente, o nó pai mantinha uma referência obsoleta para a versão antiga do filho, ignorando as atualizações recentes.

A solução definitiva envolveu a refatoração das assinaturas das funções de manipulação da árvore. Alteramos o contrato das funções de inserção para que elas obrigatoriamente retornassem o novo identificador da página modificada (Result<u64>). Isso forçou a propagação da atualização endereço acima na cadeia de recursão, garantindo que a estrutura da árvore permanecesse consistente e íntegra mesmo após múltiplas operações de rebalanceamento e realocação de páginas no disco.