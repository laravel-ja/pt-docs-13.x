# Laravel Envoy

- [Introdução](#introduction)
- [Instalação](#installation)
- [Escrevendo Tarefas](#writing-tasks)
    - [Definindo Tarefas](#defining-tasks)
    - [Múltiplos Servidores](#multiple-servers)
    - [Configuração](#setup)
    - [Variáveis](#variables)
    - [Histórias](#stories)
    - [Hooks](#completion-hooks)
- [Executando Tarefas](#running-tasks)
    - [Confirmando a Execução da Tarefa](#confirming-task-execution)
- [Notificações](#notifications)
    - [Slack](#slack)
    - [Discord](#discord)
    - [Telegram](#telegram)
    - [Microsoft Teams](#microsoft-teams)

<a name="introduction"></a>
## Introdução

[Laravel Envoy](https://github.com/laravel/envoy) é uma ferramenta para executar tarefas comuns que você executa em seus servidores remotos. Usando a sintaxe no estilo [Blade](/docs/{{version}}/blade), você pode configurar facilmente tarefas de implantação, comandos do Artisan e muito mais. Atualmente, o Envoy é compatível apenas com os sistemas operacionais Mac e Linux. No entanto, o suporte ao Windows pode ser obtido usando o [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

<a name="installation"></a>
## Instalação

Primeiro, instale o Envoy no seu projeto usando o gerenciador de pacotes Composer:

```shell
composer require laravel/envoy --dev
```

Depois que o Envoy for instalado, o binário do Envoy estará disponível no diretório `vendor/bin` da sua aplicação:

```shell
php vendor/bin/envoy
```

<a name="writing-tasks"></a>
## Escrevendo Tarefas

<a name="defining-tasks"></a>
### Definindo Tarefas

As tarefas são o bloco de construção básico do Envoy. As tarefas definem os comandos shell que devem ser executados em seus servidores remotos quando a tarefa é invocada. Por exemplo, você pode definir uma tarefa que executa o comando `php artisan queue:restart` em todos os servidores de worker de fila da sua aplicação.

Todas as suas tarefas do Envoy devem ser definidas em um arquivo `Envoy.blade.php` na raiz da sua aplicação. Aqui está um exemplo para você começar:

```blade
@servers(['web' => ['user@192.168.1.1'], 'workers' => ['user@192.168.1.2']])

@task('restart-queues', ['on' => 'workers'])
    cd /home/user/example.com
    php artisan queue:restart
@endtask
```

Como você pode ver, um array de `@servers` é definido no topo do arquivo, permitindo que você referencie esses servidores por meio da opção `on` das declarações das suas tarefas. A declaração `@servers` deve sempre ser colocada em uma única linha. Dentro das suas declarações `@task`, você deve colocar os comandos shell que devem ser executados em seus servidores quando a tarefa é invocada.

<a name="local-tasks"></a>
#### Tarefas Locais

Você pode forçar um script a ser executado no seu computador local especificando o endereço IP do servidor como `127.0.0.1`:

```blade
@servers(['localhost' => '127.0.0.1'])
```

<a name="importing-envoy-tasks"></a>
#### Importando Tarefas do Envoy

Usando a diretiva `@import`, você pode importar outros arquivos do Envoy para que suas histórias e tarefas sejam adicionadas às suas. Depois que os arquivos forem importados, você pode executar as tarefas que eles contêm como se tivessem sido definidas no seu próprio arquivo do Envoy:

```blade
@import('vendor/package/Envoy.blade.php')
```

<a name="multiple-servers"></a>
### Múltiplos Servidores

O Envoy permite executar facilmente uma tarefa em vários servidores. Primeiro, adicione servidores adicionais à sua declaração `@servers`. Cada servidor deve receber um nome exclusivo. Depois de definir seus servidores adicionais, você pode listar cada um deles no array `on` da tarefa:

```blade
@servers(['web-1' => '192.168.1.1', 'web-2' => '192.168.1.2'])

@task('deploy', ['on' => ['web-1', 'web-2']])
    cd /home/user/example.com
    git pull origin {{ $branch }}
    php artisan migrate --force
@endtask
```

<a name="parallel-execution"></a>
#### Execução Paralela

Por padrão, as tarefas serão executadas em cada servidor em série. Em outras palavras, uma tarefa terminará de ser executada no primeiro servidor antes de prosseguir para ser executada no segundo servidor. Se você quiser executar uma tarefa em vários servidores em paralelo, adicione a opção `parallel` à declaração da sua tarefa:

```blade
@servers(['web-1' => '192.168.1.1', 'web-2' => '192.168.1.2'])

@task('deploy', ['on' => ['web-1', 'web-2'], 'parallel' => true])
    cd /home/user/example.com
    git pull origin {{ $branch }}
    php artisan migrate --force
@endtask
```

<a name="setup"></a>
### Configuração

Às vezes, você pode precisar executar código PHP arbitrário antes de executar suas tarefas do Envoy. Você pode usar a diretiva `@setup` para definir um bloco de código PHP que deve ser executado antes das suas tarefas:

```blade
@setup
    $now = new DateTime;
@endsetup
```

Se você precisar carregar outros arquivos PHP antes que sua tarefa seja executada, você pode usar a diretiva `@include` no topo do seu arquivo `Envoy.blade.php`:

```blade
@include('vendor/autoload.php')

@task('restart-queues')
    # ...
@endtask
```

<a name="variables"></a>
### Variáveis

Se necessário, você pode passar argumentos para as tarefas do Envoy especificando-os na linha de comando ao invocar o Envoy:

```shell
php vendor/bin/envoy run deploy --branch=master
```

Você pode acessar as opções dentro das suas tarefas usando a sintaxe "echo" do Blade. Você também pode definir instruções `if` do Blade e loops dentro das suas tarefas. Por exemplo, vamos verificar a presença da variável `$branch` antes de executar o comando `git pull`:

```blade
@servers(['web' => ['user@192.168.1.1']])

@task('deploy', ['on' => 'web'])
    cd /home/user/example.com

    @if ($branch)
        git pull origin {{ $branch }}
    @endif

    php artisan migrate --force
@endtask
```

<a name="stories"></a>
### Histórias

As histórias agrupam um conjunto de tarefas sob um único nome conveniente. Por exemplo, uma história `deploy` pode executar as tarefas `update-code` e `install-dependencies` listando os nomes das tarefas dentro da sua definição:

```blade
@servers(['web' => ['user@192.168.1.1']])

@story('deploy')
    update-code
    install-dependencies
@endstory

@task('update-code')
    cd /home/user/example.com
    git pull origin master
@endtask

@task('install-dependencies')
    cd /home/user/example.com
    composer install
@endtask
```

Depois que a história for escrita, você pode invocá-la da mesma maneira que invocaria uma tarefa:

```shell
php vendor/bin/envoy run deploy
```

<a name="completion-hooks"></a>
### Hooks

Quando tarefas e histórias são executadas, vários hooks são executados. Os tipos de hook com suporte do Envoy são `@before`, `@after`, `@error`, `@success` e `@finished`. Todo o código nesses hooks é interpretado como PHP e executado localmente, não nos servidores remotos com os quais suas tarefas interagem.

Você pode definir quantos de cada um desses hooks quiser. Eles serão executados na ordem em que aparecem no seu script do Envoy.

<a name="hook-before"></a>
#### `@before`

Antes de cada execução de tarefa, todos os hooks `@before` registrados no seu script do Envoy serão executados. Os hooks `@before` recebem o nome da tarefa que será executada:

```blade
@before
    if ($task === 'deploy') {
        // ...
    }
@endbefore
```

<a name="completion-after"></a>
#### `@after`

Após cada execução de tarefa, todos os hooks `@after` registrados no seu script do Envoy serão executados. Os hooks `@after` recebem o nome da tarefa que foi executada:

```blade
@after
    if ($task === 'deploy') {
        // ...
    }
@endafter
```

<a name="completion-error"></a>
#### `@error`

Após cada falha de tarefa (encerrada com um código de status maior que `0`), todos os hooks `@error` registrados no seu script do Envoy serão executados. Os hooks `@error` recebem o nome da tarefa que foi executada:

```blade
@error
    if ($task === 'deploy') {
        // ...
    }
@enderror
```

<a name="completion-success"></a>
#### `@success`

Se todas as tarefas tiverem sido executadas sem erros, todos os hooks `@success` registrados no seu script do Envoy serão executados:

```blade
@success
    // ...
@endsuccess
```

<a name="completion-finished"></a>
#### `@finished`

Depois que todas as tarefas tiverem sido executadas (independentemente do status de saída), todos os hooks `@finished` serão executados. Os hooks `@finished` recebem o código de status da tarefa concluída, que pode ser `null` ou um `integer` maior ou igual a `0`:

```blade
@finished
    if ($exitCode > 0) {
        // There were errors in one of the tasks...
    }
@endfinished
```

<a name="running-tasks"></a>
## Executando Tarefas

Para executar uma tarefa ou história definida no arquivo `Envoy.blade.php` da sua aplicação, execute o comando `run` do Envoy, passando o nome da tarefa ou história que você gostaria de executar. O Envoy executará a tarefa e exibirá a saída dos seus servidores remotos enquanto a tarefa estiver em execução:

```shell
php vendor/bin/envoy run deploy
```

<a name="confirming-task-execution"></a>
### Confirmando a Execução da Tarefa

Se você gostaria de ser solicitado a confirmar antes de executar uma determinada tarefa em seus servidores, você deve adicionar a diretiva `confirm` à declaração da sua tarefa. Essa opção é particularmente útil para operações destrutivas:

```blade
@task('deploy', ['on' => 'web', 'confirm' => true])
    cd /home/user/example.com
    git pull origin {{ $branch }}
    php artisan migrate
@endtask
```

<a name="notifications"></a>
## Notificações

<a name="slack"></a>
### Slack

O Envoy suporta o envio de notificações para o [Slack](https://slack.com) após a execução de cada tarefa. A diretiva `@slack` aceita uma URL de hook do Slack e um nome de canal / usuário. Você pode obter a URL do seu webhook criando uma integração "Incoming WebHooks" no seu painel de controle do Slack.

Você deve passar a URL completa do webhook como o primeiro argumento fornecido à diretiva `@slack`. O segundo argumento fornecido à diretiva `@slack` deve ser um nome de canal (`#channel`) ou um nome de usuário (`@user`):

```blade
@finished
    @slack('webhook-url', '#bots')
@endfinished
```

Por padrão, as notificações do Envoy enviarão uma mensagem ao canal de notificação descrevendo a tarefa que foi executada. No entanto, você pode substituir essa mensagem pela sua própria mensagem personalizada passando um terceiro argumento para a diretiva `@slack`:

```blade
@finished
    @slack('webhook-url', '#bots', 'Hello, Slack.')
@endfinished
```

<a name="discord"></a>
### Discord

O Envoy também suporta o envio de notificações para o [Discord](https://discord.com) após a execução de cada tarefa. A diretiva `@discord` aceita uma URL de hook do Discord e uma mensagem. Você pode obter a URL do seu webhook criando um "Webhook" nas Configurações do Servidor e escolhendo para qual canal o webhook deve publicar. Você deve passar a URL completa do Webhook para a diretiva `@discord`:

```blade
@finished
    @discord('discord-webhook-url')
@endfinished
```

<a name="telegram"></a>
### Telegram

O Envoy também suporta o envio de notificações para o [Telegram](https://telegram.org) após a execução de cada tarefa. A diretiva `@telegram` aceita um ID de Bot do Telegram e um ID de Chat. Você pode obter seu ID de Bot criando um novo bot usando o [BotFather](https://t.me/botfather). Você pode obter um ID de Chat válido usando o [@username_to_id_bot](https://t.me/username_to_id_bot). Você deve passar o ID completo do Bot e o ID de Chat para a diretiva `@telegram`:

```blade
@finished
    @telegram('bot-id','chat-id')
@endfinished
```

<a name="microsoft-teams"></a>
### Microsoft Teams

O Envoy também suporta o envio de notificações para o [Microsoft Teams](https://www.microsoft.com/en-us/microsoft-teams) após a execução de cada tarefa. A diretiva `@microsoftTeams` aceita um Webhook do Teams (obrigatório), uma mensagem, uma cor de tema (success, info, warning, error), e um array de opções. Você pode obter seu Webhook do Teams criando um novo [webhook de entrada](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook). A API do Teams tem muitos outros atributos para personalizar sua caixa de mensagem, como título, resumo e seções. Você pode encontrar mais informações na [documentação do Microsoft Teams](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/connectors-using?tabs=cURL#example-of-connector-message). Você deve passar a URL completa do Webhook para a diretiva `@microsoftTeams`:

```blade
@finished
    @microsoftTeams('webhook-url')
@endfinished
```
