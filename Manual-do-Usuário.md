## Como utilizar

Esse projeto é uma API que possui rotas para a manipulação de dados dentro de um banco de dados que armazena metadados da entrada do Diário Oficial, de entidades encontradas e de vetores de recomendação extraídos dessa entrada. Um framework gratuito em que podem ser realizadas as requisições é o `Insomnia`, o qual é possível apenas utilizar o endereço destinado, selecionar a opção de \GET ou \POST e adicionar o `name = file` e o arquivo csv/excel a ser processado.

## Rotas

### GET
`/excerpt_metadata/`

Retorna uma lista de metadados das entradas do Diário Oficial registradas no banco de dados.

`/excerpt_metadata/{excerpt_id}`

Retorna uma entrada metadados do Diário Oficial registrada no banco de dados com id = excerpt_id.

`/entities/`

Retorna uma lista de entidades encontradas nas entradas do Diário Oficial.

`/entities/{excerpt_id}`

Retorna uma lista de entidades encontradas na entrada do Diário Oficial com id = excerpt_id.

`/vectors/{excerpt_id}`

Retorna uma lista de vetores de recomendação encontrados na entrada do Diário Oficial com id = excerpt_id.

### POST
`/excerpt_metadata/`

Registra uma entrada de metadados de uma entrada do Diário Oficial no banco de dados recebendo um JSON:
``` 
{
    "excerpt_id": "123"
    "uf": "RJ"
    "cidade": "Rio de Janeiro"
    "tema": "Diário Oficial"
    "data": "2023-01-01"
}
```

`/entities/`

Registra uma entrada de entidade no banco de dados recebendo um JSON:
``` 
{
    "excerpt_id": "123"
    "content": "A"
    "entity_type": "PESSOA"
    "start_offset": 0
    "end_offset": 1
}
```

`/execute/`

Recebe um arquivo .csv e processa usando o algoritmo de identificação de entidades para pessoas e popula o banco de dados com as entidades encontradas, retornando como resposta o total de entidades salvas no banco de dados.

`/execute/regex`

Recebe um arquivo .csv e processa usando o algoritmo de identificação de entidades para url, e-mail, CPF e CNPJ, populando o banco de dados com as entidades encontradas, retornando como resposta o total de entidades salvas no banco de dados.

`/execute/law`

Recebe um arquivo .csv e processa e reconhece entidades da legislaçâo brasileira utilizando regex, após a identidicaçâo da lei existe um processamento de scraping na api de leis do planalto, coletando e enriquecendo informaçôes acerca da lei, com isso o banco de dados é populado com as entidades encontradas, retornando como resposta o total de entidades salvas no banco de dados.

Observaçâo: no caso em que a entidade for uma lei, o campo content no banco de dados será um dumb de um json com as informações de enriquecimento para o modelo.

