`# Controle de Acesso e Perfis

Esta página descreve como funciona o sistema de autenticação, autorização e controle de permissões no sistema da distribuidora de bebidas.

---

## Autenticação (Login)

O sistema utiliza autenticação via **token JWT (JSON Web Token)**.

### Endpoint de login:

POST /auth/login

shell
Copiar
Editar

### Body (exemplo):

{
"email": "usuario@exemplo.com",
"senha": "123456"
}

nginx
Copiar
Editar

Ao autenticar com sucesso, o sistema retorna um token JWT no formato:

{
"access_token": "jwt.token.aqui",
"token_type": "bearer"
}

yaml
Copiar
Editar

Este token deve ser enviado no cabeçalho de todas as requisições protegidas:

Authorization: Bearer <access_token>

yaml
Copiar
Editar

---

## Perfis de Usuário

O sistema define diferentes **perfis de acesso**, cada um com permissões específicas. A seguir, os perfis padrão:

### 1. admin

- Acesso total ao sistema
- Pode criar, editar e excluir usuários
- Pode acessar todas as áreas (vendas, financeiro, estoque, relatórios, etc.)
- Pode criar e gerenciar perfis e permissões

### 2. financeiro

- Acesso à área de contas a pagar e receber
- Acesso ao fluxo de caixa
- Visualização e geração de relatórios financeiros
- Sem acesso ao cadastro de usuários ou controle de estoque

### 3. operador

- Acesso ao módulo de vendas e movimentações de estoque
- Pode consultar produtos e clientes
- Sem acesso à área financeira, relatórios estratégicos ou gerenciamento de usuários

---

## Regras de Permissão

- Apenas usuários com perfil **admin** podem criar ou editar outros usuários
- Cada endpoint da API verifica se o token JWT contém o perfil necessário
- Em caso de acesso não autorizado, a API retorna:

403 Forbidden - Acesso não permitido para este perfil

yaml
Copiar
Editar

---

## Segurança

- Senhas são armazenadas de forma segura utilizando `bcrypt`
- Os tokens JWT possuem tempo de expiração configurável
- O sistema pode ser integrado com autenticação externa (LDAP, OAuth) em versões futuras

---

Esta página será atualizada conforme novos perfis ou regras forem implementadas.
`