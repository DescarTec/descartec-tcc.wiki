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

# Execução
Para rodar o projeto poderá simplesmente buildar o projeto em uma IDE como por exemplo o Visual Studio 2022, Jet Brains Rider 2022, entre outros. Porém a aplicação já vem preparada para utilização do Docker que é uma plataforma de virtualização de aplicativos que permite criar, executar e gerenciar contêineres de software.

## Docker
Após a instalação correta de todas as dependências poderá executar o projeto no diretório `/backend` e executar o comando `docker network create descartec-network` somente na primeira vez. Para executar utilize o comando `docker-compose up -d` que estará lendo o docker-compose.yml que permite definir e executar múltiplos contêineres Docker como uma aplicação.

Aqui vai uma breve explicação sobre o nosso docker-compose.yml

A versão usada do Docker Compose é a 3.
Há dois serviços definidos: "descartecapi" e "descartecbase".
O serviço "descartecapi" é baseado em uma imagem existente do Docker e tem um nome de container definido como "descartecapi". Ele expõe a porta 80 do contêiner e a mapeia para a porta 5004 do host, e o mesmo acontece com a porta 443 para 5005. Também tem um volume definido, que mapeia a pasta "Properties" do host para a pasta "/usr/share/app/Properties" do contêiner.
O serviço "descartecbase" é criado a partir de um Dockerfile definido localmente e tem um nome de container definido como "descartecdb". Ele expõe a porta 3308 do contêiner e a mapeia para a porta 3309 do host. Também tem um volume definido, que mapeia a pasta ".mysql-data/_data" do host para a pasta "/var/lib/mysql" do contêiner. Além disso, ele possui variáveis de ambiente definidas para configurar o banco de dados MySQL que será executado dentro do contêiner.
Uma rede externa chamada "descartec-network" é definida para que os contêineres possam se comunicar entre si.
O comando "restart: unless-stopped" é definido para que os contêineres sejam reiniciados automaticamente, a menos que sejam explicitamente parados ou removidos.
Em resumo, esse arquivo de configuração do Docker Compose define uma aplicação que consiste em dois contêineres: um contêiner que executa um aplicativo .NET e outro contêiner que executa um banco de dados MySQL, com as configurações e volumes necessários para que os contêineres possam se comunicar e persistir dados.
Para rodar sem erros na aplicação deverá criar um certificado SSL [certificado](#certificados)

Um erro comum é quando o container nao tem permissão pra copiar um diretório com este erro:
```
PermissionError: [Errno 13] Permission denied: '/home/ubuntu/descartec-tcc/backend/DescarTec.Api/.mysql-data/_data/ca-key.pem'
```
Pode-se ser corrigido com o seguinte comando `sudo chmod 777 -R ./.mysql-data/`


### API
Agora poderá acessar em seu navegador a interface do Swagger em http://localhost:5004/swagger/index.html ou https://localhost:5005/swagger/index.html
![image](https://user-images.githubusercontent.com/78824150/229097513-4067a0a8-11fe-4bd0-bf76-10375004ffb9.png)

### MySql
Você também poderá iniciar sua conexao com o MySql na porta 3308
Para acessar o MySQL através do MySQL Workbench, siga os seguintes passos:
Abra o MySQL Workbench e clique em "Nova Conexão" na tela inicial.
Na tela "Nova Conexão", preencha os seguintes campos:

- Hostname: host.docker.internal (Também pode  ser usado o comando `ip addr show`no Linux ou `ipconfig` no Windows para pegar o endereço Endereço IPv4.)
- Port: 3308
- Username: descartec
- Password: bob@123
- Default Schema: descartec


*caso ache necessário, poderá alterar senha e username no arquivo startup.sql antes de rodar o docker

Clique em "Testar Conexão" para verificar se as informações de conexão estão corretas e, em seguida, clique em "OK" para salvar a conexão.
Agora você deve estar conectado ao MySQL e pode explorar os bancos de dados, tabelas e executar consultas SQL usando a interface gráfica do MySQL Workbench.
Lembre-se de que para se conectar ao MySQL, é necessário que o serviço esteja em execução na porta definida e que o nome de usuário e senha sejam válidos para o banco de dados que você deseja acessar.

![image](https://user-images.githubusercontent.com/78824150/228900430-3cf7ecd8-95b6-4426-82b6-9c87600556ee.png)

# Desenvolvimento

## Certificados
~~Para criar um certificado autoassinado com OpenSSL, siga os seguintes passos:~~
Certifique-se de que o OpenSSL esteja instalado em sua máquina. Você pode verificar digitando o comando `openssl version` no terminal.
Caso não tenha, você pode instalar a [página oficial do OpenSSL](https://www.openssl.org/source/). Execute o instalador e siga as instruções para concluir a instalação. Certifique-se de selecionar a opção "Adicionar OpenSSL à variável de ambiente PATH" durante o processo de instalação.

~~Após a instalação, você deve adicionar o diretório onde o OpenSSL está instalado ao caminho do sistema para que ele possa ser acessado em qualquer diretório.~~
~~Execute o seguinte comando para gerar a chave privada:
`openssl genrsa -out server.key 2048`
Este comando irá gerar uma chave privada com o nome "server.key" e o tamanho de 2048 bits.
Em seguida, execute o seguinte comando para gerar o certificado autoassinado:
`openssl req -new -x509 -sha256 -key server.key -out server.crt -days 3650`
Este comando irá criar um certificado autoassinado com o nome "server.crt" que será válido por 10 anos (3650 dias).
Após isto, executar o seguite comando:~~
~~`openssl pkcs12 -export -out server.pfx -inkey server.key -in server.crt`
isto irá gerar o arquivo server.pfx que será usado na nossa aplicação. Estamos configurados para receber este certificado no diretório `"...\descartec-tcc\backend\DescarTec.Api\server.pfx"`~~

<br> Para utilizar https na api é necessário instalar um certificado e para que o front utilize-o é necessário utilizar um certificado que não seja auto-assinado.<br>
E para isso no projeto está sendo usado o [Let’s Encrypt](https://letsencrypt.org/pt-br/):
```
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
sudo certbot certonly --standalone
``` 
no Let’s Encrypt é necessário ter um domínio e para isso utilizamos a plataforma [NoIp](https://my.noip.com) utilizando o descartec-api.ddns.net 
também é necessário que nenhum outro serviço esteja sendo executado na porta :80 

e executando o seguinte comando é possivel gerar um certificado server.pfx
`openssl pkcs12 -inkey cert/privkey.pem -in fullchain.cert -export -out server.pfx `
para então referenciar na Program.cs 
```
builder.Services.Configure<KestrelServerOptions>(options =>
{

    var crt = "path/server.pfx"; // Docker

    var cert = new X509Certificate2(crt, "senha");

    options.Listen(IPAddress.Any, portaHttp); // http
    options.Listen(IPAddress.Any, portaHttps, listenOptions => // https
    {
        listenOptions.UseHttps(cert);
    });
});
```


## Design-Pattern
Em nosso projeto, utilizamos uma abordagem baseada no Domain Driven Design (DDD), que tem como objetivo principal desenvolver uma modelagem de domínio rico e complexo. A arquitetura é dividida em camadas distintas, sendo a camada do Controller exclusivamente responsável por receber e devolver os dados na forma esperada. A camada do Service é responsável por implementar toda a lógica de negócio específica do domínio, enquanto a camada do Repository é responsável por fornecer uma infraestrutura técnica para persistir os dados do domínio.
Essa abordagem permite uma melhor separação de responsabilidades e garante que a lógica de negócio esteja bem encapsulada e seja facilmente testável. Além disso, o DDD também enfatiza a importância da linguagem ubíqua e da colaboração estreita entre as diferentes partes da equipe de desenvolvimento, o que pode ajudar a garantir que o código seja claro, coeso e bem documentado.

## Dependências 

### EntityFrameworkCore nugget package
Entity Framework Core (EF Core) é um Object-Relational Mapping (ORM) framework open-source desenvolvido pela Microsoft e disponível como um pacote NuGet. Ele permite que desenvolvedores trabalhem com dados em um banco de dados relacional usando objetos .NET e LINQ (Language Integrated Query) em vez de escrever SQL diretamente.
O pacote NuGet do EF Core inclui as bibliotecas necessárias para criar e gerenciar um modelo de dados usando classes .NET, além de fornecer recursos como migrações de banco de dados, mapeamento de relacionamento de objeto-relacional e consultas LINQ. Ele suporta vários provedores de banco de dados, incluindo SQL Server, MySQL, PostgreSQL e SQLite, permitindo que os desenvolvedores escolham o banco de dados que melhor se adequa às suas necessidades.
Ao usar o Entity Framework Core, os desenvolvedores podem focar na lógica de negócios de suas aplicações, em vez de se preocupar com as complexidades de como os dados são armazenados e recuperados no banco de dados. Isso pode levar a um desenvolvimento mais rápido e eficiente, bem como a um código mais limpo e organizado.

Há dois comandos principais utilizados no nosso desenvolvimento. São eles: `Add-Migration` e `Update-Database`.
O comando `Add-Migration` é usado para criar uma nova migração no projeto. Migrações são usadas para modificar o esquema do banco de dados para refletir alterações no modelo de dados da aplicação. O comando `Add-Migration` cria um arquivo de classe C# que descreve as alterações a serem aplicadas no banco de dados.
Por exemplo, o comando `Add-Migration AddUserTable` criará um arquivo de classe C# que descreve a criação da tabela "User" no banco de dados.
O comando `Update-Database` é usado para aplicar as migrações pendentes no banco de dados. Ele aplica todas as migrações que ainda não foram aplicadas, na ordem em que foram criadas. Por exemplo, se existem duas migrações pendentes, "Migration1" e "Migration2", o comando "Update-Database" aplicará "Migration1" e depois "Migration2".
O comando `Update-Database` atualiza o esquema do banco de dados para refletir as alterações descritas nas migrações. Por exemplo, se a migração `AddUserTable` foi criada usando o comando `Add-Migration` e ainda não foi aplicada no banco de dados, o comando `Update-Database` irá aplicar essa migração, criando a tabela "User" no banco de dados.
Em resumo, o comando `Add-Migration` é usado para criar migrações que descrevem alterações no modelo de dados da aplicação, enquanto o comando `Update-Database` é usado para aplicar essas migrações no banco de dados e atualizar seu esquema. Ambos os comandos são extremamente úteis para gerenciar o ciclo de vida do banco de dados em uma aplicação que usa o Entity Framework Core.