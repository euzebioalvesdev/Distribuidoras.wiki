# Endpoints da API

Abaixo estão descritos os principais endpoints disponíveis na API do sistema. Todos os endpoints protegidos requerem autenticação via token JWT.

---

## 🔐 Autenticação

### `POST /auth/login`

Autentica o usuário e retorna o token JWT.

**Body (JSON):**
```json
{
  "email": "usuario@exemplo.com",
  "senha": "123456"
}
Response:

json
Copiar
Editar
{
  "access_token": "jwt.token.aqui",
  "token_type": "bearer"
}
👥 Usuários
POST /usuarios/
Cria um novo usuário (apenas admin pode acessar).

GET /usuarios/
Lista todos os usuários cadastrados.

GET /usuarios/{id}
Consulta um usuário pelo ID.

PUT /usuarios/{id}
Atualiza dados de um usuário.

DELETE /usuarios/{id}
Remove um usuário.

🧾 Clientes
POST /clientes/
Cadastra um novo cliente.

GET /clientes/
Lista todos os clientes.

GET /clientes/{id}
Consulta um cliente pelo ID.

PUT /clientes/{id}
Atualiza dados do cliente.

DELETE /clientes/{id}
Exclui o cliente.

📦 Produtos
POST /produtos/
Cadastra um novo produto.

GET /produtos/
Lista todos os produtos.

GET /produtos/{id}
Consulta um produto pelo ID.

PUT /produtos/{id}
Atualiza um produto.

DELETE /produtos/{id}
Remove um produto.

🛒 Vendas
POST /vendas/
Registra uma nova venda.

GET /vendas/
Lista todas as vendas registradas.

GET /vendas/{id}
Consulta uma venda pelo ID.

💸 Contas a Pagar e a Receber
GET /contas/receber
Lista contas a receber.

GET /contas/pagar
Lista contas a pagar.

POST /contas/
Cria uma conta a pagar ou receber.

PUT /contas/{id}
Atualiza o status de uma conta (ex: marcar como paga).

📊 Relatórios (previstos)
Os endpoints de relatórios ainda estão em desenvolvimento, mas incluirão:

GET /relatorios/vendas

GET /relatorios/estoque

GET /relatorios/caixa

⚙️ Observações
Todos os endpoints seguem o padrão REST.

As respostas são no formato JSON.

Autenticação JWT deve ser enviada no header:
Authorization: Bearer <seu_token>

Esta documentação será atualizada conforme novos endpoints forem publicados na API.