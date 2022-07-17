# ER: Requirements Specification Component
O projeto DreamSailor surge com intuito de proporcionar a oportunidade a negócios novos, ou já existentes de se expandirem no mundo digital através uma plataforma online e intuitiva para venda e aluguer de embarcações. 

## A1: DreamSailor
O objetivo do projeto DreamSailor é o desenvolvimento de uma online shop de embarcações de luxo onde os utilizadores têm a possibilidade de experienciar as embarcações dos seus sonhos. Os clientes terão a possibilidade de comprar ou alugar a sua embarcação favorita. As empresas parceiras terão, então, a oportunidade de criar páginas online dos seus produtos nesta plataforma e, assim, expandir o seu negócio para o mercado online.<br><br>
Existirão seis user profiles diferentes, sendo eles Guest, User, Client, Seller, Support e Admin.<br><br>
O Guest terá acesso à homepage, poderá pesquisar os produtos utilizando varias métricas para os filtrar, visitar páginas de produtos, visualizar os respetivos reviews, tem acesso a FAQs, pode contactar a Help Desk e pode ainda registar-se na plataforma.<br><br>
Um User, além de ter todas as permissões de um Guest, tem direito a uma página de perfil e a editar esta mesma, criar e modificar a sua lista de desejos, comprar/alugar um produto, adicionar produtos ao seu carrinho de compras e edtar este mesmo, tem acesso a contactos de vendedores, pode fazer denuncias de fraude, e ainda candidatar-se a vendedor.<br><br>
O client terá todas as capacidades e permissões do user, podendo ainda, ter acesso a páginas de estado do pedido, dar review dos produtos que comprou ou alugou e dos vendedores com quem fez negócio e também pode ver a classificação que lhe foi atribuida.<br><br>
O seller terá todas as capacidades e permissões do cliente, podendo ainda, criar paginas de produto, alterar as próprias paginas de produto, faz review aos clientes com quem fez negócio e atualizar estado do pedido, e tambem contactar este.<br><br>
As contas classificados como help desk tem todas as permissões de um guest, mas estão responsáveis por fornecer suporte aos utilizadores, e podem modificar o FAQ ou adicionar novas questões.<br><br>
As contas de Admin servem como administradores do site, possuindo todas as capacidades dos tipos de contas anteriores mas com acesso a uma área de administracao que permite banir ou suspender qualquer outro tipo de conta, caso estas infrinjam alguma regra, e modificar ou apagar paginas do site, incluindo, paginas de venda e review, estao tambem responsaveis por avaliar as candidaturas a parceiro;

---

## A2: Actors and User stories 

Os atores que pertencem ao Projeto DreamSailor estão representados na imagem 1 e descritos na tabela 1.


### 1. Actors
<figure>
<p align="center">
![A2_Actors_v2](uploads/f65bc57ab51280c7c8cbe874abbe1071/A2_Actors_v2.jpg)
<figcaption align = "center"><b>Fig.1 - Atores do Projeto DreamSailor</b></figcaption>
</p>
</figure>


| Identificação | Descrição      |
| ------------- | -------------- |
| Guest         | Perfil genérico e não autenticado com acesso a informação pública e que pode eventualmente registar-se. |
| User          | Perfil registado com acesso a contactos de suporte e vendedores e com a possibilidade de compra/aluguer de produtos. |
| Client        | Perfil registado com alguma compra/aluguer efetuado. |
| Seller        | Perfil registado com a possibilidade de criar e editar anúncios de produtos. |
| Support       | Perfil registado destinado a suporte ao cliente. |
| Admin         | Perfil registado responsável por administração e supervisão de perfis e funções. |
| OAuth API     | API externa responsável por registo e autenticação. |
<figcaption align = "center"><b>Tabela 1 - Actors</b></figcaption>

### 2. User Stories
Para o Projeto DreamSailor, temos abaixo algumas user stories para exemplificar o funcionamento do site.

