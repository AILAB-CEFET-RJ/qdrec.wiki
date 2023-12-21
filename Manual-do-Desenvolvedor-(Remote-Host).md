## 1. Introdução

### 1.1. Como a aplicação funciona
Antes de realizar o processo de configuração e execução da aplicação no servidor remoto, é importante ter conhecimento de como o processo funciona. Em suma, o projeto do Querido diário realizado por parte do CEFET/RJ busca desenvolver uma aplicação que, por meio de conjuntos de dados disponibilizados com informações dos Diários Oficiais do país, realizar o processamento de linguagem natural com Aprendizado de Máquina para identificar entidades específicas e guardar as informações obtidas em um banco de dados para serem acessadas posteriormente.

Visto o propósito mencionado acima, foi desenvolvida uma aplicação (presente neste repositório) que apresenta scripts referentes ao processamento de linguagem natural com Aprendizado de Máquina. Para acessar os scripts, junto à aplicação, é levantada uma API que apresenta métodos de \GET e \POST (Descritos no Manual do Usuário). Paralelamente, há um banco de dados PostgreSQL que é preenchido com o resultado obtido pelo processamento de linguagem natural com as entidades específicas aplicadas pelos scripts. Para a composição do banco de dados PostgreSQL, também há um script no projeto que evidencia todos os comandos necessários para a criação de todas as tabelas que “abrigarão” os resultados pós processamento.

Basicamente, o fluxo da aplicação funciona da seguinte forma:

1. Inicialmente, é necessário rodar a aplicação que irá levantar a API e deixar os scripts que realizarão o processamento dos conjuntos de dados disponibilizado conforme as requisições \POST e \GET.

2. Com a API disponível, o intuito inicial é guardar as informações processadas para serem visualizadas posteriormente com requisições \GET. Para isso, o usuário necessita ter os conjuntos de dados disponibilizados e fazer requisições específicas \POST para escolher o script que será utilizado para processamento dos dados. Nessa etapa, após a requisição \POST, um banco de dados PostgreSQL é populado para guardar as informações que foram processadas.

3. Por fim, após a população do banco de dados PostgreSQL, é possível acessar as informações processadas por meio de requisições \GET.

Por meio do fluxo evidenciado acima, é realizado todo o processamento dos dados com scripts específicos acessas por requsições \POST e o acesso aos resultados por meio de um banco de dados populado com requisições \GET. Vale ressaltar que todas as requisições mencionadas são descritas na página “Manual do Usuário”.

### 1.2. Diferenças da aplicação no servidor remoto e localhost

A aplicação no servidor remoto ao invés de local apresenta alguns benefícios a respeito de praticidade. O primeiro ponto é o fato de que a API pode ser mantida enquanto o servidor estiver ativo, não precisando levantar novamente após fechar o terminal. Um segundo ponto é o fato de que, por se tratar de um servidor, há um PostgreSQL já criado que pode ser populado apenas uma vez com a requisição \POST, ou seja, apesar dos scripts demorarem para ser processados e haver preenchimento do banco, não seria necessário ficar repetindo essa etapa. Visto isso, os dados estariam disponíveis no banco do servidor para serem acessados, tanto por Query’s no servidor quanto por usuários externos com requisições \GET, persistindo até que houvesse uma exclusão das informações por parte do usuário.

Nesse Manual, será abordado sobre todo o processo de configuração para conseguir executar o projeto do Querido diário em um servidor remoto. Inicialmente, o projeto do Querido diário focou em realizar um desenvolvimento em um host local, porém, agora o Querido diário pode ser executado por um servidor remoto. Com isso, dois pontos principais valem ser ressaltados sobre a diferença da aplicação no localhost e no servidor remoto.

- O Docker na aplicação local possui o intuito principal de criar, por meio de um docker compose, Postgres e Pgadmin locais que possam ser populados. Porém, para o servidor remoto há uma conta Postgres vinculada (caso não haja, procurar um responsável para criar), não havendo mais a necessidade de utilizar o Docker. Dessa maneira, torna-se mais simples apenas conectar no banco Psql do servidor e acessar as informações disponíveis.

