# Roteamento

- [Roteamento Básico](#basic-routing)
    - [Os Arquivos de Rotas Padrão](#the-default-route-files)
    - [Rotas de Redirecionamento](#redirect-routes)
    - [Rotas de View](#view-routes)
    - [Listando Suas Rotas](#listing-your-routes)
    - [Personalização do Roteamento](#routing-customization)
- [Parâmetros de Rota](#route-parameters)
    - [Parâmetros Obrigatórios](#required-parameters)
    - [Parâmetros Opcionais](#parameters-optional-parameters)
    - [Restrições com Expressão Regular](#parameters-regular-expression-constraints)
- [Rotas Nomeadas](#named-routes)
- [Grupos de Rotas](#route-groups)
    - [Middleware](#route-group-middleware)
    - [Controladores](#route-group-controllers)
    - [Roteamento de Subdomínio](#route-group-subdomain-routing)
    - [Prefixos de Rota](#route-group-prefixes)
    - [Prefixos de Nome de Rota](#route-group-name-prefixes)
- [Binding de Modelos de Rota](#route-model-binding)
    - [Binding Implícito](#implicit-binding)
    - [Binding Implícito de Enum](#implicit-enum-binding)
    - [Binding Explícito](#explicit-binding)
- [Rotas de Fallback](#fallback-routes)
- [Limitação de Taxa](#rate-limiting)
    - [Definindo Limitadores de Taxa](#defining-rate-limiters)
    - [Anexando Limitadores de Taxa a Rotas](#attaching-rate-limiters-to-routes)
- [Falsificação do Método do Formulário](#form-method-spoofing)
- [Acessando a Rota Atual](#accessing-the-current-route)
- [Compartilhamento de Recursos de Origem Cruzada (CORS)](#cors)
- [Cache de Rotas](#route-caching)

<a name="basic-routing"></a>
## Roteamento Básico

As rotas mais básicas do Laravel aceitam uma URI e um closure, oferecendo uma maneira muito simples e expressiva de definir rotas e comportamento sem arquivos de configuração de roteamento complicados:

```php
use Illuminate\Support\Facades\Route;

Route::get('/greeting', function () {
    return 'Hello World';
});
```

<a name="the-default-route-files"></a>
### Os Arquivos de Rotas Padrão

Todas as rotas do Laravel são definidas nos seus arquivos de rotas, localizados no diretório `routes`. Esses arquivos são carregados automaticamente pelo Laravel usando a configuração especificada no arquivo `bootstrap/app.php` da sua aplicação. O arquivo `routes/web.php` define rotas destinadas à sua interface web. Essas rotas são atribuídas ao [grupo de middleware](/docs/{{version}}/middleware#laravels-default-middleware-groups) `web`, que fornece recursos como estado da sessão e proteção CSRF.

Para a maioria das aplicações, você começará definindo rotas no seu arquivo `routes/web.php`. As rotas definidas em `routes/web.php` podem ser acessadas digitando a URL da rota definida no seu navegador. Por exemplo, você pode acessar a seguinte rota navegando até `http://example.com/user` no seu navegador:

```php
use App\Http\Controllers\UserController;

Route::get('/user', [UserController::class, 'index']);
```

<a name="api-routes"></a>
#### Rotas de API

Se a sua aplicação também oferecer uma API stateless, você pode habilitar o roteamento de API usando o comando Artisan `install:api`:

```shell
php artisan install:api
```

O comando `install:api` instala o [Laravel Sanctum](/docs/{{version}}/sanctum), que fornece um guard de autenticação por token de API robusto, porém simples, que pode ser usado para autenticar consumidores de API de terceiros, SPAs ou aplicações móveis. Além disso, o comando `install:api` cria o arquivo `routes/api.php`:

```php
Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

Claro, você pode omitir o middleware `auth:sanctum` nas rotas que devem ser acessíveis publicamente.

As rotas em `routes/api.php` são stateless e são atribuídas ao [grupo de middleware](/docs/{{version}}/middleware#laravels-default-middleware-groups) `api`. Além disso, o prefixo de URI `/api` é aplicado automaticamente a essas rotas, então você não precisa aplicá-lo manualmente a cada rota do arquivo. Você pode alterar o prefixo modificando o arquivo `bootstrap/app.php` da sua aplicação:

```php
->withRouting(
    api: __DIR__.'/../routes/api.php',
    apiPrefix: 'api/admin',
    // ...
)
```

<a name="available-router-methods"></a>
#### Métodos Disponíveis do Roteador

O roteador permite registrar rotas que respondem a qualquer verbo HTTP:

```php
Route::get($uri, $callback);
Route::post($uri, $callback);
Route::put($uri, $callback);
Route::patch($uri, $callback);
Route::delete($uri, $callback);
Route::options($uri, $callback);
Route::query($uri, $callback);
```

O método `query` registra uma rota que responde ao verbo HTTP `QUERY`, permitindo que os clientes enviem um corpo de requisição para uma consulta. As rotas `QUERY` no grupo de middleware `web` estão sujeitas à [proteção CSRF](/docs/{{version}}/csrf).

Às vezes, você pode precisar registrar uma rota que responda a vários verbos HTTP. Você pode fazer isso usando o método `match`. Ou você pode até registrar uma rota que responda a todos os verbos HTTP, incluindo `QUERY`, usando o método `any`:

```php
Route::match(['get', 'post'], '/', function () {
    // ...
});

Route::any('/', function () {
    // ...
});
```

> [!NOTE]
> Ao definir várias rotas que compartilham a mesma URI, as rotas que usam os métodos `get`, `post`, `put`, `patch`, `delete`, `options` e `query` devem ser definidas antes das rotas que usam os métodos `any`, `match` e `redirect`. Isso garante que a requisição recebida corresponda à rota correta.

<a name="dependency-injection"></a>
#### Injeção de Dependência

Você pode declarar o type-hint de qualquer dependência necessária para a sua rota na assinatura do callback da rota. As dependências declaradas serão resolvidas e injetadas automaticamente no callback pelo [service container](/docs/{{version}}/container) do Laravel. Por exemplo, você pode declarar o type-hint da classe `Illuminate\Http\Request` para que a requisição HTTP atual seja injetada automaticamente no callback da sua rota:

```php
use Illuminate\Http\Request;

Route::get('/users', function (Request $request) {
    // ...
});
```

<a name="csrf-protection"></a>
#### Proteção CSRF

Lembre-se: qualquer formulário HTML que aponte para rotas `POST`, `PUT`, `PATCH` ou `DELETE` definidas no arquivo de rotas `web` deve incluir um campo de token CSRF. Caso contrário, a requisição será rejeitada. Você pode ler mais sobre proteção CSRF na [documentação do CSRF](/docs/{{version}}/csrf):

```blade
<form method="POST" action="/profile">
    @csrf
    ...
</form>
```

<a name="redirect-routes"></a>
### Rotas de Redirecionamento

Se você estiver definindo uma rota que redireciona para outra URI, você pode usar o método `Route::redirect`. Esse método fornece um atalho conveniente para que você não precise definir uma rota completa ou um controlador para executar um redirecionamento simples:

```php
Route::redirect('/here', '/there');
```

Por padrão, `Route::redirect` retorna um código de status `302`. Você pode personalizar o código de status usando o terceiro parâmetro opcional:

```php
Route::redirect('/here', '/there', 301);
```

Ou você pode usar o método `Route::permanentRedirect` para retornar um código de status `301`:

```php
Route::permanentRedirect('/here', '/there');
```

> [!WARNING]
> Ao usar parâmetros de rota em rotas de redirecionamento, os seguintes parâmetros são reservados pelo Laravel e não podem ser usados: `destination` e `status`.

<a name="view-routes"></a>
### Rotas de View

Se a sua rota precisar apenas retornar uma [view](/docs/{{version}}/views), você pode usar o método `Route::view`. Assim como o método `redirect`, esse método fornece um atalho simples para que você não precise definir uma rota completa ou um controlador. O método `view` aceita uma URI como primeiro argumento e um nome de view como segundo argumento. Além disso, você pode fornecer um array de dados para passar à view como um terceiro argumento opcional:

```php
Route::view('/welcome', 'welcome');

Route::view('/welcome', 'welcome', ['name' => 'Taylor']);
```

> [!WARNING]
> Ao usar parâmetros de rota em rotas de view, os seguintes parâmetros são reservados pelo Laravel e não podem ser usados: `view`, `data`, `status` e `headers`.

<a name="listing-your-routes"></a>
### Listando Suas Rotas

O comando Artisan `route:list` pode fornecer facilmente uma visão geral de todas as rotas definidas pela sua aplicação:

```shell
php artisan route:list
```

Por padrão, os middleware de rota atribuídos a cada rota não serão exibidos na saída do `route:list`; no entanto, você pode instruir o Laravel a exibir os nomes dos middleware de rota e dos grupos de middleware adicionando a opção `-v` ao comando:

```shell
php artisan route:list -v

# Expand middleware groups...
php artisan route:list -vv
```

Você também pode instruir o Laravel a mostrar apenas rotas cuja URI contém uma determinada string:

```shell
php artisan route:list --path=api
```

Além disso, você pode instruir o Laravel a ocultar qualquer rota definida por pacotes de terceiros fornecendo a opção `--except-vendor` ao executar o comando `route:list`:

```shell
php artisan route:list --except-vendor
```

Da mesma forma, você também pode instruir o Laravel a mostrar apenas rotas definidas por pacotes de terceiros fornecendo a opção `--only-vendor` ao executar o comando `route:list`:

```shell
php artisan route:list --only-vendor
```

<a name="routing-customization"></a>
### Personalização do Roteamento

Por padrão, as rotas da sua aplicação são configuradas e carregadas pelo arquivo `bootstrap/app.php`:

```php
<?php

use Illuminate\Foundation\Application;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )->create();
```

No entanto, às vezes você pode querer definir um arquivo totalmente novo para conter um subconjunto das rotas da sua aplicação. Para isso, você pode fornecer um closure `then` ao método `withRouting`. Dentro desse closure, você pode registrar quaisquer rotas adicionais necessárias para a sua aplicação:

```php
use Illuminate\Support\Facades\Route;

->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
    then: function () {
        Route::middleware('api')
            ->prefix('webhooks')
            ->name('webhooks.')
            ->group(base_path('routes/webhooks.php'));
    },
)
```

Ou você pode até assumir o controle completo do registro de rotas fornecendo um closure `using` ao método `withRouting`. Quando esse argumento é passado, nenhuma rota HTTP será registrada pelo framework e você será responsável por registrar manualmente todas as rotas:

```php
use Illuminate\Support\Facades\Route;

->withRouting(
    commands: __DIR__.'/../routes/console.php',
    using: function () {
        Route::middleware('api')
            ->prefix('api')
            ->group(base_path('routes/api.php'));

        Route::middleware('web')
            ->group(base_path('routes/web.php'));
    },
)
```

<a name="route-parameters"></a>
## Parâmetros de Rota

<a name="required-parameters"></a>
### Parâmetros Obrigatórios

Às vezes, você precisará capturar segmentos da URI dentro da sua rota. Por exemplo, você pode precisar capturar o ID de um usuário a partir da URL. Você pode fazer isso definindo parâmetros de rota:

```php
Route::get('/user/{id}', function (string $id) {
    return 'User '.$id;
});
```

Você pode definir quantos parâmetros de rota forem necessários para a sua rota:

```php
Route::get('/posts/{post}/comments/{comment}', function (string $postId, string $commentId) {
    // ...
});
```

Os parâmetros de rota são sempre envolvidos por chaves `{}` e devem ser compostos por caracteres alfabéticos. Underscores (`_`) também são aceitáveis dentro dos nomes de parâmetros de rota. Os parâmetros de rota são injetados nos callbacks / controladores de rota com base na sua ordem — os nomes dos argumentos do callback / controlador de rota não importam.

<a name="parameters-and-dependency-injection"></a>
#### Parâmetros e Injeção de Dependência

Se a sua rota tiver dependências que você gostaria que o service container do Laravel injetasse automaticamente no callback da rota, você deve listar os parâmetros da rota após as suas dependências:

```php
use Illuminate\Http\Request;

Route::get('/user/{id}', function (Request $request, string $id) {
    return 'User '.$id;
});
```

<a name="parameters-optional-parameters"></a>
### Parâmetros Opcionais

Ocasionalmente, você pode precisar especificar um parâmetro de rota que nem sempre esteja presente na URI. Você pode fazer isso colocando um sinal `?` após o nome do parâmetro. Certifique-se de atribuir um valor padrão à variável correspondente da rota:

```php
Route::get('/user/{name?}', function (?string $name = null) {
    return $name;
});

Route::get('/user/{name?}', function (?string $name = 'John') {
    return $name;
});
```

<a name="parameters-regular-expression-constraints"></a>
### Restrições com Expressão Regular

Você pode restringir o formato dos seus parâmetros de rota usando o método `where` em uma instância de rota. O método `where` aceita o nome do parâmetro e uma expressão regular que define como o parâmetro deve ser restringido:

```php
Route::get('/user/{name}', function (string $name) {
    // ...
})->where('name', '[A-Za-z]+');

Route::get('/user/{id}', function (string $id) {
    // ...
})->where('id', '[0-9]+');

Route::get('/user/{id}/{name}', function (string $id, string $name) {
    // ...
})->where(['id' => '[0-9]+', 'name' => '[a-z]+']);
```

Por conveniência, os métodos `whereNumber`, `whereAlpha`, `whereAlphaNumeric`, `whereUuid`, `whereUlid` e `whereIn` adicionam restrições de padrão comuns às suas rotas:

```php
Route::get('/user/{id}/{name}', function (string $id, string $name) {
    // ...
})->whereNumber('id')->whereAlpha('name');

Route::get('/user/{name}', function (string $name) {
    // ...
})->whereAlphaNumeric('name');

Route::get('/user/{id}', function (string $id) {
    // ...
})->whereUuid('id');

Route::get('/user/{id}', function (string $id) {
    // ...
})->whereUlid('id');

Route::get('/category/{category}', function (string $category) {
    // ...
})->whereIn('category', ['movie', 'song', 'painting']);

Route::get('/category/{category}', function (string $category) {
    // ...
})->whereIn('category', CategoryEnum::cases());
```

Se a requisição recebida não corresponder às restrições de padrão da rota, uma resposta HTTP 404 será retornada.

<a name="parameters-global-constraints"></a>
#### Restrições Globais

Se você quiser que um parâmetro de rota seja sempre restringido por uma determinada expressão regular, você pode usar o método `pattern`. Você deve definir esses padrões no método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\Route;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Route::pattern('id', '[0-9]+');
}
```

Depois que o padrão for definido, ele será aplicado automaticamente a todas as rotas que usam esse nome de parâmetro:

```php
Route::get('/user/{id}', function (string $id) {
    // Executado apenas se {id} for numérico
});
```

<a name="parameters-encoded-forward-slashes"></a>
#### Barras Codificadas

O componente de roteamento do Laravel permite que todos os caracteres, exceto `/`, estejam presentes dentro dos valores dos parâmetros de rota. Você deve permitir explicitamente que `/` faça parte do seu marcador de posição usando uma expressão regular de condição `where`:

```php
Route::get('/search/{search}', function (string $search) {
    return $search;
})->where('search', '.*');
```

> [!WARNING]
> Barras codificadas só são suportadas no último segmento da rota.

<a name="named-routes"></a>
## Rotas Nomeadas

Rotas nomeadas permitem a geração conveniente de URLs ou redirecionamentos para rotas específicas. Você pode especificar um nome para uma rota encadeando o método `name` à definição da rota:

```php
Route::get('/user/profile', function () {
    // ...
})->name('profile');
```

Você também pode especificar nomes de rota para ações de controlador:

```php
Route::get(
    '/user/profile',
    [UserProfileController::class, 'show']
)->name('profile');
```

> [!WARNING]
> Os nomes de rota devem ser sempre únicos.

<a name="generating-urls-to-named-routes"></a>
#### Gerando URLs para Rotas Nomeadas

Depois de atribuir um nome a uma determinada rota, você pode usar o nome da rota ao gerar URLs ou redirecionamentos por meio das funções auxiliares `route` e `redirect` do Laravel:

```php
// Generating URLs...
$url = route('profile');

// Generating Redirects...
return redirect()->route('profile');

return to_route('profile');
```

Se a rota nomeada definir parâmetros, você pode passar os parâmetros como segundo argumento para a função `route`. Os parâmetros fornecidos serão inseridos automaticamente na URL gerada nas suas posições corretas:

```php
Route::get('/user/{id}/profile', function (string $id) {
    // ...
})->name('profile');

$url = route('profile', ['id' => 1]);
```

Se você passar parâmetros adicionais no array, esses pares chave / valor serão adicionados automaticamente à query string da URL gerada:

```php
Route::get('/user/{id}/profile', function (string $id) {
    // ...
})->name('profile');

$url = route('profile', ['id' => 1, 'photos' => 'yes']);

// http://example.com/user/1/profile?photos=yes
```

> [!NOTE]
> Às vezes, você pode querer especificar valores padrão para parâmetros de URL em toda a requisição, como o locale atual. Para isso, você pode usar o [método URL::defaults](/docs/{{version}}/urls#default-values).

<a name="inspecting-the-current-route"></a>
#### Inspecionando a Rota Atual

Se você quiser determinar se a requisição atual foi roteada para uma determinada rota nomeada, você pode usar o método `named` em uma instância de Route. Por exemplo, você pode verificar o nome da rota atual a partir de um middleware de rota:

```php
use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

/**
 * Manipular uma requisição recebida
 *
 * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
 */
public function handle(Request $request, Closure $next): Response
{
    if ($request->route()->named('profile')) {
        // ...
    }

    return $next($request);
}
```

<a name="route-groups"></a>
## Grupos de Rotas

Grupos de rotas permitem compartilhar atributos de rota, como middleware, entre um grande número de rotas sem precisar definir esses atributos em cada rota individual.

Grupos aninhados tentam "mesclar" de forma inteligente os atributos com o seu grupo pai. Middleware e condições `where` são mesclados, enquanto nomes e prefixos são acrescentados. Delimitadores de namespace e barras em prefixos de URI são adicionados automaticamente onde apropriado.

<a name="route-group-middleware"></a>
### Middleware

Para atribuir [middleware](/docs/{{version}}/middleware) a todas as rotas dentro de um grupo, você pode usar o método `middleware` antes de definir o grupo. Os middleware são executados na ordem em que são listados no array:

```php
Route::middleware(['first', 'second'])->group(function () {
    Route::get('/', function () {
        // Uses first & second middleware...
    });

    Route::get('/user/profile', function () {
        // Uses first & second middleware...
    });
});
```

<a name="route-group-controllers"></a>
### Controladores

Se um grupo de rotas utilizar o mesmo [controlador](/docs/{{version}}/controllers), você pode usar o método `controller` para definir o controlador comum para todas as rotas dentro do grupo. Então, ao definir as rotas, você só precisa fornecer o método do controlador que elas invocam:

```php
use App\Http\Controllers\OrderController;

Route::controller(OrderController::class)->group(function () {
    Route::get('/orders/{id}', 'show');
    Route::post('/orders', 'store');
});
```

<a name="route-group-subdomain-routing"></a>
### Roteamento de Subdomínio

Grupos de rotas também podem ser usados para lidar com o roteamento de subdomínio. Subdomínios podem receber parâmetros de rota assim como as URIs de rota, permitindo capturar uma parte do subdomínio para uso na sua rota ou controlador. O subdomínio pode ser especificado chamando o método `domain` antes de definir o grupo:

```php
Route::domain('{account}.example.com')->group(function () {
    Route::get('/user/{id}', function (string $account, string $id) {
        // ...
    });
});
```

<a name="route-group-prefixes"></a>
### Prefixos de Rota

O método `prefix` pode ser usado para prefixar cada rota do grupo com uma determinada URI. Por exemplo, você pode querer prefixar todas as URIs de rota dentro do grupo com `admin`:

```php
Route::prefix('admin')->group(function () {
    Route::get('/users', function () {
        // Matches The "/admin/users" URL
    });
});
```

<a name="route-group-name-prefixes"></a>
### Prefixos de Nome de Rota

O método `name` pode ser usado para prefixar cada nome de rota do grupo com uma determinada string. Por exemplo, você pode querer prefixar os nomes de todas as rotas do grupo com `admin`. A string fornecida é prefixada ao nome da rota exatamente como especificada, então certifique-se de fornecer o caractere `.` final no prefixo:

```php
Route::name('admin.')->group(function () {
    Route::get('/users', function () {
        // Route assigned name "admin.users"...
    })->name('users');
});
```

<a name="route-model-binding"></a>
## Binding de Modelos de Rota

Ao injetar um ID de modelo em uma rota ou ação de controlador, você geralmente consultará o banco de dados para recuperar o modelo que corresponde a esse ID. O binding de modelos de rota do Laravel fornece uma maneira conveniente de injetar automaticamente as instâncias de modelo diretamente nas suas rotas. Por exemplo, em vez de injetar o ID de um usuário, você pode injetar toda a instância do modelo `User` que corresponde ao ID fornecido.

<a name="implicit-binding"></a>
### Binding Implícito

O Laravel resolve automaticamente os modelos Eloquent definidos em rotas ou ações de controlador cujos nomes de variáveis com type-hint correspondem a um nome de segmento de rota. Por exemplo:

```php
use App\Models\User;

Route::get('/users/{user}', function (User $user) {
    return $user->email;
});
```

Como a variável `$user` tem o type-hint do modelo Eloquent `App\Models\User` e o nome da variável corresponde ao segmento de URI `{user}`, o Laravel injetará automaticamente a instância do modelo que tem um ID correspondente ao valor da URI da requisição. Se uma instância de modelo correspondente não for encontrada no banco de dados, uma resposta HTTP 404 será gerada automaticamente.

Claro, o binding implícito também é possível ao usar métodos de controlador. Novamente, observe que o segmento de URI `{user}` corresponde à variável `$user` no controlador que contém um type-hint `App\Models\User`:

```php
use App\Http\Controllers\UserController;
use App\Models\User;

// Definição de rota
Route::get('/users/{user}', [UserController::class, 'show']);

// Controller method definition...
public function show(User $user)
{
    return view('user.profile', ['user' => $user]);
}
```

<a name="implicit-soft-deleted-models"></a>
#### Modelos Excluídos Temporariamente (Soft Deleted)

Normalmente, o binding implícito de modelo não recuperará modelos que foram [excluídos temporariamente (Soft Deleted)](/docs/{{version}}/eloquent#soft-deleting). No entanto, você pode instruir o binding implícito a recuperar esses modelos encadeando o método `withTrashed` à definição da sua rota:

```php
use App\Models\User;

Route::get('/users/{user}', function (User $user) {
    return $user->email;
})->withTrashed();
```

<a name="customizing-the-default-key-name"></a>
#### Personalizando a Chave

Às vezes, você pode querer resolver modelos Eloquent usando uma coluna diferente de `id`. Para isso, você pode especificar a coluna na definição do parâmetro de rota:

```php
use App\Models\Post;

Route::get('/posts/{post:slug}', function (Post $post) {
    return $post;
});
```

Se você quiser que o binding de modelo sempre use uma coluna do banco de dados diferente de `id` ao recuperar uma determinada classe de modelo, você pode aplicar o atributo `RouteKey` ao modelo Eloquent:

```php
use Illuminate\Database\Eloquent\Attributes\RouteKey;
use Illuminate\Database\Eloquent\Model;

#[RouteKey('slug')]
class Post extends Model
{
    // ...
}
```

<a name="implicit-model-binding-scoping"></a>
#### Chaves Personalizadas e Escopo

Ao vincular implicitamente vários modelos Eloquent em uma única definição de rota, você pode querer aplicar escopo ao segundo modelo Eloquent de modo que ele deva ser filho do modelo Eloquent anterior. Por exemplo, considere esta definição de rota que recupera um post de blog pelo slug para um usuário específico:

```php
use App\Models\Post;
use App\Models\User;

Route::get('/users/{user}/posts/{post:slug}', function (User $user, Post $post) {
    return $post;
});
```

Ao usar um binding implícito com chave personalizada como parâmetro de rota aninhado, o Laravel escopará automaticamente a consulta para recuperar o modelo aninhado pelo seu pai usando convenções para adivinhar o nome do relacionamento no pai. Nesse caso, será presumido que o modelo `User` tem um relacionamento chamado `posts` (a forma plural do nome do parâmetro de rota) que pode ser usada para recuperar o modelo `Post`.

Se desejar, você pode instruir o Laravel a aplicar escopo aos bindings "filhos" mesmo quando uma chave personalizada não for fornecida. Para isso, você pode invocar o método `scopeBindings` ao definir a sua rota:

```php
use App\Models\Post;
use App\Models\User;

Route::get('/users/{user}/posts/{post}', function (User $user, Post $post) {
    return $post;
})->scopeBindings();
```

Ou você pode instruir todo um grupo de definições de rota a usar bindings com escopo:

```php
Route::scopeBindings()->group(function () {
    Route::get('/users/{user}/posts/{post}', function (User $user, Post $post) {
        return $post;
    });
});
```

Da mesma forma, você pode instruir explicitamente o Laravel a não aplicar escopo aos bindings invocando o método `withoutScopedBindings`:

```php
Route::get('/users/{user}/posts/{post:slug}', function (User $user, Post $post) {
    return $post;
})->withoutScopedBindings();
```

<a name="customizing-missing-model-behavior"></a>
#### Personalizando o Comportamento de Modelo Ausente

Normalmente, uma resposta HTTP 404 será gerada se um modelo vinculado implicitamente não for encontrado. No entanto, você pode personalizar esse comportamento chamando o método `missing` ao definir a sua rota. O método `missing` aceita um closure que será invocado se um modelo vinculado implicitamente não puder ser encontrado:

```php
use App\Http\Controllers\LocationsController;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Redirect;

Route::get('/locations/{location:slug}', [LocationsController::class, 'show'])
    ->name('locations.view')
    ->missing(function (Request $request) {
        return Redirect::route('locations.index');
    });
```

<a name="implicit-enum-binding"></a>
### Binding Implícito de Enum

O PHP 8.1 introduziu suporte para [Enums](https://www.php.net/manual/en/language.enumerations.backed.php). Para complementar esse recurso, o Laravel permite que você declare o type-hint de um [Enum respaldado por string](https://www.php.net/manual/en/language.enumerations.backed.php) na sua definição de rota e o Laravel só invocará a rota se esse segmento de rota corresponder a um valor válido do Enum. Caso contrário, uma resposta HTTP 404 será retornada automaticamente. Por exemplo, dado o seguinte Enum:

```php
<?php

namespace App\Enums;

enum Category: string
{
    case Fruits = 'fruits';
    case People = 'people';
}
```

Você pode definir uma rota que só será invocada se o segmento de rota `{category}` for `fruits` ou `people`. Caso contrário, o Laravel retornará uma resposta HTTP 404:

```php
use App\Enums\Category;
use Illuminate\Support\Facades\Route;

Route::get('/categories/{category}', function (Category $category) {
    return $category->value;
});
```

<a name="explicit-binding"></a>
### Binding Explícito

Você não é obrigado a usar a resolução de modelo implícita e baseada em convenções do Laravel para usar o binding de modelo. Você também pode definir explicitamente como os parâmetros de rota correspondem aos modelos. Para registrar um binding explícito, use o método `model` do roteador para especificar a classe para um determinado parâmetro. Você deve definir seus bindings explícitos de modelo no início do método `boot` da sua classe `AppServiceProvider`:

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Route::model('user', User::class);
}
```

Em seguida, defina uma rota que contém um parâmetro `{user}`:

```php
use App\Models\User;

Route::get('/users/{user}', function (User $user) {
    // ...
});
```

Como vinculamos todos os parâmetros `{user}` ao modelo `App\Models\User`, uma instância dessa classe será injetada na rota. Assim, por exemplo, uma requisição para `users/1` injetará a instância `User` do banco de dados que tem um ID `1`.

Se uma instância de modelo correspondente não for encontrada no banco de dados, uma resposta HTTP 404 será gerada automaticamente.

<a name="customizing-the-resolution-logic"></a>
#### Personalizando a Lógica de Resolução

Se você desejar definir sua própria lógica de resolução de binding de modelo, você pode usar o método `Route::bind`. O closure que você passa para o método `bind` receberá o valor do segmento da URI e deve retornar a instância da classe que deve ser injetada na rota. Novamente, essa personalização deve ocorrer no método `boot` do `AppServiceProvider` da sua aplicação:

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Route::bind('user', function (string $value) {
        return User::where('name', $value)->firstOrFail();
    });
}
```

Alternativamente, você pode sobrescrever o método `resolveRouteBinding` no seu modelo Eloquent. Esse método receberá o valor do segmento da URI e deve retornar a instância da classe que deve ser injetada na rota:

```php
/**
 * Retrieve the model for a bound value.
 *
 * @param  mixed  $value
 * @param  string|null  $field
 * @return \Illuminate\Database\Eloquent\Model|null
 */
public function resolveRouteBinding($value, $field = null)
{
    return $this->where('name', $value)->firstOrFail();
}
```

Se uma rota estiver utilizando [binding implícito com escopo](#implicit-model-binding-scoping), o método `resolveChildRouteBinding` será usado para resolver o binding filho do modelo pai:

```php
/**
 * Retrieve the child model for a bound value.
 *
 * @param  string  $childType
 * @param  mixed  $value
 * @param  string|null  $field
 * @return \Illuminate\Database\Eloquent\Model|null
 */
public function resolveChildRouteBinding($childType, $value, $field)
{
    return parent::resolveChildRouteBinding($childType, $value, $field);
}
```

<a name="fallback-routes"></a>
## Rotas de Fallback

Usando o método `Route::fallback`, você pode definir uma rota que será executada quando nenhuma outra rota corresponder à requisição recebida. Normalmente, requisições não tratadas renderizarão automaticamente uma página "404" por meio do manipulador de exceções da sua aplicação. No entanto, já que você normalmente define a rota `fallback` dentro do seu arquivo `routes/web.php`, todos os middleware no grupo de middleware `web` serão aplicados à rota. Você pode adicionar middleware adicionais a essa rota conforme necessário:

```php
Route::fallback(function () {
    // ...
});
```

<a name="rate-limiting"></a>
## Limitação de Taxa

<a name="defining-rate-limiters"></a>
### Definindo Limitadores de Taxa

O Laravel inclui serviços poderosos e personalizáveis de limitação de taxa que você pode utilizar para restringir a quantidade de tráfego para uma determinada rota ou grupo de rotas. Para começar, você deve definir configurações de limitador de taxa que atendam às necessidades da sua aplicação.

Os limitadores de taxa podem ser definidos dentro do método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    RateLimiter::for('api', function (Request $request) {
        return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
    });
}
```

Os limitadores de taxa são definidos usando o método `for` da facade `RateLimiter`. O método `for` aceita um nome de limitador de taxa e um closure que retorna a configuração de limite que deve ser aplicada às rotas atribuídas ao limitador de taxa. As configurações de limite são instâncias da classe `Illuminate\Cache\RateLimiting\Limit`. Essa classe contém métodos "builder" úteis para que você possa definir o seu limite rapidamente. O nome do limitador de taxa pode ser qualquer string que você desejar:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    RateLimiter::for('global', function (Request $request) {
        return Limit::perMinute(1000);
    });
}
```

Se a requisição recebida exceder o limite de taxa especificado, uma resposta com código de status HTTP 429 será retornada automaticamente pelo Laravel. Se você quiser definir sua própria resposta que deve ser retornada por um limite de taxa, você pode usar o método `response`:

```php
RateLimiter::for('global', function (Request $request) {
    return Limit::perMinute(1000)->response(function (Request $request, array $headers) {
        return response('Custom response...', 429, $headers);
    });
});
```

Como os callbacks do limitador de taxa recebem a instância da requisição HTTP recebida, você pode construir o limite de taxa apropriado dinamicamente com base na requisição recebida ou no usuário autenticado:

```php
RateLimiter::for('uploads', function (Request $request) {
    return $request->user()?->vipCustomer()
        ? Limit::none()
        : Limit::perHour(10);
});
```

<a name="segmenting-rate-limits"></a>
#### Segmentando Limites de Taxa

Às vezes, você pode querer segmentar limites de taxa por algum valor arbitrário. Por exemplo, você pode querer permitir que os usuários acessem uma determinada rota 100 vezes por minuto por endereço IP. Para isso, você pode usar o método `by` ao construir o seu limite de taxa:

```php
RateLimiter::for('uploads', function (Request $request) {
    return $request->user()->vipCustomer()
        ? Limit::none()
        : Limit::perMinute(100)->by($request->ip());
});
```

Para ilustrar esse recurso usando outro exemplo, podemos limitar o acesso à rota a 100 vezes por minuto por ID de usuário autenticado ou 10 vezes por minuto por endereço IP para usuários convidados:

```php
RateLimiter::for('uploads', function (Request $request) {
    return $request->user()
        ? Limit::perMinute(100)->by($request->user()->id)
        : Limit::perMinute(10)->by($request->ip());
});
```

<a name="multiple-rate-limits"></a>
#### Vários Limites de Taxa

Se necessário, você pode retornar um array de limites de taxa para uma determinada configuração de limitador de taxa. Cada limite de taxa será avaliado para a rota com base na ordem em que são colocados no array:

```php
RateLimiter::for('login', function (Request $request) {
    return [
        Limit::perMinute(500),
        Limit::perMinute(3)->by($request->input('email')),
    ];
});
```

Se você estiver atribuindo vários limites de taxa segmentados por valores `by` idênticos, você deve garantir que cada valor `by` seja único. A maneira mais fácil de conseguir isso é prefixar os valores fornecidos ao método `by`:

```php
RateLimiter::for('uploads', function (Request $request) {
    return [
        Limit::perMinute(10)->by('minute:'.$request->user()->id),
        Limit::perDay(1000)->by('day:'.$request->user()->id),
    ];
});
```

<a name="response-base-rate-limiting"></a>
#### Limitação de Taxa Baseada em Resposta

Além de limitar a taxa de requisições recebidas, o Laravel permite limitar a taxa com base na resposta usando o método `after`. Isso é útil quando você só quer contar determinadas respostas para o limite de taxa, como erros de validação, respostas 404 ou outros códigos de status HTTP específicos.

O método `after` aceita um closure que recebe a resposta e deve retornar `true` se a resposta deve ser contada para o limite de taxa, ou `false` se deve ser ignorada. Isso é particularmente útil para prevenir ataques de enumeração limitando respostas 404 consecutivas, ou permitir que os usuários tentem novamente requisições que falham na validação sem esgotar o seu limite de taxa em um endpoint que deve limitar apenas operações bem-sucedidas:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;
use Symfony\Component\HttpFoundation\Response;

RateLimiter::for('resource-not-found', function (Request $request) {
    return Limit::perMinute(10)
        ->by($request->user()?->id ?: $request->ip())
        ->after(function (Response $response) {
            // Contar apenas respostas 404 para o limite de taxa a fim de evitar enumeração
            return $response->status() === 404;
        });
});
```

<a name="attaching-rate-limiters-to-routes"></a>
### Anexando Limitadores de Taxa a Rotas

Os limitadores de taxa podem ser anexados a rotas ou grupos de rotas usando o [middleware](/docs/{{version}}/middleware) `throttle`. O middleware throttle aceita o nome do limitador de taxa que você deseja atribuir à rota:

```php
Route::middleware(['throttle:uploads'])->group(function () {
    Route::post('/audio', function () {
        // ...
    });

    Route::post('/video', function () {
        // ...
    });
});
```

<a name="throttling-with-redis"></a>
#### Limitação com Redis

Por padrão, o middleware `throttle` é mapeado para a classe `Illuminate\Routing\Middleware\ThrottleRequests`. No entanto, se você estiver usando o Redis como driver de cache da sua aplicação, você pode querer instruir o Laravel a usar o Redis para gerenciar a limitação de taxa. Para isso, você deve usar o método `throttleWithRedis` no arquivo `bootstrap/app.php` da sua aplicação. Esse método mapeia o middleware `throttle` para a classe de middleware `Illuminate\Routing\Middleware\ThrottleRequestsWithRedis`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->throttleWithRedis();
    // ...
})
```

<a name="form-method-spoofing"></a>
## Falsificação do Método do Formulário

Formulários HTML não suportam ações `PUT`, `PATCH` ou `DELETE`. Portanto, ao definir rotas `PUT`, `PATCH` ou `DELETE` chamadas a partir de um formulário HTML, você precisará adicionar um campo oculto `_method` ao formulário. O valor enviado com o campo `_method` será usado como o método da requisição HTTP:

```blade
<form action="/example" method="POST">
    <input type="hidden" name="_method" value="PUT">
    <input type="hidden" name="_token" value="{{ csrf_token() }}">
</form>
```

Por conveniência, você pode usar a [diretiva Blade](/docs/{{version}}/blade) `@method` para gerar o campo de entrada `_method`:

```blade
<form action="/example" method="POST">
    @method('PUT')
    @csrf
</form>
```

<a name="accessing-the-current-route"></a>
## Acessando a Rota Atual

Você pode usar os métodos `current`, `currentRouteName` e `currentRouteAction` na facade `Route` para acessar informações sobre a rota que está tratando a requisição recebida:

```php
use Illuminate\Support\Facades\Route;

$route = Route::current(); // Illuminate\Routing\Route
$name = Route::currentRouteName(); // string
$action = Route::currentRouteAction(); // string
```

Você pode consultar a documentação da API tanto da [classe subjacente da facade Route](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Router.html) quanto da [instância de Route](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Route.html) para revisar todos os métodos disponíveis nas classes de roteador e rota.

<a name="cors"></a>
## Compartilhamento de Recursos de Origem Cruzada (CORS)

O Laravel pode responder automaticamente a requisições HTTP `OPTIONS` de CORS com os valores que você configurar. As requisições `OPTIONS` serão tratadas automaticamente pelo [middleware](/docs/{{version}}/middleware) `HandleCors` incluído automaticamente na pilha global de middleware da sua aplicação.

Às vezes, você pode precisar personalizar os valores de configuração de CORS da sua aplicação. Você pode fazer isso publicando o arquivo de configuração `cors` usando o comando Artisan `config:publish`:

```shell
php artisan config:publish cors
```

Esse comando colocará um arquivo de configuração `cors.php` dentro do diretório `config` da sua aplicação.

> [!NOTE]
> Para mais informações sobre CORS e cabeçalhos CORS, consulte a [documentação web do MDN sobre CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS#The_HTTP_response_headers).

<a name="route-caching"></a>
## Cache de Rotas

Ao implantar a sua aplicação em produção, você deve aproveitar o cache de rotas do Laravel. Usar o cache de rotas diminuirá drasticamente o tempo necessário para registrar todas as rotas da sua aplicação. Para gerar um cache de rotas, execute o comando Artisan `route:cache`:

```shell
php artisan route:cache
```

Após executar esse comando, o seu arquivo de rotas em cache será carregado a cada requisição. Lembre-se: se você adicionar novas rotas, precisará gerar um cache de rotas novo. Por isso, você deve executar o comando `route:cache` somente durante a implantação do seu projeto.

Você pode usar o comando `route:clear` para limpar o cache de rotas:

```shell
php artisan route:clear
```
