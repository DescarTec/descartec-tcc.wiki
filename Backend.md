Página dedicada para descrever o instalação, desenvolvimento e execução do backend.

# Tecnologias utilizadas

| Tecnologia | Versão   |
| :--------: | :------: |
| .NET       | 6.0      |
| Docker     | 20.10.12 |
| MySql      | 8        |

## Instalação do .NET 6.0

### Windows
Para instalar o .NET 6.0, siga as instruções abaixo:

1. Baixe o instalador apropriado para o seu sistema operacional na [página oficial de downloads do .NET](https://dotnet.microsoft.com/download/dotnet/6.0).

2. Execute o instalador e siga as instruções na tela.

3. Após a instalação, abra um terminal ou prompt de comando e execute o seguinte comando para verificar se a instalação foi concluída com sucesso:
`dotnet --version`
Este comando deve retornar a versão do .NET instalada em seu sistema, por exemplo:
`6.0.100`

4. Pronto, o .NET 6.0 está instalado e pronto para uso!

### Linux
1. Abra um terminal.
2. Adicione a chave Microsoft GPG usando o seguinte comando: `wget https://packages.microsoft.com/config/debian/10/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb`
3. Instale os pacotes necessários: `sudo apt-get update
sudo apt-get install -y apt-transport-https
sudo apt-get update
sudo apt-get install -y dotnet-sdk-6.0`
4. Após a instalação, execute o seguinte comando para verificar se a instalação foi concluída com sucesso: `dotnet --version`
Este comando deve retornar a versão do .NET instalada em seu sistema, por exemplo: `6.0.100`

## Instalação do Docker

### Windows
Para instalar o Docker, você deve seguir os seguintes passos:

1. Acesse o [site oficial do Docker](https://www.docker.com/get-started) e baixe a versão compatível com o seu sistema operacional.
2. Após o download, execute o arquivo de instalação.
3. Siga as instruções de instalação do assistente de instalação.
4. Durante a instalação, você será solicitado a autorizar o acesso do Docker às portas necessárias. Certifique-se de permitir o acesso para garantir que o Docker funcione corretamente.
5. Após a instalação, verifique se o Docker foi instalado corretamente, abrindo o terminal e digitando o comando: `docker --version`
6. Se o Docker foi instalado corretamente, você verá a versão do Docker instalada no seu sistema operacional.

### Linux
Para instalar o Docker no Linux, você pode seguir os seguintes passos, dependendo da sua distribuição:

#### **Ubuntu/Debian**
1. Abra o terminal e atualize o índice de pacotes apt: `sudo apt-get update`
2. Instale os pacotes necessários para permitir o apt usar um repositório HTTPS: `sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common`
3. Adicione a chave GPG oficial do Docker: `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
4. Adicione o repositório do Docker ao sistema: `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`
5. Atualize novamente o índice de pacotes apt: `sudo apt-get update`
6. Instale o Docker: `sudo apt-get install docker-ce docker-ce-cli containerd.io`
7. Verifique se o Docker foi instalado corretamente: `sudo docker run hello-world`

#### **CentOS/Fedora**
1. Abra o terminal e instale o repositório yum-utils: `sudo yum install -y yum-utils`
2. Adicione o repositório do Docker ao sistema: `sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`
3. Instale o Docker: `sudo yum install docker-ce docker-ce-cli containerd.io`
4. Inicie o Docker: `sudo systemctl start docker`
5. Verifique se o Docker foi instalado corretamente: `sudo docker run hello-world`

## Execução
Para rodar o projeto poderá simplesmente buildar o projeto em uma IDE como por exemplo o Visual Studio 2022, Jet Brains Rider 2022, entre outros. Porém a aplicação já vem preparada para utilização do Docker que é uma plataforma de virtualização de aplicativos que permite criar, executar e gerenciar contêineres de software.

### Docker
Após a instalação correta de todas as dependências poderá executar o projeto no diretório `/backend` e executar o comando `docker network create descartec-network` somente na primeira vez. Para executar utilize o comando `docker-compose up -d` que estará lendo o docker-compose.yml que permite definir e executar múltiplos contêineres Docker como uma aplicação.

Aqui vai uma breve explicação sobre o nosso docker-compose.yml

A versão usada do Docker Compose é a 3.
Há dois serviços definidos: "dotnet-sdk" e "descartecbase".
O serviço "dotnet-sdk" é baseado em uma imagem existente do Docker e tem um nome de container definido como "descartecapi". Ele expõe a porta 80 do contêiner e a mapeia para a porta 5004 do host. Também tem um volume definido, que mapeia a pasta "Properties" do host para a pasta "/usr/share/app/Properties" do contêiner.
O serviço "descartecbase" é criado a partir de um Dockerfile definido localmente e tem um nome de container definido como "descartecdb". Ele expõe a porta 3308 do contêiner e a mapeia para a porta 3309 do host. Também tem um volume definido, que mapeia a pasta ".mysql-data/_data" do host para a pasta "/var/lib/mysql" do contêiner. Além disso, ele possui variáveis de ambiente definidas para configurar o banco de dados MySQL que será executado dentro do contêiner.
Uma rede externa chamada "descartec-network" é definida para que os contêineres possam se comunicar entre si.
O comando "restart: unless-stopped" é definido para que os contêineres sejam reiniciados automaticamente, a menos que sejam explicitamente parados ou removidos.
Em resumo, esse arquivo de configuração do Docker Compose define uma aplicação que consiste em dois contêineres: um contêiner que executa um aplicativo .NET e outro contêiner que executa um banco de dados MySQL, com as configurações e volumes necessários para que os contêineres possam se comunicar e persistir dados.

#### API
Agora poderá acessar em seu navegador a interface do Swagger em http://localhost:5004/swagger/index.html

#### MySql
Você também poderá iniciar sua conexao com o MySql na porta 3308
Para acessar o MySQL através do MySQL Workbench, siga os seguintes passos:
Abra o MySQL Workbench e clique em "Nova Conexão" na tela inicial.
Na tela "Nova Conexão", preencha os seguintes campos:

- Hostname: host.docker.internal (Também pode  ser usado o comando `ip addr show`no Linux ou `ipconfig` no Windows para pegar o endereço Endereço IPv4. Procure pelo campo IPAddress)
- Port: 3308
- Username: descartec
- Password: bob@123
- Default Schema: descartec


*caso ache necessário, poderá alterar senha e username no arquivo startup.sql antes de rodar o docker

Clique em "Testar Conexão" para verificar se as informações de conexão estão corretas e, em seguida, clique em "OK" para salvar a conexão.
Agora você deve estar conectado ao MySQL e pode explorar os bancos de dados, tabelas e executar consultas SQL usando a interface gráfica do MySQL Workbench.
Lembre-se de que para se conectar ao MySQL, é necessário que o serviço esteja em execução na porta definida e que o nome de usuário e senha sejam válidos para o banco de dados que você deseja acessar.

![image](https://user-images.githubusercontent.com/78824150/228900430-3cf7ecd8-95b6-4426-82b6-9c87600556ee.png)
