# Instalacao e Execucao

Esta página apresenta os passos necessários para clonar, configurar e executar o projeto localmente em ambiente de desenvolvimento.

---

## Pre-requisitos

Antes de iniciar, certifique-se de ter os seguintes itens instalados:

- Python 3.10 ou superior
- Git

---

## Clonando o repositório

Abra o terminal e execute:

git clone https://github.com/euzebioalvesdev/Distribuidoras.git
cd Distribuidoras

yaml
Copiar
Editar

---

## Criando o ambiente virtual

### Linux/macOS

python3 -m venv venv
source venv/bin/activate

shell
Copiar
Editar

### Windows

python -m venv venv
venv\Scripts\activate

yaml
Copiar
Editar

---

## Instalando as dependencias

Com o ambiente virtual ativado:

pip install -r requirements.txt

yaml
Copiar
Editar

---

## Executando o servidor

Execute o comando abaixo para iniciar o servidor em modo de desenvolvimento:

uvicorn main:app --reload

css
Copiar
Editar

A aplicação estará disponível em:

http://127.0.0.1:8000

yaml
Copiar
Editar

---

## Documentação da API

- Swagger: http://127.0.0.1:8000/docs  
- Redoc: http://127.0.0.1:8000/redoc

---

## Variaveis de ambiente (.env)

O sistema pode utilizar um arquivo `.env` na raiz do projeto com informações como:

DATABASE_URL=sqlite:///./app.db
SECRET_KEY=chave-secreta

yaml
Copiar
Editar

---

## Estrutura de pastas (sugestao)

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

Esta página será atualizada conforme novas instruções forem definidas.
