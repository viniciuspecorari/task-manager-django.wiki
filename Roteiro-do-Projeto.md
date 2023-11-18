# Introdução
Nessa Wiki apresento todo o roteiro de desenvolvimento de um projeto em Django com Python. Aqui terá todo o passo a passo e os comandos utilizados para a criação e estruturação e desenvolvimento do projeto.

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
> * **Comando**: python manage.py startapp todos

2. Configurando uma página:
> * Dentro da pasta **todos** crie uma pasta chamada **templates** 
> * Dentro de **templates** crie um arquivo chamado home.html
> * Dentro da pasta **todos** em **Views** crie um método que será a sua view e retorne a página home.html:
`def home(request):
    return render(request, "todos/home.html")`
> * Dentro da pasta **setup** em **urls** configure uma nova rota `path("", home),`

3. Configurando uma model (Banco de Dados):
> * Dentro de **todos** em **models** crie a classe todo:
`class Todo(models.Model):
    title = models.CharField(max_length=100, null=False, blank=False)
    created_at = models.DateTimeField(auto_now_add=True, null=False, blank=False)
    deadline = models.DateTimeField(null=False, blank=False)
    finished_at = models.DateTimeField(null=True)`
> * Crie a migração da model: `python manage.py makemigrations`
> * Inicialize as migrações do projeto: `python manage.py migrate`
