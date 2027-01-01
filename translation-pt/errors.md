# Tratamento de Erros

- [Introdução](#introduction)
- [Configuração](#configuration)
- [Tratamento de Exceções](#handling-exceptions)
    - [Relatando Exceções](#reporting-exceptions)
    - [Níveis de Log de Exceções](#exception-log-levels)
    - [Ignorando Exceções por Tipo](#ignoring-exceptions-by-type)
    - [Renderizando Exceções](#rendering-exceptions)
    - [Exceções Relatáveis e Renderizáveis](#renderable-exceptions)
- [Limitando a Taxa de Exceções Relatadas](#throttling-reported-exceptions)
- [Exceções HTTP](#http-exceptions)
    - [Páginas de Erro HTTP Personalizadas](#custom-http-error-pages)

<a name="introduction"></a>
## Introdução

Quando você inicia um novo projeto Laravel, o tratamento de erros e exceções já está configurado para você; no entanto, a qualquer momento, você pode usar o método `withExceptions` no `bootstrap/app.php` da sua aplicação para gerenciar como as exceções são relatadas e renderizadas pela sua aplicação.

O objeto `$exceptions` fornecido ao closure `withExceptions` é uma instância de `Illuminate\Foundation\Configuration\Exceptions` e é responsável por gerenciar o tratamento de exceções na sua aplicação. Vamos analisar esse objeto mais a fundo ao longo desta documentação.

<a name="configuration"></a>
## Configuração

A opção `debug` no seu arquivo de configuração `config/app.php` determina quanta informação sobre um erro é realmente exibida ao usuário. Por padrão, essa opção é definida para respeitar o valor da variável de ambiente `APP_DEBUG`, armazenada no seu arquivo `.env`.

Durante o desenvolvimento local, você deve definir a variável de ambiente `APP_DEBUG` como `true`.

> [!WARNING]
> No seu ambiente de produção, o valor de `APP_DEBUG` deve ser sempre `false`. Se o valor for definido como `true` em produção, você corre o risco de expor valores de configuração sensíveis aos usuários finais da sua aplicação.

<a name="handling-exceptions"></a>
## Tratamento de Exceções

<a name="reporting-exceptions"></a>
### Relatando Exceções

No Laravel, o relato de exceções é usado para registrar exceções em log ou enviá-las a um serviço externo como [Laravel Nightwatch](https://nightwatch.laravel.com), [Sentry](https://github.com/getsentry/sentry-laravel) ou [Flare](https://flareapp.io). Por padrão, as exceções serão registradas com base na sua configuração de [logging](/docs/{{version}}/logging). No entanto, você pode registrar as exceções da maneira que preferir.

Se você precisar relatar diferentes tipos de exceções de maneiras diferentes, pode usar o método `report` no `bootstrap/app.php` da sua aplicação para registrar um closure que deve ser executado quando uma exceção de um determinado tipo precisar ser relatada. O Laravel determinará qual tipo de exceção o closure relata examinando o type-hint do closure:

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->report(function (InvalidOrderException $e) {
        // ...
    });
})
```

Quando você registra um callback personalizado de relato de exceções usando o método `report`, o Laravel ainda registrará a exceção usando a configuração de logging padrão da aplicação. Se você quiser interromper a propagação da exceção para a pilha de logging padrão, pode usar o método `stop` ao definir seu callback de relato ou retornar `false` do callback:

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->report(function (InvalidOrderException $e) {
        // ...
    })->stop();

    $exceptions->report(function (InvalidOrderException $e) {
        return false;
    });
})
```

> [!NOTE]
> Para personalizar o relato de uma exceção, você também pode usar [exceções relatáveis](/docs/{{version}}/errors#renderable-exceptions).

<a name="global-log-context"></a>
#### Contexto Global de Log

Se disponível, o Laravel adiciona automaticamente o ID do usuário atual à mensagem de log de cada exceção como dados contextuais. Você pode definir seus próprios dados contextuais globais usando o método `context` no arquivo `bootstrap/app.php` da sua aplicação. Essas informações serão incluídas na mensagem de log de cada exceção gravada pela sua aplicação:

```php
->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->context(fn () => [
        'foo' => 'bar',
    ]);
})
```

<a name="exception-log-context"></a>
#### Contexto de Log da Exceção

Enquanto adicionar contexto a cada mensagem de log pode ser útil, às vezes uma exceção específica pode ter um contexto único que você gostaria de incluir nos seus logs. Ao definir um método `context` em uma das exceções da sua aplicação, você pode especificar qualquer dado relevante para essa exceção que deve ser adicionado à entrada de log da exceção:

```php
<?php

namespace App\Exceptions;

use Exception;

class InvalidOrderException extends Exception
{
    // ...

    /**
     * Obtenha as informações de contexto da exceção
     *
     * @return array<string, mixed>
     */
    public function context(): array
    {
        return ['order_id' => $this->orderId];
    }
}
```

<a name="the-report-helper"></a>
#### A Função Auxiliar `report`

Às vezes, você pode precisar relatar uma exceção mas continuar tratando a requisição atual. A função auxiliar `report` permite que você relate rapidamente uma exceção sem renderizar uma página de erro para o usuário:

```php
public function isValid(string $value): bool
{
    try {
        // Validate the value...
    } catch (Throwable $e) {
        report($e);

        return false;
    }
}
```

<a name="deduplicating-reported-exceptions"></a>
#### Deduplicando Exceções Relatadas

Se você estiver usando a função `report` em toda a sua aplicação, pode ocasionalmente relatar a mesma exceção várias vezes, criando entradas duplicadas nos seus logs.

Se você quiser garantir que uma única instância de uma exceção seja relatada apenas uma vez, pode invocar o método `dontReportDuplicates` no arquivo `bootstrap/app.php` da sua aplicação:

```php
->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReportDuplicates();
})
```

Agora, quando a função auxiliar `report` for chamada com a mesma instância de uma exceção, apenas a primeira chamada será relatada:

```php
$original = new RuntimeException('Whoops!');

report($original); // reported

try {
    throw $original;
} catch (Throwable $caught) {
    report($caught); // ignored
}

report($original); // ignored
report($caught); // ignored
```

<a name="exception-log-levels"></a>
### Níveis de Log de Exceções

Quando mensagens são gravadas nos [logs](/docs/{{version}}/logging) da sua aplicação, as mensagens são gravadas em um determinado [nível de log](/docs/{{version}}/logging#log-levels), que indica a gravidade ou a importância da mensagem que está sendo registrada.

Como observado acima, mesmo quando você registra um callback personalizado de relato de exceções usando o método `report`, o Laravel ainda registrará a exceção usando a configuração de logging padrão da aplicação; no entanto, como o nível de log às vezes pode influenciar os canais em que uma mensagem é registrada, você pode querer configurar o nível de log em que determinadas exceções são registradas.

Para fazer isso, você pode usar o método `level` no arquivo `bootstrap/app.php` da sua aplicação. Esse método recebe o tipo da exceção como seu primeiro argumento e o nível de log como seu segundo argumento:

```php
use PDOException;
use Psr\Log\LogLevel;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->level(PDOException::class, LogLevel::CRITICAL);
})
```

<a name="ignoring-exceptions-by-type"></a>
### Ignorando Exceções por Tipo

Ao construir sua aplicação, haverá alguns tipos de exceções que você nunca vai querer relatar. Para ignorar essas exceções, você pode usar o método `dontReport` no arquivo `bootstrap/app.php` da sua aplicação. Qualquer classe fornecida a esse método nunca será relatada; no entanto, essa classe ainda pode ter uma lógica de renderização personalizada:

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReport([
        InvalidOrderException::class,
    ]);
})
```

Alternativamente, você pode simplesmente "marcar" uma classe de exceção com a interface `Illuminate\Contracts\Debug\ShouldntReport`. Quando uma exceção é marcada com essa interface, ela nunca será relatada pelo manipulador de exceções do Laravel:

```php
<?php

namespace App\Exceptions;

use Exception;
use Illuminate\Contracts\Debug\ShouldntReport;

class PodcastProcessingException extends Exception implements ShouldntReport
{
    //
}
```

Se você precisar de ainda mais controle sobre quando um determinado tipo de exceção é ignorado, pode fornecer um closure ao método `dontReportWhen`:

```php
use App\Exceptions\InvalidOrderException;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReportWhen(function (Throwable $e) {
        return $e instanceof PodcastProcessingException &&
               $e->reason() === 'Subscription expired';
    });
})
```

Internamente, o Laravel já ignora alguns tipos de erros para você, como exceções resultantes de erros HTTP 404, respostas HTTP 403 geradas por incompatibilidades de origem ou respostas HTTP 419 geradas por tokens CSRF inválidos. Se você quiser instruir o Laravel a parar de ignorar um determinado tipo de exceção, pode usar o método `stopIgnoring` no arquivo `bootstrap/app.php` da sua aplicação:

```php
use Symfony\Component\HttpKernel\Exception\HttpException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->stopIgnoring(HttpException::class);
})
```

<a name="rendering-exceptions"></a>
### Renderizando Exceções

Por padrão, o manipulador de exceções do Laravel converterá as exceções em uma resposta HTTP para você. No entanto, você pode registrar um closure de renderização personalizado para exceções de um determinado tipo. Você pode fazer isso usando o método `render` no arquivo `bootstrap/app.php` da sua aplicação.

O closure passado ao método `render` deve retornar uma instância de `Illuminate\Http\Response`, que pode ser gerada por meio da função auxiliar `response`. O Laravel determinará qual tipo de exceção o closure renderiza examinando o type-hint do closure:

```php
use App\Exceptions\InvalidOrderException;
use Illuminate\Http\Request;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (InvalidOrderException $e, Request $request) {
        return response()->view('errors.invalid-order', status: 500);
    });
})
```

Você também pode usar o método `render` para substituir o comportamento de renderização de exceções internas do Laravel ou do Symfony, como `NotFoundHttpException`. Se o closure fornecido ao método `render` não retornar um valor, a renderização de exceção padrão do Laravel será utilizada:

```php
use Illuminate\Http\Request;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (NotFoundHttpException $e, Request $request) {
        if ($request->is('api/*')) {
            return response()->json([
                'message' => 'Record not found.'
            ], 404);
        }
    });
})
```

<a name="rendering-exceptions-as-json"></a>
#### Renderizando Exceções como JSON

Ao renderizar uma exceção, o Laravel determinará automaticamente se a exceção deve ser renderizada como uma resposta HTML ou JSON com base no cabeçalho `Accept` da requisição. Se você quiser personalizar como o Laravel determina se deve renderizar respostas de exceção HTML ou JSON, pode usar o método `shouldRenderJsonWhen`:

```php
use Illuminate\Http\Request;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->shouldRenderJsonWhen(function (Request $request, Throwable $e) {
        if ($request->is('admin/*')) {
            return true;
        }

        return $request->expectsJson();
    });
})
```

<a name="customizing-the-exception-response"></a>
#### Personalizando a Resposta de Exceção

Raramente, você pode precisar personalizar toda a resposta HTTP renderizada pelo manipulador de exceções do Laravel. Para fazer isso, você pode registrar um closure de personalização de resposta usando o método `respond`:

```php
use Symfony\Component\HttpFoundation\Response;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->respond(function (Response $response) {
        if ($response->getStatusCode() === 419) {
            return back()->with([
                'message' => 'The page expired, please try again.',
            ]);
        }

        return $response;
    });
})
```

<a name="renderable-exceptions"></a>
### Exceções Relatáveis e Renderizáveis

Em vez de definir comportamento personalizado de relato e renderização no arquivo `bootstrap/app.php` da sua aplicação, você pode definir métodos `report` e `render` diretamente nas exceções da sua aplicação. Quando esses métodos existem, eles serão chamados automaticamente pelo framework:

```php
<?php

