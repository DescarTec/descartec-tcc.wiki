Página dedicada para descrever o desenvolvimento e execução do frontend

# Tecnologias Utilizadas

O Frontend da aplicação foi desenvolvido utilizando as seguintes tecnologias:

Tecnologia | Versão
:--: | :--:
Angular/CLI | 15.2.4
Bootstrap | 5.0.1


O Angular CLI é uma ferramenta de linha de comando que facilita a criação, o desenvolvimento e o teste de aplicativos Angular. Já o Bootstrap é um framework CSS que auxilia na criação de interfaces responsivas e elegantes para a web.
Ambas as tecnologias foram escolhidas por sua popularidade e suporte pela comunidade de desenvolvimento, além de fornecerem um ambiente seguro e escalável para a criação de interfaces de usuário modernas e atraentes. Além disso, a versão mais recente do Angular CLI (15.2.4) traz diversas melhorias e recursos novos, permitindo uma experiência ainda mais agradável para o desenvolvedor.

O Bootstrap, por sua vez, é um framework CSS popular e amplamente utilizado que fornece componentes e estilos pré-definidos para ajudar na criação de interfaces responsivas e visualmente atraentes. Além disso, o Bootstrap é compatível com o Angular e pode ser facilmente integrado a aplicativos Angular.

## Instalação do Angular

Para instalar o Angular CLI, siga os seguintes passos:
Certifique-se de que o Node.js e o npm (Node Package Manager) estão instalados em seu computador. Para verificar, abra o terminal ou prompt de comando e execute os seguintes comandos:
`node -v`
`npm -v`
Se ambos retornarem uma versão, significa que o Node.js e o npm estão instalados.
Abra o terminal ou prompt de comando e execute o seguinte comando para instalar o Angular CLI globalmente: `npm install -g @angular/cli`. Este comando instalará a versão mais recente do Angular CLI.Após a instalação, verifique se o Angular CLI foi instalado corretamente, executando o seguinte comando no terminal: `ng version`. Este comando exibirá a versão do Angular CLI instalada.
Com o Angular CLI instalado, você está pronto para criar e executar projetos Angular.
Após instalar o Node.js e NPM, você pode abrir o terminal e navegar até o diretório raiz do projeto. Em seguida, execute o seguinte comando:`npm install`
Esse comando instalará todas as dependências listadas no arquivo package.json e suas respectivas versões. Ele também criará um diretório chamado node_modules que contém todos os pacotes instalados.

# Execução

Após a conclusão do processo de instalação, você pode iniciar o servidor local do Angular usando o seguinte comando: `ng serve -o --port 5600`
Este comando iniciará o servidor de desenvolvimento do Angular em http://localhost:5600/. Você poderá visualizar a aplicação em seu navegador a partir deste endereço.

# GitHub Pages

O GitHub Pages é um serviço gratuito de hospedagem de sites estáticos que permite que desenvolvedores hospedem seus sites diretamente em seus repositórios GitHub. Isso significa que você pode implantar um aplicativo Angular no GitHub Pages e torná-lo acessível publicamente na web sem precisar se preocupar com hospedagem e servidores dedicados.

Para implantar um site no GitHub Pages, é necessário criar uma branch separada para os deploys, geralmente chamada de "gh-pages". É nessa branch que o site será criado e publicado.

No caso deste projeto, a branch utilizada para deploys é a "[gh-pages](https://github.com/DescarTec/descartec-tcc/tree/gh-pages)" e o comando utilizado para iniciar o deploy é o seguinte: `ng deploy --base-href=https://descartec.github.io/descartec-tcc/`. É possível visualizar a atividade de deploys na página de "[deployments](https://github.com/DescarTec/descartec-tcc/deployments/activity_log?environment=github-pages)" do repositório. O site implantado pode ser acessado através do link https://descartec.github.io/descartec-tcc/.

