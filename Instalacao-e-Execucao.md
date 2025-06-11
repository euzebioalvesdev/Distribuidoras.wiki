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

---

## Criando o ambiente virtual

### Linux/macOS

python3 -m venv venv
source venv/bin/activate

### Windows

python -m venv venv
venv\Scripts\activate

---

## Instalando as dependencias

Com o ambiente virtual ativado:

pip install -r requirements.txt

---

## Executando o servidor

Execute o comando abaixo para iniciar o servidor em modo de desenvolvimento:

uvicorn main:app --reload

A aplicação estará disponível em:

http://127.0.0.1:8000

---

## Documentação da API

- Swagger: http://127.0.0.1:8000/docs  
- Redoc: http://127.0.0.1:8000/redoc

---

## Variaveis de ambiente (.env)

O sistema pode utilizar um arquivo `.env` na raiz do projeto com informações como:

DATABASE_URL=sqlite:///./app.db
SECRET_KEY=chave-secreta

---

```## Estrutura de pastas (sugestao)```

```.```
```├── app/```
```│ ├── models/```
```│ ├── routes/```
```│ ├── services/```
```│ ├── core/```
```│ └── main.py```
```├── .env```
```├── requirements.txt```
```├── README.md```
```└── .gitignore```

---

Esta página será atualizada conforme novas instruções forem definidas.