- o Pipenv não foi utilizado na aplicação para criar um ambiente virtual com a versão 3.9.12 do Python e as dependências necessárias. Para substituir o Pipenv, é criado um ambiente virtual utilizando Anaconda para poder instalar as dependências presentes em um arquivo requirements.txt.

Obs: A aplicação do Querido diário ja foi configurada no servidor remoto do CEFET/RJ e pode ser executado. O acesso ao servidor remoto é feito por SSH e necessita da porta específica, do login e senha para acessá-lo, cujos podem ser providenciados por um responsável pelo servidor. Todavia, o intuito desse Manual serve para orientar futuros desenvolvedores a conseguir configurar e executar uma nova versão desde o início, caso não tenham acesso ao servidor remoto em que já haja a aplicação.


## 2. Como Configurar
### 2.1. Conexão remota por SSH
O primeiro passo a ser realizado é a conexão SSH ao servidor remoto disponibilizado por meio do CMD Ubuntu. Para isso, é necessário que haja a instalação do WSL Ubuntu e a conexão é feita ao servidor sem interface gráfica. Sem interface gráfica torna-se mais complexo observar os projetos intrínsecos ao servidor remoto, porém há outras formas de acessá-lo. Lembrando que ainda se trata de um ambiente com sistema Operacional Linux.

Uma boa forma de acessar o servidor com visualização gráfica (que foi utilizada nesse processo) é por meio do Visual Studio Code (VSCode). Nele, é possível fazer a conexão remota SSH e ver todos os arquivos existentes no diretório conectado e adicionar a aplicação mais facilmente. Para usar esse artifício, é necessário instalar a Extensão `Remote SSH` pelo VSCode. Com a instalação feita, a conexão pode ser feita no canto inferior esquerdo, no botão azul “Open a Remote Window”. Com isso, no topo da tela, basta selecionar a opção `Connect to Host... Remote SSH` e adicionar o endereço do servidor remoto. Depois disso, será solicitada a senha para acessar, insira-a e abra a aba “Explorer” à esquerda e clique em “Open Folder” e selecione o diretório desejado (normalmente é /home/...), inserindo novamente a senha.

Caso haja dúvidas sobre a utilização do VSCode e Remote SSH, a documentação pode ser de grande ajuda no link https://code.visualstudio.com/docs/remote/ssh.

### 2.2. Adição da aplicação
Para adicionar a aplicação no servidor remoto, primeiro é necessário instalá-la através deste repositório do Github. A aplicação está na Branch `qdrec-remoteserver` e pode ser instalada para um arquivo .zip, extraindo o conteúdo para uma pasta na máquina local. A Branch `qdrec-remoteserver` é uma ramificação da aplicação principal (local), não apresentando os arquivos Docker e Pipenv.

Com o VSCode conectado ao servidor remoto SSH, é possível simplesmente arrastar a pasta para o diretório do servidor remoto no VSCode, do lado direito. Dessa forma, a aplicação será devidamente adicionada ao diretório do servidor remoto conectado e poderá ser trabalhada por lá.

### 2.3. Configuração e Conexão da Aplicação ao Banco Psql
Nessa etapa, como mencionado anteriormente, é necessário haver uma conta Psql com Database criado no servidor remoto para adicionar os dados obtidos com a aplicação desenvolvida e poder acessar as informações adicionadas.

Para se conectar ao banco Psql e acessar as informações via Query manualmente, basta escrever no CMD o comando `psql` e automaticamente haverá a conexão. Com isso, é necessário utilizar um script para criar todas as tabelas necessárias para o funcionamento correto do projeto. Sendo assim, após realizar a conexão com o comando `psql`, basta copiar todo o conteúdo do arquivo `create_tables.sql` e pressionar Enter. Assim, o banco Psql estará devidamente configurado e pode fazer buscas via Query. Caso queira sair do CMD do Psql, basta escrever o comando `quit`. Se houver dúvidas relacionadas ao Psql, escreva o comando `help`.

Para a aplicação, a conexão ao banco Psql para realizar o preenchimento das tabelas é feita utilizando a biblioteca SQLAlchemy. Dessa forma, é utilizada uma URL presente no arquivo `connection.py`. Nessa URL, são destacados alguns parâmetros:

- `user` = nome de usuário utilizado para acessar o servidor remoto.

