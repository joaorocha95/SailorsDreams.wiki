# PA: Product and Presentation

O projeto DreamSailor surge com intuito de proporcionar a oportunidade a negócios novos, ou já existentes de se expandirem no mundo digital através uma plataforma online e intuitiva para venda e aluguer de embarcações.

## A9: Product

O produto desenvolvido funciona como uma plataforma online onde vendedores podem exibir as suas diversas embarcações de luxo. Os utilizadores podem visualizar estas embarcações, e começar o processo de compra ou aluguer no site.

### 1. Installation
[Source Code](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2182/-/tree/main/Source%20Code)

* docker-compose up

* php artisan db:seed 

* docker run -it -p 8000:80 --name=lbaw2182 -e DB_DATABASE="lbaw2182" -e DB_SCHEMA="lbaw2182" -e DB_USERNAME="lbaw2182" -e DB_PASSWORD="kJpUCZXS" git.fe.up.pt:5050/lbaw/lbaw2122/lbaw2182

### 2. Usage

http://lbaw2182.lbaw.fe.up.pt

#### 2.1. Administration Credentials

[Administration URL](http://lbaw2182.lbaw.fe.up.pt/user/11)

| Username | Password |
|----------|----------|
| admin@admin.com | user123|

#### 2.2. User Credentials
| Type | Username | Password |
|------|----------|----------|
| user account | user@user.com | user123 |
| seller account | seller@seller.com | user123|

### 3. Application Help

### 4. Input Validation

Do lado do cliente, os dados de input dos forms são validados, restringindo o seu input a valores desejados. Como exemplo temos a classificação nas reviews.

```html
<div class="form-group row">
      <label for="rating" class="col-sm-2 col-form-label">Score(1-5)*:</label>
      <div class="col-sm-10"></div>
      <input class="form-control-plaintext smaller" id="rating" type="int" name="rating" value="{{ old('rating') }}" pattern="/^[1-5]$/" required autofocus>
</div>
```


Do lado do servidor os dados recebidos são comparados com os ja existentes na base de dados, para garantir que não existe sobreposição destes.

```php
protected function validator(array $data)
    {
        return Validator::make($data, [
            'username' => 'required|string|max:255',
            'email' => 'required|string|email|max:255|unique:users',
            'password' => 'required|string|min:6|confirmed',
            'birthdate' => '',
            'phone' => ''
        ]);
    }
```

### 5. Check Accessibility and Usability

[Accessibility: 18/18](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2182/-/blob/main/pa%20files/Checklist_de_Acessibilidade_-_SAPO_UX.pdf)

[Usability:21/28](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2182/-/blob/main/pa%20files/Checklist_de_Usabilidade_-_SAPO_UX.pdf)

### 6. HTML & CSS Validation

### 7. Revisions to the Project

Adicionamos uma nova tabela SQL, application, para os pedidos dos utilizadores se tornarem sellers, adicionamos um campo Seller as orders e adicionamos uma nova tabela para guardar o nome das categorias.

### 8. Implementation Details

#### 8.1. Libraries Used

No nosso trabalho utilizamos:
* Bootstrap: Uma toolkit open source para desenvolver em HTML, CSS, and JS.
* Laravel: Uma Framework PHP.

#### 8.2 User Stories

| Identificação | Nome    | Prioridade | Team Members | State |
| ------------- | ----    | ---------- | --------- |--------- |
| US01 | Ir para Homepage | Alto | **João Gonçalves**, Eduardo Amaral | 100% |
| US07 | Registo | Alto | **João Rocha**, Eduardo Amaral | 100% |
| US08 | Login | Alto | **Eduardo Amaral**, João Rocha | 100% |
| US17 | Logout | Alto | **João Gonçalves**, João Rocha | 100% |
| US09 | Aceder à página "Sobre nós" | Baixo | **João Gonçalves**, Nuno Castro | 100% |
| US03 | Selecionar produto | Alto | **Nuno Castro**, João Gonçalves | 100% |
| US02 | Pesquisar | Alto | **Eduardo Amaral**, Nuno Castro| 100% |
| US11 | Ir para página de perfil | Alto | **João Gonçalves**, João Rocha | 100% |
| US13 | Comprar/alugar produto | Alto | **Nuno Castro**, Eduardo Amaral | 100% |
| US31 | Criar pagina de produto | Alto | **João Rocha**, Nuno Castro | 100% |
| US21 | Verificar estado do pedido | Alto | **João Rocha**, Eduardo Amaral | 100% |
| US110 | Editar página de perfil | Baixo | **João Gonçalves** | 100% |
| US32 | Modificar pagina do produto | Médio | **Nuno Castro** | 100% |
| US33 | Atualizar estado do pedido | Médio | **Eduardo Amaral** | 100% |
| US14 | Contactar vendedor | Alto | **João Rocha**, João Gonçalves | 100% |
| US34 | Contactar cliente | Médio | **João Rocha**, João Gonçalves | 100% |
| US22 | Fazer review | Baixo | **Eduardo Amaral**, João Rocha | 100% |
| US04 | Consultar reviews | Alto | **João Rocha**, Eduardo Amaral | 100% |
| US24 | Ver própria review | Baixo | **João Rocha**, Eduardo Amaral | 100% |
| US16 | Tornar-me vendedor | Alto | **Eduardo Amaral** | 100% |
| US56 | Ver candidaturas a seller   | Alto     | **Nuno Castro** | 100%  |
| US57 | Aceitar candidatura a seller   | Alto     | **Eduardo Amaral** | 100%  |
| US58 | Rejeitar candidatura a seller   | Alto     | **Eduardo Amaral** | 100%  |
| US51 | Ver página de administração | Alto   | **Nuno Castro**  | 100% |
| US52 | Banir   | Alto     | **Nuno Castro** | 100% |
| US54 | Apagar pagina   | Alto     | **Nuno Castro** | 100% |
| US59 | Modificar páginas        | Baixo      | **João Gonçalves**, João Rocha | 100% |
| US18 | Apagar conta | Alto | **João Gonçalves**, Eduardo Amaral | 100% |

---

## A10: Presentation

Este artefacto lida com a apresentação efetuado pelo grupo.

### 1. Product presentation

O propósito deste projeto foi desenvolver um Marketplace online, de embarcações, chamado "Sailor's Dream". De forma a poder trazer experiências únicas aos nossos clientes, para além da possibilidade de comprar e vender, os utilizadores podem alugar os barcos, por tempo limitado para que possam passar alguns dias incríveis de descanso.

O Projeto "Sailor's Dream" permite aos utilizadores pesquisarem produtos navegando a página de categorias ou diretamente utilizando a barra de pesquisa. Na página de produto o utilizador pode verificar um número pequeno de reviews do vendedor do produto ou, caso o desejar, pode ir para uma página com um maior volume de reviews. Depois de iniciar a compra o comprador entra em contacto direto com o vendedor, para poder agendar a transação. Após a transação o vendedor pode mudar o estado da encomenda para completo. O vendedor pode editar e adicionar novos produtos. O admin tem também a capacidade de editar produtos bem como os apagar, pode adicionar ou modificar categorias e banir utilizadores. 

URL to the product: http://lbaw2182.lbaw.fe.up.pt

### 2. Video presentation

[lbaw2182.mp4](https://drive.google.com/file/d/1dgvFvU1_4ljM6RaH-rr3mkhsXbtCsVxF/view?usp=sharing)


<figure>
![image](uploads/bad1e3b78bcf65089117d5e67558c4a5/image.png)
<figcaption align = "center"><b>Fig.1 - Home Page</b></figcaption>
</figure>

<figure>
![image](uploads/5edd712c237c9a86231f7644c9c47559/image.png)
<figcaption align = "center"><b>Fig.2 - Pagina de Produtos</b></figcaption>
</figure>

<figure>
![image](uploads/614c7b36d3b1910940068f48aca977c3/image.png)
<figcaption align = "center"><b>Fig.3 - Pagina de Perfil</b></figcaption>
</figure>

<figure>
![image](uploads/bd1ae9542c832f238f7a5c4e1628c83e/image.png)
<figcaption align = "center"><b>Fig.4 - Troca de mensagens</b></figcaption>
</figure>


---

## Revision history

Changes made to the first submission:

---

GROUP2182, 27/01/2022

* Eduardo Amaral, [up201805189@up.pt](mailto:up201805189@up.pt)
* João Rocha, [up201805199@up.pt](mailto:up201805199@up.pt)
* João Gonçalves, [up201805137@up.pt](mailto:up201805137@up.pt)
* Nuno Castro, [up202003324@up.pt](mailto:up202003324@up.pt) (Editor)