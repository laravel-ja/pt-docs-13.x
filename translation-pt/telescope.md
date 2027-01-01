# Laravel Telescope

- [Introdução](#introduction)
- [Instalação](#installation)
    - [Instalação Somente Local](#local-only-installation)
    - [Configuração](#configuration)
    - [Limpeza de Dados](#data-pruning)
    - [Autorização do Painel de Administração](#dashboard-authorization)
- [Atualizando o Telescope](#upgrading-telescope)
- [Filtragem](#filtering)
    - [Entradas](#filtering-entries)
    - [Lotes](#filtering-batches)
- [Marcação](#tagging)
- [Watchers Disponíveis](#available-watchers)
    - [Watcher de Lote](#batch-watcher)
    - [Watcher de Cache](#cache-watcher)
    - [Watcher de Comando](#command-watcher)
    - [Watcher de Dump](#dump-watcher)
    - [Watcher de Eventos](#event-watcher)
    - [Watcher de Exceções](#exception-watcher)
    - [Watcher de Gate](#gate-watcher)
    - [Watcher do Cliente HTTP](#http-client-watcher)
    - [Watcher de Job](#job-watcher)
    - [Watcher de Log](#log-watcher)
    - [Watcher de E-mail](#mail-watcher)
    - [Watcher de Model](#model-watcher)
    - [Watcher de Notificações](#notification-watcher)
    - [Watcher de Consultas](#query-watcher)
    - [Watcher do Redis](#redis-watcher)
    - [Watcher de Requisição](#request-watcher)
    - [Watcher de Agendamento](#schedule-watcher)
    - [Watcher de View](#view-watcher)
- [Exibindo Avatares de Usuário](#displaying-user-avatars)

<a name="introduction"></a>
## Introdução

[Laravel Telescope](https://github.com/laravel/telescope) é um excelente complemento para o seu ambiente de desenvolvimento Laravel local. O Telescope fornece informações sobre as requisições que chegam à sua aplicação, exceções, entradas de log, consultas ao banco de dados, jobs enfileirados, e-mails, notificações, operações de cache, tarefas agendadas, dumps de variáveis e muito mais.

<img src="https://laravel.com/img/docs/telescope-example.png">

<a name="installation"></a>
## Instalação

Você pode usar o gerenciador de pacotes Composer para instalar o Telescope no seu projeto Laravel:

```shell
composer require laravel/telescope
```

Depois de instalar o Telescope, publique seus assets e migrações usando o comando Artisan `telescope:install`. Depois de instalar o Telescope, você também deve executar o comando `migrate` para criar as tabelas necessárias para armazenar os dados do Telescope:

```shell
php artisan telescope:install

php artisan migrate
```

Por fim, você pode acessar o painel de administração do Telescope pela rota `/telescope`.

<a name="local-only-installation"></a>
### Instalação Somente Local

Se você planeja usar o Telescope apenas para auxiliar seu desenvolvimento local, você pode instalar o Telescope usando a flag `--dev`:

```shell
composer require laravel/telescope --dev

php artisan telescope:install

php artisan migrate
```

Depois de executar `telescope:install`, você deve remover o registro do service provider `TelescopeServiceProvider` do arquivo de configuração `bootstrap/providers.php` da sua aplicação. Em vez disso, registre manualmente os service providers do Telescope no método `register` da sua classe `App\Providers\AppServiceProvider`. Verificaremos se o ambiente atual é `local` antes de registrar os providers:

```php
/**
 * Register any application services.
 */
public function register(): void
{
    if ($this->app->environment('local') && class_exists(\Laravel\Telescope\TelescopeServiceProvider::class)) {
        $this->app->register(\Laravel\Telescope\TelescopeServiceProvider::class);
        $this->app->register(TelescopeServiceProvider::class);
    }
}
```

Por fim, você também deve impedir que o pacote do Telescope seja [descoberto automaticamente](/docs/{{version}}/packages#package-discovery) adicionando o seguinte ao seu arquivo `composer.json`:

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "laravel/telescope"
        ]
    }
},
```

<a name="configuration"></a>
### Configuração

Depois de publicar os assets do Telescope, seu principal arquivo de configuração ficará localizado em `config/telescope.php`. Esse arquivo de configuração permite configurar suas [opções de watcher](#available-watchers). Cada opção de configuração inclui uma descrição de sua finalidade, então certifique-se de explorar bem este arquivo.

Se desejar, você pode desativar completamente a coleta de dados do Telescope usando a opção de configuração `enabled`:

```php
'enabled' => env('TELESCOPE_ENABLED', true),
```

<a name="content-security-policy-csp-nonce"></a>
#### Nonce da Content Security Policy (CSP)

Se você quiser usar um [atributo nonce](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/nonce) nas tags de script e estilo usadas nas views do Telescope como parte da sua [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP), você pode usar o método `Telescope::cspNonce` para especificar o nonce a ser usado. Esse método normalmente deve ser chamado dentro de um middleware para que um novo nonce seja atribuído a cada requisição:

```php
use Closure;
use Illuminate\Http\Request;
use Laravel\Telescope\Telescope;
use Symfony\Component\HttpFoundation\Response;

public function handle(Request $request, Closure $next): Response
{
    Telescope::cspNonce('csp-nonce');

    return $next($request);
}
```

Você pode adicionar esse middleware à opção `middleware` no arquivo de configuração `config/telescope.php` da sua aplicação:

```php
'middleware' => [
    'web',
    App\Http\Middleware\AddTelescopeCspNonce::class,
    Authorize::class,
],
```

<a name="data-pruning"></a>
### Limpeza de Dados

Sem a limpeza, a tabela `telescope_entries` pode acumular registros muito rapidamente. Para mitigar isso, você deve [agendar](/docs/{{version}}/scheduling) o comando Artisan `telescope:prune` para ser executado diariamente:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('telescope:prune')->daily();
```

Por padrão, todas as entradas com mais de 24 horas serão limpas. Você pode usar a opção `hours` ao chamar o comando para determinar por quanto tempo manter os dados do Telescope. Por exemplo, o comando a seguir excluirá todos os registros criados há mais de 48 horas:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('telescope:prune --hours=48')->daily();
```

<a name="dashboard-authorization"></a>
### Autorização do Painel de Administração

O painel de administração do Telescope pode ser acessado pela rota `/telescope`. Por padrão, você só poderá acessar esse painel no ambiente `local`. No seu arquivo `app/Providers/TelescopeServiceProvider.php`, há uma definição de [gate de autorização](/docs/{{version}}/authorization#gates). Esse gate de autorização controla o acesso ao Telescope em ambientes **não locais**. Você pode modificar esse gate como achar necessário para restringir o acesso à sua instalação do Telescope:

```php
use App\Models\User;

/**
 * Register the Telescope gate.
 *
 * This gate determines who can access Telescope in non-local environments.
 */
protected function gate(): void
{
    Gate::define('viewTelescope', function (User $user) {
        return in_array($user->email, [
            'taylor@laravel.com',
        ]);
    });
}
```

> [!WARNING]
> Certifique-se de alterar sua variável de ambiente `APP_ENV` para `production` no ambiente de produção. Caso contrário, sua instalação do Telescope ficará disponível publicamente.

<a name="upgrading-telescope"></a>
## Atualizando o Telescope

Ao atualizar para uma nova versão principal do Telescope, é importante revisar cuidadosamente [o guia de atualização](https://github.com/laravel/telescope/blob/master/UPGRADE.md).

Além disso, ao atualizar para qualquer nova versão do Telescope, você deve republicar os assets do Telescope:

```shell
php artisan telescope:publish
```

Para manter os assets atualizados e evitar problemas em atualizações futuras, você pode adicionar o comando `vendor:publish --tag=laravel-assets` aos scripts `post-update-cmd` no arquivo `composer.json` da sua aplicação:

```json
{
    "scripts": {
        "post-update-cmd": [
            "@php artisan vendor:publish --tag=laravel-assets --ansi --force"
        ]
    }
}
```

<a name="filtering"></a>
## Filtragem

<a name="filtering-entries"></a>
### Entradas

Você pode filtrar os dados registrados pelo Telescope por meio da closure `filter` definida na sua classe `App\Providers\TelescopeServiceProvider`. Por padrão, essa closure registra todos os dados no ambiente `local` e, em todos os outros ambientes, exceções, jobs com falha, tarefas agendadas e dados com tags monitoradas:

```php
use Laravel\Telescope\IncomingEntry;
use Laravel\Telescope\Telescope;

/**
 * Registrar quaisquer serviços da aplicação
 */
public function register(): void
{
    $this->hideSensitiveRequestDetails();

    Telescope::filter(function (IncomingEntry $entry) {
        if ($this->app->environment('local')) {
            return true;
        }

        return $entry->isReportableException() ||
            $entry->isFailedJob() ||
            $entry->isScheduledTask() ||
            $entry->isSlowQuery() ||
            $entry->hasMonitoredTag();
    });
}
```

<a name="filtering-batches"></a>
### Lotes

Embora a closure `filter` filtre dados de entradas individuais, você pode usar o método `filterBatch` para registrar uma closure que filtra todos os dados de uma determinada requisição ou comando de console. Se a closure retornar `true`, todas as entradas serão registradas pelo Telescope:

```php
use Illuminate\Support\Collection;
use Laravel\Telescope\IncomingEntry;
use Laravel\Telescope\Telescope;

/**
 * Registrar quaisquer serviços da aplicação
 */
public function register(): void
{
    $this->hideSensitiveRequestDetails();

    Telescope::filterBatch(function (Collection $entries) {
        if ($this->app->environment('local')) {
            return true;
        }

        return $entries->contains(function (IncomingEntry $entry) {
            return $entry->isReportableException() ||
                $entry->isFailedJob() ||
                $entry->isScheduledTask() ||
                $entry->isSlowQuery() ||
                $entry->hasMonitoredTag();
            });
    });
}
```

<a name="tagging"></a>
## Marcação

O Telescope permite que você procure entradas por "tag". Frequentemente, as tags são nomes de classes de model do Eloquent ou IDs de usuários autenticados que o Telescope adiciona automaticamente às entradas. Ocasionalmente, você pode querer anexar suas próprias tags personalizadas às entradas. Para fazer isso, você pode usar o método `Telescope::tag`. O método `tag` aceita uma closure que deve retornar um array de tags. As tags retornadas pela closure serão mescladas com quaisquer tags que o Telescope anexaria automaticamente à entrada. Normalmente, você deve chamar o método `tag` dentro do método `register` da sua classe `App\Providers\TelescopeServiceProvider`:

```php
use Laravel\Telescope\EntryType;
use Laravel\Telescope\IncomingEntry;
use Laravel\Telescope\Telescope;

/**
 * Registrar quaisquer serviços da aplicação
 */
public function register(): void
{
    $this->hideSensitiveRequestDetails();

    Telescope::tag(function (IncomingEntry $entry) {
        return $entry->type === EntryType::REQUEST
            ? ['status:'.$entry->content['response_status']]
            : [];
    });
}
```

<a name="available-watchers"></a>
## Watchers Disponíveis

Os "watchers" do Telescope coletam dados da aplicação quando uma requisição ou comando de console é executado. Você pode personalizar a lista de watchers que deseja ativar no seu arquivo de configuração `config/telescope.php`:

```php
'watchers' => [
    Watchers\CacheWatcher::class => true,
    Watchers\CommandWatcher::class => true,
    // ...
],
```

Alguns watchers também permitem fornecer opções adicionais de personalização:

```php
'watchers' => [
    Watchers\QueryWatcher::class => [
        'enabled' => env('TELESCOPE_QUERY_WATCHER', true),
        'slow' => 100,
    ],
    // ...
],
```

<a name="batch-watcher"></a>
### Watcher de Lote

O watcher de lote registra informações sobre [lotes](/docs/{{version}}/queues#job-batching) enfileirados, incluindo informações do job e da conexão.

<a name="cache-watcher"></a>
### Watcher de Cache

O watcher de cache registra dados quando uma chave de cache recebe um hit, sofre um miss, é atualizada e é esquecida.

<a name="command-watcher"></a>
### Watcher de Comando

O watcher de comando registra os argumentos, opções, código de saída e saída sempre que um comando Artisan é executado. Se você quiser excluir determinados comandos do registro pelo watcher, você pode especificar o comando na opção `ignore` no seu arquivo `config/telescope.php`:

```php
'watchers' => [
    Watchers\CommandWatcher::class => [
        'enabled' => env('TELESCOPE_COMMAND_WATCHER', true),
        'ignore' => ['key:generate'],
    ],
    // ...
],
```

<a name="dump-watcher"></a>
### Watcher de Dump

O watcher de dump registra e exibe seus dumps de variáveis no Telescope. Ao usar o Laravel, as variáveis podem ser despejadas usando a função global `dump`. A aba do watcher de dump precisa estar aberta em um navegador para que o dump seja registrado; caso contrário, os dumps serão ignorados pelo watcher.

<a name="event-watcher"></a>
### Watcher de Eventos

O watcher de eventos registra o payload, os listeners e os dados de broadcast de quaisquer [eventos](/docs/{{version}}/events) despachados pela sua aplicação. Os eventos internos do framework Laravel são ignorados pelo watcher de eventos.

<a name="exception-watcher"></a>
### Watcher de Exceções

O watcher de exceções registra os dados e o stack trace de qualquer exceção lançada pela sua aplicação que possa ser relatada.

<a name="gate-watcher"></a>
### Watcher de Gate

O watcher de gate registra os dados e o resultado das verificações de [gate e policy](/docs/{{version}}/authorization) feitas pela sua aplicação. Se você quiser excluir determinadas habilidades do registro pelo watcher, você pode especificá-las na opção `ignore_abilities` no seu arquivo `config/telescope.php`:

```php
'watchers' => [
    Watchers\GateWatcher::class => [
        'enabled' => env('TELESCOPE_GATE_WATCHER', true),
        'ignore_abilities' => ['viewNova'],
    ],
    // ...
],
```

<a name="http-client-watcher"></a>
### Watcher do Cliente HTTP

O watcher do cliente HTTP registra as requisições de saída do [cliente HTTP](/docs/{{version}}/http-client) feitas pela sua aplicação.

<a name="job-watcher"></a>
### Watcher de Job

O watcher de job registra os dados e o status de quaisquer [jobs](/docs/{{version}}/queues) despachados pela sua aplicação.

<a name="log-watcher"></a>
### Watcher de Log

O watcher de log registra os [dados de log](/docs/{{version}}/logging) de quaisquer logs escritos pela sua aplicação.

Por padrão, o Telescope só registrará logs no nível `error` e acima. No entanto, você pode modificar a opção `level` no arquivo de configuração `config/telescope.php` da sua aplicação para alterar esse comportamento:

```php
'watchers' => [
    Watchers\LogWatcher::class => [
        'enabled' => env('TELESCOPE_LOG_WATCHER', true),
        'level' => 'debug',
    ],

    // ...
],
```

<a name="mail-watcher"></a>
### Watcher de E-mail

O watcher de e-mail permite ver no navegador uma pré-visualização dos [e-mails](/docs/{{version}}/mail) enviados pela sua aplicação, juntamente com seus dados associados. Você também pode baixar o e-mail como um arquivo `.eml`.

<a name="model-watcher"></a>
### Watcher de Model

O watcher de model registra alterações de model sempre que um [evento de model](/docs/{{version}}/eloquent#events) do Eloquent é despachado. Você pode especificar quais eventos de model devem ser registrados por meio da opção `events` do watcher:

```php
'watchers' => [
    Watchers\ModelWatcher::class => [
        'enabled' => env('TELESCOPE_MODEL_WATCHER', true),
        'events' => ['eloquent.created*', 'eloquent.updated*'],
    ],
    // ...
],
```

Se você quiser registrar o número de models hidratados durante uma determinada requisição, ative a opção `hydrations`:

```php
'watchers' => [
    Watchers\ModelWatcher::class => [
        'enabled' => env('TELESCOPE_MODEL_WATCHER', true),
        'events' => ['eloquent.created*', 'eloquent.updated*'],
        'hydrations' => true,
    ],
    // ...
],
```

<a name="notification-watcher"></a>
### Watcher de Notificações

O watcher de notificações registra todas as [notificações](/docs/{{version}}/notifications) enviadas pela sua aplicação. Se a notificação disparar um e-mail e você tiver o watcher de e-mail ativado, o e-mail também ficará disponível para visualização na tela do watcher de e-mail.

<a name="query-watcher"></a>
### Watcher de Consultas

O watcher de consultas registra o SQL bruto, os bindings e o tempo de execução de todas as consultas executadas pela sua aplicação. O watcher também marca qualquer consulta mais lenta que 100 milissegundos como `slow`. Você pode personalizar o limiar de consultas lentas usando a opção `slow` do watcher:

```php
'watchers' => [
    Watchers\QueryWatcher::class => [
        'enabled' => env('TELESCOPE_QUERY_WATCHER', true),
        'slow' => 50,
    ],
    // ...
],
```

<a name="redis-watcher"></a>
### Watcher do Redis

O watcher do Redis registra todos os comandos [Redis](/docs/{{version}}/redis) executados pela sua aplicação. Se você estiver usando o Redis para cache, os comandos de cache também serão registrados pelo watcher do Redis.

<a name="request-watcher"></a>
### Watcher de Requisição

O watcher de requisição registra a requisição, os cabeçalhos, a sessão e os dados de resposta associados a quaisquer requisições tratadas pela aplicação. Você pode limitar os dados de resposta registrados por meio da opção `size_limit` (em kilobytes):

```php
'watchers' => [
    Watchers\RequestWatcher::class => [
        'enabled' => env('TELESCOPE_REQUEST_WATCHER', true),
        'size_limit' => env('TELESCOPE_RESPONSE_SIZE_LIMIT', 64),
    ],
    // ...
],
```

<a name="schedule-watcher"></a>
### Watcher de Agendamento

O watcher de agendamento registra o comando e a saída de quaisquer [tarefas agendadas](/docs/{{version}}/scheduling) executadas pela sua aplicação.

<a name="view-watcher"></a>
### Watcher de View

O watcher de view registra o nome, o caminho, os dados e os "composers" utilizados ao renderizar [views](/docs/{{version}}/views).

<a name="displaying-user-avatars"></a>
## Exibindo Avatares de Usuário

O painel de administração do Telescope exibe o avatar do usuário que estava autenticado quando uma determinada entrada foi salva. Por padrão, o Telescope recupera avatares usando o serviço web Gravatar. No entanto, você pode personalizar a URL do avatar registrando um callback na sua classe `App\Providers\TelescopeServiceProvider`. O callback receberá o ID e o endereço de e-mail do usuário e deverá retornar a URL da imagem do avatar do usuário:

```php
use App\Models\User;
use Laravel\Telescope\Telescope;

/**
 * Register any application services.
 */
public function register(): void
{
    // ...

    Telescope::avatar(function (?string $id, ?string $email) {
        return ! is_null($id)
            ? '/avatars/'.User::find($id)->avatar_path
            : '/generic-avatar.jpg';
    });
}
```
