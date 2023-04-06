# Introdução

Aqui está um codespace de exemplo para a aplicação

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://nicolasbuscarini-supreme-train-x4pqrxv4jj73vw75.github.dev/)

# Execução

vamos precisar instalar o dotnet 6.0. Execute esses comando um de cada vez:
```
wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb

sudo apt-get update
sudo apt-get install -y apt-transport-https
sudo apt-get update
sudo apt-get install -y dotnet-sdk-6.0
```
após isso verifique se foi instalado neste 

criar um network `docker network create descartec-network`

será necessário comentar este trecho de código backend/Descartec.Api/Program.cs:
![image](https://user-images.githubusercontent.com/78824150/230351005-cb6e207a-2da9-41f0-9fa7-e427a8b1b0fe.png)

Tambem ainda na Programs.cs substituir o cor com o endereço do seu codespace conforme o exemplo abaixo: 
```
builder.Services.AddCors(options =>
{
    options.AddPolicy(name: myAllowSpecificOrigins,
        policyBuilder =>
        {
            policyBuilder.WithOrigins("https://nicolasbuscarini-supreme-train-x4pqrxv4jj73vw75-5004.preview.app.github.dev");
        });
});
```

Alterar o backend/Descartec.Api/Dockerfile
```
FROM mcr.microsoft.com/dotnet/sdk:6.0.202-bullseye-slim-amd64 AS base

WORKDIR /usr/share/app
COPY . .

#CMD ["/bin/sh", "-ec", "while :; do echo '.'; sleep 6 ; done"]


RUN dotnet build


WORKDIR /usr/share/app/bin/Debug/net6.0

EXPOSE 80
EXPOSE 443

ENTRYPOINT ["dotnet", "DescarTec.Api.dll"]
```

e em backend/Descartec.Api/Dockerfile-db :
```
FROM mysql/mysql-server:8.0.20
EXPOSE 3308
ADD startup.sql /docker-entrypoint-initdb.d
```

será necessario criar um [certificado](https://github.com/DescarTec/descartec-tcc/wiki/Backend#certificados)

por fim execute os comandos a seguir 
```
docker-compose descartecbase 
dotnet ef database update
docker-compose descartecbase
```


## Erros Comuns
- permissões na pasta 📂/workspaces/descartec-tcc/backend/DescarTec.Api/.mysql-data/_data/#innodb_temp 

você pode remover esta pasta e resetar o BD utilizando este comando: `sudo rm -r <diretório /.mysql-data>`

------

- versão do dotnet ef ao executar `dotnet ef database update`

execute `dotnet new tool-manifest` no diretório do .csproj e depois `dotnet tool install dotnet-ef --version 6.0.0 --local` para instalar a versão correta do dotnet tools 

------

- conexão com o banco de dados 
```
MySqlConnector.MySqlException (0x80004005): Unable to connect to any of the specified MySQL hosts.
   at MySqlConnector.Core.ServerSession.ConnectAsync(ConnectionSettings cs, MySqlConnection connection, Int32 startTickCount, ILoadBalancer loadBalancer, IOBehavior ioBehavior, CancellationToken cancellationToken) in /_/src/MySqlConnector/Core/ServerSession.cs:line 433
```

certifique que seu appsetings.json  
o erro pode estar no campo "DefaultConnection" segue um exmplo:
```
{
  "ConnectionStrings": {
    "DefaultConnection": "server=localhost;userid=descartec;pwd=bob@123;port=3308;database=descartec;sslmode=none;AllowPublicKeyRetrieval=True;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "JWT": {
    "ValidAudience": "https://144.22.138.210:5005",
    "ValidIssuer": "http://144.22.138.210:5004",
    "Secret": "fedaf7d8863b48e197b9287d492b708e"
  }
}
```

------
