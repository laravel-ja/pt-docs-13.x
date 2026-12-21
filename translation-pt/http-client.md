# Cliente HTTP

- [Introdução](#introduction)
- [Fazendo Requisições](#making-requests)
    - [Dados da Requisição](#request-data)
    - [Cabeçalhos](#headers)
    - [Autenticação](#authentication)
    - [Timeout](#timeout)
    - [Novas Tentativas](#retries)
    - [Tratamento de Erros](#error-handling)
    - [Middleware do Guzzle](#guzzle-middleware)
    - [Opções do Guzzle](#guzzle-options)
- [Requisições Concorrentes](#concurrent-requests)
    - [Agrupamento de Requisições](#request-pooling)
    - [Lote de Requisições](#request-batching)
- [Macros](#macros)
- [Testes](#testing)
    - [Simulando Respostas](#faking-responses)
    - [Inspecionando Requisições](#inspecting-requests)
    - [Evitando Requisições não Simuladas](#preventing-stray-requests)
- [Eventos](#events)

<a name="introduction"></a>
## Introdução

O Laravel oferece uma API expressiva e minimalista em torno do [cliente HTTP Guzzle](http://docs.guzzlephp.org/en/stable/), permitindo que você faça rapidamente requisições HTTP de saída para se comunicar com outras aplicações web. O wrapper do Laravel em torno do Guzzle concentra-se nos seus casos de uso mais comuns e em uma excelente experiência do desenvolvedor.

<a name="making-requests"></a>
## Fazendo Requisições

Para fazer requisições, você pode usar os métodos `head`, `get`, `post`, `put`, `patch` e `delete` fornecidos pela facade `Http`. Primeiro, vamos examinar como fazer uma requisição `GET` básica para outra URL:

```php
use Illuminate\Support\Facades\Http;

$response = Http::get('http://example.com');
```

O método `get` retorna uma instância de `Illuminate\Http\Client\Response`, que fornece uma variedade de métodos que podem ser usados para inspecionar a resposta:

```php
$response->body() : string;
$response->json($key = null, $default = null, $flags = null) : mixed;
$response->object() : object;
$response->collect($key = null) : Illuminate\Support\Collection;
$response->resource() : resource;
$response->status() : int;
$response->successful() : bool;
$response->redirect(): bool;
$response->failed() : bool;
$response->clientError() : bool;
$response->header($header) : string;
$response->headers() : array;
```

O objeto `Illuminate\Http\Client\Response` também implementa a interface `ArrayAccess` do PHP, permitindo que você acesse diretamente os dados JSON da resposta no próprio objeto de resposta:

```php
return Http::get('http://example.com/users/1')['name'];
```

Além dos métodos de resposta listados acima, os seguintes métodos podem ser usados para determinar se a resposta tem um código de status específico:

```php
$response->ok() : bool;                  // 200 OK
$response->created() : bool;             // 201 Created
$response->accepted() : bool;            // 202 Accepted
$response->noContent() : bool;           // 204 No Content
$response->movedPermanently() : bool;    // 301 Moved Permanently
$response->found() : bool;               // 302 Found
$response->badRequest() : bool;          // 400 Bad Request
$response->unauthorized() : bool;        // 401 Unauthorized
$response->paymentRequired() : bool;     // 402 Payment Required
$response->forbidden() : bool;           // 403 Forbidden
$response->notFound() : bool;            // 404 Not Found
$response->requestTimeout() : bool;      // 408 Request Timeout
$response->conflict() : bool;            // 409 Conflict
$response->unprocessableEntity() : bool; // 422 Unprocessable Entity
$response->tooManyRequests() : bool;     // 429 Too Many Requests
$response->serverError() : bool;         // >= 500 Server Error
```

<a name="uri-templates"></a>
#### Templates de URI

O cliente HTTP também permite construir URLs de requisição usando a [especificação de template de URI](https://www.rfc-editor.org/rfc/rfc6570). Para definir os parâmetros de URL que podem ser expandidos pelo seu template de URI, você pode usar o método `withUrlParameters`:

```php
Http::withUrlParameters([
    'endpoint' => 'https://laravel.com',
    'page' => 'docs',
    'version' => '13.x',
    'topic' => 'validation',
])->get('{+endpoint}/{page}/{version}/{topic}');
```

<a name="dumping-requests"></a>
#### Fazendo Dump de Requisições

Se você quiser inspecionar a instância da requisição de saída antes de ela ser enviada e interromper a execução do script, você pode adicionar o método `dd` ao início da definição da sua requisição:

```php
return Http::dd()->get('http://example.com');
```

<a name="request-data"></a>
### Dados da Requisição

Claro, é comum ao fazer requisições `POST`, `PUT` e `PATCH` enviar dados adicionais junto com a sua requisição, então esses métodos aceitam um array de dados como segundo argumento. Por padrão, os dados serão enviados usando o tipo de conteúdo `application/json`:

```php
use Illuminate\Support\Facades\Http;

$response = Http::post('http://example.com/users', [
    'name' => 'Steve',
    'role' => 'Network Administrator',
]);
```

<a name="get-request-query-parameters"></a>
#### Parâmetros de Query String de Requisições GET

Ao fazer requisições `GET`, você pode anexar uma query string diretamente à URL ou passar um array de pares chave / valor como segundo argumento para o método `get`:

```php
$response = Http::get('http://example.com/users', [
    'name' => 'Taylor',
    'page' => 1,
]);
```

Como alternativa, o método `withQueryParameters` pode ser usado:

```php
Http::retry(3, 100)->withQueryParameters([
    'name' => 'Taylor',
    'page' => 1,
])->get('http://example.com/users');
```

<a name="sending-form-url-encoded-requests"></a>
#### Enviando Requisições com Formulário Codificado em URL

Se você quiser enviar dados usando o tipo de conteúdo `application/x-www-form-urlencoded`, você deve chamar o método `asForm` antes de fazer a sua requisição:

```php
$response = Http::asForm()->post('http://example.com/users', [
    'name' => 'Sara',
    'role' => 'Privacy Consultant',
]);
```

<a name="sending-a-raw-request-body"></a>
#### Enviando um Corpo de Requisição Bruto

Você pode usar o método `withBody` se quiser fornecer um corpo de requisição bruto ao fazer uma requisição. O tipo de conteúdo deve ser fornecido por meio do segundo argumento do método:

```php
$response = Http::withBody(
    base64_encode($photo), 'image/jpeg'
)->post('http://example.com/photo');
```

<a name="multi-part-requests"></a>
#### Requisições Multipart

Se você quiser enviar arquivos como requisições multipart, você deve chamar o método `attach` antes de fazer a sua requisição. Esse método aceita o nome do arquivo e seu conteúdo. Se necessário, você pode fornecer um terceiro argumento que será considerado o nome do arquivo, enquanto um quarto argumento pode ser usado para fornecer cabeçalhos associados ao arquivo:

```php
$response = Http::attach(
    'attachment', file_get_contents('photo.jpg'), 'photo.jpg', ['Content-Type' => 'image/jpeg']
)->post('http://example.com/attachments');
```

Em vez de passar o conteúdo bruto de um arquivo, você pode passar um recurso de stream:

```php
$photo = fopen('photo.jpg', 'r');

$response = Http::attach(
    'attachment', $photo, 'photo.jpg'
)->post('http://example.com/attachments');
```

<a name="headers"></a>
### Cabeçalhos

Os cabeçalhos podem ser adicionados às requisições usando o método `withHeaders`. Esse método `withHeaders` aceita um array de pares chave / valor:

```php
$response = Http::withHeaders([
    'X-First' => 'foo',
    'X-Second' => 'bar'
])->post('http://example.com/users', [
    'name' => 'Taylor',
]);
```

Você pode usar o método `accept` para especificar o tipo de conteúdo que a sua aplicação está esperando em resposta à sua requisição:

```php
$response = Http::accept('application/json')->get('http://example.com/users');
```

Por conveniência, você pode usar o método `acceptJson` para especificar rapidamente que a sua aplicação espera o tipo de conteúdo `application/json` em resposta à sua requisição:

```php
$response = Http::acceptJson()->get('http://example.com/users');
```

O método `withHeaders` mescla novos cabeçalhos aos cabeçalhos existentes da requisição. Se necessário, você pode substituir todos os cabeçalhos por completo usando o método `replaceHeaders`:

```php
$response = Http::withHeaders([
    'X-Original' => 'foo',
])->replaceHeaders([
    'X-Replacement' => 'bar',
])->post('http://example.com/users', [
    'name' => 'Taylor',
]);
```

<a name="authentication"></a>
### Autenticação

Você pode especificar credenciais de autenticação básica e digest usando os métodos `withBasicAuth` e `withDigestAuth`, respectivamente:

```php
// Basic authentication...
$response = Http::withBasicAuth('taylor@laravel.com', 'secret')->post(/* ... */);

// Digest authentication...
$response = Http::withDigestAuth('taylor@laravel.com', 'secret')->post(/* ... */);
```

<a name="bearer-tokens"></a>
#### Tokens Bearer

Se você quiser adicionar rapidamente um token bearer ao cabeçalho `Authorization` da requisição, você pode usar o método `withToken`:

```php
$response = Http::withToken('token')->post(/* ... */);
```

<a name="timeout"></a>
### Timeout

O método `timeout` pode ser usado para especificar o número máximo de segundos para aguardar uma resposta. Por padrão, o cliente HTTP expirará após 30 segundos:

```php
$response = Http::timeout(3)->get(/* ... */);
```

Se o timeout fornecido for excedido, uma instância de `Illuminate\Http\Client\ConnectionException` será lançada.

Você pode especificar o número máximo de segundos para aguardar ao tentar se conectar a um servidor usando o método `connectTimeout`. O padrão é 10 segundos:

```php
$response = Http::connectTimeout(3)->get(/* ... */);
```

<a name="retries"></a>
### Novas Tentativas

Se você quiser que o cliente HTTP tente a requisição automaticamente novamente se ocorrer um erro do cliente ou do servidor, você pode usar o método `retry`. O método `retry` aceita o número máximo de vezes que a requisição deve ser tentada e o número de milissegundos que o Laravel deve aguardar entre as tentativas:

```php
$response = Http::retry(3, 100)->post(/* ... */);
```

Se você quiser calcular manualmente o número de milissegundos a aguardar entre as tentativas, você pode passar uma closure como segundo argumento para o método `retry`:

```php
use Exception;

$response = Http::retry(3, function (int $attempt, Exception $exception) {
    return $attempt * 100;
})->post(/* ... */);
```

Por conveniência, você também pode fornecer um array como primeiro argumento para o método `retry`. Esse array será usado para determinar quantos milissegundos aguardar entre as tentativas subsequentes:

```php
$response = Http::retry([100, 200])->post(/* ... */);
```

Se necessário, você pode passar um terceiro argumento para o método `retry`. O terceiro argumento deve ser um callable que determina se as novas tentativas devem realmente ser realizadas. Por exemplo, você pode querer tentar a requisição novamente apenas se a requisição inicial resultar em uma `ConnectionException`:

```php
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\PendingRequest;
use Throwable;

$response = Http::retry(3, 100, function (Throwable $exception, PendingRequest $request) {
    return $exception instanceof ConnectionException;
})->post(/* ... */);
```

Se uma tentativa de requisição falhar, você pode querer fazer uma alteração na requisição antes que uma nova tentativa seja feita. Você pode conseguir isso modificando o argumento de requisição fornecido ao callable que você forneceu para o método `retry`. Por exemplo, você pode querer tentar a requisição novamente com um novo token de autorização se a primeira tentativa retornou um erro de autenticação:

```php
use Illuminate\Http\Client\PendingRequest;
use Illuminate\Http\Client\RequestException;
use Throwable;

$response = Http::withToken($this->getToken())->retry(2, 0, function (Throwable $exception, PendingRequest $request) {
    if (! $exception instanceof RequestException || $exception->response->status() !== 401) {
        return false;
    }

    $request->withToken($this->getNewToken());

    return true;
})->post(/* ... */);
```

Se todas as requisições falharem, uma instância de `Illuminate\Http\Client\RequestException` será lançada. Se você quiser desativar esse comportamento, pode fornecer um argumento `throw` com valor `false`. Quando desativado, a última resposta recebida pelo cliente será retornada após todas as novas tentativas terem sido feitas:

```php
$response = Http::retry(3, 100, throw: false)->post(/* ... */);
```

> [!WARNING]
> Se todas as requisições falharem por causa de um problema de conexão, uma `Illuminate\Http\Client\ConnectionException` ainda será lançada mesmo quando o argumento `throw` estiver definido como `false`.

<a name="error-handling"></a>
### Tratamento de Erros

Ao contrário do comportamento padrão do Guzzle, o wrapper do cliente HTTP do Laravel não lança exceções em erros do cliente ou do servidor (respostas de nível `400` e `500` dos servidores). Você pode determinar se um desses erros foi retornado usando os métodos `successful`, `clientError` ou `serverError`:

```php
// Determine if the status code is >= 200 and < 300...
$response->successful();

// Determine if the status code is >= 400...
$response->failed();

// Determine if the response has a 400 level status code...
$response->clientError();

// Determine if the response has a 500 level status code...
$response->serverError();

// Immediately execute the given callback if there was a client or server error...
$response->onError(callable $callback);
```

<a name="throwing-exceptions"></a>
#### Lançando Exceções

Se você tiver uma instância de resposta e quiser lançar uma instância de `Illuminate\Http\Client\RequestException` se o código de status da resposta indicar um erro do cliente ou do servidor, você pode usar os métodos `throw` ou `throwIf`:

```php
use Illuminate\Http\Client\Response;

$response = Http::post(/* ... */);

// Throw an exception if a client or server error occurred...
$response->throw();

// Throw an exception if an error occurred and the given condition is true...
$response->throwIf($condition);

// Throw an exception if an error occurred and the given closure resolves to true...
$response->throwIf(fn (Response $response) => true);

// Throw an exception if an error occurred and the given condition is false...
$response->throwUnless($condition);

// Throw an exception if an error occurred and the given closure resolves to false...
$response->throwUnless(fn (Response $response) => false);

// Throw an exception if the response has a specific status code...
$response->throwIfStatus(403);

// Throw an exception unless the response has a specific status code...
$response->throwUnlessStatus(200);

// Throw an exception if a server error occurred (status >= 500)...
$response->throwIfServerError();

// Throw an exception if a client error occurred (status >= 400 and < 500)...
$response->throwIfClientError();

return $response['user']['id'];
```

A instância de `Illuminate\Http\Client\RequestException` tem uma propriedade pública `$response` que permitirá inspecionar a resposta retornada.

O método `throw` retorna a instância da resposta se nenhum erro ocorreu, permitindo encadear outras operações ao método `throw`:

```php
return Http::post(/* ... */)->throw()->json();
```

Se você quiser executar alguma lógica adicional antes que a exceção seja lançada, pode passar uma closure para o método `throw`. A exceção será lançada automaticamente após a closure ser invocada, então você não precisa relançar a exceção de dentro da closure:

```php
use Illuminate\Http\Client\Response;
use Illuminate\Http\Client\RequestException;

return Http::post(/* ... */)->throw(function (Response $response, RequestException $e) {
    // ...
})->json();
```

Por padrão, as mensagens de `RequestException` são truncadas para 120 caracteres quando registradas ou relatadas. Para personalizar ou desativar esse comportamento, você pode utilizar os métodos `truncateAt` e `dontTruncate` ao configurar o comportamento registrado da sua aplicação no seu arquivo `bootstrap/app.php`:

```php
use Illuminate\Http\Client\RequestException;

->registered(function (): void {
    // Truncate request exception messages to 240 characters...
    RequestException::truncateAt(240);

    // Disable request exception message truncation...
    RequestException::dontTruncate();
})
```

Como alternativa, você pode personalizar o comportamento de truncamento de exceções por requisição usando o método `truncateExceptionsAt`:

```php
return Http::truncateExceptionsAt(240)->post(/* ... */);
```

<a name="guzzle-middleware"></a>
### Middleware do Guzzle

Como o cliente HTTP do Laravel funciona com base no Guzzle, você pode aproveitar o [Middleware do Guzzle](https://docs.guzzlephp.org/en/stable/handlers-and-middleware.html) para manipular a requisição de saída ou inspecionar a resposta de entrada. Para manipular a requisição de saída, registre um middleware do Guzzle por meio do método `withRequestMiddleware`:

```php
use Illuminate\Support\Facades\Http;
use Psr\Http\Message\RequestInterface;

$response = Http::withRequestMiddleware(
    function (RequestInterface $request) {
        return $request->withHeader('X-Example', 'Value');
    }
)->get('http://example.com');
```

Da mesma forma, você pode inspecionar a resposta HTTP de entrada registrando um middleware por meio do método `withResponseMiddleware`:

```php
use Illuminate\Support\Facades\Http;
use Psr\Http\Message\ResponseInterface;

$response = Http::withResponseMiddleware(
    function (ResponseInterface $response) {
        $header = $response->getHeader('X-Example');

        // ...

        return $response;
    }
)->get('http://example.com');
```

<a name="global-middleware"></a>
#### Middleware Global

Às vezes, você pode querer registrar um middleware que se aplique a cada requisição de saída e a cada resposta de entrada. Para isso, você pode usar os métodos `globalRequestMiddleware` e `globalResponseMiddleware`. Normalmente, esses métodos devem ser invocados no método `boot` do `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\Http;

Http::globalRequestMiddleware(fn ($request) => $request->withHeader(
    'User-Agent', 'Example Application/1.0'
));

Http::globalResponseMiddleware(fn ($response) => $response->withHeader(
    'X-Finished-At', now()->toDateTimeString()
));
```

<a name="guzzle-options"></a>
### Opções do Guzzle

Você pode especificar [opções de requisição do Guzzle](http://docs.guzzlephp.org/en/stable/request-options.html) adicionais para uma requisição de saída usando o método `withOptions`. O método `withOptions` aceita um array de pares chave / valor:

```php
$response = Http::withOptions([
    'debug' => true,
])->get('http://example.com/users');
```

<a name="global-options"></a>
#### Opções Globais

Para configurar opções padrão para cada requisição de saída, você pode utilizar o método `globalOptions`. Normalmente, esse método deve ser invocado a partir do método `boot` do `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\Http;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Http::globalOptions([
        'allow_redirects' => false,
    ]);
}
```

<a name="concurrent-requests"></a>
## Requisições Concorrentes

Às vezes, você pode querer fazer várias requisições HTTP ao mesmo tempo. Em outras palavras, você quer que várias requisições sejam despachadas ao mesmo tempo em vez de enviar as requisições sequencialmente. Isso pode levar a melhorias substanciais de desempenho ao interagir com APIs HTTP lentas.

<a name="request-pooling"></a>
### Agrupamento de Requisições

Felizmente, você pode conseguir isso usando o método `pool`. O método `pool` aceita uma closure que recebe uma instância de `Illuminate\Http\Client\Pool`, permitindo que você adicione facilmente requisições ao agrupamento de requisições para despacho:

```php
use Illuminate\Http\Client\Pool;
use Illuminate\Support\Facades\Http;

$responses = Http::pool(fn (Pool $pool) => [
    $pool->get('http://localhost/first'),
    $pool->get('http://localhost/second'),
    $pool->get('http://localhost/third'),
]);

return $responses[0]->ok() &&
       $responses[1]->ok() &&
       $responses[2]->ok();
```

Como você pode ver, cada instância de resposta pode ser acessada com base na ordem em que foi adicionada ao agrupamento. Se você quiser, pode nomear as requisições usando o método `as`, que permite acessar as respostas correspondentes pelo nome:

```php
use Illuminate\Http\Client\Pool;
use Illuminate\Support\Facades\Http;

$responses = Http::pool(fn (Pool $pool) => [
    $pool->as('first')->get('http://localhost/first'),
    $pool->as('second')->get('http://localhost/second'),
    $pool->as('third')->get('http://localhost/third'),
]);

return $responses['first']->ok();
```

A concorrência máxima do agrupamento de requisições pode ser controlada fornecendo o argumento `concurrency` para o método `pool`. Esse valor determina o número máximo de requisições HTTP que podem estar em andamento simultaneamente enquanto o agrupamento de requisições é processado:

```php
$responses = Http::pool(fn (Pool $pool) => [
    // ...
], concurrency: 5);
```

Se uma requisição agrupada falhar no nível de conexão (por exemplo, um timeout ou falha de DNS), a entrada correspondente no array `$responses` será uma instância de `Illuminate\Http\Client\ConnectionException` em vez de uma instância de `Response`:

```php
foreach ($responses as $response) {
    if ($response instanceof Throwable) {
        // The request failed to connect...
    } elseif ($response->failed()) {
        // The request connected but received an error response...
    }
}
```

<a name="customizing-concurrent-requests"></a>
#### Personalizando Requisições Concorrentes

O método `pool` não pode ser encadeado com outros métodos do cliente HTTP, como os métodos `withHeaders` ou `middleware`. Se você quiser aplicar cabeçalhos ou middleware personalizados às requisições agrupadas, você deve configurar essas opções em cada requisição do agrupamento:

```php
use Illuminate\Http\Client\Pool;
use Illuminate\Support\Facades\Http;

$headers = [
    'X-Example' => 'example',
];

$responses = Http::pool(fn (Pool $pool) => [
    $pool->withHeaders($headers)->get('http://laravel.test/test'),
    $pool->withHeaders($headers)->get('http://laravel.test/test'),
    $pool->withHeaders($headers)->get('http://laravel.test/test'),
]);
```

<a name="request-batching"></a>
### Lote de Requisições

Outra forma de trabalhar com requisições concorrentes no Laravel é usar o método `batch`. Como o método `pool`, ele aceita uma closure que recebe uma instância de `Illuminate\Http\Client\Batch`, permitindo adicionar facilmente requisições ao agrupamento de requisições para despacho, mas também permite definir callbacks de conclusão:

```php
use Illuminate\Http\Client\Batch;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\RequestException;
use Illuminate\Http\Client\Response;
use Illuminate\Support\Facades\Http;

$responses = Http::batch(fn (Batch $batch) => [
    $batch->get('http://localhost/first'),
    $batch->get('http://localhost/second'),
    $batch->get('http://localhost/third'),
])->before(function (Batch $batch) {
    // The batch has been created but no requests have been initialized...
})->progress(function (Batch $batch, int|string $key, Response $response) {
    // An individual request has completed successfully...
})->then(function (Batch $batch, array $results) {
    // All requests completed successfully...
})->catch(function (Batch $batch, int|string $key, Response|RequestException|ConnectionException $response) {
    // Batch request failure detected...
})->finally(function (Batch $batch, array $results) {
    // The batch has finished executing...
})->send();
```

Como o método `pool`, você pode usar o método `as` para nomear as suas requisições:

```php
$responses = Http::batch(fn (Batch $batch) => [
    $batch->as('first')->get('http://localhost/first'),
    $batch->as('second')->get('http://localhost/second'),
    $batch->as('third')->get('http://localhost/third'),
])->send();
```

Depois que um `batch` é iniciado chamando o método `send`, você não pode adicionar novas requisições a ele. Tentar fazer isso resultará no lançamento de uma exceção `Illuminate\Http\Client\BatchInProgressException`.

A concorrência máxima do lote de requisições pode ser controlada por meio do método `concurrency`. Esse valor determina o número máximo de requisições HTTP que podem estar em andamento simultaneamente enquanto o lote de requisições é processado:

```php
$responses = Http::batch(fn (Batch $batch) => [
    // ...
])->concurrency(5)->send();
```

<a name="inspecting-batches"></a>
#### Inspecionando Lotes

A instância de `Illuminate\Http\Client\Batch` fornecida aos callbacks de conclusão de lote tem uma variedade de propriedades e métodos para ajudar você a interagir com um lote de requisições e inspecioná-lo:

```php
// The number of requests assigned to the batch...
$batch->totalRequests;

// The number of requests that have not been processed yet...
$batch->pendingRequests;

// The number of requests that have failed...
$batch->failedRequests;

// The number of requests that have been processed thus far...
$batch->processedRequests();

// Indicates if the batch has finished executing...
$batch->finished();

// Indicates if the batch has request failures...
$batch->hasFailures();
```
<a name="deferring-batches"></a>
#### Adiando Lotes

Quando o método `defer` é invocado, o lote de requisições não é executado imediatamente. Em vez disso, o Laravel executará o lote após a resposta HTTP da requisição atual da aplicação ter sido enviada ao usuário, mantendo a sua aplicação rápida e responsiva:

```php
use Illuminate\Http\Client\Batch;
use Illuminate\Support\Facades\Http;

$responses = Http::batch(fn (Batch $batch) => [
    $batch->get('http://localhost/first'),
    $batch->get('http://localhost/second'),
    $batch->get('http://localhost/third'),
])->then(function (Batch $batch, array $results) {
    // All requests completed successfully...
})->defer();
```

<a name="macros"></a>
## Macros

O cliente HTTP do Laravel permite definir "macros", que podem servir como um mecanismo fluente e expressivo para configurar caminhos de requisição e cabeçalhos comuns ao interagir com serviços em toda a sua aplicação. Para começar, você pode definir a macro dentro do método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\Http;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Http::macro('github', function () {
        return Http::withHeaders([
            'X-Example' => 'example',
        ])->baseUrl('https://github.com');
    });
}
```

Depois que a sua macro for configurada, você pode invocá-la de qualquer lugar da sua aplicação para criar uma requisição pendente com a configuração especificada:

```php
$response = Http::github()->get('/');
```

<a name="testing"></a>
## Testes

Muitos serviços do Laravel fornecem funcionalidades para ajudar você a escrever testes facilmente e de forma expressiva, e o cliente HTTP do Laravel não é exceção. O método `fake` da facade `Http` permite instruir o cliente HTTP a retornar respostas simuladas / fictícias quando as requisições forem feitas.

<a name="faking-responses"></a>
### Simulando Respostas

Por exemplo, para instruir o cliente HTTP a retornar respostas vazias, com código de status `200`, para todas as requisições, você pode chamar o método `fake` sem argumentos:

```php
use Illuminate\Support\Facades\Http;

Http::fake();

$response = Http::post(/* ... */);
```

<a name="faking-specific-urls"></a>
#### Simulando URLs Específicas

Como alternativa, você pode passar um array para o método `fake`. As chaves do array devem representar padrões de URL que você deseja simular e as suas respostas associadas. O caractere `*` pode ser usado como caractere curinga. Você pode usar o método `response` da facade `Http` para construir respostas simuladas / fictícias para esses endpoints:

```php
Http::fake([
    // Stub a JSON response for GitHub endpoints...
    'github.com/*' => Http::response(['foo' => 'bar'], 200, $headers),

    // Stub a string response for Google endpoints...
    'google.com/*' => Http::response('Hello World', 200, $headers),
]);
```

Quaisquer requisições feitas para URLs que não foram simuladas serão realmente executadas. Se você quiser especificar um padrão de URL de fallback que simulará todas as URLs não correspondentes, pode usar um único caractere `*`:

```php
Http::fake([
    // Stub a JSON response for GitHub endpoints...
    'github.com/*' => Http::response(['foo' => 'bar'], 200, ['Headers']),

    // Stub a string response for all other endpoints...
    '*' => Http::response('Hello World', 200, ['Headers']),
]);
```

Por conveniência, respostas simples de string, JSON e vazias podem ser geradas fornecendo uma string, um array ou um inteiro como resposta:

```php
Http::fake([
    'google.com/*' => 'Hello World',
    'github.com/*' => ['foo' => 'bar'],
    'chatgpt.com/*' => 200,
]);
```

Chamar `fake` novamente não substitui os stubs que você já registrou. Novos stubs são adicionados após os existentes, e o primeiro stub que corresponde à URL de uma requisição fornece sua resposta. Portanto, se um teste simula uma URL e depois chama `fake` com o mesmo padrão de URL, o stub anterior continua respondendo. Cada stub correspondente ainda é invocado em cada requisição, portanto uma [sequência de respostas](#faking-response-sequences) registrada para a mesma URL é consumida mesmo quando um stub anterior fornece a resposta.

<a name="faking-connection-exceptions"></a>
#### Simulando Exceções

Às vezes você pode precisar testar o comportamento da sua aplicação se o cliente HTTP se deparar com uma `Illuminate\Http\Client\ConnectionException` ao tentar fazer uma requisição. Você pode instruir o cliente HTTP a lançar uma exceção de conexão usando o método `failedConnection`:

```php
Http::fake([
    'github.com/*' => Http::failedConnection(),
]);
```

Para testar o comportamento da sua aplicação se uma `Illuminate\Http\Client\RequestException` for lançada, você pode usar o método `failedRequest`:

```php
$this->mock(GithubService::class)
    ->shouldReceive('getUser')
    ->andThrow(
        Http::failedRequest(['code' => 'not_found'], 404)
    );
```

<a name="faking-response-sequences"></a>
#### Simulando Sequências de Respostas

Às vezes você pode precisar especificar que uma única URL deve retornar uma série de respostas simuladas em uma ordem específica. Você pode fazer isso usando o método `Http::sequence` para construir as respostas:

```php
Http::fake([
    // Stub a series of responses for GitHub endpoints...
    'github.com/*' => Http::sequence()
        ->push('Hello World', 200)
        ->push(['foo' => 'bar'], 200)
        ->pushStatus(404),
]);
```

Quando todas as respostas em uma sequência de respostas tiverem sido consumidas, quaisquer requisições adicionais farão a sequência de respostas lançar uma exceção. Se você quiser especificar uma resposta padrão que deve ser retornada quando uma sequência estiver vazia, pode usar o método `whenEmpty`:

```php
Http::fake([
    // Stub a series of responses for GitHub endpoints...
    'github.com/*' => Http::sequence()
        ->push('Hello World', 200)
        ->push(['foo' => 'bar'], 200)
        ->whenEmpty(Http::response()),
]);
```

Se você quiser simular uma sequência de respostas mas não precisar especificar um padrão de URL específico que deve ser simulado, pode usar o método `Http::fakeSequence`:

```php
Http::fakeSequence()
    ->push('Hello World', 200)
    ->whenEmpty(Http::response());
```

<a name="fake-callback"></a>
#### Callback de Simulação

Se você precisar de uma lógica mais complicada para determinar quais respostas retornar para determinados endpoints, pode passar uma closure para o método `fake`. Essa closure receberá uma instância de `Illuminate\Http\Client\Request` e deve retornar uma instância de resposta. Dentro da sua closure, você pode executar qualquer lógica necessária para determinar que tipo de resposta retornar:

```php
use Illuminate\Http\Client\Request;

Http::fake(function (Request $request) {
    return Http::response('Hello World', 200);
});
```

<a name="inspecting-requests"></a>
### Inspecionando Requisições

Ao simular respostas, você ocasionalmente pode querer inspecionar as requisições que o cliente recebe para garantir que a sua aplicação esteja enviando os dados ou cabeçalhos corretos. Você pode fazer isso chamando o método `Http::assertSent` após chamar `Http::fake`.

O método `assertSent` aceita uma closure que receberá uma instância de `Illuminate\Http\Client\Request` e deve retornar um valor booleano indicando se a requisição corresponde às suas expectativas. Para que o teste passe, pelo menos uma requisição deve ter sido enviada de acordo com as expectativas fornecidas:

```php
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

Http::fake();

Http::withHeaders([
    'X-First' => 'foo',
])->post('http://example.com/users', [
    'name' => 'Taylor',
    'role' => 'Developer',
]);

Http::assertSent(function (Request $request) {
    return $request->hasHeader('X-First', 'foo') &&
           $request->url() == 'http://example.com/users' &&
           $request['name'] == 'Taylor' &&
           $request['role'] == 'Developer';
});
```

Se necessário, você pode afirmar que uma requisição específica não foi enviada usando o método `assertNotSent`:

```php
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

Http::fake();

Http::post('http://example.com/users', [
    'name' => 'Taylor',
    'role' => 'Developer',
]);

Http::assertNotSent(function (Request $request) {
    return $request->url() === 'http://example.com/posts';
});
```

Você pode usar o método `assertSentCount` para afirmar quantas requisições foram "enviadas" durante o teste:

```php
Http::fake();

Http::assertSentCount(5);
```

Ou, você pode usar o método `assertNothingSent` para afirmar que nenhuma requisição foi enviada durante o teste:

```php
Http::fake();

Http::assertNothingSent();
```

<a name="recording-requests-and-responses"></a>
#### Gravando Requisições / Respostas

Você pode usar o método `recorded` para reunir todas as requisições e as suas respostas correspondentes. O método `recorded` retorna uma coleção de arrays que contém instâncias de `Illuminate\Http\Client\Request` e `Illuminate\Http\Client\Response`:

```php
Http::fake([
    'https://laravel.com' => Http::response(status: 500),
    'https://nova.laravel.com/' => Http::response(),
]);

Http::get('https://laravel.com');
Http::get('https://nova.laravel.com/');

$recorded = Http::recorded();

[$request, $response] = $recorded[0];
```

Além disso, o método `recorded` aceita uma closure que receberá uma instância de `Illuminate\Http\Client\Request` e `Illuminate\Http\Client\Response` e pode ser usado para filtrar pares de requisição / resposta com base nas suas expectativas:

```php
use Illuminate\Http\Client\Request;
use Illuminate\Http\Client\Response;

Http::fake([
    'https://laravel.com' => Http::response(status: 500),
    'https://nova.laravel.com/' => Http::response(),
]);

Http::get('https://laravel.com');
Http::get('https://nova.laravel.com/');

$recorded = Http::recorded(function (Request $request, Response $response) {
    return $request->url() !== 'https://laravel.com' &&
           $response->successful();
});
```

<a name="preventing-stray-requests"></a>
### Evitando Requisições não Simuladas

Se você quiser garantir que todas as requisições enviadas por meio do cliente HTTP tenham sido simuladas ao longo do seu teste individual ou de toda a suíte de testes, você pode chamar o método `preventStrayRequests`. Depois de chamar esse método, quaisquer requisições que não tenham uma resposta simulada correspondente lançarão uma exceção em vez de fazer a requisição HTTP real:

```php
use Illuminate\Support\Facades\Http;

Http::preventStrayRequests();

Http::fake([
    'github.com/*' => Http::response('ok'),
]);

// An "ok" response is returned...
Http::get('https://github.com/laravel/framework');

// An exception is thrown...
Http::get('https://laravel.com');
```

Às vezes, você pode querer evitar a maioria das requisições não simuladas enquanto ainda permite que requisições específicas sejam executadas. Para isso, você pode passar um array de padrões de URL para o método `allowStrayRequests`. Qualquer requisição correspondente a um dos padrões fornecidos será permitida, enquanto todas as outras requisições continuarão a lançar uma exceção:

```php
use Illuminate\Support\Facades\Http;

Http::preventStrayRequests();

Http::allowStrayRequests([
    'http://127.0.0.1:5000/*',
]);

// This request is executed...
Http::get('http://127.0.0.1:5000/generate');

// An exception is thrown...
Http::get('https://laravel.com');
```

<a name="events"></a>
## Eventos

O Laravel dispara três eventos durante o processo de envio de requisições HTTP. O evento `RequestSending` é disparado antes que uma requisição seja enviada, enquanto o evento `ResponseReceived` é disparado após uma resposta ser recebida para uma determinada requisição. O evento `ConnectionFailed` é disparado se nenhuma resposta for recebida para uma determinada requisição.

Os eventos `RequestSending` e `ConnectionFailed` contêm uma propriedade pública `$request` que você pode usar para inspecionar a instância de `Illuminate\Http\Client\Request`. Da mesma forma, o evento `ResponseReceived` contém uma propriedade `$request` e também uma propriedade `$response` que pode ser usada para inspecionar a instância de `Illuminate\Http\Client\Response`. Você pode criar [event listeners](/docs/{{version}}/events) para esses eventos dentro da sua aplicação:

```php
use Illuminate\Http\Client\Events\RequestSending;

class LogRequest
{
    /**
     * Handle the event.
     */
    public function handle(RequestSending $event): void
    {
        // $event->request ...
    }
}
```
