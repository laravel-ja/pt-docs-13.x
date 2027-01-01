# Controladores

- [Introdução](#introduction)
- [Escrevendo Controladores](#writing-controllers)
    - [Controladores Básicos](#basic-controllers)
    - [Controladores de Ação Única](#single-action-controllers)
- [Middleware de Controlador](#controller-middleware)
    - [Atributos de Middleware](#middleware-attributes)
    - [Atributos de Autorização](#authorization-attributes)
- [Controladores de Recursos](#resource-controllers)
    - [Rotas Parciais de Recursos](#restful-partial-resource-routes)
    - [Recursos Aninhados](#restful-nested-resources)
    - [Nomeando Rotas de Recursos](#restful-naming-resource-routes)
    - [Nomeando Parâmetros de Rotas de Recursos](#restful-naming-resource-route-parameters)
    - [Escopando Rotas de Recursos](#restful-scoping-resource-routes)
    - [Localizando URIs de Recursos](#restful-localizing-resource-uris)
    - [Complementando Controladores de Recursos](#restful-supplementing-resource-controllers)
    - [Controladores de Recursos Singleton](#singleton-resource-controllers)
    - [Middleware e Controladores de Recursos](#middleware-and-resource-controllers)
- [Injeção de Dependência e Controladores](#dependency-injection-and-controllers)

<a name="introduction"></a>
## Introdução

Em vez de definir toda a lógica de tratamento de requisições como closures nos arquivos de rotas, você pode organizar esse comportamento usando classes "controller". Os controladores podem agrupar a lógica de tratamento de requisições relacionada em uma única classe. Por exemplo, uma classe `UserController` pode lidar com todas as requisições recebidas relacionadas a usuários, incluindo mostrar, criar, atualizar e excluir usuários. Por padrão, os controladores são armazenados no diretório `app/Http/Controllers`.

<a name="writing-controllers"></a>
## Escrevendo Controladores

<a name="basic-controllers"></a>
### Controladores Básicos

Para gerar rapidamente um novo controlador, você pode executar o comando Artisan `make:controller`. Por padrão, todos os controladores da sua aplicação são armazenados no diretório `app/Http/Controllers`:

```shell
php artisan make:controller UserController
```

Vamos dar uma olhada em um exemplo de um controlador básico. Um controlador pode ter qualquer número de métodos públicos que responderão às requisições HTTP recebidas:

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Mostre o perfil de um usuário fornecido
     */
    public function show(string $id): View
    {
        return view('user.profile', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

Depois de escrever a classe do controlador e um método, você pode definir uma rota para o método do controlador assim:

```php
use App\Http\Controllers\UserController;

Route::get('/user/{id}', [UserController::class, 'show']);
```

Quando uma requisição recebida corresponde à URI da rota especificada, o método `show` da classe `App\Http\Controllers\UserController` será invocado e os parâmetros da rota serão passados para o método.

> [!NOTE]
> Os controladores não são **obrigados** a estender uma classe base. No entanto, às vezes é conveniente estender uma classe base de controlador que contenha métodos que devem ser compartilhados por todos os seus controladores.

<a name="single-action-controllers"></a>
### Controladores de Ação Única

Se uma ação do controlador for particularmente complexa, você pode achar conveniente dedicar uma classe de controlador inteira a essa única ação. Para fazer isso, você pode definir um único método `__invoke` dentro do controlador:

```php
<?php

namespace App\Http\Controllers;

class ProvisionServer extends Controller
{
    /**
     * Provision a new web server.
     */
    public function __invoke()
    {
        // ...
    }
}
```

Ao registrar rotas para controladores de ação única, você não precisa especificar um método do controlador. Em vez disso, você pode simplesmente passar o nome do controlador para o roteador:

```php
use App\Http\Controllers\ProvisionServer;

Route::post('/server', ProvisionServer::class);
```

Você pode gerar um controlador invocável usando a opção `--invokable` do comando Artisan `make:controller`:

```shell
php artisan make:controller ProvisionServer --invokable
```

> [!NOTE]
> Os stubs de controladores podem ser personalizados usando [a publicação de stubs](/docs/{{version}}/artisan#stub-customization).

<a name="controller-middleware"></a>
## Middleware de Controlador

[Middleware](/docs/{{version}}/middleware) pode ser atribuído às rotas do controlador nos seus arquivos de rotas:

```php
Route::get('/profile', [UserController::class, 'show'])->middleware('auth');
```

Ou você pode achar conveniente especificar middleware dentro da sua classe de controlador. Para fazer isso, seu controlador deve implementar a interface `HasMiddleware`, que determina que o controlador deve ter um método estático `middleware`. A partir desse método, você pode retornar um array de middleware que deve ser aplicado às ações do controlador:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Routing\Controllers\HasMiddleware;
use Illuminate\Routing\Controllers\Middleware;

class UserController implements HasMiddleware
{
    /**
     * Get the middleware that should be assigned to the controller.
     */
    public static function middleware(): array
    {
        return [
            'auth',
            new Middleware('log', only: ['index']),
            new Middleware('subscribed', except: ['store']),
        ];
    }

    // ...
}
```

Você também pode definir o middleware do controlador como closures, o que oferece uma maneira conveniente de definir um middleware embutido sem escrever uma classe middleware inteira:

```php
use Closure;
use Illuminate\Http\Request;

/**
 * Get the middleware that should be assigned to the controller.
 */
public static function middleware(): array
{
    return [
        function (Request $request, Closure $next) {
            return $next($request);
        },
    ];
}
```

<a name="middleware-attributes"></a>
### Atributos de Middleware

Você também pode atribuir middleware aos controladores usando atributos PHP:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
#[Middleware('log', only: ['index'])]
#[Middleware('subscribed', except: ['store'])]
class UserController
{
    // ...
}
```

Você também pode colocar atributos de middleware em métodos individuais do controlador. O middleware atribuído aos métodos será mesclado com o middleware atribuído no nível da classe:

```php
<?php

namespace App\Http\Controllers;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
class UserController
{
    #[Middleware('log')]
    #[Middleware('subscribed')]
    public function index()
    {
        // ...
    }

    #[Middleware(static function (Request $request, Closure $next) {
        // ...

        return $next($request);
    })]
    public function store()
    {
        // ...
    }
}
```

Para excluir middleware de um controlador ou de métodos individuais do controlador, use o atributo `WithoutMiddleware`. Você pode usar os argumentos `only` e `except` para limitar um atributo de nível de classe a métodos específicos do controlador:

```php
<?php

namespace App\Http\Controllers;

use App\Http\Middleware\EnsureTokenIsValid;
use Illuminate\Routing\Attributes\Controllers\WithoutMiddleware;

#[WithoutMiddleware('subscribed', except: ['index'])]
class UserController
{
    #[WithoutMiddleware(EnsureTokenIsValid::class)]
    public function index()
    {
        // ...
    }

    public function show()
    {
        // ...
    }
}
```

Atributos `WithoutMiddleware` de nível de classe são herdados pelos controladores filhos. O atributo só pode remover o middleware da rota e não se aplica ao [middleware global](/docs/{{version}}/middleware#global-middleware).

<a name="authorization-attributes"></a>
### Atributos de Autorização

Se você estiver autorizando ações do controlador via policies, pode usar o atributo `Authorize` como um atalho conveniente para o middleware `can`:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Comment;
use App\Models\Post;
use Illuminate\Routing\Attributes\Controllers\Authorize;

class CommentController
{
    #[Authorize('create', [Comment::class, 'post'])]
    public function store(Post $post)
    {
        // ...
    }

    #[Authorize('delete', 'comment')]
    public function destroy(Comment $comment)
    {
        // ...
    }
}
```

O primeiro argumento é a habilidade que você deseja autorizar. O segundo argumento é a classe do modelo, o parâmetro da rota ou os parâmetros que devem ser passados à policy.

<a name="resource-controllers"></a>
## Controladores de Recursos

Se você pensar em cada modelo Eloquent na sua aplicação como um "recurso", é típico executar os mesmos conjuntos de ações em cada recurso da sua aplicação. Por exemplo, imagine que sua aplicação contém um modelo `Photo` e um modelo `Movie`. É provável que os usuários possam criar, ler, atualizar ou excluir esses recursos.

Por causa desse caso de uso comum, o roteamento de recursos do Laravel atribui as rotas típicas de criar, ler, atualizar e excluir ("CRUD") a um controlador com uma única linha de código. Para começar, podemos usar a opção `--resource` do comando Artisan `make:controller` para criar rapidamente um controlador para lidar com essas ações:

```shell
php artisan make:controller PhotoController --resource
```

Este comando irá gerar um controlador em `app/Http/Controllers/PhotoController.php`. O controlador conterá um método para cada uma das operações de recurso disponíveis. Em seguida, você pode registrar uma rota de recurso que aponta para o controlador:

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class);
```

Essa única declaração de rota cria várias rotas para lidar com uma variedade de ações no recurso. O controlador gerado já terá métodos stub para cada uma dessas ações. Lembre-se: você sempre pode ter uma visão geral rápida das rotas da sua aplicação executando o comando Artisan `route:list`.

Você pode até registrar vários controladores de recursos de uma vez passando um array para o método `resources`:

```php
Route::resources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

O método `softDeletableResources` registra vários controladores de recursos que usam o método `withTrashed`:

```php
Route::softDeletableResources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

<a name="actions-handled-by-resource-controllers"></a>
#### Ações Tratadas por Controladores de Recursos

<div class="overflow-auto">

| Verbo     | URI                    | Ação    | Nome da Rota   |
| --------- | ---------------------- | ------- | -------------- |
| GET       | `/photos`              | index   | photos.index   |
| GET       | `/photos/create`       | create  | photos.create  |
| POST      | `/photos`              | store   | photos.store   |
| GET       | `/photos/{photo}`      | show    | photos.show    |
| GET       | `/photos/{photo}/edit` | edit    | photos.edit    |
| PUT/PATCH | `/photos/{photo}`      | update  | photos.update  |
| DELETE    | `/photos/{photo}`      | destroy | photos.destroy |

</div>

<a name="customizing-missing-model-behavior"></a>
#### Personalizando o Comportamento de Modelos Ausentes

Normalmente, uma resposta HTTP 404 será gerada se um modelo de recurso vinculado implicitamente não for encontrado. No entanto, você pode personalizar esse comportamento chamando o método `missing` ao definir sua rota de recurso. O método `missing` aceita uma closure que será invocada se um modelo vinculado implicitamente não puder ser encontrado para nenhuma das rotas do recurso:

```php
use App\Http\Controllers\PhotoController;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Redirect;

Route::resource('photos', PhotoController::class)
    ->missing(function (Request $request) {
        return Redirect::route('photos.index');
    });
```

<a name="soft-deleted-models"></a>
#### Modelos Excluídos Temporariamente (Soft Deleted)

Normalmente, o binding implícito de modelos não recuperará modelos que foram [excluídos temporariamente](/docs/{{version}}/eloquent#soft-deleting) e, em vez disso, retornará uma resposta HTTP 404. No entanto, você pode instruir o framework a permitir modelos excluídos temporariamente invocando o método `withTrashed` ao definir sua rota de recurso:

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->withTrashed();
```

Chamar `withTrashed` sem argumentos permitirá modelos excluídos temporariamente nas rotas de recurso `show`, `edit` e `update`. Você pode especificar um subconjunto dessas rotas passando um array para o método `withTrashed`:

```php
Route::resource('photos', PhotoController::class)->withTrashed(['show']);
```

<a name="specifying-the-resource-model"></a>
#### Especificando o Modelo do Recurso

Se você estiver usando [binding de modelo de rota](/docs/{{version}}/routing#route-model-binding) e gostaria que os métodos do controlador de recurso recebam um tipo de instância de modelo, você pode usar a opção `--model` ao gerar o controlador:

```shell
php artisan make:controller PhotoController --model=Photo --resource
```

<a name="generating-form-requests"></a>
#### Gerando Requisições de Formulário

Você pode fornecer a opção `--requests` ao gerar um controlador de recurso para instruir o Artisan a gerar [classes de requisição de formulário](/docs/{{version}}/validation#form-request-validation) para os métodos de armazenamento e atualização do controlador:

```shell
php artisan make:controller PhotoController --model=Photo --resource --requests
```

<a name="restful-partial-resource-routes"></a>
### Rotas Parciais de Recursos

Ao declarar uma rota de recurso, você pode especificar um subconjunto de ações que o controlador deve tratar em vez do conjunto completo de ações padrão:

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->only([
    'index', 'show'
]);

Route::resource('photos', PhotoController::class)->except([
    'create', 'store', 'update', 'destroy'
]);
```

<a name="api-resource-routes"></a>
#### Rotas de Recursos de API

Ao declarar rotas de recursos que serão consumidas por APIs, você geralmente vai querer excluir rotas que apresentam templates HTML, como `create` e `edit`. Para maior conveniência, você pode usar o método `apiResource` para excluir automaticamente essas duas rotas:

```php
use App\Http\Controllers\PhotoController;

Route::apiResource('photos', PhotoController::class);
```

Você pode registrar vários controladores de recursos de API de uma só vez passando um array para o método `apiResources`:

```php
use App\Http\Controllers\PhotoController;
use App\Http\Controllers\PostController;

Route::apiResources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

Para gerar rapidamente um controlador de recurso de API que não inclui os métodos `create` ou `edit`, use a opção `--api` ao executar o comando `make:controller`:

```shell
php artisan make:controller PhotoController --api
```

<a name="restful-nested-resources"></a>
### Recursos Aninhados

Às vezes, você pode precisar definir rotas para um recurso aninhado. Por exemplo, um recurso foto pode ter vários comentários que podem ser anexados à foto. Para aninhar os controladores de recursos, você pode usar a notação de ponto na sua declaração de rota:

```php
use App\Http\Controllers\PhotoCommentController;

Route::resource('photos.comments', PhotoCommentController::class);
```

Esta rota registrará um recurso aninhado que pode ser acessado com URIs como as seguintes:

```text
/photos/{photo}/comments/{comment}
```

<a name="scoping-nested-resources"></a>
#### Escopando Recursos Aninhados

O recurso de [binding implícito de modelo](/docs/{{version}}/routing#implicit-model-binding-scoping) do Laravel pode escopar automaticamente os bindings aninhados de forma que o modelo filho resolvido seja confirmado como pertencente ao modelo pai. Usando o método `scoped` ao definir seu recurso aninhado, você pode habilitar o escopo automático e também instruir o Laravel sobre por qual campo o recurso filho deve ser recuperado. Para mais informações sobre como fazer isso, consulte a documentação sobre [escopo de rotas de recursos](#restful-scoping-resource-routes).

<a name="shallow-nesting"></a>
#### Aninhamento Raso (Shallow Nesting)

Frequentemente, não é totalmente necessário ter os IDs do pai e do filho dentro de uma URI, já que o ID do filho já é um identificador único. Ao usar identificadores únicos, como chaves primárias de auto-incremento, para identificar seus modelos em segmentos de URI, você pode optar pelo "aninhamento raso":

```php
use App\Http\Controllers\CommentController;

Route::resource('photos.comments', CommentController::class)->shallow();
```

Esta definição de rota definirá as seguintes rotas:

<div class="overflow-auto">

| Verbo     | URI                               | Ação    | Nome da Rota           |
| --------- | --------------------------------- | ------- | ---------------------- |
| GET       | `/photos/{photo}/comments`        | index   | photos.comments.index  |
| GET       | `/photos/{photo}/comments/create` | create  | photos.comments.create |
| POST      | `/photos/{photo}/comments`        | store   | photos.comments.store  |
| GET       | `/comments/{comment}`             | show    | comments.show          |
| GET       | `/comments/{comment}/edit`        | edit    | comments.edit          |
| PUT/PATCH | `/comments/{comment}`             | update  | comments.update        |
| DELETE    | `/comments/{comment}`             | destroy | comments.destroy       |

</div>

<a name="restful-naming-resource-routes"></a>
### Nomeando Rotas de Recursos

Por padrão, todas as ações do controlador de recurso têm um nome de rota; no entanto, você pode substituir esses nomes passando um array `names` com os nomes de rota desejados:

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->names([
    'create' => 'photos.build'
]);
```

<a name="restful-naming-resource-route-parameters"></a>
### Nomeando Parâmetros de Rotas de Recursos

Por padrão, `Route::resource` criará os parâmetros de rota para suas rotas de recursos com base na versão "singularizada" do nome do recurso. Você pode facilmente substituir isso para cada recurso usando o método `parameters`. O array passado para o método `parameters` deve ser um array associativo de nomes de recursos e nomes de parâmetros:

```php
use App\Http\Controllers\AdminUserController;

Route::resource('users', AdminUserController::class)->parameters([
    'users' => 'admin_user'
]);
```

O exemplo acima gera a seguinte URI para a rota `show` do recurso:

```text
/users/{admin_user}
```

<a name="restful-scoping-resource-routes"></a>
### Escopando Rotas de Recursos

O recurso de [binding implícito de modelo com escopo](/docs/{{version}}/routing#implicit-model-binding-scoping) do Laravel pode escopar automaticamente os bindings aninhados de forma que o modelo filho resolvido seja confirmado como pertencente ao modelo pai. Usando o método `scoped` ao definir seu recurso aninhado, você pode habilitar o escopo automático e também instruir o Laravel sobre por qual campo o recurso filho deve ser recuperado:

```php
use App\Http\Controllers\PhotoCommentController;

Route::resource('photos.comments', PhotoCommentController::class)->scoped([
    'comment' => 'slug',
]);
```

Esta rota registrará um recurso aninhado com escopo que pode ser acessado com URIs como as seguintes:

```text
/photos/{photo}/comments/{comment:slug}
```

Ao usar um binding implícito com chave personalizada como parâmetro de rota aninhado, o Laravel escopará automaticamente a consulta para recuperar o modelo aninhado pelo seu pai usando convenções para adivinhar o nome do relacionamento no pai. Nesse caso, será presumido que o modelo `Photo` tem um relacionamento chamado `comments` (a forma plural do nome do parâmetro de rota) que pode ser usada para recuperar o modelo `Comment`.

<a name="restful-localizing-resource-uris"></a>
### Localizando URIs de Recursos

Por padrão, `Route::resource` criará URIs de recursos usando verbos em inglês e regras de plural. Se você precisar localizar os verbos de ação `create` e `edit`, pode usar o método `Route::resourceVerbs`. Isso pode ser feito no início do método `boot` dentro do `App\Providers\AppServiceProvider` da sua aplicação:

```php
/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Route::resourceVerbs([
        'create' => 'crear',
        'edit' => 'editar',
    ]);
}
```

O pluralizador do Laravel suporta [vários idiomas diferentes que você pode configurar de acordo com suas necessidades](/docs/{{version}}/localization#pluralization-language). Depois que os verbos e o idioma de pluralização forem personalizados, um registro de rota de recurso como `Route::resource('publicacion', PublicacionController::class)` produzirá as seguintes URIs:

```text
/publicacion/crear

/publicacion/{publicacion}/editar
```

<a name="restful-supplementing-resource-controllers"></a>
### Complementando Controladores de Recursos

Se você precisar adicionar rotas adicionais a um controlador de recurso além do conjunto padrão de rotas de recursos, deve definir essas rotas antes da sua chamada ao método `Route::resource`; caso contrário, as rotas definidas pelo método `resource` podem ter precedência sobre suas rotas suplementares sem intenção:

```php
use App\Http\Controllers\PhotoController;

Route::get('/photos/popular', [PhotoController::class, 'popular']);
Route::resource('photos', PhotoController::class);
```

> [!NOTE]
> Lembre-se de manter seus controladores focados. Se você perceber que rotineiramente precisa de métodos fora do conjunto típico de ações de recursos, considere dividir seu controlador em dois controladores menores.

<a name="singleton-resource-controllers"></a>
### Controladores de Recursos Singleton

Às vezes, sua aplicação terá recursos que podem ter apenas uma única instância. Por exemplo, um "perfil" de usuário pode ser editado ou atualizado, mas um usuário não pode ter mais de um "perfil". Da mesma forma, uma imagem pode ter uma única "miniatura". Esses recursos são chamados de "recursos singleton", significando que uma e somente uma instância do recurso pode existir. Nesses cenários, você pode registrar um controlador de recurso "singleton":

```php
use App\Http\Controllers\ProfileController;
use Illuminate\Support\Facades\Route;

Route::singleton('profile', ProfileController::class);
```

A definição de recurso singleton acima registrará as seguintes rotas. Como você pode ver, as rotas de "criação" não são registradas para recursos singleton, e as rotas registradas não aceitam um identificador, já que apenas uma instância do recurso pode existir:

<div class="overflow-auto">

| Verbo     | URI             | Ação   | Nome da Rota   |
| --------- | --------------- | ------ | -------------- |
| GET       | `/profile`      | show   | profile.show   |
| GET       | `/profile/edit` | edit   | profile.edit   |
| PUT/PATCH | `/profile`      | update | profile.update |

</div>

Recursos singleton também podem ser aninhados dentro de um recurso padrão:

```php
Route::singleton('photos.thumbnail', ThumbnailController::class);
```

Neste exemplo, o recurso `photos` receberia todas as [rotas de recursos padrão](#actions-handled-by-resource-controllers); no entanto, o recurso `thumbnail` seria um recurso singleton com as seguintes rotas:

<div class="overflow-auto">

| Verbo     | URI                              | Ação   | Nome da Rota            |
| --------- | -------------------------------- | ------ | ----------------------- |
| GET       | `/photos/{photo}/thumbnail`      | show   | photos.thumbnail.show   |
| GET       | `/photos/{photo}/thumbnail/edit` | edit   | photos.thumbnail.edit   |
| PUT/PATCH | `/photos/{photo}/thumbnail`      | update | photos.thumbnail.update |

</div>

<a name="creatable-singleton-resources"></a>
#### Recursos Singleton Criáveis

Ocasionalmente, você pode querer definir rotas de criação e armazenamento para um recurso singleton. Para fazer isso, você pode invocar o método `creatable` ao registrar a rota do recurso singleton:

```php
Route::singleton('photos.thumbnail', ThumbnailController::class)->creatable();
```

Neste exemplo, as seguintes rotas serão registradas. Como você pode ver, uma rota `DELETE` também será registrada para recursos singleton criáveis:

<div class="overflow-auto">

| Verbo     | URI                                | Ação    | Nome da Rota             |
| --------- | ---------------------------------- | ------- | ------------------------ |
| GET       | `/photos/{photo}/thumbnail/create` | create  | photos.thumbnail.create  |
| POST      | `/photos/{photo}/thumbnail`        | store   | photos.thumbnail.store   |
| GET       | `/photos/{photo}/thumbnail`        | show    | photos.thumbnail.show    |
| GET       | `/photos/{photo}/thumbnail/edit`   | edit    | photos.thumbnail.edit    |
| PUT/PATCH | `/photos/{photo}/thumbnail`        | update  | photos.thumbnail.update  |
| DELETE    | `/photos/{photo}/thumbnail`        | destroy | photos.thumbnail.destroy |

</div>

Se você gostaria que o Laravel registrasse a rota `DELETE` para um recurso singleton, mas não registrasse as rotas de criação ou armazenamento, você pode utilizar o método `destroyable`:

```php
Route::singleton(...)->destroyable();
```

<a name="api-singleton-resources"></a>
#### Recursos Singleton de API

O método `apiSingleton` pode ser usado para registrar um recurso singleton que será manipulado via uma API, tornando as rotas `create` e `edit` desnecessárias:

```php
Route::apiSingleton('profile', ProfileController::class);
```

Claro, recursos singleton de API também podem ser `creatable`, o que registrará rotas `store` e `destroy` para o recurso:

```php
Route::apiSingleton('photos.thumbnail', ProfileController::class)->creatable();
```
<a name="middleware-and-resource-controllers"></a>
### Middleware e Controladores de Recursos

O Laravel permite atribuir middleware a todos os métodos, ou apenas a métodos específicos, das rotas de recursos usando os métodos `middleware`, `middlewareFor` e `withoutMiddlewareFor`. Esses métodos oferecem controle detalhado sobre qual middleware é aplicado a cada ação de recurso.

#### Aplicando Middleware a Todos os Métodos

Você pode usar o método `middleware` para atribuir middleware a todas as rotas geradas por uma rota de recurso ou de recurso singleton:

```php
Route::resource('users', UserController::class)
    ->middleware(['auth', 'verified']);

Route::singleton('profile', ProfileController::class)
    ->middleware('auth');
```

#### Aplicando Middleware a Métodos Específicos

Você pode usar o método `middlewareFor` para atribuir middleware a um ou mais métodos específicos de um determinado controlador de recurso:

```php
Route::resource('users', UserController::class)
    ->middlewareFor('show', 'auth');

Route::apiResource('users', UserController::class)
    ->middlewareFor(['show', 'update'], 'auth');

Route::resource('users', UserController::class)
    ->middlewareFor('show', 'auth')
    ->middlewareFor('update', 'auth');

Route::apiResource('users', UserController::class)
    ->middlewareFor(['show', 'update'], ['auth', 'verified']);
```

O método `middlewareFor` também pode ser usado em conjunto com controladores de recursos singleton e de API singleton:

```php
Route::singleton('profile', ProfileController::class)
    ->middlewareFor('show', 'auth');

Route::apiSingleton('profile', ProfileController::class)
    ->middlewareFor(['show', 'update'], 'auth');
```

#### Excluindo Middleware de Métodos Específicos

Você pode usar o método `withoutMiddlewareFor` para excluir middleware de métodos específicos de um controlador de recurso:

```php
Route::middleware(['auth', 'verified', 'subscribed'])->group(function () {
    Route::resource('users', UserController::class)
        ->withoutMiddlewareFor('index', ['auth', 'verified'])
        ->withoutMiddlewareFor(['create', 'store'], 'verified')
        ->withoutMiddlewareFor('destroy', 'subscribed');
});
```

<a name="dependency-injection-and-controllers"></a>
## Injeção de Dependência e Controladores

<a name="constructor-injection"></a>
#### Injeção no Construtor

O [service container](/docs/{{version}}/container) do Laravel é usado para resolver todos os controladores do Laravel. Como resultado, você pode declarar o type-hint de qualquer dependência de que seu controlador possa precisar no construtor. As dependências declaradas serão resolvidas e injetadas automaticamente na instância do controlador:

```php
<?php

namespace App\Http\Controllers;

use App\Repositories\UserRepository;

class UserController extends Controller
{
    /**
     * Crie uma nova instância de controlador
     */
    public function __construct(
        protected UserRepository $users,
    ) {}
}
```

<a name="method-injection"></a>
#### Injeção em Métodos

Além da injeção no construtor, você também pode declarar o type-hint de dependências nos métodos do seu controlador. Um caso de uso comum para injeção em métodos é injetar a instância `Illuminate\Http\Request` nos métodos do seu controlador:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Armazene um novo usuário
     */
    public function store(Request $request): RedirectResponse
    {
        $name = $request->name;

        // Store the user...

        return redirect('/users');
    }
}
```

Se o método do seu controlador também espera entrada de um parâmetro de rota, liste os argumentos da sua rota depois das outras dependências. Por exemplo, se sua rota for definida assim:

```php
use App\Http\Controllers\UserController;

Route::put('/user/{id}', [UserController::class, 'update']);
```

Você ainda pode declarar o type-hint de `Illuminate\Http\Request` e acessar seu parâmetro `id` definindo o método do controlador da seguinte forma:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Atualize o usuário fornecido
     */
    public function update(Request $request, string $id): RedirectResponse
    {
        // Update the user...

        return redirect('/users');
    }
}
```
