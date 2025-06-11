# Endpoints da API

Esta página lista os principais endpoints REST disponíveis no sistema da distribuidora de bebidas. A maioria das rotas requer autenticação via token JWT.

---

## Autenticação

### POST /auth/login

Autentica o usuário e retorna um token JWT.

**Body (JSON):**

{
"email": "usuario@exemplo.com",
"senha": "123456"
}

javascript
Copiar
Editar

**Resposta (JSON):**

{
"access_token": "jwt.token.aqui",
"token_type": "bearer"
}

yaml
Copiar
Editar

---

## Usuários

- **POST /usuarios/** – Cria um novo usuário (acesso restrito ao perfil admin)
- **GET /usuarios/** – Lista todos os usuários
- **GET /usuarios/{id}** – Consulta um usuário por ID
- **PUT /usuarios/{id}** – Atualiza dados de um usuário
- **DELETE /usuarios/{id}** – Remove um usuário

---

## Clientes

- **POST /clientes/** – Cadastra um novo cliente
- **GET /clientes/** – Lista todos os clientes
- **GET /clientes/{id}** – Consulta um cliente por ID
- **PUT /clientes/{id}** – Atualiza os dados do cliente
- **DELETE /clientes/{id}** – Exclui um cliente

---

## Produtos

- **POST /produtos/** – Cadastra um novo produto
- **GET /produtos/** – Lista todos os produtos
- **GET /produtos/{id}** – Consulta um produto por ID
- **PUT /produtos/{id}** – Atualiza um produto
- **DELETE /produtos/{id}** – Remove um produto

---

## Vendas

- **POST /vendas/** – Registra uma nova venda
- **GET /vendas/** – Lista todas as vendas
- **GET /vendas/{id}** – Consulta uma venda por ID

---

## Contas a Pagar e a Receber

- **GET /contas/receber** – Lista contas a receber
- **GET /contas/pagar** – Lista contas a pagar
- **POST /contas/** – Cria uma nova conta a pagar ou receber
- **PUT /contas/{id}** – Atualiza status da conta (ex: marcar como paga)

---

## Relatórios (em desenvolvimento)

Os seguintes endpoints estão previstos:

- **GET /relatorios/vendas** – Vendas por período e cliente
- **GET /relatorios/estoque** – Estoque atual e movimentações
- **GET /relatorios/caixa** – Fluxo de caixa por período

---

## Observações

- Todas as rotas retornam dados no formato **JSON**
- Para endpoints protegidos, enviar o cabeçalho:

Authorization: Bearer <seu_token_jwt>

yaml
Copiar
Editar

---

Esta documentação será atualizada conforme novos endpoints forem implementados.