- `password` = senha utilizada para acessar o servidor remoto.

- `localhost` = host em que será feita a conexão (Como o psql já está nesse servidor, é utilizado o localhost mesmo).

- `NomeDatabase` = nome do Database criado no psql para ser conectado.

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

3. Conecte no ambiente virtual novo criado como o comando `conda activate NomeDoAmbienteVirtual` e, caso entre no CMD do python, escreva `quit()`.

4. Já no ambiente virtual novo, para instalar as dependências que serão utilizadas na aplicação, acesse o caminho do diretório referente à aplicação que foi adicionada no servidor remoto (Mesmo local em que estiver o requirements.txt). Em seguida, rode o comando `pip install -r requirements.txt`. Dessa maneira, todas as dependências terão sido instaladas devidamente de acordo com a versão do Python 3.9.12 que foi utilizada no projeto. 

Caso haja dúvidas relacionadas à configuração do ambiente virtual Python criado, consultar o video: https://www.youtube.com/watch?v=uFjHs_wTUIQ.

Após a instalação do Anaconda e configuração do ambiente virtual, junto à instalação das dependências necessárias, é possível ser feita a execução do projeto. Lembrando que o projeto sempre deve ser executado dentro do ambiente virtual criado no Anaconda, pois apenas nele há a versão correta do Python e todas as dependências necessárias.

## 3. Como executar

Para executar a aplicação, primeiramente é necessário fazer o levantamento da API que permitirá aos usuários externos fazerem as requisições desejadas. Todos os comandos \GET e \POST podem ser utilizados da mesma forma que descritos no Manual do Usuário, a única diferença consiste na URL em que serão feitas as requisições, pois será necessário o endereço do servidor remoto e a porta em que foi disponibilizado acesso para usuários externos ao servidor. 

Sendo assim, para executar o levantamento da API após as configurações desenvolvidas nas etapas anteriores no Querido Diário, siga o passo a passo: 

1. Conecte no servidor remoto por SSH com o VSCode. No caso do Querido Diário do CEFET/RJ, pode ser acessado no diretório /home/queridodiário.

2. Após conectado no servidor remoto, abra o Terminal e escreva o comanda `bash` para acessar o ambiente Anaconda. Normalmente, o usuário é conectado diretamente ao ambiente virtual `base`. Sendo assim, basta conectar no ambiente virtual com as configurações necessárias (Python 3.9.12), já havendo um existente com nome de `python3.9.12`. Caso queira ver outros ambientes ou criar um novo, basta olhar a seção de configuração do ambiente virtual descrita previamente. Finalmente, com o comando `conda activate python3.9.12`, conecte-se ao ambiente virtual com a versão correta do Python e as dependências necessárias.

3. Dentro do ambiente virtual certo já existente na máquina, acesse o diretório que possua a pasta com a aplicação e principalmente o arquivo `main.py`.

4.  Finalmente, a API pode ser levantada com o comando `nohup uvicorn main:app --reload --host 0.0.0.0 –port 8002’. Vale mencionar alguns pontos:

- O comando `nohup` faz parte do Linux e não do FastAPI, servindo apenas para não derrubar a aplicação após o terminal ser fechado pelo desenvolvedor. Caso o servidor remoto seja reiniciado, é necessário realizar o passo a passo novamente. Uma melhoria seria reiniciar a aplicação quando o servidor remoto fosse reiniciado para não ter que repetir todo o processo novamente.

- `uvicorn main:app –reload --host 0.0.0.0 –port 8002` serve para levantar uma aplicação com o FastAPI, de acordo com o arquivo `main.py`. Por default, possui os valores –host 0.0.0.0 e –port 8000, porém nesse servidor remoto necessita-se especificar a porta a ser acessada (como mencionado nas configurações anteriormente), nesse caso sendo a porta 8002. É diferente da aplicação pelo Local Host (Manual do Desenvolvedor (Local Host) que podia ter a API levantada apenas com o comando `uvicorn main:app –reload`.

Com isso, encerra-se a etapa de configurações realizadas e passo a passo para levantar a API. Para realizar os comandos \GET e \POST, pode-se utilizar do guia e comandos apresentados no Tópico de “Manual do Usuário”.
