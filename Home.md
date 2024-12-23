**Descrição da temática da base de dados:**

**Introdução:**

Este projeto tem como objetivo o desenvolvimento de uma base de dados para um sistema de e-commer. A base de dados está estruturada para atender às principais funcionalidades necessárias para operações comerciais online, incluindo gestão de produtos, usuários, pedidos, pagamentos e logística de envio. O projeto prioriza uma arquitetura que permita escalabilidade, segurança e integração futura com análises e relatórios gerenciais. Essa solução destina-se a atender tanto pequenas quanto médias empresas que desejam gerenciar suas operações comerciais de forma eficiente.

**Objetivo:**

O objetivo principal deste projeto é criar uma base de dados robusta para um sistema de e-commerce. Especificamente, busca-se:

⦁	**Gestão de Produtos:** Permitir a inclusão, edição, exclusão e consulta de informações sobre produtos, incluindo descrição, preço e estoque.

⦁	**Gestão de Usuários:** Registrar e armazenar dados de clientes, incluindo informações de contato e credenciais de acesso.

⦁	**Processamento de Pedidos:** Registrar pedidos realizados pelos clientes, associando-os aos produtos, valores totais, status e datas relevantes.

⦁	**Gestão de Pagamentos:** Controlar os pagamentos realizados, com detalhes sobre o método de pagamento, status e datas de processamento.

⦁	**Logística de Envio:** Armazenar e gerenciar informações de endereços para entrega, otimizando o processo logístico.

⦁	**Integração Contábil e Analítica:** Fornecer estrutura para futuras integrações com módulos de relatórios financeiros e análises de desempenho.

**Situação Problemática:**

No cenário atual, muitas pequenas e médias empresas enfrentam desafios significativos para gerenciar suas operações de e-commerce. Entre os principais problemas estão:

**1.	Gestão Descentralizada:** Dados de clientes, produtos e pedidos frequentemente estão armazenados em sistemas ou planilhas isoladas, dificultando a consulta e análise integrada.

**2.	Erros Operacionais:** A falta de uma base de dados centralizada aumenta a propensão a erros, como falta de controle de estoque e inconsistência em informações de pagamento.

**3.	Falta de Integração:** A ausência de uma solução estruturada impede a expansão para análises mais aprofundadas ou integração com sistemas de logística e relatórios financeiros.
A implementação da base de dados proposta, resolve essas brechas ao centralizar todas as informações essenciais e estruturar as operações de forma eficiente e escalável.

**Modelo de Negócio:**

A solução proposta é voltada para uma organização fictícia chamada **ComercioMax**, uma pequena empresa que iniciou operações de vendas online e planeja expandir suas atividades. O modelo de negócio da ComercioMax inclui:

**1.	Vendas Online:** Comercialização de produtos eletrônicos diretamente para consumidores finais por meio de um site de e-commerce.

**2.	Estoque Centralizado:** Um armazém gerencia todos os produtos, e o controle de estoque é realizado automaticamente pela base de dados.

**3.	Pagamentos Digitais:** A empresa aceita pagamentos via cartões de crédito, PIX e boletos bancários, sendo o status desses pagamentos integrado ao sistema.

**4.	Logística Simplificada:** Utiliza uma transportadora parceira para realização das entregas, com endereços coletados diretamente no momento do pedido.

**5.	Análises e Relatórios:** Planeja gerar relatórios de vendas, desempenho de produtos e comportamento do cliente para apoiar decisões estratégicas.

**Representação Gráfica (Modelo Textual):**

**Usuários (Clientes):** Criam contas para realizar compras.

**Produtos:** Listados para compra no site.

**Carrinho de Compras:** Gerenciado por usuários antes da finalização do pedido.

**Pedidos:** Associados aos clientes e contêm os produtos adquiridos.

**Pagamentos:** Vinculados a cada pedido.

**Logística:** Gerencia endereços e status de entrega dos pedidos.

Este modelo de negócio reflete as operações integradas e fluídas que a base de dados possibilita, resolvendo os problemas identificados e permitindo futuras expansões.

**Diagrama Entidade-Relacionamento (ER):**

**Usuário (Cliente)**

⦁	Entidade principal para armazenar informações dos clientes.

⦁	Relacionamento: Um cliente pode realizar muitos pedidos.

**Produto**

⦁	Armazena informações dos itens disponíveis para compra.

⦁	Relacionamento: Um produto pode estar em muitos pedidos.

**Pedido**

⦁	Representa a compra de um cliente, incluindo informações do pagamento e envio.

⦁	Relacionamentos: Um pedido pertence a um cliente // Um pedido contém vários produtos.

**Pagamento**

⦁	Detalhes do pagamento associado a um pedido.

⦁	Relacionamento: Um pagamento está vinculado a um pedido.

**Endereço de Envio**

⦁	Informações sobre onde o pedido será entregue.

⦁	Relacionamento: Um endereço está vinculado a um pedido.

**Carrinho de Compras**

⦁	Itens temporariamente armazenados antes da finalização do pedido.

⦁	Relacionamento: Um cliente possui um carrinho que contém vários produtos.