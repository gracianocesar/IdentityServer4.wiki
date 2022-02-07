Welcome to the IdentityServer4 wiki!
**IdentityServer4**
**Implementa os protocolos:**
   1. OAuth 2.0 
      Framework de autorização com objetivo de protejer api's http. Protocolo mais seguro.
   2. OpenId Connect  
      Camada de identidade simples que fica no topo do protocolo OAuth. 
      Habilita o client a verifica a identidade do usuário final com base em uma autenticação feita o servidor de autorização.
      Obtem e expõe informações basicas de perfil do usuario final usando api's rest.
      OpenId é necessário porque embora o OAuth forneça autorização ele não fornece autenticação.
   3. Oferece controle de acesso para api's
   4. Open Souce, permitindo criar sistema de SSO personlizado
   5. É diferente do ASP.NET Identity que tem o objetivo de gerenciar os usuarios. Eles são aliados e se complementam.
   6. Mas não se limita ao ASP.Net Identity para gerenciar os usuarios, podendo se conectar uma base em mogodb ou mesmo LDAP.