# EBD: Database Specification Component

O projeto DreamSailor surge com intuito de proporcionar a oportunidade a negócios novos, ou já existentes de se expandirem no mundo digital através uma plataforma online e intuitiva para venda e aluguer de embarcações.

## A4: Conceptual Data Model

Esta secção contem a identificação e descrição das entidades e relacionamentos presentes no projeto DreamSailor.

### 1. Class diagram

<figure>
![UML_v3](uploads/1603d9139e2f1c592eb2da55d623df4b/UML_v3.png)
<figcaption align = "center"><b>Fig.1 - Diagrama de classes</b></figcaption>
</figure>

### 2. Additional Business Rules


* BR01. Um user não pode arrendar um produto a si próprio.

* BR02. Um produto só pode ser arrendado pelo seu proprietário.

* BR03. Um produto só pode ser arrendado a um usuário de cada vez.

* BR04. Um Client só pode dar review a seller ao qual comprou ou alugou produtos.

* BR05. Um Seller só pode dar review a um Client que comprou ou alugou um produto seu.

* BR06. Um User pode candidatar-se a Seller.

---

## A5: Relational Schema, validation and schema refinement

Este artefacto contem o modelo relacional obtido depois de mapeado o modelo conceptual apresentado anteriormente.

### 1. Relational Schema

