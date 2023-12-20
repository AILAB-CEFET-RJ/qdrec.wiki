## 1. Introdução
Nesse Manual, será abordado sobre todo o processo de configuração para conseguir executar o projeto do Querido diário em um servidor remoto. Inicialmente, o projeto do Querido diário focou em realizar um desenvolvimento em um host local, porém, agora o Querido diário pode ser executado por um servidor remoto. Com isso, dois pontos principais valem ser ressaltados sobre a diferença da aplicação no localhost e no servidor remoto.

(i) O Docker na aplicação local possui o intuito principal de criar, por meio de um docker compose, Postgres e Pgadmin locais que possam ser populados. Porém, para o servidor remoto há uma conta Postgres vinculada (caso não haja, procurar um responsável para criar), não havendo mais a necessidade de utilizar o Docker. Dessa maneira, torna-se mais simples apenas conectar no banco Psql do servidor e acessar as informações disponíveis.

(ii) o Pipenv não foi utilizado na aplicação para criar um ambiente virtual com a versão 3.9.12 do Python e as dependências necessárias. Para substituir o Pipenv, é criado um ambiente virtual utilizando Anaconda para poder instalar as dependências presentes em um arquivo requirements.txt.
Obs: A aplicação do Querido diário ja foi configurada no servidor remoto do CEFET/RJ e pode ser executado. O acesso ao servidor remoto é feito por SSH e necessita da porta específica, do login e senha para acessá-lo, cujos podem ser providenciados por um responsável pelo servidor. Todavia, o intuito desse Manual serve para orientar futuros desenvolvedores a conseguir configurar uma nova versão desde o início, caso não tenham acesso ao servidor remoto em que já haja a aplicação. 

## 2. Como Configurar
### 2.1. Conexão remota por SSH
O primeiro passo a ser realizado é a conexão SSH ao servidor remoto disponibilizado por meio do CMD Ubuntu. Para isso, é necessário que haja a instalação do WSL Ubuntu e a conexão é feita ao servidor sem interface gráfica. Sem interface gráfica torna-se mais complexo observar os projetos intrínsecos ao servidor remoto, porém há outras formas de acessá-lo. Lembrando que ainda se trata de um ambiente com sistema Operacional Linux.

Uma boa forma de acessar o servidor com visualização gráfica (que foi utilizada nesse processo) é por meio do Visual Studio Code (VSCode). Nele, é possível fazer a conexão remota SSH e ver todos os arquivos existentes no diretório conectado e adicionar a aplicação mais facilmente. Para usar esse artifício, é necessário instalar a Extensão `Remote SSH` pelo VSCode. Com a instalação feita, a conexão pode ser feita no canto inferior esquerdo, no botão azul. Com isso, no topo da tela, basta selecionar a opção `Connect to Host... Remote SSH` e adicionar o endereço do servidor remoto. Depois disso, será solicitada a senha para acessar e o diretório que será acessado. 

Caso haja dúvidas sobre a utilização do VSCode e Remote SSH, a documentação pode ser de grande ajuda no link https://code.visualstudio.com/docs/remote/ssh.

### 2.2. Adição da aplicação
Para adicionar a aplicação no servidor remoto, primeiro é necessário instalá-la através deste repositório do Github. A aplicação está na Branch `qdrec-remoteserver` e pode ser instalada para um arquivo .zip, extraindo o conteúdo para uma pasta na máquina local. A Branch `qdrec-remoteserver` é uma ramificação da aplicação principal (local), não apresentando os arquivos Docker e Pipenv.

Com o VSCode conectado ao servidor remoto SSH, é possível simplesmente arrastar a pasta para o diretório do servidor remoto no VSCode, do lado direito. Dessa forma, a aplicação será devidamente adicionada ao diretório do servidor remoto conectado e poderá ser trabalhada por lá.

### 2.3. Configuração e Conexão da Aplicação ao Banco Psql
Nessa etapa, como mencionado anteriormente, é necessário haver uma conta Psql com Database criado no servidor remoto para adicionar os dados obtidos com a aplicação desenvolvida e poder acessar as informações adicionadas.

Para se conectar ao banco Psql e acessar as informações via Query manualmente, basta escrever no CMD o comando `psql` e automaticamente haverá a conexão. Com isso, é necessário utilizar um script para criar todas as tabelas necessárias para o funcionamento correto do projeto. Sendo assim, após realizar a conexão com o comando `psql`, basta copiar todo o conteúdo do arquivo `create_tables.sql` e pressionar Enter. Assim, o banco Psql estará devidamente configurado e pode fazer buscas via Query. Caso queira sair do CMD do Psql, basta escrever o comando `quit`. Se houver dúvidas relacionadas ao Psql, escreva o comando `help`.

Para a aplicação, a conexão ao banco Psql para realizar o preenchimento das tabelas é feita utilizando a biblioteca SQLAlchemy. Dessa forma, é utilizada uma URL presente no arquivo `connection.py`. Nessa URL, são destacados alguns parâmetros:

`user` = nome de usuário utilizado para acessar o servidor remoto.
`password` = senha utilizada para acessar o servidor remoto.
`localhost` = host em que será feita a conexão (Como o psql já está nesse servidor, é utilizado o localhost mesmo).
`NomeDatabase` = nome do Database criado no psql para ser conectado.

 Com isso, conclui-se as configurações do banco Psql e a conexão da aplicação a ele. Para mais informações sobre essa conexão do SQLAlchemy ao banco Psql com a URL, acesse: https://docs.sqlalchemy.org/en/20/core/connections.html.

### 2.4. Acesso à API
Este projeto possui uma API feita em Python com FastAPI que se conecta à um banco de dados para armazenar metadados de entradas do Diário Oficial e dados processados em cima dessa entrada. Mais informações sobre FastAPI podem ser acessadas em: https://devdocs.io/fastapi/. 

