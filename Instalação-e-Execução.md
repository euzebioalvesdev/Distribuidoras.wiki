# Instalação e Execução

Esta página apresenta os passos necessários para clonar, configurar e executar o projeto localmente em ambiente de desenvolvimento.

---

## Pré-requisitos

Antes de iniciar, certifique-se de ter os seguintes itens instalados em sua máquina:

- Python 3.10 ou superior
- Git
- (Opcional) Virtualenv

---

## Clonando o repositório

Execute o seguinte comando no terminal:

git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
cd SEU-REPOSITORIO

yaml
Copiar
Editar

---

## Criando e ativando um ambiente virtual

**Linux/macOS:**

python3 -m venv venv
source venv/bin/activate

markdown
Copiar
Editar

**Windows (cmd):**

python -m venv venv
venv\Scripts\activate

yaml
Copiar
Editar

---

## Instalando as dependências

Após ativar o ambiente virtual, execute:

pip install -r requirements.txt

yaml
Copiar
Editar

---

## Executando o servidor

Para iniciar a aplicação em modo de desenvolvimento com reload automático:

uvicorn main:app --reload

yaml
Copiar
Editar

> Substitua `main:app` pelo caminho correto do seu arquivo principal, se estiver em outra pasta ou com outro nome.

---

## Acessando a API

Após iniciar o servidor, acesse no navegador:

http://127.0.0.1:8000

yaml
Copiar
Editar

A documentação interativa da API estará disponível em:

- Swagger UI: http://127.0.0.1:8000/docs
- Redoc: http://127.0.0.1:8000/redoc

---

## Variáveis de ambiente (.env)

O projeto pode utilizar um arquivo `.env` para configurar dados sensíveis. Exemplo:

DATABASE_URL=sqlite:///./app.db
SECRET_KEY=sua-chave-secreta

yaml
Copiar
Editar

---

## Estrutura recomendada do projeto

.
├── app/
│ ├── models/
│ ├── routes/
│ ├── services/
│ ├── core/
│ └── main.py
├── .env
├── requirements.txt
├── README.md
└── .gitignore

yaml
Copiar
Editar

---

Esta página será atualizada conforme o projeto evoluir.