| Relation reference | Relation Compact Notation |
|--------------------|---------------------------|
| R01 | user(<ins>id</ins>, name **NN**, email **UK** **NN**, birthDate **NN**, password **NN**, banned **NN**, accType **NN CK** accType IN ACC_TYPE **DF** User, img, phone **NN** **UK** |
| R02 | product(<ins>id</ins>, seller -> user, category -> category, name **NN**, description **NN**, active **DF** false, price **CK** price > 0, pricePerDay **CK** > 0) |
| R03 | review(<ins>id</ins>, order -> order, to -> user, from -> user, rating **NN** **CK** rating> 0 AND rating< = 5, comment, date **NN DF** Now) |
| R04 | order(<ins>id</ins>, product -> product, client -> user, status **NN CK** status IN ORDER_STATUS, type **NN CK** type IN ORDER_TYPE, start , end **CK** end > start, total_price **NN CK** total_price > 0) |
| R05 | address(<ins>user</ins> -> user, address **NN**, city **NN**, country **NN**, zipcode **NN**) |
| R06 | category(<ins>product_id</ins>, <ins>name</ins> **UK NN**) |
| R07 | message(<ins>id</ins>, type **NN CK** type IN MESSAGE_TYPE, associated_order -> order, associated_ticket -> ticket, message **NN**, date **NN DF** Now) |
| R08 | wishlist(<ins>user</ins> -> user, <ins>product</ins> -> product) |
| R09 | ticket(<ins>id</ins>, user -> user, support -> support, title **NN**) |

Legend:
* UK = UNIQUE KEY
* NN = NOT NULL
* DF = DEFAULT
* CK = CHECK

### 2. Domains

| Domain Name | Domain Specification |
|-------------|----------------------|
| ORDER_STATUS | ENUM('In_Negotiation', 'Transaction_Completed', 'Transaction_Failed') |
| MESSAGE_TYPE | ENUM('Ticket', 'Order') |
| ORDER_TYPE | ENUM('Loan', 'Purchase') |
| ACC_TYPE | ENUM ('User', 'Client', 'Seller', 'Admin', 'Support') |

### 3. Schema validation
| **TABLE R01** | User |
|---------------|------|
| **Keys** | { id }, { email } |
| **Functional Dependencies:** |  |
| FD0101 | id → {name, email, birthDate, password, banned, accType, img, phone} |
| FD0102 | email → {id, name, birthDate, password, banned, accType, img, phone} |
| **NORMAL FORM** | BCNF |

| **TABLE R02** | Product |
|---------------|------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0201 | id → {seller, category , name, description, active, price , pricePerDay} |
| **NORMAL FORM** | BCNF |

| **TABLE R03** | Review |
|---------------|------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0301 | id → {order, to, from, rating, comment, date} |
| **NORMAL FORM** | BCNF |

| **TABLE R04** | Order |
|---------------|-------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0401 | id → {status, product, client, type, start, end, total_price} |
| **NORMAL FORM** | BCNF |

| **TABLE R05** | Address |
|---------------|------|
| **Keys** | {user} |
| **Functional Dependencies:** |  |
| FD0701 | user → {address, city, country, zipcode} |
| **NORMAL FORM** | BCNF |

| **TABLE R06** | Category |
|---------------|------|
| **Keys** | {product_id, name} |
| **Functional Dependencies:** |  |
| **NORMAL FORM** | BCNF |

| **TABLE R07** | Message |
|---------------|------|
| **Keys** | {id} |
| **Functional Dependencies:** |  |
| FD0901 | id → {type, associated_order, associated_ticket, message, date} |
| **NORMAL FORM** | BCNF |

| **TABLE R08** | Whishlist |
|---------------|------|
| **Keys** | { user, product } |
| **Functional Dependencies:** |  |
| **NORMAL FORM** | BCNF |

| **TABLE R09** | Ticket |
|---------------|------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1301 | id → {user, support, title} |
| **NORMAL FORM** | BCNF |

Todos as relações estão no esquema BCNF e como o modelo relacional também esta neste esquema, não e necessário fazer normalização.

### 4. SQL Code
[Link para o codigo SQL](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2182/-/tree/main/sql)

<figure>
![c1](uploads/98811eed19f7ed27b7386e62e4cb1b0c/image.png)
</figure>
<figure>
![c2](uploads/c00282f89ed58925b48e560fd1f1451c/image.png)
</figure>
<figure>
![c3](uploads/144ec19508263d329f86260e585a4653/image.png)
</figure>

---

## A6: Indexes, triggers, transactions and database population

Esta secção apresenta os conteúdos da base de dados.

### 1. Database Workload

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
|------------------------|-------------------|------------------------|----------------------|
| R01 | Users | 1 k | 1 / dia |
| R02 | Product | 100 | 1 / semana |
| R03 | Order | 100 | 1 / semana |
| R04 | Review | 100 | 1 / semana |
| R05 | Addresses | 1 k | 1 / dia |
| R06 | Category | 10 | 1 / mês |
| R07 | Ticket | 10 | 1 / semana |
| R08 | Message | 10 k | 100 / dia |
| R09 | Wishlist | 1 k | 10 / dia |

### 2. Proposed Indices

#### 2.1. Performance Indices

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | Message |
| **Attribute** | associated_order |
| **Type** | B-Tree|
| **Cardinality** | Baixa |
| **Clustering** | Sim |
| **Justification** | Como os nossos utilizadores podem ter a necessidade de trocar um elevado número de mensagens com os vendedores para chegar a um acordo, encontrar a order associada a esta troca de mensagem deve ter uma alta prioridade. |
| **SQL code** | ![Screenshot_from_2021-12-08_16-47-40](uploads/727896c49a51987be632d1bcf6c12fd9/Screenshot_from_2021-12-08_16-47-40.png) |

| **Index** | IDX02 |
|-----------|-------|
| **Relation** | Category |
| **Attribute** | name |
| **Type** | Hash |
| **Cardinality** | Baixa |
| **Clustering** | Não |
| **Justification** | Como os produtos podem ser pesquisados por categoria, é importante poder encontrar produtos que pertencem a uma com rapidez. |
| **SQL code** | ![Screenshot_from_2021-12-08_16-47-52](uploads/0220621feb4a136fb7fac3e601765f46/Screenshot_from_2021-12-08_16-47-52.png) |

| **Index** | IDX03 |
|-----------|-------|
| **Relation** | Product |
| **Attribute** | productname |
| **Type** | Hash |
| **Cardinality** | Média |
| **Clustering** | Não |
| **Justification** | Os produtos podem ser pesquisados por quaisquer utilizadores incluindo guests. Este index serve para tornar este processo mais rápido e eficiente |
| **SQL code** | ![Screenshot_from_2021-12-08_16-48-01](uploads/1e6773bfaaf68959cac9255bde771fae/Screenshot_from_2021-12-08_16-48-01.png) |

### 3. Triggers

| **Trigger** | TRIGGER01 |
|-------------|-----------|
| **Description** | Quando um User apaga a sua conta na plataforma, as reviews feitas por ele mantêm-se na plataforma sem estarem associadas a ninguém |
| `SQL code` | ![Screenshot_from_2021-12-08_16-39-22](uploads/c6d0d229c5a985005c0b83ee1f6318ce/Screenshot_from_2021-12-08_16-39-22.png) |

| **Trigger** | TRIGGER02 |
|-------------|-----------|
| **Description** |  Quando um User apaga a sua conta na plataforma, as reviews direcionadas a ele são eliminadas |
| `SQL code` | ![Screenshot_from_2021-12-08_16-39-12](uploads/38b5005cc6f2d4cd80ea64e34fbdaec1/Screenshot_from_2021-12-08_16-39-12.png) |

| **Trigger** | TRIGGER03 |
|-------------|-----------|
| **Description** | Quando um Seller apaga a sua conta na plataforma, páginas de produto serão eliminados |
| `SQL code` | ![Screenshot_from_2021-12-08_16-39-12](uploads/0df56aa2ffd4cde54eaa3a11c49bec3b/Screenshot_from_2021-12-08_16-39-12.png) |

| **Trigger** | TRIGGER04 |
|-------------|-----------|
| **Description** | Um user não pode arrendar um produto a si próprio |
| `SQL code` | ![Screenshot_from_2021-12-08_16-39-01](uploads/4de6c8dca9bc9aff184b8212a5bd57b3/Screenshot_from_2021-12-08_16-39-01.png) |

| **Trigger** | TRIGGER05 |
|-------------|-----------|
| **Description** | Um Client só pode dar review a um seller ao qual comprou ou alugou produtos |
| `SQL code` | ![Screenshot_from_2021-12-08_16-38-46](uploads/b26448bd82869e19db858a9a4c816bbb/Screenshot_from_2021-12-08_16-38-46.png) |

| **Trigger** | TRIGGER06 |
|-------------|-----------|
| **Description** | Um Seller só pode dar review a um Client que comprou ou alugou um produto seu |
| `SQL code` | ![Screenshot_from_2021-12-08_16-38-46](uploads/71eb5881e42b738f1e0728b8f0f0b40b/Screenshot_from_2021-12-08_16-38-46.png) |

| **Trigger** | TRIGGER07 |
|-------------|-----------|
| **Description** | Quando um produto é comprado fica marcado como inativo |
| `SQL code` | ![Screenshot_from_2021-12-08_16-38-35](uploads/80de845acac652e40b7e001375b10bbd/Screenshot_from_2021-12-08_16-38-35.png) |

| **Trigger** | TRIGGER08 |
|-------------|-----------|
| **Description** | Um produto que seja apagado é removido das wishlists dos users |
| `SQL code` | ![Screenshot_from_2021-12-08_16-38-25](uploads/f314600551e149f92cf7289fe6db1323/Screenshot_from_2021-12-08_16-38-25.png) |

| **Trigger** | TRIGGER09 |
|-------------|-----------|
| **Description** | Quando um produto é removido, a order na qual está associado passa a ter associado um produto NULL |
| `SQL code` | ![Screenshot_from_2021-12-08_16-38-13](uploads/87953d2ecd61cff0e4afbdc726afaf2e/Screenshot_from_2021-12-08_16-38-13.png) |

| **Trigger** | TRIGGER10 |
|-------------|-----------|
| **Description** | Só uma Conta do tipo Seller pode vender produtos |
| `SQL code` | ![Screenshot_from_2021-12-08_16-38-01](uploads/bf24eef1691bcc34cd631d59ae3e9bf8/Screenshot_from_2021-12-08_16-38-01.png) |


### 4. Transactions

Devido à natureza isolada da nossa base de dados não foi necessária criar nenhuma transação, visto que todas as modificações a esta são efetuadas individualmente.

## Annex A. SQL Code

### A.1. Database schema
![image](uploads/21fb9868a0b0eba2d06c42f8b9b38115/image.png)
![image](uploads/c9760914e194268e02f61cb5140fc7b3/image.png)
![image](uploads/ffd42f3b6e18a2a6c3dcb24c3d75c553/image.png)
![image](uploads/e5ee4f9139e77f20df1e69071bbb6d16/image.png)
![image](uploads/c4ba3dc38a71370c06960307f7c4b44c/image.png)
![image](uploads/db4d879ba779b79c148a7d6a27e2c048/image.png)

### A.2. Database population
![image](uploads/9d69c84054de07b2c31e2c024694d2fe/image.png)
![image](uploads/b68e2abce3f7a397d88613f337667b12/image.png)
---

## Revision history

Changes made to the first submission:

---

GROUP2182, 30/11/2021

* Eduardo Amaral, [up201805189@up.pt](mailto:up201805189@up.pt)
* João Rocha, [up201805199@up.pt](mailto:up201805199@up.pt) (Editor)
* João Gonçalves, [up201805137@up.pt](mailto:up201805137@up.pt)
* Nuno Castro, [up202003324@up.pt](mailto:up202003324@up.pt)