Obs: Essa seção servirá como orientação ao desenvolvedor sobre como as requisições devem ser acessadas quando trabalhadas em servidor remoto com uma API. A instalação de todas as dependências, incluindo a FastAPI será realizada na próxima seção.

De forma local, a API é simplesmente acessada pelo próprio navegador Web do localhost para conseguir fazer as requisições \GET e \POST do projeto. Isso normalmente é feito com a URL `http://localhost:8000`, na qual teve a porta 8000 configurada para acesso, mas poderia ser outras.  O problema disso, quando se trata de um servidor remoto, é o fato de que não estamos trabalhando mais com um servidor local e a URL irá se tratar do servidor com uma porta em que esteja disponível publicamente. 

Sendo assim, a intenção nesse momento é conseguir fazer as requisições \GET e \POST pela própria máquina local do usuário e, com isso, executar a aplicação no servidor remoto e popular/acessar o banco de dados nele. Logo, para esse intuito, é necessário que um responsável pelo servidor disponibilize uma porta para ser aberta e, com a API levantada nessa porta, permitir aos usuários externos ao servidor realizarem as requisições \GET e \POST. Como exemplo, a aplicação atual do Querido diário levantou a API na porta 8002, ou seja, essa porta precisou ter sido disponibilizada para acesso externamente por um responsável do servidor.

### 2.5. Configuração e Instalação do Conda e das dependências
Como mencionado anteriormente, as dependências que serão utilizadas na aplicação serão todas instaladas conforme um arquivo requirements.txt. A questão principal é que a aplicação foi toda desenvolvida com o Python na versão 3.9.12. Sendo assim, as dependências necessitam ser instaladas em um ambiente virtual que estejam disponíveis nas mesmas condições da versão do projeto. Versões do Python abaixo da versão 3.9.12 podem causar conflitos de versões e consequentemente não serem devidamente instaladas para funcionamento da aplicação.

Dessa forma, utiliza-se a ferramenta Anaconda para criar um ambiente virtual específico para trabalhar com a linguagem de programação Python na versão 3.9.12. Primeiramente, abaixo há um passo a passo das etapas para instalar o Anaconda no servidor remoto:

1. Acesse o site https://www.anaconda.com/download e ao final da página, copie o endereço da primeira opção de Instalação no Linux (64-Bit (x86) Installer).
2. Abra o terminal do servidor remoto e escreva o comando wget junto ao endereço que foi copiado anteriormente. Assim, será baixado no diretório remoto o instalador do Anaconda. 
3. Após baixar o instalador, irá ser originado um Arquivo.sh relacionado ao instalador do Anaconda (Por exemplo: `Anaconda3-2023.09-0-Linux-x86_64`). Com isso, será possível realizar a instalação, porém, primeiro é necessário rodar o comando `chmod +x Arquivo.sh` para permitir acesso ao arquivo e em seguida utilize o comando `./Arquivo.sh` para começar o processo de instalação do Anaconda. 
4. Aperte ENTER e continue apertando até aparecer no terminal se você aceita os termos de licença, então escreva `yes`. Em seguida, aperte ENTER novamente para iniciar a instalação no diretório desejado. Com o fim da instalação, escreva `yes` novamente. 
5. Com isso, é ao conectar no Anaconda, o usuário é direcionado automaticamente para o ambiente virtual `base`. Para sair basta escrever o comando `conda deactivate`. Para acessar novamente o ambiente Anaconda, basta escrever o comando `bash`. Para mais dúvidas relacionados aos comandos do Anaconda, utilize o comando `conda -h`.

Caso haja dúvidas relacionadas à instalação, consultar o video: https://www.youtube.com/watch?v=AshsPB3KT-E.

Após ter sido realizada a instalação do Anaconda no servidor remoto, o próximo passo é realizar a configuração do ambiente virtual Python 3.9.12:
1. Utilize o comando `bash` para acessar o ambiente do Anaconda. Em seguida, há a possibilidade de observar quais ambientes virtuais há no Anaconda do servidor remoto utilizando o comando `conda env list’. Inicialmente haverá apenas o ambiente virtual `base`, que é criado por default ao instalar o Anaconda.
2. Em seguida, crie o ambiente virtual na versão específica do Python com o comando `conda create -n NomeDoAmbienteVirtual python=3.9.12`. Obs: Desse comando, ajuste apenas o `NomeDoAmbienteVirtual` para o nome que desejar. Após a instalação dos pacotes do Python nesse ambiente virtual novo, escreva `y` para proceder. Dessa maneira, o ambiente terá sido criado e poderá ser observado quando o comando `conda env list` for utilizado.
3. Conecte no ambiente virtual novo criado como o comando `conda activate NomeDoAmbienteVirtual` e se entrar no CMD do python, escreva `quit()`.
4. Já no ambiente virtual novo, para instalar as dependências que serão utilizadas na aplicação, acesse o caminho do diretório referente à aplicação que foi adicionada no servidor remoto (Mesmo local em que estiver o requirements.txt). Em seguida, rode o comando `pip install -r requirements.txt`. Dessa maneira, todas as dependências terão sido instaladas devidamente de acordo com a versão do Python 3.9.12 que foi utilizada no projeto. 

Caso haja dúvidas relacionadas à configuração do ambiente virtual Python criado, consultar o video: https://www.youtube.com/watch?v=uFjHs_wTUIQ.

Após a instalação do Anaconda e configuração do ambiente virtual, junto à instalação das dependências necessárias, é possível ser feita a execução do projeto. Lembrando que o projeto sempre deve ser executado dentro do ambiente virtual criado no Anaconda, pois apenas nele há a versão correta do Python e todas as dependências necessárias.

## 3. Como executar
