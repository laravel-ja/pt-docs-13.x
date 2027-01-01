# Logging

- [Introdução](#introduction)
- [Configuração](#configuration)
    - [Drivers de Canal Disponíveis](#available-channel-drivers)
    - [Pré-requisitos de Canal](#channel-prerequisites)
    - [Avisos de Descontinuação em Logging](#logging-deprecation-warnings)
- [Construindo Pilhas de Log](#building-log-stacks)
- [Escrevendo Mensagens de Log](#writing-log-messages)
    - [Informações de Contexto](#contextual-information)
    - [Escrevendo em Canais Específicos](#writing-to-specific-channels)
- [Personalização de Canal Monolog](#monolog-channel-customization)
    - [Personalizando o Monolog para Canais](#customizing-monolog-for-channels)
    - [Criando Canais de Manipulador Monolog](#creating-monolog-handler-channels)
    - [Criando Canais Personalizados via Factories](#creating-custom-channels-via-factories)
- [Acompanhando Mensagens de Log com o Pail](#tailing-log-messages-using-pail)
    - [Instalação](#pail-installation)
    - [Uso](#pail-usage)
    - [Filtrando Logs](#pail-filtering-logs)

<a name="introduction"></a>
## Introdução

Para ajudar você a saber mais sobre o que está acontecendo na sua aplicação, o Laravel fornece serviços robustos de logging que permitem registrar mensagens em arquivos, no log de erros do sistema e até mesmo no Slack para notificar toda a sua equipe.

O logging do Laravel é baseado em "canais". Cada canal representa uma forma específica de escrever informações de log. Por exemplo, o canal `single` escreve os arquivos de log em um único arquivo de log, enquanto o canal `slack` envia mensagens de log para o Slack. As mensagens de log podem ser escritas em vários canais, de acordo com a gravidade delas.

Por baixo dos panos, o Laravel usa a biblioteca [Monolog](https://github.com/Seldaek/monolog), que oferece suporte a uma variedade de manipuladores de log poderosos. O Laravel torna muito fácil configurar esses manipuladores, permitindo combiná-los como quiser para personalizar o tratamento de log da sua aplicação.

<a name="configuration"></a>
## Configuração

Todas as opções de configuração que controlam o comportamento de logging da sua aplicação ficam no arquivo de configuração `config/logging.php`. Esse arquivo permite configurar os canais de log da sua aplicação, então não deixe de revisar cada um dos canais disponíveis e suas opções. Vamos revisar algumas opções comuns abaixo.

Por padrão, o Laravel usará o canal `stack` ao registrar mensagens. O canal `stack` é usado para agregar vários canais de log em um único canal. Para obter mais informações sobre como construir pilhas, consulte a [documentação abaixo](#building-log-stacks).

<a name="available-channel-drivers"></a>
### Drivers de Canal Disponíveis

Cada canal de log é alimentado por um "driver". O driver determina como e onde a mensagem de log é realmente registrada. Os drivers de canal de log a seguir estão disponíveis em todas as aplicações Laravel. A entrada da maioria desses drivers já está presente no arquivo de configuração `config/logging.php` da sua aplicação, então não deixe de revisar esse arquivo para se familiarizar com o conteúdo dele:

<div class="overflow-auto">

| Nome | Descrição |
| ------------ | -------------------------------------------------------------------- |
| `custom` | Um driver que chama uma factory especificada para criar um canal. |
| `daily` | Um driver Monolog baseado em `RotatingFileHandler` que faz rotação diariamente. |
| `monthly` | Um driver Monolog baseado em `RotatingFileHandler` que faz rotação mensalmente. |
| `errorlog` | Um driver Monolog baseado em `ErrorLogHandler`. |
| `monolog` | Um driver de factory Monolog que pode usar qualquer manipulador Monolog suportado. |
| `single` | Um canal de logger baseado em um único arquivo ou caminho (`StreamHandler`). |
| `slack` | Um driver Monolog baseado em `SlackWebhookHandler`. |
| `stack` | Um wrapper para facilitar a criação de canais "multicanal". |
| `syslog` | Um driver Monolog baseado em `SyslogHandler`. |

</div>

> [!NOTE]
> Consulte a documentação sobre [personalização avançada de canais](#monolog-channel-customization) para saber mais sobre os drivers `monolog` e `custom`.

<a name="configuring-the-channel-name"></a>
#### Configurando o Nome do Canal

Por padrão, o Monolog é instanciado com um "nome de canal" que corresponde ao ambiente atual, como `production` ou `local`. Para alterar esse valor, você pode adicionar uma opção `name` à configuração do seu canal:

```php
'stack' => [
    'driver' => 'stack',
    'name' => 'channel-name',
    'channels' => ['single', 'slack'],
],
```

<a name="channel-prerequisites"></a>
### Pré-requisitos de Canal

<a name="configuring-the-single-daily-and-monthly-channels"></a>
#### Configurando os Canais Single, Daily e Monthly

Os canais `single`, `daily` e `monthly` têm três opções de configuração opcionais: `bubble`, `permission` e `locking`.

<div class="overflow-auto">

| Nome | Descrição | Padrão |
| ------------ | ----------------------------------------------------------------------------- | ------- |
| `bubble` | Indica se as mensagens devem ser propagadas para outros canais depois de serem tratadas. | `true` |
| `locking` | Tenta bloquear o arquivo de log antes de escrever nele. | `false` |
| `permission` | As permissões do arquivo de log. | `0644` |

</div>

Além disso, a política de retenção dos canais `daily` e `monthly` pode ser configurada pela opção de configuração `max_files`. A variável de ambiente `LOG_DAILY_DAYS` também pode ser usada para configurar a retenção do canal `daily`.

<a name="configuring-the-papertrail-channel"></a>
#### Configurando o Canal Papertrail

O canal `papertrail` exige as opções de configuração `host` e `port`. Elas podem ser definidas pelas variáveis de ambiente `PAPERTRAIL_URL` e `PAPERTRAIL_PORT`. Você pode obter esses valores no [Papertrail](https://help.papertrailapp.com/kb/configuration/configuring-centralized-logging-from-php-apps/#send-events-from-php-app).

<a name="configuring-the-slack-channel"></a>
#### Configurando o Canal Slack

O canal `slack` exige uma opção de configuração `url`. Esse valor pode ser definido pela variável de ambiente `LOG_SLACK_WEBHOOK_URL`. Essa URL deve corresponder à URL de um [webhook de entrada](https://slack.com/apps/A0F7XDUAZ-incoming-webhooks) que você configurou para a sua equipe do Slack.

Por padrão, o Slack receberá logs apenas no nível `critical` e acima; no entanto, você pode ajustar isso usando a variável de ambiente `LOG_LEVEL` ou modificando a opção de configuração `level` dentro do array de configuração do canal de log Slack.

<a name="logging-deprecation-warnings"></a>
### Avisos de Descontinuação em Logging

O PHP, o Laravel e outras bibliotecas costumam notificar seus usuários de que alguns de seus recursos foram descontinuados e serão removidos em uma versão futura. Se você quiser registrar esses avisos de descontinuação, pode especificar o canal de log `deprecations` de sua preferência usando a variável de ambiente `LOG_DEPRECATIONS_CHANNEL`, ou dentro do arquivo de configuração `config/logging.php` da sua aplicação:

```php
'deprecations' => [
    'channel' => env('LOG_DEPRECATIONS_CHANNEL', 'null'),
    'trace' => env('LOG_DEPRECATIONS_TRACE', false),
],

'channels' => [
    // ...
]
```

Ou você pode definir um canal de log chamado `deprecations`. Se existir um canal de log com esse nome, ele sempre será usado para registrar descontinuações:

```php
'channels' => [
    'deprecations' => [
        'driver' => 'single',
        'path' => storage_path('logs/php-deprecation-warnings.log'),
    ],
],
```

<a name="building-log-stacks"></a>
## Construindo Pilhas de Log

Como mencionado anteriormente, o driver `stack` permite combinar vários canais em um único canal de log por conveniência. Para ilustrar como usar pilhas de log, vamos dar uma olhada em um exemplo de configuração que você pode ver em uma aplicação em produção:

```php
'channels' => [
    'stack' => [
        'driver' => 'stack',
        'channels' => ['syslog', 'slack'], // [tl! add]
        'ignore_exceptions' => false,
    ],

    'syslog' => [
        'driver' => 'syslog',
        'level' => env('LOG_LEVEL', 'debug'),
        'facility' => env('LOG_SYSLOG_FACILITY', LOG_USER),
        'replace_placeholders' => true,
    ],

    'slack' => [
        'driver' => 'slack',
        'url' => env('LOG_SLACK_WEBHOOK_URL'),
        'username' => env('LOG_SLACK_USERNAME', 'Laravel Log'),
        'emoji' => env('LOG_SLACK_EMOJI', ':boom:'),
        'level' => env('LOG_LEVEL', 'critical'),
        'replace_placeholders' => true,
    ],
],
```

Vamos analisar essa configuração. Primeiro, observe que nosso canal `stack` agrega dois outros canais por meio da sua opção `channels`: `syslog` e `slack`. Assim, ao registrar mensagens, ambos os canais terão a oportunidade de registrar a mensagem. No entanto, como veremos abaixo, se esses canais realmente registram a mensagem pode ser determinado pela gravidade / "nível" da mensagem.

<a name="log-levels"></a>
#### Níveis de Log

Observe a opção de configuração `level` presente nas configurações dos canais `syslog` e `slack` no exemplo acima. Essa opção determina o "nível" mínimo que uma mensagem precisa ter para ser registrada pelo canal. O Monolog, que sustenta os serviços de logging do Laravel, oferece todos os níveis de log definidos na [especificação RFC 5424](https://tools.ietf.org/html/rfc5424). Em ordem decrescente de gravidade, esses níveis de log são: **emergency**, **alert**, **critical**, **error**, **warning**, **notice**, **info** e **debug**.

Então, imagine que registramos uma mensagem usando o método `debug`:

```php
Log::debug('An informational message.');
```

Com a nossa configuração, o canal `syslog` escreverá a mensagem no log do sistema; no entanto, como a mensagem de erro não é `critical` ou acima, ela não será enviada ao Slack. Porém, se registrarmos uma mensagem `emergency`, ela será enviada tanto ao log do sistema quanto ao Slack, já que o nível `emergency` está acima do limite mínimo de nível para ambos os canais:

```php
Log::emergency('The system is down!');
```

<a name="writing-log-messages"></a>
## Escrevendo Mensagens de Log

Você pode escrever informações nos logs usando a [facade](/docs/{{version}}/facades) `Log`. Como mencionado anteriormente, o logger fornece os oito níveis de logging definidos na [especificação RFC 5424](https://tools.ietf.org/html/rfc5424): **emergency**, **alert**, **critical**, **error**, **warning**, **notice**, **info** e **debug**:

```php
use Illuminate\Support\Facades\Log;

Log::emergency($message);
Log::alert($message);
Log::critical($message);
Log::error($message);
Log::warning($message);
Log::notice($message);
Log::info($message);
Log::debug($message);
```

Você pode chamar qualquer um desses métodos para registrar uma mensagem no nível correspondente. Por padrão, a mensagem será escrita no canal de log padrão, conforme configurado pelo seu arquivo de configuração `logging`:

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Support\Facades\Log;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Exiba o perfil do usuário fornecido
     */
    public function show(string $id): View
    {
        Log::info('Showing the user profile for user: {id}', ['id' => $id]);

        return view('user.profile', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

<a name="contextual-information"></a>
### Informações de Contexto

Um array de dados de contexto pode ser passado aos métodos de log. Esses dados de contexto serão formatados e exibidos junto com a mensagem de log:

```php
use Illuminate\Support\Facades\Log;

Log::info('User {id} failed to login.', ['id' => $user->id]);
```

Às vezes, você pode querer especificar algumas informações de contexto que devem ser incluídas em todas as entradas de log subsequentes em um canal específico. Por exemplo, você pode querer registrar um ID de requisição associado a cada requisição recebida pela sua aplicação. Para isso, você pode chamar o método `withContext` da facade `Log`:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AssignRequestId
{
    /**
     * Manipular uma requisição recebida
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = (string) Str::uuid();

        Log::withContext([
            'request-id' => $requestId
        ]);

        $response = $next($request);

        $response->headers->set('Request-Id', $requestId);

        return $response;
    }
}
```

Se você quiser compartilhar informações de contexto em _todos_ os canais de logging, pode invocar o método `Log::shareContext()`. Esse método fornecerá as informações de contexto a todos os canais criados e a quaisquer canais criados posteriormente:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AssignRequestId
{
    /**
     * Manipular uma requisição recebida
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = (string) Str::uuid();

        Log::shareContext([
            'request-id' => $requestId
        ]);

        // ...
    }
}
```

> [!NOTE]
> Se você precisar compartilhar o contexto de log ao processar jobs enfileirados, pode utilizar o [job middleware](/docs/{{version}}/queues#job-middleware).

<a name="writing-to-specific-channels"></a>
### Escrevendo em Canais Específicos

Às vezes, você pode querer registrar uma mensagem em um canal diferente do canal padrão da sua aplicação. Você pode usar o método `channel` da facade `Log` para obter e registrar em qualquer canal definido no seu arquivo de configuração:

```php
use Illuminate\Support\Facades\Log;

Log::channel('slack')->info('Something happened!');
```

Se você quiser criar uma pilha de logging sob demanda composta por vários canais, pode usar o método `stack`:

```php
Log::stack(['single', 'slack'])->info('Something happened!');
```

<a name="on-demand-channels"></a>
#### Canais Sob Demanda

Também é possível criar um canal sob demanda fornecendo a configuração em tempo de execução, sem que essa configuração esteja presente no arquivo de configuração `logging` da sua aplicação. Para isso, você pode passar um array de configuração ao método `build` da facade `Log`:

```php
use Illuminate\Support\Facades\Log;

Log::build([
  'driver' => 'single',
  'path' => storage_path('logs/custom.log'),
])->info('Something happened!');
```

Você também pode querer incluir um canal sob demanda em uma pilha de logging sob demanda. Isso pode ser feito incluindo a instância do seu canal sob demanda no array passado ao método `stack`:

```php
use Illuminate\Support\Facades\Log;

$channel = Log::build([
  'driver' => 'single',
  'path' => storage_path('logs/custom.log'),
]);

Log::stack(['slack', $channel])->info('Something happened!');
```

<a name="monolog-channel-customization"></a>
## Personalização de Canal Monolog

<a name="customizing-monolog-for-channels"></a>
### Personalizando o Monolog para Canais

Às vezes, você pode precisar de controle completo sobre como o Monolog é configurado para um canal existente. Por exemplo, você pode querer configurar uma implementação personalizada de `FormatterInterface` do Monolog para o canal `single` integrado do Laravel.

Para começar, defina um array `tap` na configuração do canal. O array `tap` deve conter uma lista de classes que devem ter a oportunidade de personalizar (ou "tap") a instância do Monolog depois que ela for criada. Não há um local convencional onde essas classes devem ser colocadas, então você pode criar um diretório dentro da sua aplicação para conter essas classes:

```php
'single' => [
    'driver' => 'single',
    'tap' => [App\Logging\CustomizeFormatter::class],
    'path' => storage_path('logs/laravel.log'),
    'level' => env('LOG_LEVEL', 'debug'),
    'replace_placeholders' => true,
],
```

Depois de configurar a opção `tap` no seu canal, você está pronto para definir a classe que personalizará a sua instância do Monolog. Essa classe precisa de apenas um único método: `__invoke`, que recebe uma instância de `Illuminate\Log\Logger`. A instância de `Illuminate\Log\Logger` faz proxy de todas as chamadas de método para a instância subjacente do Monolog:

```php
<?php

namespace App\Logging;

use Illuminate\Log\Logger;
use Monolog\Formatter\LineFormatter;

class CustomizeFormatter
{
    /**
     * Customize the given logger instance.
     */
    public function __invoke(Logger $logger): void
    {
        foreach ($logger->getHandlers() as $handler) {
            $handler->setFormatter(new LineFormatter(
                '[%datetime%] %channel%.%level_name%: %message% %context% %extra%'
            ));
        }
    }
}
```

> [!NOTE]
> Todas as suas classes "tap" são resolvidas pelo [service container](/docs/{{version}}/container), então quaisquer dependências de construtor que elas exigirem serão injetadas automaticamente.

<a name="creating-monolog-handler-channels"></a>
### Criando Canais de Manipulador Monolog

O Monolog tem uma variedade de [manipuladores disponíveis](https://github.com/Seldaek/monolog/tree/main/src/Monolog/Handler) e o Laravel não inclui um canal integrado para cada um deles. Em alguns casos, você pode querer criar um canal personalizado que seja apenas uma instância de um manipulador Monolog específico que não tenha um driver de log do Laravel correspondente. Esses canais podem ser criados facilmente usando o driver `monolog`.

Ao usar o driver `monolog`, a opção de configuração `handler` é usada para especificar qual manipulador será instanciado. Opcionalmente, quaisquer parâmetros do construtor que o manipulador precise podem ser especificados usando a opção de configuração `handler_with`:

```php
'logentries' => [
    'driver'  => 'monolog',
    'handler' => Monolog\Handler\SyslogUdpHandler::class,
    'handler_with' => [
        'host' => 'my.logentries.internal.datahubhost.company.com',
        'port' => '10000',
    ],
],
```

<a name="monolog-formatters"></a>
#### Formatadores Monolog

Ao usar o driver `monolog`, o `LineFormatter` do Monolog será usado como o formatador padrão. No entanto, você pode personalizar o tipo de formatador passado ao manipulador usando as opções de configuração `formatter` e `formatter_with`:

```php
'browser' => [
    'driver' => 'monolog',
    'handler' => Monolog\Handler\BrowserConsoleHandler::class,
    'formatter' => Monolog\Formatter\HtmlFormatter::class,
    'formatter_with' => [
        'dateFormat' => 'Y-m-d',
    ],
],
```

Se você estiver usando um manipulador Monolog capaz de fornecer seu próprio formatador, pode definir o valor da opção de configuração `formatter` como `default`:

```php
'newrelic' => [
    'driver' => 'monolog',
    'handler' => Monolog\Handler\NewRelicHandler::class,
    'formatter' => 'default',
],
```

<a name="monolog-processors"></a>
#### Processadores Monolog

O Monolog também pode processar mensagens antes de registrá-las. Você pode criar seus próprios processadores ou usar os [processadores existentes oferecidos pelo Monolog](https://github.com/Seldaek/monolog/tree/main/src/Monolog/Processor).

Se você quiser personalizar os processadores de um driver `monolog`, adicione um valor de configuração `processors` à configuração do seu canal:

```php
'memory' => [
    'driver' => 'monolog',
    'handler' => Monolog\Handler\StreamHandler::class,
    'handler_with' => [
        'stream' => 'php://stderr',
    ],
    'processors' => [
        // Sintaxe simples
        Monolog\Processor\MemoryUsageProcessor::class,

        // Com opções
        [
            'processor' => Monolog\Processor\PsrLogMessageProcessor::class,
            'with' => ['removeUsedContextFields' => true],
        ],
    ],
],
```

<a name="creating-custom-channels-via-factories"></a>
### Criando Canais Personalizados via Factories

Se você quiser definir um canal totalmente personalizado no qual você tem controle total sobre a instanciação e a configuração do Monolog, pode especificar um tipo de driver `custom` no seu arquivo de configuração `config/logging.php`. Sua configuração deve incluir uma opção `via` que contenha o nome da classe factory que será invocada para criar a instância do Monolog:

```php
'channels' => [
    'example-custom-channel' => [
        'driver' => 'custom',
        'via' => App\Logging\CreateCustomLogger::class,
    ],
],
```

Depois de configurar o canal com o driver `custom`, você está pronto para definir a classe que criará a sua instância do Monolog. Essa classe precisa apenas de um único método `__invoke` que deve retornar a instância do logger Monolog. O método receberá o array de configuração do canal como seu único argumento:

```php
<?php

namespace App\Logging;

use Monolog\Logger;

class CreateCustomLogger
{
    /**
     * Create a custom Monolog instance.
     */
    public function __invoke(array $config): Logger
    {
        return new Logger(/* ... */);
    }
}
```

<a name="tailing-log-messages-using-pail"></a>
## Acompanhando Mensagens de Log com o Pail

Muitas vezes, você pode precisar acompanhar os logs da sua aplicação em tempo real. Por exemplo, ao depurar um problema ou ao monitorar os logs da sua aplicação em busca de tipos específicos de erros.

O Laravel Pail é um pacote que permite mergulhar facilmente nos arquivos de log da sua aplicação Laravel diretamente pela linha de comando. Diferentemente do comando `tail` padrão, o Pail foi projetado para funcionar com qualquer driver de log, incluindo [Laravel Nightwatch](https://nightwatch.laravel.com), Sentry ou Flare. Além disso, o Pail fornece um conjunto de filtros úteis para ajudar você a encontrar rapidamente o que procura.

<img src="https://laravel.com/img/docs/pail-example.png">

<a name="pail-installation"></a>
### Instalação

> [!WARNING]
> O Laravel Pail exige a extensão PHP [PCNTL](https://www.php.net/manual/en/book.pcntl.php).

Para começar, instale o Pail no seu projeto usando o gerenciador de pacotes Composer:

```shell
composer require --dev laravel/pail
```

<a name="pail-usage"></a>
### Uso

Para começar a acompanhar os logs, execute o comando `pail`:

```shell
php artisan pail
```

Para aumentar a verbosidade da saída e evitar o truncamento (…), use a opção `-v`:

```shell
php artisan pail -v
```

Para obter a verbosidade máxima e exibir rastreamentos de pilha de exceções, use a opção `-vv`:

```shell
php artisan pail -vv
```

Para parar de acompanhar os logs, pressione `Ctrl+C` a qualquer momento.

<a name="pail-filtering-logs"></a>
### Filtrando Logs

<a name="pail-filtering-logs-filter-option"></a>
#### `--filter`

Você pode usar a opção `--filter` para filtrar logs pelo tipo, arquivo, mensagem e conteúdo do rastreamento de pilha deles:

```shell
php artisan pail --filter="QueryException"
```

<a name="pail-filtering-logs-message-option"></a>
#### `--message`

Para filtrar logs apenas pela mensagem deles, você pode usar a opção `--message`:

```shell
php artisan pail --message="User created"
```

<a name="pail-filtering-logs-level-option"></a>
#### `--level`

A opção `--level` pode ser usada para filtrar logs pelo [nível de log](#log-levels) deles:

```shell
php artisan pail --level=error
```

<a name="pail-filtering-logs-user-option"></a>
#### `--user`

Para exibir apenas os logs que foram escritos enquanto um determinado usuário estava autenticado, você pode fornecer o ID do usuário à opção `--user`:

```shell
php artisan pail --user=1
```