namespace App\Exceptions;

use Exception;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class InvalidOrderException extends Exception
{
    /**
     * Report the exception.
     */
    public function report(): void
    {
        // ...
    }

    /**
     * Renderize a exceção como uma resposta HTTP
     */
    public function render(Request $request): Response
    {
        return response(/* ... */);
    }
}
```

Se sua exceção estender uma exceção que já é renderizável, como uma exceção interna do Laravel ou do Symfony, você pode retornar `false` do método `render` da exceção para renderizar a resposta HTTP padrão da exceção:

```php
/**
 * Render the exception as an HTTP response.
 */
public function render(Request $request): Response|bool
{
    if (/** Determine se a exceção precisa de renderização personalizada*/) {

        return response(/* ... */);
    }

    return false;
}
```

Se sua exceção contiver uma lógica de relato personalizada que só seja necessária quando determinadas condições forem atendidas, às vezes, pode ser necessário instruir o Laravel a relatar a exceção usando a configuração padrão de tratamento de exceções. Para fazer isso, você pode retornar `false` do método `report` da exceção:

```php
/**
 * Report the exception.
 */
public function report(): bool
{
    if (/** Determine se a exceção precisa de relato personalizado*/) {

        // ...

        return true;
    }

    return false;
}
```

> [!NOTE]
> Você pode declarar o type-hint de quaisquer dependências exigidas pelo método `report` e elas serão injetadas automaticamente no método pelo [service container](/docs/{{version}}/container) do Laravel.

<a name="throttling-reported-exceptions"></a>
### Limitando a Taxa de Exceções Relatadas

Se sua aplicação relatar um número muito grande de exceções, você pode querer limitar quantas exceções são realmente registradas ou enviadas ao serviço externo de rastreamento de erros da sua aplicação.

Para usar uma taxa de amostragem aleatória de exceções, você pode usar o método `throttle` no arquivo `bootstrap/app.php` da sua aplicação. O método `throttle` recebe um closure que deve retornar uma instância de `Lottery`:

```php
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        return Lottery::odds(1, 1000);
    });
})
```

Também é possível amostrar condicionalmente com base no tipo da exceção. Se você quiser amostrar apenas instâncias de uma classe de exceção específica, pode retornar uma instância de `Lottery` somente para essa classe:

```php
use App\Exceptions\ApiMonitoringException;
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof ApiMonitoringException) {
            return Lottery::odds(1, 1000);
        }
    });
})
```

Você também pode limitar a taxa de exceções registradas ou enviadas a um serviço externo de rastreamento de erros retornando uma instância de `Limit` em vez de uma instância de `Lottery`. Isso é útil se você quiser se proteger contra rajadas repentinas de exceções lotando seus logs, por exemplo, quando um serviço de terceiros usado pela sua aplicação está fora do ar:

```php
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof BroadcastException) {
            return Limit::perMinute(300);
        }
    });
})
```

Por padrão, os limites usarão a classe da exceção como chave de limitação de taxa. Você pode personalizar isso especificando sua própria chave usando o método `by` no `Limit`:

```php
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof BroadcastException) {
            return Limit::perMinute(300)->by($e->getMessage());
        }
    });
})
```

Claro, você pode retornar uma mistura de instâncias de `Lottery` e `Limit` para diferentes exceções:

```php
use App\Exceptions\ApiMonitoringException;
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        return match (true) {
            $e instanceof BroadcastException => Limit::perMinute(300),
            $e instanceof ApiMonitoringException => Lottery::odds(1, 1000),
            default => Limit::none(),
        };
    });
})
```

<a name="http-exceptions"></a>
## Exceções HTTP

Algumas exceções descrevem códigos de erro HTTP do servidor. Por exemplo, pode ser um erro de "página não encontrada" (404), um "erro de não autorizado" (401) ou até mesmo um erro 500 gerado pelo desenvolvedor. Para gerar tal resposta de qualquer lugar da sua aplicação, você pode usar a função auxiliar `abort`:

```php
abort(404);
```

<a name="custom-http-error-pages"></a>
### Páginas de Erro HTTP Personalizadas

O Laravel facilita a exibição de páginas de erro personalizadas para vários códigos de status HTTP. Por exemplo, para personalizar a página de erro para códigos de status HTTP 404, crie um template de view `resources/views/errors/404.blade.php`. Essa view será renderizada para todos os erros 404 gerados pela sua aplicação. As views dentro desse diretório devem ser nomeadas de acordo com o código de status HTTP a que correspondem. A instância de `Symfony\Component\HttpKernel\Exception\HttpException` lançada pela função `abort` será passada à view como uma variável `$exception`:

```blade
<h2>{{ $exception->getMessage() }}</h2>
```

Você pode publicar os templates de páginas de erro padrão do Laravel usando o comando Artisan `vendor:publish`. Depois que os templates forem publicados, você poderá personalizá-los como quiser:

```shell
php artisan vendor:publish --tag=laravel-errors
```

<a name="fallback-http-error-pages"></a>
#### Páginas de Erro HTTP de Fallback

Você também pode definir uma página de erro "fallback" para uma determinada série de códigos de status HTTP. Essa página será renderizada se não houver uma página correspondente para o código de status HTTP específico que ocorreu. Para fazer isso, defina um template `4xx.blade.php` e um template `5xx.blade.php` no diretório `resources/views/errors` da sua aplicação.

Quando definir páginas de erro de fallback, as páginas de fallback não afetarão as respostas de erro `401`, `402`, `403`, `404`, `419`, `429`, `500` e `503`, pois o Laravel possui páginas internas e dedicadas para esses códigos de status. Para personalizar as páginas renderizadas para esses códigos de status, você deve definir uma página de erro personalizada para cada um deles individualmente.
