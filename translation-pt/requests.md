# Requisições HTTP

- [Introdução](#introduction)
- [Interagindo com a Requisição](#interacting-with-the-request)
    - [Acessando a Requisição](#accessing-the-request)
    - [Caminho, Host e Método da Requisição](#request-path-and-method)
    - [Cabeçalhos da Requisição](#request-headers)
    - [Endereço IP da Requisição](#request-ip-address)
    - [Negociação de Conteúdo](#content-negotiation)
    - [Requisições PSR-7](#psr7-requests)
- [Entrada](#input)
    - [Obtendo a Entrada](#retrieving-input)
    - [Presença da Entrada](#input-presence)
    - [Mesclando Entrada Adicional](#merging-additional-input)
    - [Entrada Antiga](#old-input)
    - [Cookies](#cookies)
    - [Aparagem e Normalização da Entrada](#input-trimming-and-normalization)
- [Arquivos](#files)
    - [Obtendo Arquivos Enviados](#retrieving-uploaded-files)
    - [Armazenando Arquivos Enviados](#storing-uploaded-files)
- [Configurando Proxies Confiáveis](#configuring-trusted-proxies)
- [Configurando Hosts Confiáveis](#configuring-trusted-hosts)

<a name="introduction"></a>
## Introdução

A classe `Illuminate\Http\Request` do Laravel fornece uma forma orientada a objetos de interagir com a requisição HTTP atual que está sendo tratada pela sua aplicação, bem como de recuperar a entrada, os cookies e os arquivos enviados com a requisição.

<a name="interacting-with-the-request"></a>
## Interagindo com a Requisição

<a name="accessing-the-request"></a>
### Acessando a Requisição

Para obter uma instância da requisição HTTP atual por meio da injeção de dependência, você deve usar a type-hint da classe `Illuminate\Http\Request` na closure da rota ou no método do controlador. A instância da requisição recebida será injetada automaticamente pelo [service container](/docs/{{version}}/container) do Laravel:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Store a new user.
     */
    public function store(Request $request): RedirectResponse
    {
        $name = $request->input('name');

        // Store the user...

        return redirect('/users');
    }
}
```

Como mencionado, você também pode usar a type-hint da classe `Illuminate\Http\Request` em uma closure de rota. O service container injetará automaticamente a requisição recebida na closure quando ela for executada:

```php
use Illuminate\Http\Request;

Route::get('/', function (Request $request) {
    // ...
});
```

<a name="dependency-injection-route-parameters"></a>
#### Injeção de Dependência e Parâmetros de Rota

Se o método do seu controlador também espera a entrada de um parâmetro de rota, você deve listar seus parâmetros de rota depois das outras dependências. Por exemplo, se sua rota for definida assim:

```php
use App\Http\Controllers\UserController;

Route::put('/user/{id}', [UserController::class, 'update']);
```

Você ainda pode usar a type-hint de `Illuminate\Http\Request` e acessar seu parâmetro de rota `id` definindo o método do controlador da seguinte forma:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Update the specified user.
     */
    public function update(Request $request, string $id): RedirectResponse
    {
        // Update the user...

        return redirect('/users');
    }
}
```

<a name="request-path-and-method"></a>
### Caminho, Host e Método da Requisição

A instância de `Illuminate\Http\Request` fornece vários métodos para examinar a requisição HTTP recebida e estende a classe `Symfony\Component\HttpFoundation\Request`. Discutiremos alguns dos métodos mais importantes abaixo.

<a name="retrieving-the-request-path"></a>
#### Obtendo o Caminho da Requisição

O método `path` retorna as informações do caminho da requisição. Assim, se a requisição recebida for direcionada a `http://example.com/foo/bar`, o método `path` retornará `foo/bar`:

```php
$uri = $request->path();
```

<a name="inspecting-the-request-path"></a>
#### Inspecionando o Caminho / a Rota da Requisição

O método `is` permite verificar se o caminho da requisição recebida corresponde a um padrão informado. Você pode usar o caractere `*` como curinga ao utilizar este método:

```php
if ($request->is('admin/*')) {
    // ...
}
```

Usando o método `routeIs`, você pode determinar se a requisição recebida correspondeu a uma [rota nomeada](/docs/{{version}}/routing#named-routes):

```php
if ($request->routeIs('admin.*')) {
    // ...
}
```

<a name="retrieving-the-request-url"></a>
#### Obtendo a URL da Requisição

Para recuperar a URL completa da requisição recebida, você pode usar os métodos `url` ou `fullUrl`. O método `url` retornará a URL sem a query string, enquanto o método `fullUrl` inclui a query string:

```php
$url = $request->url();

$urlWithQueryString = $request->fullUrl();
```

Se quiser acrescentar dados à query string na URL atual, você pode chamar o método `fullUrlWithQuery`. Este método mescla o array informado de variáveis da query string com a query string atual:

```php
$request->fullUrlWithQuery(['type' => 'phone']);
```

Se quiser obter a URL atual sem um determinado parâmetro da query string, você pode utilizar o método `fullUrlWithoutQuery`:

```php
$request->fullUrlWithoutQuery(['type']);
```

<a name="retrieving-the-request-host"></a>
#### Obtendo o Host da Requisição

Você pode recuperar o "host" da requisição recebida por meio dos métodos `host`, `httpHost` e `schemeAndHttpHost`:

```php
// http://localhost:8000
$request->host(); // localhost
$request->httpHost(); // localhost:8000
$request->schemeAndHttpHost(); // http://localhost:8000
```

<a name="retrieving-the-request-method"></a>
#### Obtendo o Método da Requisição

O método `method` retornará o verbo HTTP da requisição. Você pode usar o método `isMethod` para verificar se o verbo HTTP corresponde a uma string informada:

```php
$method = $request->method();

if ($request->isMethod('post')) {
    // ...
}
```

<a name="request-headers"></a>
### Cabeçalhos da Requisição

Você pode recuperar um cabeçalho da requisição a partir da instância de `Illuminate\Http\Request` usando o método `header`. Se o cabeçalho não estiver presente na requisição, `null` será retornado. No entanto, o método `header` aceita um segundo argumento opcional que será retornado se o cabeçalho não estiver presente na requisição:

```php
$value = $request->header('X-Header-Name');

$value = $request->header('X-Header-Name', 'default');
```

O método `hasHeader` pode ser usado para determinar se a requisição contém um determinado cabeçalho:

```php
if ($request->hasHeader('X-Header-Name')) {
    // ...
}
```

Por conveniência, o método `bearerToken` pode ser usado para recuperar um token bearer do cabeçalho `Authorization`. Se nenhum token estiver presente, `null` será retornado:

```php
$token = $request->bearerToken();
```

<a name="request-ip-address"></a>
### Endereço IP da Requisição

O método `ip` pode ser usado para recuperar o endereço IP do cliente que fez a requisição à sua aplicação:

```php
$ipAddress = $request->ip();
```

Se quiser recuperar um array de endereços IP, incluindo todos os endereços IP do cliente que foram encaminhados por proxies, você pode usar o método `ips`. O endereço IP "original" do cliente estará no final do array:

```php
$ipAddresses = $request->ips();
```

Em geral, os endereços IP devem ser considerados entrada não confiável e controlada pelo usuário e devem ser usados apenas para fins informativos.

<a name="content-negotiation"></a>
### Negociação de Conteúdo

O Laravel fornece vários métodos para inspecionar os tipos de conteúdo solicitados pela requisição recebida por meio do cabeçalho `Accept`. Primeiro, o método `getAcceptableContentTypes` retornará um array contendo todos os tipos de conteúdo aceitos pela requisição:

```php
$contentTypes = $request->getAcceptableContentTypes();
```

O método `accepts` aceita um array de tipos de conteúdo e retorna `true` se algum dos tipos de conteúdo for aceito pela requisição. Caso contrário, `false` será retornado:

```php
if ($request->accepts(['text/html', 'application/json'])) {
    // ...
}
```

Você pode usar o método `prefers` para determinar qual tipo de conteúdo, dentre um determinado array de tipos de conteúdo, a requisição prefere mais. Se nenhum dos tipos de conteúdo informados for aceito pela requisição, `null` será retornado:

```php
$preferred = $request->prefers(['text/html', 'application/json']);
```

Como muitas aplicações servem apenas HTML ou JSON, você pode usar o método `expectsJson` para determinar rapidamente se a requisição recebida espera uma resposta JSON:

```php
if ($request->expectsJson()) {
    // ...
}
```

Se você precisar determinar se a requisição prefere especificamente Markdown ou se aceita Markdown entre outros tipos de conteúdo, como ao servir agentes de IA ou outros clientes que consomem respostas em Markdown, você pode usar os métodos `wantsMarkdown` e `acceptsMarkdown`:

```php
if ($request->wantsMarkdown()) {
    // The client's most preferred content type is text/markdown...
}

if ($request->acceptsMarkdown()) {
    // The client accepts Markdown responses...
}
```

<a name="psr7-requests"></a>
### Requisições PSR-7

O [padrão PSR-7](https://www.php-fig.org/psr/psr-7/) especifica interfaces para mensagens HTTP, incluindo requisições e respostas. Se quiser obter uma instância de uma requisição PSR-7 em vez de uma requisição do Laravel, será preciso primeiro instalar algumas bibliotecas. O Laravel usa o componente *Symfony HTTP Message Bridge* para converter requisições e respostas típicas do Laravel em implementações compatíveis com PSR-7:

```shell
composer require symfony/psr-http-message-bridge
composer require nyholm/psr7
```

Depois de instalar essas bibliotecas, você pode obter uma requisição PSR-7 usando a type-hint da interface da requisição na closure da sua rota ou no método do controlador:

```php
use Psr\Http\Message\ServerRequestInterface;

Route::get('/', function (ServerRequestInterface $request) {
    // ...
});
```

> [!NOTE]
> Se você retornar uma instância de resposta PSR-7 de uma rota ou controlador, ela será convertida automaticamente de volta para uma instância de resposta do Laravel e será exibida pelo framework.

<a name="input"></a>
## Entrada

<a name="retrieving-input"></a>
### Obtendo a Entrada

<a name="retrieving-all-input-data"></a>
#### Obtendo Todos os Dados de Entrada

Você pode recuperar todos os dados de entrada da requisição recebida como um `array` usando o método `all`. Este método pode ser usado independentemente de a requisição recebida ser de um formulário HTML ou ser uma requisição XHR:

```php
$input = $request->all();
```

Usando o método `collect`, você pode recuperar todos os dados de entrada da requisição recebida como uma [coleção](/docs/{{version}}/collections):

```php
$input = $request->collect();
```

O método `collect` também permite recuperar um subconjunto da entrada da requisição recebida como uma coleção:

```php
$request->collect('users')->each(function (string $user) {
    // ...
});
```

<a name="retrieving-an-input-value"></a>
#### Obtendo um Valor de Entrada

Usando alguns métodos simples, você pode acessar toda a entrada do usuário a partir da sua instância de `Illuminate\Http\Request` sem se preocupar com qual verbo HTTP foi usado para a requisição. Independentemente do verbo HTTP, o método `input` pode ser usado para recuperar a entrada do usuário:

```php
$name = $request->input('name');
```

Você pode passar um valor padrão como segundo argumento para o método `input`. Este valor será retornado se o valor de entrada solicitado não estiver presente na requisição:

```php
$name = $request->input('name', 'Sally');
```

Ao trabalhar com formulários que contêm entradas em array, use a notação "ponto" para acessar os arrays:

```php
$name = $request->input('products.0.name');

$names = $request->input('products.*.name');
```

Você pode chamar o método `input` sem nenhum argumento para recuperar todos os valores de entrada como um array associativo:

```php
$input = $request->input();
```

<a name="retrieving-input-from-the-query-string"></a>
#### Obtendo a Entrada da Query String

Embora o método `input` recupere valores de todo o payload da requisição (incluindo a query string), o método `query` recuperará apenas valores da query string:

```php
$name = $request->query('name');
```

Se o valor solicitado da query string não estiver presente, o segundo argumento deste método será retornado:

```php
$name = $request->query('name', 'Helen');
```

Você pode chamar o método `query` sem nenhum argumento para recuperar todos os valores da query string como um array associativo:

```php
$query = $request->query();
```

<a name="retrieving-json-input-values"></a>
#### Obtendo Valores de Entrada JSON

Ao enviar requisições JSON para sua aplicação, você pode acessar os dados JSON por meio do método `input`, desde que o cabeçalho `Content-Type` da requisição esteja corretamente definido como `application/json`. Você pode até usar a sintaxe "ponto" para recuperar valores aninhados em arrays / objetos JSON:

```php
$name = $request->input('user.name');
```

<a name="retrieving-stringable-input-values"></a>
#### Obtendo Valores de Entrada Stringable

Em vez de recuperar os dados de entrada da requisição como uma `string` primitiva, você pode usar o método `string` para recuperar os dados da requisição como uma instância de [Illuminate\Support\Stringable](/docs/{{version}}/strings):

```php
$name = $request->string('name')->trim();
```

<a name="retrieving-integer-input-values"></a>
#### Obtendo Valores de Entrada Inteiros

Para recuperar valores de entrada como inteiros, você pode usar o método `integer`. Este método tentará converter o valor de entrada para um inteiro. Se a entrada não estiver presente, ele retornará o valor padrão que você especificar. Isso é particularmente útil para paginação ou outras entradas numéricas:

```php
$perPage = $request->integer('per_page');
```

<a name="retrieving-boolean-input-values"></a>
#### Obtendo Valores de Entrada Booleanos

Ao lidar com elementos HTML como checkboxes, sua aplicação pode receber valores "truthy" que são, na verdade, strings. Por exemplo, "true" ou "on". Por conveniência, você pode usar o método `boolean` para recuperar esses valores como booleanos. O método `boolean` retorna `true` para 1, "1", true, "true", "on" e "yes". Todos os outros valores retornarão `false`:

```php
$archived = $request->boolean('archived');
```

<a name="retrieving-input-values-strictly"></a>
#### Obtendo Valores de Entrada de Forma Estrita

Os métodos `string`, `integer`, `float` e `boolean` convertem qualquer entrada que recebam. Por exemplo, `?count=abc` é convertido para `0` pelo método `integer`, enquanto `?name[]=taylor` faz com que o método `string` lance um erro "Array to string conversion". Se você preferir receber o valor padrão quando a entrada não tiver o tipo esperado, você pode passar `strict: true` para esses métodos:

```php
$count = $request->integer('count', 5, strict: true);

$price = $request->float('price', strict: true);

$name = $request->string('name', 'Guest', strict: true);

$archived = $request->boolean('archived', strict: true);
```

Quando estrito, os métodos `integer` e `float` retornam o padrão, a menos que a entrada seja um inteiro ou número válido, o método `string` retorna o padrão, a menos que a entrada seja uma string ou um número, e o método `boolean` retorna o padrão, a menos que a entrada seja um dos valores `1`, `true`, `on`, `yes`, `0`, `false`, `off` ou `no`.

<a name="retrieving-array-input-values"></a>
#### Obtendo Valores de Entrada em Array

Valores de entrada que contêm arrays podem ser recuperados usando o método `array`. Este método sempre converterá o valor de entrada para um array. Se a requisição não contiver um valor de entrada com o nome informado, um array vazio será retornado:

```php
$versions = $request->array('versions');
```

<a name="retrieving-date-input-values"></a>
#### Obtendo Valores de Entrada de Data

Por conveniência, valores de entrada que contêm datas / horas podem ser recuperados como instâncias Carbon usando o método `date`. Se a requisição não contiver um valor de entrada com o nome informado, `null` será retornado:

```php
$birthday = $request->date('birthday');
```

O segundo e o terceiro argumentos aceitos pelo método `date` podem ser usados para especificar o formato e o fuso horário da data, respectivamente:

```php
$elapsed = $request->date('elapsed', '!H:i', 'Europe/Madrid');
```

Se o valor de entrada estiver presente, mas tiver um formato inválido, uma `InvalidArgumentException` será lançada; portanto, recomenda-se validar a entrada antes de invocar o método `date`.

<a name="retrieving-interval-input-values"></a>
#### Obtendo Valores de Entrada de Intervalo

Valores de entrada que contêm durações podem ser recuperados como instâncias de `CarbonInterval` usando o método `interval`. Se a requisição não contiver um valor de entrada com o nome informado, `null` será retornado:

```php
$duration = $request->interval('duration');
```

Se o valor de entrada for numérico, você pode fornecer uma unidade como segundo argumento. A unidade pode ser uma string como `second`, `minute` ou `day`, ou uma instância do enum `Carbon\Unit`:

```php
use Carbon\Unit;

$timeout = $request->interval('timeout', 'second');

$delay = $request->interval('delay', Unit::Minute);
```

Se o valor de entrada estiver presente, mas tiver um formato inválido, uma `InvalidArgumentException` será lançada; portanto, recomenda-se validar a entrada antes de invocar o método `interval`.

<a name="retrieving-uuid-input-values"></a>
#### Obtendo Valores de Entrada UUID e ULID

Valores de entrada que contêm UUIDs ou ULIDs podem ser recuperados usando os métodos `uuid` e `ulid`, que retornam instâncias de `Ramsey\Uuid\UuidInterface` e `Symfony\Component\Uid\Ulid`, respectivamente. Se a requisição não contiver um valor de entrada com o nome informado, `null` será retornado:

```php
$orderId = $request->uuid('order_id');

$eventId = $request->ulid('event_id');
```

Se o valor de entrada estiver presente, mas não for um UUID ou ULID válido, uma `InvalidArgumentException` será lançada; portanto, recomenda-se validar a entrada antes de invocar esses métodos.

<a name="retrieving-enum-input-values"></a>
#### Obtendo Valores de Entrada Enum

Valores de entrada que correspondem a [enums do PHP](https://www.php.net/manual/en/language.types.enumerations.php) também podem ser recuperados da requisição. Se a requisição não contiver um valor de entrada com o nome informado ou se o enum não tiver um valor de suporte que corresponda ao valor de entrada, `null` será retornado. O método `enum` aceita o nome do valor de entrada e a classe do enum como primeiro e segundo argumentos:

```php
use App\Enums\Status;

$status = $request->enum('status', Status::class);
```

Você também pode fornecer um valor padrão que será retornado se o valor estiver ausente ou for inválido:

```php
$status = $request->enum('status', Status::class, Status::Pending);
```

Se o valor de entrada for um array de valores que correspondem a um enum do PHP, você pode usar o método `enums` para recuperar o array de valores como instâncias de enum:

```php
use App\Enums\Product;

$products = $request->enums('products', Product::class);
```

<a name="retrieving-model-input-values"></a>
#### Obtendo Valores de Entrada de Modelo

Ao usar [requisições de formulário](/docs/{{version}}/validation#form-request-validation), você pode recuperar modelos Eloquent usando os identificadores presentes na entrada da requisição. O método `model` retorna `null` se a entrada estiver vazia ou se nenhum registro correspondente existir, enquanto o método `modelOrFail` lança uma `Illuminate\Database\Eloquent\ModelNotFoundException`. Se o valor de entrada for um array de identificadores, você pode usar o método `models` para recuperar uma coleção Eloquent dos registros correspondentes:

```php
use App\Models\User;

$user = $request->model('user_id', User::class);

$user = $request->modelOrFail('user_id', User::class);

$users = $request->models('user_ids', User::class);
```

Se você omitir a classe do modelo, o Laravel a adivinhará a partir da chave de entrada removendo qualquer sufixo `_id` ou `_ids` e convertendo o nome restante para sua forma singular e em "studly" case. O modelo é resolvido a partir do namespace `Models` da sua aplicação, recorrendo ao namespace raiz da aplicação se tal modelo não existir:

```php
$user = $request->model('user_id'); // App\Models\User

$users = $request->models('user_ids'); // Collection<App\Models\User>
```

Você também pode passar uma closure para restringir a consulta usada para recuperar os modelos. A closure recebe uma instância do construtor de consultas Eloquent, e suas condições são agrupadas antes que os identificadores da entrada da requisição sejam aplicados. A closure pode ser informada como segundo argumento, ou como terceiro argumento após uma classe de modelo explícita:

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Builder;

$user = $request->model('user_id', function (Builder $query) use ($request) {
    $query->where('team_id', $request->user()->team_id);
});

$author = $request->modelOrFail('author_id', User::class, function (Builder $query) use ($request) {
    $query->where('team_id', $request->user()->team_id);
});
```

<a name="retrieving-input-via-dynamic-properties"></a>
#### Obtendo a Entrada por Meio de Propriedades Dinâmicas

Você também pode acessar a entrada do usuário usando propriedades dinâmicas na instância de `Illuminate\Http\Request`. Por exemplo, se um dos formulários da sua aplicação contiver um campo `name`, você pode acessar o valor do campo da seguinte forma:

```php
$name = $request->name;
```

Ao usar propriedades dinâmicas, o Laravel primeiro procurará o valor do parâmetro no payload da requisição. Se ele não estiver presente, o Laravel procurará o campo nos parâmetros da rota correspondente.

<a name="retrieving-a-portion-of-the-input-data"></a>
#### Obtendo uma Parte dos Dados de Entrada

Se você precisar recuperar um subconjunto dos dados de entrada, você pode usar os métodos `only` e `except`. Ambos aceitam um único `array` ou uma lista dinâmica de argumentos:

```php
$input = $request->only(['username', 'password']);

$input = $request->only('username', 'password');

$input = $request->except(['credit_card']);

$input = $request->except('credit_card');
```

> [!WARNING]
> O método `only` retorna todos os pares de chave / valor que você solicitar; no entanto, ele não retornará pares de chave / valor que não estejam presentes na requisição.

<a name="input-presence"></a>
### Presença da Entrada

Você pode usar o método `has` para determinar se um valor está presente na requisição. O método `has` retorna `true` se o valor estiver presente na requisição:

```php
if ($request->has('name')) {
    // ...
}
```

Quando recebe um array, o método `has` determinará se todos os valores especificados estão presentes:

```php
if ($request->has(['name', 'email'])) {
    // ...
}
```

O método `hasAny` retorna `true` se qualquer um dos valores especificados estiver presente:

```php
if ($request->hasAny(['name', 'email'])) {
    // ...
}
```

O método `whenHas` executará a closure informada se um valor estiver presente na requisição:

```php
$request->whenHas('name', function (string $input) {
    // ...
});
```

Uma segunda closure pode ser passada para o método `whenHas` que será executada se o valor especificado não estiver presente na requisição:

```php
$request->whenHas('name', function (string $input) {
    // The "name" value is present...
}, function () {
    // The "name" value is not present...
});
```

Se você quiser determinar se um valor está presente na requisição e não é uma string vazia, você pode usar o método `filled`:

```php
if ($request->filled('name')) {
    // ...
}
```

Se você quiser determinar se um valor está ausente da requisição ou é uma string vazia, você pode usar o método `isNotFilled`:

```php
if ($request->isNotFilled('name')) {
    // ...
}
```

Quando recebe um array, o método `isNotFilled` determinará se todos os valores especificados estão ausentes ou vazios:

```php
if ($request->isNotFilled(['name', 'email'])) {
    // ...
}
```

O método `anyFilled` retorna `true` se qualquer um dos valores especificados não for uma string vazia:

```php
if ($request->anyFilled(['name', 'email'])) {
    // ...
}
```

O método `whenFilled` executará a closure informada se um valor estiver presente na requisição e não for uma string vazia:

```php
$request->whenFilled('name', function (string $input) {
    // ...
});
```

Uma segunda closure pode ser passada para o método `whenFilled` que será executada se o valor especificado não estiver "preenchido":

```php
$request->whenFilled('name', function (string $input) {
    // The "name" value is filled...
}, function () {
    // The "name" value is not filled...
});
```

Para determinar se uma determinada chave está ausente da requisição, você pode usar os métodos `missing` e `whenMissing`:

```php
if ($request->missing('name')) {
    // ...
}

$request->whenMissing('name', function () {
    // The "name" value is missing...
}, function () {
    // The "name" value is present...
});
```

<a name="merging-additional-input"></a>
### Mesclando Entrada Adicional

Às vezes você pode precisar mesclar manualmente entrada adicional com os dados de entrada existentes da requisição. Para isso, você pode usar o método `merge`. Se uma determinada chave de entrada já existir na requisição, ela será substituída pelos dados fornecidos ao método `merge`:

```php
$request->merge(['votes' => 0]);
```

O método `mergeIfMissing` pode ser usado para mesclar entrada na requisição se as chaves correspondentes ainda não existirem nos dados de entrada da requisição:

```php
$request->mergeIfMissing(['votes' => 0]);
```

<a name="old-input"></a>
### Entrada Antiga

O Laravel permite que você mantenha a entrada de uma requisição durante a requisição seguinte. Esse recurso é particularmente útil para repopular formulários após detectar erros de validação. No entanto, se você estiver usando os [recursos de validação](/docs/{{version}}/validation) incluídos no Laravel, é possível que você não precise usar esses métodos de envio de entrada para a sessão diretamente, pois alguns dos recursos de validação integrados do Laravel os chamarão automaticamente.

<a name="flashing-input-to-the-session"></a>
#### Enviando a Entrada para a Sessão

O método `flash` da classe `Illuminate\Http\Request` enviará a entrada atual para a [sessão](/docs/{{version}}/session) para que ela esteja disponível durante a próxima requisição do usuário à aplicação:

```php
$request->flash();
```

Você também pode usar os métodos `flashOnly` e `flashExcept` para enviar um subconjunto dos dados da requisição para a sessão. Esses métodos são úteis para manter informações confidenciais, como senhas, fora da sessão:

```php
$request->flashOnly(['username', 'email']);

$request->flashExcept('password');
```

<a name="flashing-input-then-redirecting"></a>
#### Enviando a Entrada e Redirecionando

Como muitas vezes você vai querer enviar a entrada para a sessão e depois redirecionar para a página anterior, você pode facilmente encadear o envio da entrada a um redirecionamento usando o método `withInput`:

```php
return redirect('/form')->withInput();

return redirect()->route('user.create')->withInput();

return redirect('/form')->withInput(
    $request->except('password')
);
```

<a name="retrieving-old-input"></a>
#### Obtendo a Entrada Antiga

Para recuperar a entrada enviada da requisição anterior, invoque o método `old` em uma instância de `Illuminate\Http\Request`. O método `old` obterá os dados de entrada anteriormente enviados da [sessão](/docs/{{version}}/session):

```php
$username = $request->old('username');
```

O Laravel também fornece uma função auxiliar global `old`. Se você estiver exibindo a entrada antiga dentro de um [template Blade](/docs/{{version}}/blade), é mais conveniente usar a função auxiliar `old` para repopular o formulário. Se não existir entrada antiga para o campo informado, `null` será retornado:

```blade
<input type="text" name="username" value="{{ old('username') }}">
```

<a name="cookies"></a>
### Cookies

<a name="retrieving-cookies-from-requests"></a>
#### Obtendo Cookies das Requisições

Todos os cookies criados pelo framework Laravel são criptografados e assinados com um código de autenticação, o que significa que serão considerados inválidos se tiverem sido alterados pelo cliente. Para recuperar o valor de um cookie da requisição, use o método `cookie` em uma instância de `Illuminate\Http\Request`:

```php
$value = $request->cookie('name');
```

<a name="input-trimming-and-normalization"></a>
## Aparagem e Normalização da Entrada

Por padrão, o Laravel inclui os middleware `Illuminate\Foundation\Http\Middleware\TrimStrings` e `Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull` na pilha global de middleware da sua aplicação. Esses middleware apararão automaticamente todos os campos de string recebidos da requisição, bem como converterão qualquer campo de string vazio para `null`. Isso permite que você não precise se preocupar com essas questões de normalização nas suas rotas e controladores.

#### Desativando a Normalização da Entrada

Se você quiser desativar esse comportamento para todas as requisições, você pode remover os dois middleware da pilha de middleware da sua aplicação invocando o método `$middleware->remove` no arquivo `bootstrap/app.php` da sua aplicação:

```php
use Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull;
use Illuminate\Foundation\Http\Middleware\TrimStrings;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->remove([
        ConvertEmptyStringsToNull::class,
        TrimStrings::class,
    ]);
})
```

Se você quiser desativar a aparagem de strings e a conversão de strings vazias para um subconjunto de requisições à sua aplicação, você pode usar os métodos de middleware `trimStrings` e `convertEmptyStringsToNull` no arquivo `bootstrap/app.php` da sua aplicação. Ambos os métodos aceitam um array de closures, que devem retornar `true` ou `false` para indicar se a normalização da entrada deve ser ignorada:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->convertEmptyStringsToNull(except: [
        fn (Request $request) => $request->is('admin/*'),
    ]);

    $middleware->trimStrings(except: [
        fn (Request $request) => $request->is('admin/*'),
    ]);
})
```

<a name="files"></a>
## Arquivos

<a name="retrieving-uploaded-files"></a>
### Obtendo Arquivos Enviados

Você pode recuperar arquivos enviados de uma instância de `Illuminate\Http\Request` usando o método `file` ou usando propriedades dinâmicas. O método `file` retorna uma instância da classe `Illuminate\Http\UploadedFile`, que estende a classe `SplFileInfo` do PHP e fornece vários métodos para interagir com o arquivo:

```php
$file = $request->file('photo');

$file = $request->photo;
```

Você pode determinar se um arquivo está presente na requisição usando o método `hasFile`:

```php
if ($request->hasFile('photo')) {
    // ...
}
```

Se o arquivo enviado for uma imagem que você precisa manipular antes de armazenar, você pode usar o método `image` para recuperar uma instância de `Illuminate\Image\Image`, ou `null` se o arquivo não estiver presente:

```php
$image = $request->image('photo');
```

Para mais informações sobre como manipular imagens, consulte a [documentação completa de manipulação de imagens](/docs/{{version}}/images).

<a name="validating-successful-uploads"></a>
#### Validando Uploads Bem-Sucedidos

Além de verificar se o arquivo está presente, você pode verificar se não houve problemas no envio do arquivo por meio do método `isValid`:

```php
if ($request->file('photo')->isValid()) {
    // ...
}
```

<a name="file-paths-extensions"></a>
#### Caminhos e Extensões de Arquivo

A classe `UploadedFile` também contém métodos para acessar o caminho totalmente qualificado do arquivo e sua extensão. O método `extension` tentará adivinhar a extensão do arquivo com base no seu conteúdo. Essa extensão pode ser diferente da extensão fornecida pelo cliente:

```php
$path = $request->photo->path();

$extension = $request->photo->extension();
```

<a name="other-file-methods"></a>
#### Outros Métodos de Arquivo

Há vários outros métodos disponíveis em instâncias de `UploadedFile`. Confira a [documentação da API da classe](https://github.com/symfony/symfony/blob/6.0/src/Symfony/Component/HttpFoundation/File/UploadedFile.php) para mais informações sobre esses métodos.

<a name="storing-uploaded-files"></a>
### Armazenando Arquivos Enviados

Para armazenar um arquivo enviado, você normalmente usará um dos seus [sistemas de arquivos](/docs/{{version}}/filesystem) configurados. A classe `UploadedFile` tem um método `store` que moverá um arquivo enviado para um dos seus discos, que pode ser um local no seu sistema de arquivos local ou um local de armazenamento em nuvem como o Amazon S3.

O método `store` aceita o caminho onde o arquivo deve ser armazenado em relação ao diretório raiz configurado do sistema de arquivos. Esse caminho não deve conter um nome de arquivo, pois um ID único será gerado automaticamente para servir como nome de arquivo.

O método `store` também aceita um segundo argumento opcional para o nome do disco que deve ser usado para armazenar o arquivo. O método retornará o caminho do arquivo em relação à raiz do disco:

```php
$path = $request->photo->store('images');

$path = $request->photo->store('images', 's3');
```

Se você não quiser que um nome de arquivo seja gerado automaticamente, você pode usar o método `storeAs`, que aceita caminho, nome de arquivo e nome do disco como argumentos:

```php
$path = $request->photo->storeAs('images', 'filename.jpg');

$path = $request->photo->storeAs('images', 'filename.jpg', 's3');
```

> [!NOTE]
> Para mais informações sobre o armazenamento de arquivos no Laravel, consulte a [documentação completa de armazenamento de arquivos](/docs/{{version}}/filesystem).

<a name="configuring-trusted-proxies"></a>
## Configurando Proxies Confiáveis

Ao executar suas aplicações atrás de um balanceador de carga que encerra certificados TLS / SSL, você pode perceber que sua aplicação às vezes não gera links HTTPS ao usar a função auxiliar `url`. Normalmente, isso acontece porque sua aplicação está recebendo tráfego do seu balanceador de carga na porta 80 e não sabe que deve gerar links seguros.

Para resolver isso, você pode ativar o middleware `Illuminate\Http\Middleware\TrustProxies` incluído na sua aplicação Laravel, que permite personalizar rapidamente os balanceadores de carga ou proxies que devem ser confiáveis pela sua aplicação. Seus proxies confiáveis devem ser especificados usando o método de middleware `trustProxies` no arquivo `bootstrap/app.php` da sua aplicação:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: [
        '192.168.1.1',
        '10.0.0.0/8',
    ]);
})
```

Além de configurar os proxies confiáveis, você também pode configurar os cabeçalhos de proxy que devem ser confiáveis:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(headers: Request::HEADER_X_FORWARDED_FOR |
        Request::HEADER_X_FORWARDED_HOST |
        Request::HEADER_X_FORWARDED_PORT |
        Request::HEADER_X_FORWARDED_PROTO |
        Request::HEADER_X_FORWARDED_AWS_ELB
    );
})
```

> [!NOTE]
> Se você estiver usando o AWS Elastic Load Balancing, o valor de `headers` deve ser `Request::HEADER_X_FORWARDED_AWS_ELB`. Se o seu balanceador de carga usar o cabeçalho padrão `Forwarded` da [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239#section-4), o valor de `headers` deve ser `Request::HEADER_FORWARDED`. Para mais informações sobre as constantes que podem ser usadas no valor de `headers`, consulte a documentação do Symfony sobre [confiança em proxies](https://symfony.com/doc/current/deployment/proxies.html).

<a name="trusting-all-proxies"></a>
#### Confiando em Todos os Proxies

Se você estiver usando a Amazon AWS ou outro provedor de balanceador de carga "em nuvem", você pode não conhecer os endereços IP dos seus balanceadores reais. Nesse caso, você pode usar `*` para confiar em todos os proxies:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: '*');
})
```

<a name="configuring-trusted-hosts"></a>
## Configurando Hosts Confiáveis

Por padrão, o Laravel responderá a todas as requisições que receber, independentemente do conteúdo do cabeçalho `Host` da requisição HTTP. Além disso, o valor do cabeçalho `Host` será usado ao gerar URLs absolutas para sua aplicação durante uma requisição web.

Normalmente, você deve configurar seu servidor web, como Nginx ou Apache, para enviar apenas requisições à sua aplicação que correspondam a um determinado hostname. No entanto, se você não tiver a capacidade de personalizar seu servidor web diretamente e precisar instruir o Laravel a responder apenas a determinados hostnames, você pode fazê-lo ativando o middleware `Illuminate\Http\Middleware\TrustHosts` para sua aplicação.

Para ativar o middleware `TrustHosts`, você deve invocar o método de middleware `trustHosts` no arquivo `bootstrap/app.php` da sua aplicação. Usando o argumento `at` deste método, você pode especificar os hostnames aos quais sua aplicação deve responder. A string do hostname é tratada como uma expressão regular. As requisições recebidas com outros cabeçalhos `Host` serão rejeitadas:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: ['^laravel\.test$']);
})
```

Por padrão, as requisições provenientes de subdomínios da URL da aplicação também são consideradas confiáveis automaticamente. Se você quiser desativar esse comportamento, você pode usar o argumento `subdomains`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: ['^laravel\.test$'], subdomains: false);
})
```

Se você precisar acessar os arquivos de configuração da sua aplicação ou o banco de dados para determinar seus hosts confiáveis, você pode fornecer uma closure ao argumento `at`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: fn () => config('app.trusted_hosts'));
})
```

Se você precisar confiar apenas no próprio host da sua aplicação, você pode omitir o argumento `at`. O Laravel então confiará no host definido pelo valor de configuração `app.url` da sua aplicação, juntamente com todos os seus subdomínios:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(subdomains: true);
})
```

Se você quiser confiar apenas no host definido pelo valor de configuração `app.url` da sua aplicação, sem nenhum dos seus subdomínios, você pode passar `false` ao argumento `subdomains`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(subdomains: false);
})
```
