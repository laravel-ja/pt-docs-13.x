# Middleware

- [Introdução](#introduction)
- [Definindo Middleware](#defining-middleware)
- [Registrando Middleware](#registering-middleware)
    - [Middleware Global](#global-middleware)
    - [Atribuindo Middleware a Rotas](#assigning-middleware-to-routes)
    - [Grupos de Middleware](#middleware-groups)
    - [Aliases de Middleware](#middleware-aliases)
    - [Ordenando Middleware](#sorting-middleware)
- [Parâmetros de Middleware](#middleware-parameters)
- [Middleware Terminável](#terminable-middleware)

<a name="introduction"></a>
## Introdução

Middlewares fornecem um mecanismo conveniente para inspecionar e filtrar requisições HTTP que entram na sua aplicação. Por exemplo, o Laravel inclui um middleware que verifica se o usuário da sua aplicação está autenticado. Se o usuário não estiver autenticado, o middleware o redirecionará para a tela de login da sua aplicação. No entanto, se o usuário estiver autenticado, o middleware permitirá que a requisição continue avançando na aplicação.

Middlewares adicionais podem ser escritos para executar diversas tarefas além da autenticação. Por exemplo, um middleware de log pode registrar todas as requisições que chegam à sua aplicação. Vários middlewares estão incluídos no Laravel, incluindo middlewares para autenticação e proteção CSRF; no entanto, todos os middlewares definidos pelo usuário geralmente ficam localizados no diretório `app/Http/Middleware` da sua aplicação.

<a name="defining-middleware"></a>
## Definindo Middleware

Para criar um novo middleware, use o comando Artisan `make:middleware`:

```shell
php artisan make:middleware EnsureTokenIsValid
```

Este comando colocará uma nova classe `EnsureTokenIsValid` dentro do diretório `app/Http/Middleware` da sua aplicação. Nesse middleware, só permitiremos o acesso à rota se a entrada `token` fornecida corresponder a um valor especificado. Caso contrário, redirecionaremos os usuários de volta para o URI `/home`:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureTokenIsValid
{
    /**
     * Manipular uma requisição recebida
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->input('token') !== 'my-secret-token') {
            return redirect('/home');
        }

        return $next($request);
    }
}
```

Como você pode ver, se o `token` fornecido não corresponder ao nosso token secreto, o middleware retornará um redirecionamento HTTP ao cliente; caso contrário, a requisição será repassada mais adiante na aplicação. Para passar a requisição mais profundamente na aplicação (permitindo que o middleware "passe"), você deve chamar o callback `$next` com a `$request`.

É melhor imaginar os middlewares como uma série de "camadas" pelas quais as requisições HTTP devem passar antes de chegar à sua aplicação. Cada camada pode examinar a requisição e até mesmo rejeitá-la completamente.

> [!NOTE]
> Todos os middlewares são resolvidos por meio do [service container](/docs/{{version}}/container), portanto você pode declarar o type-hint de quaisquer dependências de que precise dentro do construtor de um middleware.

<a name="middleware-and-responses"></a>
#### Middleware e Respostas

É claro que um middleware pode executar tarefas antes ou depois de passar a requisição mais profundamente na aplicação. Por exemplo, o middleware a seguir executaria alguma tarefa **antes** que a requisição seja tratada pela aplicação:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class BeforeMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        // Perform action

        return $next($request);
    }
}
```

No entanto, este middleware executaria sua tarefa **depois** que a requisição for tratada pela aplicação:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class AfterMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $response = $next($request);

        // Perform action

        return $response;
    }
}
```

<a name="registering-middleware"></a>
## Registrando Middleware

<a name="global-middleware"></a>
### Middleware Global

Se você quiser que um middleware seja executado durante todas as requisições HTTP à sua aplicação, pode adicioná-lo à pilha global de middlewares no arquivo `bootstrap/app.php` da sua aplicação:

```php
use App\Http\Middleware\EnsureTokenIsValid;

->withMiddleware(function (Middleware $middleware): void {
     $middleware->append(EnsureTokenIsValid::class);
})
```

O objeto `$middleware` fornecido ao closure `withMiddleware` é uma instância de `Illuminate\Foundation\Configuration\Middleware` e é responsável por gerenciar os middlewares atribuídos às rotas da sua aplicação. O método `append` adiciona o middleware ao final da lista de middlewares globais. Se você quiser adicionar um middleware no início da lista, deve usar o método `prepend`.

Se um middleware precisar ser executado em um ponto específico da pilha global padrão de middlewares do Laravel, você pode usar os métodos `insertBefore` e `insertAfter`. Ambos os métodos aceitam o middleware que já está na pilha, em relação ao qual você deseja posicionar o novo middleware, seguido do middleware que você deseja inserir:

```php
use App\Http\Middleware\SanitizeInput;
use App\Http\Middleware\StripCrossOriginReferer;
use Illuminate\Foundation\Http\Middleware\TrimStrings;
use Illuminate\Http\Middleware\TrustProxies;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->insertAfter(TrustProxies::class, StripCrossOriginReferer::class);

    $middleware->insertBefore(TrimStrings::class, SanitizeInput::class);
})
```

Você também pode passar um array de middlewares como segundo argumento para qualquer um dos métodos.

> [!WARNING]
> Se o middleware em relação ao qual você está se posicionando não fizer parte da pilha global de middlewares, nada será inserido.

<a name="manually-managing-laravels-default-global-middleware"></a>
#### Gerenciando Manualmente o Middleware Global Padrão do Laravel

Se você quiser gerenciar manualmente a pilha global de middlewares do Laravel, pode fornecer a pilha padrão de middlewares globais do Laravel ao método `use`. Em seguida, você pode ajustar a pilha padrão de middlewares conforme necessário:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->use([
        \Illuminate\Http\Middleware\ValidatePathEncoding::class,
        \Illuminate\Foundation\Http\Middleware\InvokeDeferredCallbacks::class,
        // \Illuminate\Http\Middleware\TrustHosts::class,
        \Illuminate\Http\Middleware\TrustProxies::class,
        \Illuminate\Http\Middleware\HandleCors::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestsDuringMaintenance::class,
        \Illuminate\Http\Middleware\ValidatePostSize::class,
        \Illuminate\Foundation\Http\Middleware\TrimStrings::class,
        \Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull::class,
    ]);
})
```

<a name="assigning-middleware-to-routes"></a>
### Atribuindo Middleware a Rotas

Se você quiser atribuir middlewares a rotas específicas, pode invocar o método `middleware` ao definir a rota:

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::get('/profile', function () {
    // ...
})->middleware(EnsureTokenIsValid::class);
```

Você pode atribuir vários middlewares à rota passando um array de nomes de middleware ao método `middleware`:

```php
Route::get('/', function () {
    // ...
})->middleware([First::class, Second::class]);
```

<a name="excluding-middleware"></a>
#### Excluindo Middleware

Ao atribuir middlewares a um grupo de rotas, ocasionalmente você pode precisar impedir que o middleware seja aplicado a uma rota individual dentro do grupo. Você pode fazer isso usando o método `withoutMiddleware`:

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::middleware([EnsureTokenIsValid::class])->group(function () {
    Route::get('/', function () {
        // ...
    });

    Route::get('/profile', function () {
        // ...
    })->withoutMiddleware([EnsureTokenIsValid::class]);
});
```

Você também pode excluir um conjunto específico de middlewares de um [grupo](/docs/{{version}}/routing#route-groups) inteiro de definições de rota:

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::withoutMiddleware([EnsureTokenIsValid::class])->group(function () {
    Route::get('/profile', function () {
        // ...
    });
});
```

O método `withoutMiddleware` só pode remover middlewares de rota e não se aplica ao [middleware global](#global-middleware).

<a name="middleware-groups"></a>
### Grupos de Middleware

Às vezes, você pode querer agrupar vários middlewares sob uma única chave para facilitar a atribuição deles a rotas. Você pode fazer isso usando o método `appendToGroup` dentro do arquivo `bootstrap/app.php` da sua aplicação:

```php
use App\Http\Middleware\First;
use App\Http\Middleware\Second;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->appendToGroup('group-name', [
        First::class,
        Second::class,
    ]);

    $middleware->prependToGroup('group-name', [
        First::class,
        Second::class,
    ]);
})
```

Grupos de middleware podem ser atribuídos a rotas e ações de controlador usando a mesma sintaxe dos middlewares individuais:

```php
Route::get('/', function () {
    // ...
})->middleware('group-name');

Route::middleware(['group-name'])->group(function () {
    // ...
});
```

<a name="laravels-default-middleware-groups"></a>
#### Grupos de Middleware Padrão do Laravel

O Laravel inclui grupos de middleware `web` e `api` predefinidos que contêm middlewares comuns que você pode querer aplicar às suas rotas web e de API. Lembre-se: o Laravel aplica automaticamente esses grupos de middleware aos arquivos `routes/web.php` e `routes/api.php` correspondentes:

<div class="overflow-auto">

| O Grupo de Middleware `web`                                |
| --------------------------------------------------------- |
| `Illuminate\Cookie\Middleware\EncryptCookies`             |
| `Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse` |
| `Illuminate\Session\Middleware\StartSession`              |
| `Illuminate\View\Middleware\ShareErrorsFromSession`       |
| `Illuminate\Foundation\Http\Middleware\PreventRequestForgery` |
| `Illuminate\Routing\Middleware\SubstituteBindings`        |

</div>

<div class="overflow-auto">

| O Grupo de Middleware `api`                         |
| -------------------------------------------------- |
| `Illuminate\Routing\Middleware\SubstituteBindings` |

</div>

Se você quiser anexar middlewares ou colocá-los no início desses grupos, pode usar os métodos `web` e `api` dentro do arquivo `bootstrap/app.php` da sua aplicação. Os métodos `web` e `api` são alternativas convenientes ao método `appendToGroup`:

```php
use App\Http\Middleware\EnsureTokenIsValid;
use App\Http\Middleware\EnsureUserIsSubscribed;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        EnsureUserIsSubscribed::class,
    ]);

    $middleware->api(prepend: [
        EnsureTokenIsValid::class,
    ]);
})
```

Você pode até mesmo substituir uma das entradas dos grupos de middleware padrão do Laravel por um middleware personalizado seu:

```php
use App\Http\Middleware\StartCustomSession;
use Illuminate\Session\Middleware\StartSession;

$middleware->web(replace: [
    StartSession::class => StartCustomSession::class,
]);
```

Ou você pode remover um middleware completamente:

```php
$middleware->web(remove: [
    StartSession::class,
]);
```

Se você precisar que um middleware seja executado em uma posição específica dentro de um grupo, pode usar os métodos `insertBeforeInGroup` e `insertAfterInGroup`:

```php
use App\Http\Middleware\EnsureUserIsSubscribed;
use Illuminate\Session\Middleware\StartSession;

$middleware->insertAfterInGroup('web', StartSession::class, EnsureUserIsSubscribed::class);
```

<a name="manually-managing-laravels-default-middleware-groups"></a>
#### Gerenciando Manualmente os Grupos de Middleware Padrão do Laravel

Se você quiser gerenciar manualmente todos os middlewares dentro dos grupos de middleware padrão `web` e `api` do Laravel, pode redefinir os grupos por completo. O exemplo abaixo definirá os grupos de middleware `web` e `api` com seus middlewares padrão, permitindo que você os personalize conforme necessário:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->group('web', [
        \Illuminate\Cookie\Middleware\EncryptCookies::class,
        \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestForgery::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
        // \Illuminate\Session\Middleware\AuthenticateSession::class,
    ]);

    $middleware->group('api', [
        // \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
        // 'throttle:api',
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
    ]);
})
```

> [!NOTE]
> Por padrão, os grupos de middleware `web` e `api` são aplicados automaticamente aos arquivos `routes/web.php` e `routes/api.php` correspondentes da sua aplicação pelo arquivo `bootstrap/app.php`.

<a name="middleware-aliases"></a>
### Aliases de Middleware

Você pode atribuir aliases a middlewares no arquivo `bootstrap/app.php` da sua aplicação. Aliases de middleware permitem definir um alias curto para uma determinada classe de middleware, o que pode ser especialmente útil para middlewares com nomes de classe longos:

```php
use App\Http\Middleware\EnsureUserIsSubscribed;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'subscribed' => EnsureUserIsSubscribed::class
    ]);
})
```

Depois que o alias do middleware for definido no arquivo `bootstrap/app.php` da sua aplicação, você pode usar o alias ao atribuir o middleware a rotas:

```php
Route::get('/profile', function () {
    // ...
})->middleware('subscribed');
```

Para conveniência, alguns dos middlewares integrados do Laravel têm aliases por padrão. Por exemplo, o middleware `auth` é um alias para o middleware `Illuminate\Auth\Middleware\Authenticate`. Veja abaixo uma lista dos aliases de middleware padrão:

<div class="overflow-auto">

| Alias              | Middleware                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------- |
| `auth`             | `Illuminate\Auth\Middleware\Authenticate`                                                                     |
| `auth.basic`       | `Illuminate\Auth\Middleware\AuthenticateWithBasicAuth`                                                        |
| `auth.session`     | `Illuminate\Session\Middleware\AuthenticateSession`                                                           |
| `cache.headers`    | `Illuminate\Http\Middleware\SetCacheHeaders`                                                                  |
| `can`              | `Illuminate\Auth\Middleware\Authorize`                                                                        |
| `guest`            | `Illuminate\Auth\Middleware\RedirectIfAuthenticated`                                                          |
| `password.confirm` | `Illuminate\Auth\Middleware\RequirePassword`                                                                  |
| `precognitive`     | `Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests`                                            |
| `signed`           | `Illuminate\Routing\Middleware\ValidateSignature`                                                             |
| `subscribed`       | `\Spark\Http\Middleware\VerifyBillableIsSubscribed`                                                           |
| `throttle`         | `Illuminate\Routing\Middleware\ThrottleRequests` ou `Illuminate\Routing\Middleware\ThrottleRequestsWithRedis` |
| `verified`         | `Illuminate\Auth\Middleware\EnsureEmailIsVerified`                                                            |

</div>

<a name="sorting-middleware"></a>
### Ordenando Middleware

Raramente, você pode precisar que seus middlewares sejam executados em uma ordem específica, mas não ter controle sobre a ordem deles quando forem atribuídos à rota. Nessas situações, você pode especificar a prioridade dos seus middlewares usando o método `priority` no arquivo `bootstrap/app.php` da sua aplicação:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->priority([
        \Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests::class,
        \Illuminate\Cookie\Middleware\EncryptCookies::class,
        \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestForgery::class,
        \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
        \Illuminate\Routing\Middleware\ThrottleRequests::class,
        \Illuminate\Routing\Middleware\ThrottleRequestsWithRedis::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
        \Illuminate\Contracts\Auth\Middleware\AuthenticatesRequests::class,
        \Illuminate\Auth\Middleware\Authorize::class,
    ]);
})
```

Se você quiser adicionar middlewares à lista de prioridade existente sem substituí-la, pode usar os métodos `prependToPriorityList` ou `appendToPriorityList`. O método `prependToPriorityList` insere o middleware fornecido antes de outro middleware, enquanto o método `appendToPriorityList` o insere depois de outro middleware:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->prependToPriorityList(
        before: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        prepend: \App\Http\Middleware\EnsureTokenIsValid::class,
    );

    $middleware->appendToPriorityList(
        after: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        append: \App\Http\Middleware\EnsureUserIsSubscribed::class,
    );
})
```

Os argumentos `before` e `after` também podem ser um array de classes de middleware.

<a name="middleware-parameters"></a>
## Parâmetros de Middleware

Middlewares também podem receber parâmetros adicionais. Por exemplo, se a sua aplicação precisar verificar se o usuário autenticado tem um determinado "papel" antes de executar uma determinada ação, você poderia criar um middleware `EnsureUserHasRole` que recebe um nome de papel como argumento adicional.

Parâmetros adicionais de middleware serão passados ao middleware após o argumento `$next`:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserHasRole
{
    /**
     * Manipular uma requisição recebida
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next, string $role): Response
    {
        if (! $request->user()->hasRole($role)) {
            // Redirect...
        }

        return $next($request);
    }
}
```

Parâmetros de middleware podem ser especificados ao definir a rota separando o nome do middleware e os parâmetros com um `:`:

```php
use App\Http\Middleware\EnsureUserHasRole;

Route::put('/post/{id}', function (string $id) {
    // ...
})->middleware(EnsureUserHasRole::class.':editor');
```

Vários parâmetros podem ser delimitados por vírgulas:

```php
Route::put('/post/{id}', function (string $id) {
    // ...
})->middleware(EnsureUserHasRole::class.':editor,publisher');
```

<a name="terminable-middleware"></a>
## Middleware Terminável

Às vezes, um middleware pode precisar fazer algum trabalho depois que a resposta HTTP tiver sido enviada ao navegador. Se você definir um método `terminate` no seu middleware e o seu servidor web estiver usando [FastCGI](https://www.php.net/manual/en/install.fpm.php), o método `terminate` será chamado automaticamente após a resposta ser enviada ao navegador:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class TerminatingMiddleware
{
    /**
     * Manipular uma requisição recebida
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        return $next($request);
    }

    /**
     * Manipular tarefas após a resposta ter sido enviada ao navegador
     */
    public function terminate(Request $request, Response $response): void
    {
        // ...
    }
}
```

O método `terminate` deve receber tanto a requisição quanto a resposta. Depois de definir um middleware terminável, você deve adicioná-lo à lista de rotas ou ao middleware global no arquivo `bootstrap/app.php` da sua aplicação.

Ao chamar o método `terminate` no seu middleware, o Laravel resolverá uma nova instância do middleware a partir do [service container](/docs/{{version}}/container). Se você quiser usar a mesma instância do middleware quando os métodos `handle` e `terminate` forem chamados, registre o middleware no container usando o método `singleton` do container. Normalmente, isso deve ser feito no método `register` do seu `AppServiceProvider`:

```php
use App\Http\Middleware\TerminatingMiddleware;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(TerminatingMiddleware::class);
}
```