### 2.1. Guest
| Identificação | Nome    | Prioridade | Descrição |
| ------------- | ----    | ---------- | --------- |
| US01 | Ir para Homepage | Alto | Como guest quero visualizar a Homepage para poder consultar os produtos mais recentes.|
| US02 | Pesquisar | Alto | Como guest quero pesquisar por um produto para conhecer melhor as suas especificações. |
| US03 | Selecionar produto | Alto | Como guest pretendo visualizar a página de determinado produto para conhecer melhor as suas especificações. |
| US04 | Consultar reviews | Alto | Como guest pretendo consultar reviews de determinado produto/vendedor para saber o feddback relativo a transações anteriores. |
| US05 | consultar FAQs | Alto | Como guest pretendo consultar a página de perguntas frequentes que me possam esclarecer facilmente alguma dúvida. |
| US06 | Contactar Support | Alto | Como guest pretendo entrar em contacto via email com o Support para esclarecer alguma dúvida diretamente.
| US07 | Registo | Alto | Como guest pretendo registar-me na plataforma para poder ter acesso a um maior número de funcionalidades. |
| US08 | Login | Alto | Como guest pretendo dar login com uma conta já existente para poder ter acesso a um maior número de funcionalidades. |
| US09 | Aceder à página "Sobre nós" | Baixo | Como guest pretendo consultar a página "Sobre nós" para obter informação acerca da empresa. |
<figcaption align = "center"><b>Tabela 2 - User Stories do Guest</b></figcaption>

### 2.2. User
| Identificação | Nome    | Prioridade | Descrição |
| ------------- | ----    | ---------- | --------- |
| US11 | Ir para página de perfil | Alto | Como user, quero visualizar a minha página de perfil para verificar que os meus dados estão corretos. |
| US12 | Ir para Wishlist | Alto | Como user, pretendo visualizar a minha wishlist para consultar os meus produtos mais desejados |
| US13 | Comprar/alugar produto | Alto | Como user, pretendo proceder com a compra/aluguer de determinado produto |
| US14 | Contactar vendedor | Alto | Como user, pretendo entrar em contacto com o vendedor de determinado produto para poder obter mais informações sobre o mesmo ou a transação. |
| US15 | Fazer denúncia | Alto | Como user, pretendo fazer denúncia de determinado produto/vendedor por determinada razão |
| US16 | Tornar-me vendedor | Alto | Como user, pretendo candidatar-me a vendedor na plataforma para poder vender os meus próprios artigos. |
| US17 | Logout | Alto | Como user, sair da conta na qual me encontro atualmente para fechar a sessão em segurança. |
| US18 | Apagar conta | Alto | Como user, quero apagar a minha conta na plataforma para apagar os meus dados pessoais da base de dados. |
| US19 | Editar Wishlist | Baixo | Como user, quero editar a minha wishlist para atualizar os meus produtos mais desejados. |
| US110 | Editar página de perfil | Baixo | Como user, quero editar a minha página de perfil para atualizar os meus dados. |
 <figcaption align = "center"><b>Tabela 3 - User Stories do  User</b></figcaption>

### 2.3. Client
| Identificação | Nome | Prioridade | Descrição |
|---------------|------|------------|-----------|
| US21 | Verificar estado do pedido | Alto | Como client, eu quero verificar o estado do meu pedido de forma a ver se está tudo a correr bem. |
| US22 | Fazer review | Baixo | Como client, eu quero fazer review de produtos e sellers de forma a especificar como foi a minha experiência. |
| US23 | Alterar review | Baixo | Como client, eu quero alterar as minhas reviews de produtos e sellers caso tenha mudado de ideias relativamente à minha experiência. |
| US24 | Ver próprio review | Baixo | Como client, eu quero poder aceder às minhas reviews para consultar o feedback que os sellers me deram. |
<figcaption align = "center"><b>Tabela 4 - User Stories do Client</b></figcaption>

### 2.4. Seller
| Identificação | Nome | Prioridade | Descrição |
|---------------|------|------------|-----------|
| US31 | Criar pagina de produto | Alto | Como seller, eu quero criar páginas com os meus produtos para os vender ou alugar. |
| US32 | Modificar pagina do produto | Médio | Como seller, eu quero alterar a página de produto caso eu queira fazer alguma alteração. |
| US33 | Atualizar estado do pedido | Médio | Como seller, eu quero atualizar o estado do pedido de forma a ter o client sempre a par do processo. |
| US34 | Contactar cliente | Médio | Como seller, eu quero contactar o client caso haja algum assunto para ser tratado. |
| US35 | Dar review de clientes | Baixo | Como seller, eu quero avaliar o client dependendo de como correu a transação. |
<figcaption align = "center"><b>Tabela 5 - User Stories do Seller</b></figcaption>

