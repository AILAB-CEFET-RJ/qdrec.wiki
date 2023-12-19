## 1. Introdução

Nesse Manual, será abordado sobre todo o processo de configuração para conseguir executar o projeto do Querido diário em um servidor remoto. Inicialmente, o projeto do Querido diário focou em realizar um desenvolvimento em um host local, porém, agora o Querido diário pode ser executado por um servidor remoto. Com isso, dois pontos principais valem ser ressaltados sobre a diferença da aplicação no localhost e no servidor remoto.

(i) O Docker na aplicação local possui o intuito principal de criar, por meio de um docker compose, Postgres e Pgadmin locais que possam ser populados. Porém, para o servidor remoto há uma conta Postgres vinculada (caso não haja, procurar um professor responsável para criar), não havendo mais a necessidade de utilizar o Docker. Dessa maneira, torna-se mais simples apenas conectar no banco Psql do servidor e acessar as informações disponíveis.

(ii) o Pipenv não foi utilizado na aplicação para criar um ambiente virtual com a versão 3.9.12 do Python e as dependências necessárias. Para substituir o Pipenv, é criado um ambiente virtual utilizando Anaconda.

Obs: A aplicação do Querido diário ja foi configurada no servidor remoto do CEFET/RJ e pode ser executado. O acesso ao servidor remoto é feito por SSH e necessita da porta específica, do login e senha para acessá-lo, cujos podem ser providenciados por um responsável pelo servidor. Todavia, o intuito desse Manual serve para orientar futuros desenvolvedores a conseguir configurar uma nova versão desde o inicio, caso não tenham acesso ao servidor remoto em que já haja a aplicação. 

## 2. Como Configurar

### 2.1. Conexão remota por SSH

### 2.2. Adição do projeto

### 2.3. Configuração e Conexão da Aplicação ao Banco Psql

### 2.4. API

## Como Executar