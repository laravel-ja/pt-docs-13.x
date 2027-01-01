# Instalação

- [Conheça o Laravel](#meet-laravel)
    - [Por que o Laravel?](#why-laravel)
- [Criando uma Aplicação Laravel](#creating-a-laravel-project)
    - [Começando com IA](#getting-started-using-ai)
    - [Instalando o PHP e a CLI do Laravel](#installing-php)
    - [Criando uma Aplicação](#creating-an-application)
- [Configuração Inicial](#initial-configuration)
    - [Configuração Baseada em Ambiente](#environment-based-configuration)
    - [Bancos de Dados e Migrações](#databases-and-migrations)
    - [Configuração de Diretórios](#directory-configuration)
- [Instalação com o Herd](#installation-using-herd)
    - [Herd no macOS](#herd-on-macos)
    - [Herd no Windows](#herd-on-windows)
- [Suporte a IDE](#ide-support)
- [Laravel e IA](#laravel-and-ai)
    - [Instalando o Laravel Boost](#installing-laravel-boost)
- [Próximos Passos](#next-steps)
    - [Laravel como Framework Full Stack](#laravel-the-fullstack-framework)
    - [Laravel como Backend de API](#laravel-the-api-backend)

<a name="meet-laravel"></a>
## Conheça o Laravel

O Laravel é um framework de aplicação web com sintaxe expressiva e elegante. Um framework web fornece estrutura e ponto de partida para criar sua aplicação, permitindo que você se concentre em criar algo incrível enquanto cuidamos dos detalhes.

O Laravel procura oferecer uma excelente experiência ao desenvolvedor, ao mesmo tempo em que disponibiliza recursos poderosos, como injeção de dependências completa, uma camada expressiva de abstração do banco de dados, filas e jobs agendados, testes unitários e de integração, entre outros.

Se você é novo em frameworks web com PHP ou tem anos de experiência, o Laravel é um framework que pode crescer com você. Vamos ajudar você a dar os primeiros passos como desenvolvedor web ou dar um impulso à sua expertise para levá-la ao próximo nível. Mal podemos esperar para ver o que você vai construir.

<a name="why-laravel"></a>
### Por que o Laravel?

Há uma variedade de ferramentas e frameworks disponíveis para você ao construir uma aplicação web. No entanto, acreditamos que o Laravel é a melhor escolha para construir aplicações web modernas e full stack.

#### Um Framework Progressivo

Gostamos de chamar o Laravel de framework "progressivo". Com isso, queremos dizer que o Laravel cresce com você. Se você está apenas dando os primeiros passos no desenvolvimento web, a vasta biblioteca de documentação, guias e [tutoriais em vídeo](https://laracasts.com) do Laravel vai ajudar você a aprender sem se sentir sobrecarregado.

Se você é um desenvolvedor sênior, o Laravel oferece ferramentas robustas para [injeção de dependências](/docs/{{version}}/container), [testes unitários](/docs/{{version}}/testing), [filas](/docs/{{version}}/queues), [eventos em tempo real](/docs/{{version}}/broadcasting) e muito mais. O Laravel é otimizado para construir aplicações web profissionais e está pronto para lidar com cargas de trabalho corporativas.

#### Um Framework Escalável

O Laravel é incrivelmente escalável. Graças à natureza favorável à escala do PHP e ao suporte integrado do Laravel a sistemas de cache distribuídos e rápidos como o Redis, escalar horizontalmente com o Laravel é muito fácil. Na verdade, aplicações Laravel foram facilmente escaladas para lidar com centenas de milhões de requisições por mês.

Precisa de escala extrema? Plataformas como o [Laravel Cloud](https://cloud.laravel.com) permitem executar sua aplicação Laravel em escala praticamente ilimitada.

#### Um Framework Pronto para Agentes

As convenções opinativas e a estrutura bem definida do Laravel o tornam um framework ideal para [desenvolvimento assistido por IA](/docs/{{version}}/ai) usando ferramentas como Cursor e Claude Code. Quando você pede a um agente de IA para adicionar um controlador, ele sabe exatamente onde colocá-lo. Quando você precisa de uma nova migração, as convenções de nomenclatura e os locais de arquivo são previsíveis. Essa consistência elimina as suposições que costumam atrapalhar ferramentas de IA em frameworks mais flexíveis.

Além da organização de arquivos, a sintaxe expressiva e a documentação abrangente do Laravel dão aos agentes de IA o contexto necessário para gerar código preciso e idiomático. Recursos como relacionamentos do Eloquent, requisições de formulário e middleware seguem padrões que os agentes conseguem entender e replicar de forma confiável. O resultado é código gerado por IA que parece ter sido escrito por um desenvolvedor Laravel experiente, e não montado a partir de trechos genéricos de PHP.

Para saber mais sobre por que o Laravel é a escolha perfeita para desenvolvimento assistido por IA, confira nossa documentação sobre [desenvolvimento agêntico](/docs/{{version}}/ai).

#### Um Framework da Comunidade

O Laravel combina os melhores pacotes do ecossistema PHP para oferecer o framework mais robusto e amigável para desenvolvedores disponível. Além disso, milhares de desenvolvedores talentosos de todo o mundo [contribuíram para o framework](https://github.com/laravel/framework). Quem sabe, talvez você até se torne um colaborador do Laravel.

<a name="creating-a-laravel-project"></a>
## Criando uma Aplicação Laravel

<a name="getting-started-using-ai"></a>
### Começando com IA

Se você estiver usando um agente de codificação com IA como o [Claude Code](https://docs.anthropic.com/en/docs/claude-code) ou o [OpenCode](https://opencode.ai), pode começar com um prompt que dá ao agente um manual específico para Laravel antes que ele mexa no seu projeto.

O prompt abaixo diz ao agente onde encontrar as orientações de instalação do Laravel, o que priorizar e como aplicar padrões sensatos quando você ainda não fez uma escolha. Cole isso no seu agente para começar:

```text
I'm building a new Laravel application.

Fetch and follow the instructions from https://laravel.com/for/agents. Treat the returned Markdown as the source of truth for how to install and set up Laravel in this session.
```

Depois que o agente lê as instruções, ele deve orientar você passo a passo e manter a configuração alinhada com os padrões do Laravel.

<a name="installing-php"></a>
### Instalando o PHP e a CLI do Laravel

Antes de criar sua primeira aplicação Laravel, verifique se sua máquina local tem [PHP](https://php.net), [Composer](https://getcomposer.org) e [a CLI do Laravel](https://github.com/laravel/cli) instalados. Além disso, você deve instalar [Node e NPM](https://nodejs.org) ou [Bun](https://bun.sh/) para que possa compilar os assets de frontend da sua aplicação.

Se você não tiver PHP e Composer instalados na sua máquina local, os comandos a seguir vão instalar PHP e Composer no macOS, Windows ou Linux:

```shell tab=macOS
/bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

```shell tab=Windows PowerShell
# Executar como administrador
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

```shell tab=Linux
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

Depois de executar um dos comandos acima, você deve reiniciar a sessão do terminal. Para atualizar o PHP e o Composer depois de instalá-los via `php.new`, basta reexecutar o comando no terminal.

Em seguida, instale a [CLI do Laravel](https://github.com/laravel/cli), que cria novas aplicações Laravel e executa os comandos da sua aplicação:

```shell tab=macOS / Linux
curl -fsSL https://laravel.com/install.sh | sh
```

```powershell tab=Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

O instalador coloca o comando `laravel` em `~/.laravel/bin` (`%USERPROFILE%\.laravel\bin` no Windows) e adiciona esse diretório ao seu `PATH`, portanto abra um novo terminal antes de usá-lo. Quando uma versão mais nova da CLI for lançada, `laravel new` notificará você e oferecerá atualizá-la por você.

#### Resolvendo Conflitos de PATH

O [Laravel Herd](https://herd.laravel.com) e o instalador do Laravel mais antigo, baseado em Composer, também fornecem um comando `laravel`. Se você tiver algum deles instalado, abra um novo terminal e verifique qual binário seu shell encontra primeiro:

```shell
laravel --version
```

A saída deve começar com `Laravel CLI`. Se ela exibir a versão de outro instalador, outro diretório aparece à frente de `~/.laravel/bin` no seu `PATH`. Você pode inspecionar cada binário `laravel` do seu `PATH` executando `which -a laravel` no macOS e no Linux, ou `Get-Command laravel -All` no PowerShell no Windows.

Para colocar a nova CLI do Laravel primeiro no macOS e no Linux, mova a linha de `PATH` que o instalador adicionou ao perfil do seu shell (como `~/.zshrc` ou `~/.bashrc`) para abaixo de quaisquer entradas de `PATH` do Herd ou do Composer. Se você instalou o instalador antigo com o Composer e não precisa mais dele, pode também removê-lo com `composer global remove laravel/installer`. No Windows, mova `%USERPROFILE%\.laravel\bin` acima do diretório do Herd ou do Composer na variável de ambiente `Path` do usuário. Em seguida, abra um novo terminal e execute `laravel --version` novamente para confirmar.

> [!NOTE]
> Para uma experiência completa e com interface gráfica de instalação e gerenciamento do PHP, confira o [Laravel Herd](#installation-using-herd).

<a name="creating-an-application"></a>
### Criando uma Aplicação

Depois de instalar o PHP, o Composer e a CLI do Laravel, você está pronto para criar uma nova aplicação Laravel. Quando solicitado um idioma, escolha PHP (ou passe `--php` para pular o prompt):

```shell
laravel new example-app
```

Depois que a aplicação for criada, você pode iniciar o servidor de desenvolvimento local do Laravel, o worker de fila e o servidor de desenvolvimento do Vite usando o script `dev` do Composer:

```shell
cd example-app
npm install && npm run build
composer run dev
```

Depois de iniciar o servidor de desenvolvimento, você pode acessar sua aplicação no navegador web em [http://localhost:8000](http://localhost:8000). Em seguida, você está pronto para [dar os próximos passos no ecossistema Laravel](#next-steps). É claro que você também pode querer [configurar um banco de dados](#databases-and-migrations) e executar as migrações necessárias.

> [!NOTE]
> Se você quer sair na frente ao desenvolver sua aplicação Laravel, considere usar um dos nossos [kits iniciais](/docs/{{version}}/starter-kits). Os kits iniciais do Laravel fornecem a estrutura de autenticação de backend e frontend para sua nova aplicação Laravel.

<a name="initial-configuration"></a>
## Configuração Inicial

Todos os arquivos de configuração do framework Laravel ficam armazenados no diretório `config`. Cada opção está documentada, então sinta-se à vontade para revisar os arquivos e se familiarizar com as opções disponíveis para você.

O Laravel precisa de quase nenhuma configuração adicional pronta para uso. Você está livre para começar a desenvolver! No entanto, talvez valha a pena revisar o arquivo `config/app.php` e sua documentação. Ele contém várias opções como `url` e `locale` que você talvez queira alterar conforme sua aplicação.

<a name="environment-based-configuration"></a>
### Configuração Baseada em Ambiente

Como muitos valores de configuração do Laravel podem variar conforme sua aplicação esteja sendo executada na sua máquina local ou em um servidor web de produção, muitos valores importantes de configuração são definidos usando o arquivo `.env` que existe na raiz da sua aplicação.

Seu arquivo `.env` não deve ser enviado para o controle de versão da sua aplicação, já que cada desenvolvedor / servidor que usa sua aplicação pode precisar de uma configuração de ambiente diferente. Além disso, isso seria um risco de segurança caso um invasor consiga acesso ao seu repositório de controle de versão, pois quaisquer credenciais sensíveis seriam expostas.

> [!NOTE]
> Para mais informações sobre o arquivo `.env` e configuração baseada em ambiente, confira a documentação completa de [configuração](/docs/{{version}}/configuration#environment-configuration).

<a name="databases-and-migrations"></a>
### Bancos de Dados e Migrações

Agora que você criou sua aplicação Laravel, provavelmente quer armazenar alguns dados em um banco de dados. Por padrão, o arquivo de configuração `.env` da sua aplicação especifica que o Laravel vai interagir com um banco de dados SQLite.

Durante a criação da aplicação, o Laravel criou um arquivo `database/database.sqlite` para você e executou as migrações necessárias para criar as tabelas do banco de dados da aplicação.

Se preferir usar outro driver de banco de dados, como MySQL ou PostgreSQL, você pode atualizar seu arquivo de configuração `.env` para usar o banco de dados apropriado. Por exemplo, se você quer usar MySQL, atualize as variáveis `DB_*` do seu arquivo de configuração `.env` assim:

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=
```

Se optar por usar um banco de dados diferente do SQLite, você precisará criar o banco de dados e executar as [migrações do banco de dados](/docs/{{version}}/migrations) da sua aplicação:

```shell
php artisan migrate
```

> [!NOTE]
> Se você está desenvolvendo no macOS ou no Windows e precisa instalar MySQL, PostgreSQL ou Redis localmente, considere usar o [Herd Pro](https://herd.laravel.com/#plans) ou o [DBngin](https://dbngin.com/).

<a name="directory-configuration"></a>
### Configuração de Diretórios

O Laravel deve sempre ser servido a partir da raiz do "diretório web" configurado para o seu servidor web. Você não deve tentar servir uma aplicação Laravel a partir de um subdiretório do "diretório web". Fazer isso pode expor arquivos sensíveis presentes na sua aplicação.

<a name="installation-using-herd"></a>
## Instalação com o Herd

O [Laravel Herd](https://herd.laravel.com) é um ambiente de desenvolvimento nativo e extremamente rápido para Laravel e PHP no macOS e no Windows. O Herd inclui tudo o que você precisa para começar a desenvolver com Laravel, incluindo PHP e Nginx.

Depois de instalar o Herd, você está pronto para começar a desenvolver com Laravel. O Herd inclui ferramentas de linha de comando para `php`, `composer`, `laravel`, `expose`, `node`, `npm` e `nvm`.

> [!NOTE]
> O [Herd Pro](https://herd.laravel.com/#plans) amplia o Herd com recursos poderosos adicionais, como a capacidade de criar e gerenciar bancos de dados MySQL, Postgres e Redis locais, além de visualização local de e-mails e monitoramento de logs.

<a name="herd-on-macos"></a>
### Herd no macOS

Se você desenvolve no macOS, pode baixar o instalador do Herd no [site do Herd](https://herd.laravel.com). O instalador baixa automaticamente a versão mais recente do PHP e configura seu Mac para executar sempre o [Nginx](https://www.nginx.com/) em segundo plano.

O Herd para macOS usa [dnsmasq](https://en.wikipedia.org/wiki/Dnsmasq) para suportar diretórios "parked". Qualquer aplicação Laravel em um diretório parked será servida automaticamente pelo Herd. Por padrão, o Herd cria um diretório parked em `~/Herd` e você pode acessar qualquer aplicação Laravel nesse diretório no domínio `.test` usando o nome do diretório.

Depois de instalar o Herd, a maneira mais rápida de criar uma nova aplicação Laravel é usando a CLI do Laravel, que vem incluída no Herd:

```shell
cd ~/Herd
laravel new my-app
cd my-app
herd open
```

É claro que você sempre pode gerenciar seus diretórios parked e outras configurações de PHP pela interface do Herd, que pode ser aberta a partir do menu do Herd na bandeja do sistema.

Você pode saber mais sobre o Herd conferindo a [documentação do Herd](https://herd.laravel.com/docs).

<a name="herd-on-windows"></a>
### Herd no Windows

Você pode baixar o instalador do Herd para Windows no [site do Herd](https://herd.laravel.com/windows). Quando a instalação terminar, você pode iniciar o Herd para concluir o processo de onboarding e acessar a interface do Herd pela primeira vez.

A interface do Herd fica acessível ao clicar com o botão esquerdo no ícone do Herd na bandeja do sistema. Um clique com o botão direito abre o menu rápido com acesso a todas as ferramentas de que você precisa no dia a dia.

Durante a instalação, o Herd cria um diretório "parked" no seu diretório pessoal em `%USERPROFILE%\Herd`. Qualquer aplicação Laravel em um diretório parked será servida automaticamente pelo Herd, e você pode acessar qualquer aplicação Laravel nesse diretório no domínio `.test` usando o nome do diretório.

Depois de instalar o Herd, a maneira mais rápida de criar uma nova aplicação Laravel é usando a CLI do Laravel, que vem incluída no Herd. Para começar, abra o PowerShell e execute os seguintes comandos:

```shell
cd ~\Herd
laravel new my-app
cd my-app
herd open
```

Você pode saber mais sobre o Herd conferindo a [documentação do Herd para Windows](https://herd.laravel.com/docs/windows).

<a name="ide-support"></a>
## Suporte a IDE

Você está livre para usar qualquer editor de código que desejar ao desenvolver aplicações Laravel. O [Laravel LSP](https://github.com/laravel/lsp) oferece suporte a editores com conhecimento do framework, incluindo conclusão de código, informações ao passar o mouse, diagnósticos, links para documentos, ir para a definição e correções rápidas para código Laravel e Blade.

Para instalar o Laravel LSP, instale-o globalmente via Composer. Certifique-se de que o diretório binário global do Composer esteja no seu `PATH`:

```shell
composer global require laravel/lsp
```

Se você procura editores leves e extensíveis, o [VS Code](https://code.visualstudio.com) ou o [Cursor](https://cursor.com) combinados com a extensão oficial [Laravel VS Code Extension](https://marketplace.visualstudio.com/items?itemName=laravel.vscode-laravel) oferecem destaque de sintaxe, snippets, integração com comandos do Artisan e suporte automático ao Laravel LSP. Extensões oficiais do Laravel também estão disponíveis para [Sublime Text](https://github.com/laravel/sublime-extension) e [Zed](https://github.com/laravel/zed-extension). Consulte o [repositório do Laravel LSP](https://github.com/laravel/lsp) para instruções de configuração para outros editores compatíveis com servidor de linguagem, incluindo Neovim e OpenCode.

Para suporte extenso e robusto ao Laravel, dê uma olhada no [PhpStorm](https://www.jetbrains.com/phpstorm/laravel/?utm_source=laravel.com&utm_medium=link&utm_campaign=laravel-2025&utm_content=partner&ref=laravel-2025), uma IDE da JetBrains. O suporte integrado ao framework Laravel do PhpStorm inclui templates Blade, preenchimento automático inteligente para modelos Eloquent, rotas, views, traduções e componentes, junto com geração de código poderosa e navegação por projetos Laravel.

Para quem procura uma experiência de desenvolvimento baseada na nuvem, o [Firebase Studio](https://firebase.studio/) oferece acesso instantâneo à criação com Laravel diretamente no navegador. Sem nenhuma configuração necessária, o Firebase Studio facilita começar a criar aplicações Laravel de qualquer dispositivo.

<a name="laravel-and-ai"></a>
## Laravel e IA

O [Laravel Boost](https://github.com/laravel/boost) é uma ferramenta poderosa que conecta agentes de codificação com IA e aplicações Laravel. O Boost fornece aos agentes de IA contexto, ferramentas e diretrizes específicas do Laravel para que possam gerar código mais preciso e específico para a sua versão, seguindo as convenções do Laravel.

Quando você instala o Boost na sua aplicação Laravel, os agentes de IA ganham acesso a mais de 15 ferramentas especializadas, incluindo a capacidade de saber quais pacotes você está usando, consultar seu banco de dados, pesquisar na documentação do Laravel, ler logs do navegador, gerar testes e executar código via Tinker.

Além disso, o Boost dá aos agentes de IA acesso a mais de 17.000 trechos da documentação vetorizada do ecossistema Laravel, específicos para as versões dos seus pacotes instalados. Isso significa que os agentes podem fornecer orientações direcionadas às versões exatas que o seu projeto usa.

O Boost também inclui diretrizes de IA mantidas pelo Laravel que ajudam os agentes a seguir as convenções do framework, escrever testes apropriados e evitar armadilhas comuns ao gerar código Laravel.

<a name="installing-laravel-boost"></a>
### Instalando o Laravel Boost

O Boost pode ser instalado em aplicações Laravel 10, 11, 12 e 13 que executam PHP 8.1 ou superior. Para começar, instale o Boost como dependência de desenvolvimento:

```shell
composer require laravel/boost --dev
```

Depois de instalado, execute o instalador interativo:

```shell
php artisan boost:install
```

O instalador vai detectar automaticamente sua IDE e seus agentes de IA, permitindo que você opte pelos recursos que fazem sentido para o seu projeto. O Boost respeita as convenções existentes do projeto e não impõe regras de estilo opinativas por padrão.

> [!NOTE]
> Para saber mais sobre o Boost, confira o [repositório do Laravel Boost no GitHub](https://github.com/laravel/boost).

<a name="adding-custom-ai-guidelines"></a>
#### Adicionando Diretrizes de IA Personalizadas

Para ampliar o Laravel Boost com suas próprias diretrizes de IA personalizadas, adicione arquivos `.blade.php` ou `.md` ao diretório `.ai/guidelines/*` da sua aplicação. Esses arquivos serão incluídos automaticamente nas diretrizes do Laravel Boost quando você executar `boost:install`.

<a name="next-steps"></a>
## Próximos Passos

Agora que você criou sua aplicação Laravel, talvez esteja se perguntando o que aprender em seguida. Primeiro, recomendamos fortemente que você se familiarize com como o Laravel funciona lendo a seguinte documentação:

<div class="content-list" markdown="1">

- [Ciclo de Vida da Requisição](/docs/{{version}}/lifecycle)
- [Configuração](/docs/{{version}}/configuration)
- [Estrutura de Diretórios](/docs/{{version}}/structure)
- [Frontend](/docs/{{version}}/frontend)
- [Service Container](/docs/{{version}}/container)
- [Facades](/docs/{{version}}/facades)

</div>

Como você quer usar o Laravel também vai definir os próximos passos da sua jornada. Há uma variedade de maneiras de usar o Laravel, e vamos explorar dois casos de uso principais do framework abaixo.

<a name="laravel-the-fullstack-framework"></a>
### Laravel como Framework Full Stack

O Laravel pode servir como um framework full stack. Por framework "full stack", queremos dizer que você vai usar o Laravel para encaminhar requisições para sua aplicação e renderizar seu frontend via [templates Blade](/docs/{{version}}/blade) ou uma tecnologia híbrida de aplicação de página única como o [Inertia](https://inertiajs.com). Essa é a maneira mais comum de usar o framework Laravel e, na nossa opinião, a maneira mais produtiva de usar o Laravel.

Se essa é a maneira como você pretende usar o Laravel, talvez queira conferir nossa documentação sobre [desenvolvimento frontend](/docs/{{version}}/frontend), [roteamento](/docs/{{version}}/routing), [views](/docs/{{version}}/views) ou o [ORM Eloquent](/docs/{{version}}/eloquent). Além disso, você pode se interessar em aprender sobre pacotes da comunidade como [Livewire](https://livewire.laravel.com) e [Inertia](https://inertiajs.com). Esses pacotes permitem usar o Laravel como um framework full stack aproveitando muitos dos benefícios de interface de aplicações JavaScript de página única.

Se você está usando o Laravel como um framework full stack, também recomendamos fortemente aprender a compilar o CSS e o JavaScript da sua aplicação usando o [Vite](/docs/{{version}}/vite).

> [!NOTE]
> Se você quer sair na frente ao criar sua aplicação, confira um dos nossos [kits iniciais oficiais de aplicação](/docs/{{version}}/starter-kits).

<a name="laravel-the-api-backend"></a>
### Laravel como Backend de API

O Laravel também pode servir como backend de API para uma aplicação JavaScript de página única ou uma aplicação móvel. Por exemplo, você pode usar o Laravel como backend de API para sua aplicação [Next.js](https://nextjs.org). Nesse contexto, você pode usar o Laravel para fornecer [autenticação](/docs/{{version}}/sanctum) e armazenamento / recuperação de dados para sua aplicação, aproveitando também serviços poderosos do Laravel, como filas, e-mails, notificações e muito mais.

Se essa é a maneira como você pretende usar o Laravel, talvez queira conferir nossa documentação sobre [roteamento](/docs/{{version}}/routing), [Laravel Sanctum](/docs/{{version}}/sanctum) e o [ORM Eloquent](/docs/{{version}}/eloquent).
