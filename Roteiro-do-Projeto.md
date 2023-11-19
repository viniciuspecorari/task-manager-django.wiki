# Introdução
Nessa Wiki apresento todo o roteiro de desenvolvimento de um projeto em Django com Python. Aqui terá todo o passo a passo e os comandos utilizados para a criação e estruturação e desenvolvimento do projeto. Confira o documento base: https://github.com/treinaweb/treinaweb-youtube-introducao-ao-django/blob/main/requirements.txt

# Estrutura
1. Ambiente Virtual:
> * **Criação**: `python -m venv .venv`
> * **Ativando**: `.\.venv\Scripts\activate`
> * **Desativar**: `.\.venv\Scripts\deactivate`

2. Instalando o Django:
> * **Instalação**: `pip install django`

3. Criando Estrutura:
> * **Criando projeto**: `django-admin startproject setup`
> * **Rodando**: `python manage.py runserver`

***

# Desenvolvimento
1. Criando uma App:
> * **Comando**: `python manage.py startapp todos`

2. Configurando uma página:
> * Dentro da pasta **todos** crie uma pasta chamada **templates** 
> * Dentro de **templates** crie um arquivo chamado home.html
> * Dentro da pasta **todos** em **views** importe a lib `from django.http import HttpResponse` e crie um método que será a sua view e retorne a página home.html
> * Dentro da pasta **setup** em **urls** importe a view home `from todos.views import home` e configure uma nova rota `path("", home),`

3. Configurando uma model (Banco de Dados):
> * Dentro de **todos** em **models** crie a classe todo
> * Crie a migração da model: `python manage.py makemigrations`
> * Inicialize as migrações do projeto: `python manage.py migrate`

4. Isolando configurações e outros:
> * Instale a lib: `pip install python-decouple`
> * Dentro da árvore principal crie o arquivo `.env`
> * Em **setup **> **settings** copie a chave SECRET_KEY e cole no arquivo `.env`. Troque o valor de SECRET_KEY para config("SECRET_KEY")
> * Instale a lib `pip install dj-database-url` e em **settings** altere o valor do objeto **DATABASE** para `{`
    `"default": config(`
        `"DATABASE_URL", default=f'sqlite:///{BASE_DIR / "db.sqlite3"}', cast=db_url`
    `)`
`}`