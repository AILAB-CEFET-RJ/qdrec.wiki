# Manual do Desenvolvedor

## Requisitos

* Docker
* Python 3.9+
* Pipenv

## API

Este projeto possui uma API feita em Python com FastAPI que se conecta à um banco de dados para armazenar metadados de entradas do Diário Oficial e dados processados em cima dessa entrada.

## Como executar

Para executar as dependências rode o comando `docker compose up` na raiz do projeto para disponibilizar a base de dados.

Para instalar as bibliotecas usadas no projeto execute o comando `pipenv install` após finalizada a instalação das bibliotecas, execute o comando `pipenv shell` para utilizar o ambiente virtual criado.

Após o banco de dados estar disponível, execute o comando `uvicorn main:app --reload` dentro do ambiente virutal para iniciar o servidor da API.

## Busca de Entidades (Pessoas)

Foi utilizado um algoritmo de aprendizado de máquina para buscar entidades dentro do texto da entrada do Diário Oficial, esse algoritmo utiliza modelos disponibilizados em: [https://github.com/neuralmind-ai/portuguese-bert](https://github.com/neuralmind-ai/portuguese-bert). Para a execução da busca de entidades o projeto realiza o download desses modelos.