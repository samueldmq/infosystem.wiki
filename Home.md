Welcome to the infosystem wiki!

criar a pasta do projeto

criar os seguintes arquivos na pasta raiz do projeto:

		requirements.txt - onde e colocado todos os pacotes que sao necessarios no projeto, que basicamente se resume ao infosystem;

		setup.cfg - descrever os dados do projeto;

		setup.py - configuracao da geracao do arquivo que ira ser executado no servidor;

		tox.ini - versao do python e testes;
		
		.gitignore - descrever os arquivos e pastas que serao ignorados quando o projeto for adicionado a um repositorio;

		app.py - programacao da aplicacao;

criar uma nova pasta dentro da anterior e dentro desta os seguintes arquivos:

		__init__.py - arquivo padrao do python, utilizado para carregar os pacotes;

		system.py - declarar os controllers;

fazer o import de system no arquivo app.py

executar o comando pip3 install infosystem





para testes:

download no chromium do aplicativo postman, para gerar as requisicoes.