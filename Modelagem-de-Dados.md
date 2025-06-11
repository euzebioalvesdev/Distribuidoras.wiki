# Modelagem de Dados

Abaixo estão descritas as principais entidades do sistema, seus atributos e relacionamentos. Essa modelagem pode evoluir com o tempo conforme novas funcionalidades forem implementadas.

---

## 1. Cliente

| Campo             | Tipo         | Descrição                                  |
|-------------------|--------------|--------------------------------------------|
| id                | int          | Identificador único                        |
| nome              | string       | Nome completo ou razão social              |
| cpf_cnpj          | string       | Documento fiscal do cliente                |
| telefone          | string       | Telefone de contato                        |
| email             | string       | E-mail do cliente                          |
| endereco          | string       | Endereço completo                          |
| tipo              | enum         | `pessoa_fisica` ou `pessoa_juridica`       |
| criado_em         | datetime     | Data de cadastro                           |

---

## 2. Produto

| Campo             | Tipo         | Descrição                                  |
|-------------------|--------------|--------------------------------------------|
| id                | int          | Identificador único                        |
| nome              | string       | Nome do produto                            |
| categoria         | string       | Ex: bebida, embalagem, brinde              |
| unidade           | string       | Ex: unidade, litro, caixa                  |
| preco_venda       | decimal      | Preço unitário de venda                    |
| preco_custo       | decimal      | Preço de custo                             |
| estoque_atual     | int          | Quantidade em estoque                      |
| estoque_minimo    | int          | Quantidade mínima para alerta              |
| criado_em         | datetime     | Data de cadastro                           |

---

## 3. Venda

| Campo             | Tipo         | Descrição                                  |
|-------------------|--------------|--------------------------------------------|
| id                | int          | Identificador único                        |
| cliente_id        | int (FK)     | Referência ao cliente                      |
| data_venda        | datetime     | Data da venda                              |
| total             | decimal      | Valor total da venda                       |
| forma_pagamento   | string       | Ex: dinheiro, cartão, boleto, Pix          |
| status_pagamento  | string       | Ex: pendente, pago, cancelado              |

### Itens da Venda (relacionamento 1:N)

| Campo             | Tipo         | Descrição                                  |
|-------------------|--------------|--------------------------------------------|
| id                | int          | Identificador do item                      |
| venda_id          | int (FK)     | Referência à venda                         |
| produto_id        | int (FK)     | Produto vendido                            |
| quantidade        | int          | Quantidade vendida                         |
| preco_unitario    | decimal      | Preço do produto na venda                  |

---

## 4. Conta a Receber / Conta a Pagar

| Campo             | Tipo         | Descrição                                  |
|-------------------|--------------|--------------------------------------------|
| id                | int          | Identificador único                        |
| tipo              | enum         | `receber` ou `pagar`                       |
| descricao         | string       | Ex: “Venda #123”, “Compra de garrafas”     |
| valor             | decimal      | Valor total da conta                       |
| data_vencimento   | date         | Data limite para pagamento/recebimento     |
| data_pagamento    | date         | Data em que foi pago/recebido (se aplicável) |
| status            | string       | `pendente`, `pago`, `vencido`              |

---

## 5. Usuário

| Campo             | Tipo         | Descrição                                  |
|-------------------|--------------|--------------------------------------------|
| id                | int          | Identificador único                        |
| nome              | string       | Nome do usuário                            |
| email             | string       | E-mail usado para login                    |
| senha_hash        | string       | Senha criptografada                        |
| perfil            | enum         | `admin`, `operador`, `financeiro`          |
| ativo             | boolean      | Indica se o usuário está ativo             |

---

## 6. Movimentação de Estoque

| Campo             | Tipo         | Descrição                                  |
|-------------------|--------------|--------------------------------------------|
| id                | int          | Identificador único                        |
| produto_id        | int (FK)     | Produto movimentado                        |
| tipo              | enum         | `entrada` ou `saida`                       |
| quantidade        | int          | Quantidade movimentada                     |
| motivo            | string       | Ex: “Venda”, “Compra”, “Ajuste manual”     |
| data              | datetime     | Data da movimentação                       |
| usuario_id        | int (FK)     | Usuário que realizou a movimentação        |

---

> Essa estrutura pode ser expandida com tabelas auxiliares como `fornecedores`, `formas_pagamento`, `categorias`, entre outras, conforme a evolução do sistema.