### 2.5. Support
| Identificação |          Nome | Prioridade | Descrição |
|------------|----------------------|----------|---------------|
| US41       | contactar Client | Alto     | Como Support, quero contactar Client para responder a alguma questão colocada ou fornecer alguma informação. |
| US42       | contactar Seller   | Alto     | Como Support, quero contactar Seller para responder a alguma questão colocada ou fornecer alguma informação |
| US43       | contactar Admin      | Alto     | Como Support, quero contactar Admin para responder a alguma questão colocada ou fornecer alguma informação |
| US44       | modificar FAQ        | Médio | Como Support, quero modificar ou adicionar alguma pergunta na pagina FAQ para atualizar/alterar esta.  |
<figcaption align = "center"><b>Tabela 6 - User Stories do Support</b></figcaption>

### 2.6. Admin
| Identificação |          Nome | Prioridade | Descrição |
|------------|----------------------|----------|---------------|
| US51       | Ver página de administração | Alto   | Como Admin quero acessar a página de administração para ter acesso a ferramentas de administração |
| US52       | Banir   | Alto     | Como Admin, quero banir uma conta fraudulenta ou de comportamento impróprio para que esta encerre atividade. |
| US53       | Suspender      | Alto     | Como Admin, quero suspender uma conta fraudulenta ou de comportamento impróprio para suspender atividade temporáriamente como aviso.  |
| US54       | Apagar pagina   | Alto     | Como Admin, quero apagar uma página para que users não tenham mais acesso a ela.  |
| US55       | Apagar reviews   | Alto     | Como Admin, quero apagar uma review para que users não tenham mais acesso a ela. |
| US56       | Ver candidaturas a seller   | Alto     | Como Admin, quero visualizar as candidaturas de users a sellers para, se aceite, promover user a seller. |
| US57       | Aceitar candidatura a seller   | Alto     | Como Admin, quero aceitar uma candidatura para promover um user a seller. |
| US58       | Rejeitar candidatura a seller   | Alto     | Como Admin, quero rejeitar uma candidatura para que o user não se torne seller. |
| US59       | Modificar páginas        | Baixo      | Como Admin, quero modificar algum aspeto de uma página para alterar a sua apresentação. |
<figcaption align = "center"><b>Tabela 7 - User Stories do Admin</b></figcaption>

### 3. Supplementary Requirements 
Neste secção cobrimos algumas regras e requisitos técnicos necessárias ao funcionamento do Projeto.

### 3.1. Business rules 
| Identificação | Nome | Descrição |
| ------------- | ---- | --------- |
| BR01 | Aluguer | A data de retorno deve ser posterior à data inicial do aluguer. |
| BR02 | Tipos de Embarcação | Os tipos de embarcações disponíveis são: ‘mota de água’, ‘canoa’, ‘barco insuflável’, ‘pequeno iate’, ‘médio iate’, ‘grande iate’, ‘cruzeiro’. |
| BR03 | Apagar conta User | Quando um User apaga a sua conta na plataforma, os dados pessoais serão eliminados,as reviews feitas por ele mantêm-se na plataforma sem estarem associadas a ninguém, as reviews direcionadas a ele são eliminadas e os registos das suas compras/alugueres são mantidos na sua integra. |
| BR04 | Apagar conta Seller | Quando um Seller apaga a sua conta na plataforma, os dados pessoais e páginas de produto serão eliminados, as reviews feitas por ele mantêm-se na plataforma sem estarem associadas a ninguém, as reviews direcionadas a ele são eliminadas e os registos das suas compras/alugueres são mantidos na sua integra. |
| BR05 | Incumprimentos dos termos | Caso um User ou Seller utilize a plataforma em não conformidade com os termos de utilização estes deverão ser banidos da plataforma. |
| BR06 | Indisponibilidade de produto | Quando o stock de determinado produto esgota, esse mesmo produto é listado como indisponível.|

<figcaption align = "center"><b>Tabela 8 - Business rules</b></figcaption>

