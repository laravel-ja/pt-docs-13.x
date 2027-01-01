# Service Providers

- [Introdução](#introduction)
- [Escrevendo Service Providers](#writing-service-providers)
    - [O Método Register](#the-register-method)
    - [O Método Boot](#the-boot-method)
- [Registrando Providers](#registering-providers)
- [Providers Diferidos](#deferred-providers)

<a name="introduction"></a>
## Introdução

Os service providers são o local central de toda a inicialização da aplicação Laravel. Sua própria aplicação, assim como todos os serviços centrais do Laravel, é inicializada por meio de service providers.

Mas o que queremos dizer com "inicializada"? Em geral, queremos dizer **registrar** coisas, incluindo registrar bindings do service container, listeners de eventos, middleware e até mesmo rotas. Os service providers são o local central para configurar sua aplicação.

O Laravel usa dezenas de service providers internamente para inicializar seus serviços centrais, como o mailer, a fila, o cache e outros. Muitos desses providers são providers "diferidos", ou seja, não serão carregados em todas as requisições, mas apenas quando os serviços que eles fornecem forem realmente necessários.

Todos os service providers definidos pelo usuário são registrados no arquivo `bootstrap/providers.php`. Na documentação a seguir, você aprenderá como escrever seus próprios service providers e registrá-los na sua aplicação Laravel.

> [!NOTE]
> Se você quiser saber mais sobre como o Laravel lida com requisições e funciona internamente, confira nossa documentação sobre o [ciclo de vida da requisição](/docs/{{version}}/lifecycle) do Laravel.

<a name="writing-service-providers"></a>
## Escrevendo Service Providers

Todos os service providers estendem a classe `Illuminate\Support\ServiceProvider`. A maioria dos service providers contém um método `register` e um método `boot`. Dentro do método `register`, você deve **registrar apenas bindings no [service container](/docs/{{version}}/container)**. Você nunca deve tentar registrar listeners de eventos, rotas ou qualquer outra funcionalidade dentro do método `register`.

A CLI do Artisan pode gerar um novo provider por meio do comando `make:provider`. O Laravel registrará automaticamente seu novo provider no arquivo `bootstrap/providers.php` da sua aplicação:

```shell
php artisan make:provider RiakServiceProvider
```

<a name="the-register-method"></a>
### O Método Register

Como mencionado anteriormente, dentro do método `register`, você deve registrar apenas bindings no [service container](/docs/{{version}}/container). Você nunca deve tentar registrar listeners de eventos, rotas ou qualquer outra funcionalidade dentro do método `register`. Caso contrário, você pode acabar usando um serviço fornecido por um service provider que ainda não foi carregado.

Vamos dar uma olhada em um service provider básico. Dentro de qualquer método do seu service provider, você sempre tem acesso à propriedade `$app`, que fornece acesso ao service container:

```php
<?php

namespace App\Providers;

use App\Services\Riak\Connection;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\ServiceProvider;

class RiakServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        $this->app->singleton(Connection::class, function (Application $app) {
            return new Connection(config('riak'));
        });
    }
}
```

Este service provider define apenas um método `register` e usa esse método para definir uma implementação de `App\Services\Riak\Connection` no service container. Se você ainda não está familiarizado com o service container do Laravel, confira [sua documentação](/docs/{{version}}/container).

<a name="the-bindings-and-singletons-properties"></a>
#### As Propriedades `bindings` e `singletons`

Se o seu service provider registrar muitos bindings simples, você pode optar por usar as propriedades `bindings` e `singletons` em vez de registrar manualmente cada binding do service container. Quando o service provider for carregado pelo framework, ele verificará automaticamente essas propriedades e registrará seus bindings:

```php
<?php

namespace App\Providers;

use App\Contracts\DowntimeNotifier;
use App\Contracts\ServerProvider;
use App\Services\DigitalOceanServerProvider;
use App\Services\PingdomDowntimeNotifier;
use App\Services\ServerToolsProvider;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Todos os bindings de contêiner que devem ser registrados
     *
     * @var array
     */
    public $bindings = [
        ServerProvider::class => DigitalOceanServerProvider::class,
    ];

    /**
     * Todos os singletons de contêiner que devem ser registrados
     *
     * @var array
     */
    public $singletons = [
        DowntimeNotifier::class => PingdomDowntimeNotifier::class,
        ServerProvider::class => ServerToolsProvider::class,
    ];
}
```

<a name="the-boot-method"></a>
### O Método Boot

Então, e se precisarmos registrar um [view composer](/docs/{{version}}/views#view-composers) dentro do nosso service provider? Isso deve ser feito dentro do método `boot`. **Este método é chamado depois que todos os outros service providers foram registrados**, o que significa que você tem acesso a todos os outros serviços que foram registrados pelo framework:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\View;
use Illuminate\Support\ServiceProvider;

class ComposerServiceProvider extends ServiceProvider
{
    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        View::composer('view', function () {
            // ...
        });
    }
}
```

<a name="boot-method-dependency-injection"></a>
#### Injeção de Dependência no Método Boot

Você pode declarar o type-hint das dependências do método `boot` do seu service provider. O [service container](/docs/{{version}}/container) injetará automaticamente todas as dependências de que você precisar:

```php
use Illuminate\Contracts\Routing\ResponseFactory;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(ResponseFactory $response): void
{
    $response->macro('serialized', function (mixed $value) {
        // ...
    });
}
```

<a name="registering-providers"></a>
## Registrando Providers

Todos os service providers são registrados no arquivo de configuração `bootstrap/providers.php`. Este arquivo retorna um array que contém os nomes das classes dos service providers da sua aplicação:

```php
<?php

return [
    App\Providers\AppServiceProvider::class,
];
```

Quando você invoca o comando Artisan `make:provider`, o Laravel adiciona automaticamente o provider gerado ao arquivo `bootstrap/providers.php`. No entanto, se você criou a classe do provider manualmente, deve adicionar manualmente a classe do provider ao array:

```php
<?php

return [
    App\Providers\AppServiceProvider::class,
    App\Providers\ComposerServiceProvider::class, // [tl! add]
];
```

<a name="deferred-providers"></a>
## Providers Diferidos

Se o seu provider estiver registrando **apenas** bindings no [service container](/docs/{{version}}/container), você pode optar por adiar seu registro até que um dos bindings registrados seja realmente necessário. Adiar o carregamento de tal provider melhora o desempenho da sua aplicação, pois ele não é carregado do sistema de arquivos em todas as requisições.

O Laravel compila e armazena uma lista de todos os serviços fornecidos por service providers diferidos, junto com o nome da classe do service provider correspondente. Então, somente quando você tenta resolver um desses serviços é que o Laravel carrega o service provider.

Para adiar o carregamento de um provider, implemente a interface `\Illuminate\Contracts\Support\DeferrableProvider` e defina um método `provides`. O método `provides` deve retornar os bindings do service container registrados pelo provider:

```php
<?php

namespace App\Providers;

use App\Services\Riak\Connection;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Contracts\Support\DeferrableProvider;
use Illuminate\Support\ServiceProvider;

class RiakServiceProvider extends ServiceProvider implements DeferrableProvider
{
    /**
     * Registrar quaisquer serviços da aplicação
     */
    public function register(): void
    {
        $this->app->singleton(Connection::class, function (Application $app) {
            return new Connection($app['config']['riak']);
        });
    }

    /**
     * Obtenha os serviços fornecidos pelo provider
     *
     * @return array<int, string>
     */
    public function provides(): array
    {
        return [Connection::class];
    }
}
```
