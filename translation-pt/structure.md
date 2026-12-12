# Estrutura de Diretórios

- [Introdução](#introduction)
- [O Diretório Raiz](#the-root-directory)
    - [O Diretório `app`](#the-root-app-directory)
    - [O Diretório `bootstrap`](#the-bootstrap-directory)
    - [O Diretório `config`](#the-config-directory)
    - [O Diretório `database`](#the-database-directory)
    - [O Diretório `public`](#the-public-directory)
    - [O Diretório `resources`](#the-resources-directory)
    - [O Diretório `routes`](#the-routes-directory)
    - [O Diretório `storage`](#the-storage-directory)
    - [O Diretório `tests`](#the-tests-directory)
    - [O Diretório `vendor`](#the-vendor-directory)
- [O Diretório App](#the-app-directory)
    - [O Diretório `Broadcasting`](#the-broadcasting-directory)
    - [O Diretório `Console`](#the-console-directory)
    - [O Diretório `Events`](#the-events-directory)
    - [O Diretório `Exceptions`](#the-exceptions-directory)
    - [O Diretório `Http`](#the-http-directory)
    - [O Diretório `Jobs`](#the-jobs-directory)
    - [O Diretório `Listeners`](#the-listeners-directory)
    - [O Diretório `Mail`](#the-mail-directory)
    - [O Diretório `Models`](#the-models-directory)
    - [O Diretório `Notifications`](#the-notifications-directory)
    - [O Diretório `Policies`](#the-policies-directory)
    - [O Diretório `Providers`](#the-providers-directory)
    - [O Diretório `Rules`](#the-rules-directory)

<a name="introduction"></a>
## Introdução

A estrutura padrão de uma aplicação Laravel destina-se a fornecer um ótimo ponto de partida tanto para aplicações grandes quanto pequenas. Mas você tem liberdade para organizar sua aplicação como preferir. O Laravel praticamente não impõe restrições sobre onde uma determinada classe está localizada, desde que o Composer consiga realizar o autoload da classe.

<a name="the-root-directory"></a>
## O Diretório Raiz

<a name="the-root-app-directory"></a>
### O Diretório App

O diretório `app` contém o código central da sua aplicação. Exploraremos este diretório em mais detalhes em breve; no entanto, quase todas as classes da sua aplicação estarão neste diretório.

<a name="the-bootstrap-directory"></a>
### O Diretório Bootstrap

O diretório `bootstrap` contém o arquivo `app.php`, que inicializa o framework. Este diretório também abriga um diretório `cache`, que contém arquivos gerados pelo framework para otimização de desempenho, como os arquivos de cache de rotas e de serviços.

<a name="the-config-directory"></a>
### O Diretório Config

Como o nome sugere, o diretório `config` contém todos os arquivos de configuração da sua aplicação. É uma ótima ideia ler todos esses arquivos e se familiarizar com todas as opções disponíveis para você.

<a name="the-database-directory"></a>
### O Diretório Database

O diretório `database` contém as migrações do banco de dados, model factories e seeds da sua aplicação. Se desejar, você também pode usar este diretório para armazenar um banco de dados SQLite.

<a name="the-public-directory"></a>
### O Diretório Public

O diretório `public` contém o arquivo `index.php`, que é o ponto de entrada para todas as requisições que entram na sua aplicação e configura o autoloading. Este diretório também abriga seus assets, como imagens, JavaScript e CSS.

<a name="the-resources-directory"></a>
### O Diretório Resources

O diretório `resources` contém suas [views](/docs/{{version}}/views), bem como seus assets brutos e não compilados, como CSS ou JavaScript.

<a name="the-routes-directory"></a>
### O Diretório Routes

O diretório `routes` contém todas as definições de rotas da sua aplicação. Por padrão, o Laravel inclui dois arquivos de rotas: `web.php` e `console.php`.

O arquivo `web.php` contém as rotas que o Laravel coloca no grupo de middleware `web`, que fornece estado de sessão, proteção CSRF e criptografia de cookies. Se sua aplicação não oferece uma API RESTful stateless, todas as suas rotas provavelmente estarão definidas no arquivo `web.php`.

O arquivo `console.php` é onde você pode definir todos os seus comandos de console baseados em closures. Cada closure é vinculada a uma instância de comando, permitindo uma abordagem simples para interagir com os métodos de entrada/saída de cada comando. Mesmo que este arquivo não defina rotas HTTP, ele define pontos de entrada (rotas) baseados em console para sua aplicação. Você também pode [agendar](/docs/{{version}}/scheduling) tarefas no arquivo `console.php`.

Opcionalmente, você pode instalar arquivos de rotas adicionais para rotas de API (`api.php`) e canais de broadcasting (`channels.php`), por meio dos comandos Artisan `install:api` e `install:broadcasting`.

O arquivo `api.php` contém rotas que devem ser stateless, portanto as requisições que entram na aplicação por essas rotas devem ser autenticadas [por tokens](/docs/{{version}}/sanctum) e não terão acesso ao estado da sessão.

O arquivo `channels.php` é onde você pode registrar todos os canais de [broadcasting de eventos](/docs/{{version}}/broadcasting) suportados pela sua aplicação.

<a name="the-storage-directory"></a>
### O Diretório Storage

O diretório `storage` contém seus logs, templates Blade compilados, sessões baseadas em arquivo, caches de arquivo e outros arquivos gerados pelo framework. Este diretório é dividido em diretórios `app`, `framework` e `logs`. O diretório `app` pode ser usado para armazenar quaisquer arquivos gerados pela sua aplicação. O diretório `framework` é usado para armazenar arquivos e caches gerados pelo framework. Por fim, o diretório `logs` contém os arquivos de log da sua aplicação.

O diretório `storage/app/public` pode ser usado para armazenar arquivos gerados pelo usuário, como avatares de perfil, que devem ser acessíveis publicamente. Você deve criar um link simbólico em `public/storage` que aponte para este diretório. Você pode criar o link usando o comando Artisan `php artisan storage:link`.

<a name="the-tests-directory"></a>
### O Diretório Tests

O diretório `tests` contém seus testes automatizados. Exemplos de testes unitários e de recurso do Pest ou do PHPUnit são fornecidos prontos para uso. Cada classe de teste deve terminar com a palavra `Test`. Você pode executar seus testes usando os comandos `/vendor/bin/pest` ou `/vendor/bin/phpunit`. Ou, se preferir uma representação mais detalhada e bonita dos resultados dos testes, você pode executar seus testes usando o comando Artisan `php artisan test`.

<a name="the-vendor-directory"></a>
### O Diretório Vendor

O diretório `vendor` contém suas dependências do [Composer](https://getcomposer.org).

<a name="the-app-directory"></a>
## O Diretório App

A maior parte da sua aplicação fica no diretório `app`. Por padrão, este diretório está no namespace `App` e é carregado automaticamente pelo Composer usando o [padrão de autoloading PSR-4](https://www.php-fig.org/psr/psr-4/).

Por padrão, o diretório `app` contém os diretórios `Http`, `Models` e `Providers`. No entanto, com o tempo, uma variedade de outros diretórios será gerada dentro do diretório app conforme você usa os comandos Artisan make para gerar classes. Por exemplo, o diretório `app/Console` não existirá até que você execute o comando Artisan `make:command` para gerar uma classe de comando.

Ambos os diretórios `Console` e `Http` são explicados com mais detalhes em suas respectivas seções abaixo, mas pense nos diretórios `Console` e `Http` como formas de fornecer uma API para o núcleo da sua aplicação. O protocolo HTTP e a CLI são mecanismos para interagir com sua aplicação, mas não contêm lógica de aplicação. Em outras palavras, são duas formas de emitir comandos para sua aplicação. O diretório `Console` contém todos os seus comandos Artisan, enquanto o diretório `Http` contém seus controllers, middleware e requisições.

> [!NOTE]
> Muitas das classes no diretório `app` podem ser geradas pelo Artisan por meio de comandos. Para revisar os comandos disponíveis, execute o comando `php artisan list make` no seu terminal.

<a name="the-broadcasting-directory"></a>
### O Diretório Broadcasting

O diretório `Broadcasting` contém todas as classes de canais de broadcast da sua aplicação. Essas classes são geradas usando o comando `make:channel`. Este diretório não existe por padrão, mas será criado para você quando você criar seu primeiro canal. Para saber mais sobre canais, consulte a documentação sobre [broadcasting de eventos](/docs/{{version}}/broadcasting).

<a name="the-console-directory"></a>
### O Diretório Console

O diretório `Console` contém todos os comandos Artisan personalizados da sua aplicação. Esses comandos podem ser gerados usando o comando `make:command`.

<a name="the-events-directory"></a>
### O Diretório Events

Este diretório não existe por padrão, mas será criado para você pelos comandos Artisan `event:generate` e `make:event`. O diretório `Events` abriga [classes de eventos](/docs/{{version}}/events). Eventos podem ser usados para alertar outras partes da sua aplicação de que uma determinada ação ocorreu, proporcionando uma grande flexibilidade e desacoplamento.

<a name="the-exceptions-directory"></a>
### O Diretório Exceptions

O diretório `Exceptions` contém todas as exceções personalizadas da sua aplicação. Essas exceções podem ser geradas usando o comando `make:exception`.

<a name="the-http-directory"></a>
### O Diretório Http

O diretório `Http` contém seus controllers, middleware e requisições de formulário. Quase toda a lógica para lidar com requisições que entram na sua aplicação será colocada neste diretório.

<a name="the-jobs-directory"></a>
### O Diretório Jobs

Este diretório não existe por padrão, mas será criado para você se você executar o comando Artisan `make:job`. O diretório `Jobs` abriga os [jobs enfileiráveis](/docs/{{version}}/queues) da sua aplicação. Os jobs podem ser enfileirados pela sua aplicação ou executados de forma síncrona dentro do ciclo de vida da requisição atual. Jobs executados de forma síncrona durante a requisição atual são às vezes chamados de "commands", pois são uma implementação do [padrão command](https://en.wikipedia.org/wiki/Command_pattern).

<a name="the-listeners-directory"></a>
### O Diretório Listeners

Este diretório não existe por padrão, mas será criado para você se você executar os comandos Artisan `event:generate` ou `make:listener`. O diretório `Listeners` contém as classes que lidam com seus [eventos](/docs/{{version}}/events). Listeners de eventos recebem uma instância de evento e executam lógica em resposta ao disparo do evento. Por exemplo, um evento `UserRegistered` pode ser tratado por um listener `SendWelcomeEmail`.

<a name="the-mail-directory"></a>
### O Diretório Mail

Este diretório não existe por padrão, mas será criado para você se você executar o comando Artisan `make:mail`. O diretório `Mail` contém todas as suas [classes que representam e-mails](/docs/{{version}}/mail) enviados pela sua aplicação. Objetos Mail permitem encapsular toda a lógica de construção de um e-mail em uma única classe simples que pode ser enviada usando o método `Mail::send`.

<a name="the-models-directory"></a>
### O Diretório Models

O diretório `Models` contém todas as suas [classes de modelos Eloquent](/docs/{{version}}/eloquent). O ORM Eloquent incluído no Laravel fornece uma implementação ActiveRecord bonita e simples para trabalhar com seu banco de dados. Cada tabela do banco de dados tem um "Model" correspondente usado para interagir com essa tabela. Models permitem consultar dados nas suas tabelas, bem como inserir novos registros na tabela.

<a name="the-notifications-directory"></a>
### O Diretório Notifications

Este diretório não existe por padrão, mas será criado para você se você executar o comando Artisan `make:notification`. O diretório `Notifications` contém todas as [notificações](/docs/{{version}}/notifications) "transacionais" enviadas pela sua aplicação, como notificações simples sobre eventos que acontecem dentro da sua aplicação. O recurso de notificações do Laravel abstrai o envio de notificações por meio de uma variedade de drivers, como e-mail, Slack ou SMS, ou o armazenamento em um banco de dados.

<a name="the-policies-directory"></a>
### O Diretório Policies

Este diretório não existe por padrão, mas será criado para você se você executar o comando Artisan `make:policy`. O diretório `Policies` contém as [classes de políticas de autorização](/docs/{{version}}/authorization) da sua aplicação. Policies são usadas para determinar se um usuário pode executar uma determinada ação em um recurso.

<a name="the-providers-directory"></a>
### O Diretório Providers

O diretório `Providers` contém todos os [service providers](/docs/{{version}}/providers) da sua aplicação. Service providers inicializam sua aplicação vinculando serviços no service container, registrando eventos ou executando qualquer outra tarefa para preparar sua aplicação para requisições recebidas.

Em uma aplicação Laravel nova, este diretório já conterá o `AppServiceProvider`. Você tem liberdade para adicionar seus próprios providers a este diretório conforme necessário.

<a name="the-rules-directory"></a>
### O Diretório Rules

Este diretório não existe por padrão, mas será criado para você se você executar o comando Artisan `make:rule`. O diretório `Rules` contém os objetos de regras de validação personalizadas da sua aplicação. Rules são usadas para encapsular a lógica de validação complicada em um objeto simples. Para mais informações, consulte a [documentação de validação](/docs/{{version}}/validation).