### 3.2. Technical requirements
| Identificação | Nome | Descrição |
| ------------- | ---- | --------- |
| **TR01**| **Disponibilidade**| **A plataforma deverá estar disponível o máximo de tempo possível por dia para que users residentes em zonas de diferentes fusos horários tenham igual oportunidade de acesso e utilização.**|
| TR02 | Acessibilidade | A plataforma deve garantir que qualquer pessoa, independentemente das suas limitações, seja capaz de utilizar a app. |
| TR03 | Usabilidade | A plataforma deverá ser o mais simples e intuitivo de usar. |
| **TR04** | **Performance**| **A plataforma deverá o mais responsiva possível de modo a manter o cliente cativado.** |
| TR05 | Web App | A plataforma deverá ser implementada como uma aplicação web de páginas dinâmicas. É imperativo que esta seja acessível através de software comum sem que haja necessidade de instalação de software adicional especifico. |
| TR06 | Portabilidade | A plataforma deve ser acessível a partir de sistemas diferentes (Windows, Linux, Mac OS, etc.) |
| TR07 | Base de Dados | O PostgreSQL database management tem de ser usado com a versão 11 ou superior. |
| **TR08** | **Segurança** | **A plataforma deve garantir que informação privada (dados pessoais, dados de pagamento, etc.) não são divulgados a pessoas não autorizadas de modo a garantir a privacidade dos nosso utilizadores.** |
| TR09 | Robustez | A plataforma deverá estar preparada para continuar em funcionamento ainda quando erros ocorrem. |
| TR10 | Escalabilidade | A plataforma deverá estar preparada para suportar um incremento de utilizadores e suas ações. |
| TR11 | Ética | A plataforma deverá respeitar os princípios éticos em desenvolvimento de software. |
<figcaption align = "center"><b>Tabela 9 - Technical requirements</b></figcaption>
 

### 3.3. Restrictions
| Identificação | Nome | Descrição |
| ------------- | ---- | --------- |
| C01	| Shopping Cart Timer | O sistema deve garantir que nenhum produto fica bloqueado por ter sido adicionado num carrinho de compras e depois esquecido, isto é, após determinado tempo um carrinho de compras deverá ser esvaziado e os stocks repostos. |
| C02	| User Login Timer | O sistema deve garantir que as sessões de cada user são encerradas após certo tempo de inatividade. |
<figcaption align = "center"><b>Tabela 10 - Restrictions</b></figcaption>

---

## A3: Information Architecture 
Neste secção apresentamos algumas informações sobre a organização e aspeto visual do Projeto DreamSailor.  

### 1. Sitemap 
O Projeto vais estar organizado em 4 tipos de paginas, paginas de produto para pesquisar e aceder a informações sobre os produtos que estão a ser vendidos, as paginas de Informação servem para fornecer informação sobre o site, as paginas de Utilizar vão servir para gerir informação sobre as contas dos utilizadores, e as paginas de administrador servem para gerir o site.

<figure>
![sitemap_v3](uploads/c535efa30621f8558379d4846789aff3/sitemap_v3.png)
<figcaption align = "center"><b>Fig.1 - Sitemap</b></figcaption>
</figure>

### 2. Wireframes 
Como wireframes apresentamos a pagina de Home, pagina do Produto, e pagina de Perfil de Utilizador.

### U01: Home
<figure>
<img src="uploads/18a2d39e8277e41c62a85a883b21537b/WireframeHomePage_v2.drawio-01.png" alt="Home" style="width:100%">
<figcaption align = "center"><b>Fig.2 - Home</b></figcaption>
</figure>

### UI06: Pagina do Produto
<figure>
<img src="uploads/83630f5c780d9aeb98d1cb510428c6cd/image.png" alt="Pagina do Produto" style="width:100%">
<figcaption align = "center"><b>Fig.3 - Pagina do Produto</b></figcaption>
</figure>

### UI14: Perfil de Utilizador
<figure>
<img src="uploads/cea27ed775319d5de18065cc4c71acc5/image.png" alt="Perfil de Utilizador" style="width:100%">
<figcaption align = "center"><b>Fig.4 - Perfil de Utilizador</b></figcaption>
</figure>
---

## Revision history 
Changes made to the first submission:

1. Mudar as setas do UML para setas abertas.
2. Correção da linguagem nas US.
3. Adicionar o método de contacto ao suporte.
4. Justificar os requisitos técnicos.
5. Alterações ao design das wireframes.

---

GROUP2182, 08/11/2021

* Eduardo Amaral, up201805189@up.pt (Editor)
* João Rocha, up201805199@up.pt
* João Gonçalves, up201805137@up.pt
* Nuno Castro, up202003324@up.pt 