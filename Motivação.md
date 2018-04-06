Para o desenvolvimento do sistema de pagamento foram escolhidas algumas tecnologias para atender os requisitos funcionais e não funcionais especificados.

Para atender os requisitos de exposição de WebServices, a aplicação foi desenvolvida utilizando a linguagem Java com Spring Boot. A escolha destas tecnologias se deve a possibilidade de criar uma arquitetura robusta e padronizada para aplicação de pagamentos. Além disso o Spring possui vários recursos para trabalhar com Webservices REST.

Para banco de dados foi utilizado o EmbeddedMongoDB. EmbeddedMongoDB é um mongodb em memória e portanto os dados são apagados quando a aplicação é parada. A escolha foi feita por se tratar de um teste, mas é facil para alterar para o mongo db, sendo necessária apenas a configuração do banco pelo Spring e a remoção da dependência do EmbeddedMongoDB de algumas dependências.

Para o frontend foi utilizado o React, uma biblioteca javascript que facilita a criação de UIs e renderização de componentes.

Foram desenvolvidos testes unitários para garantir que o código esteja funcionando corretamente.
