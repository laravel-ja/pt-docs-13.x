# Autorização

- [Introdução](#introduction)
- [Gates](#gates)
    - [Definindo Gates](#writing-gates)
    - [Autorizando Ações](#authorizing-actions-via-gates)
    - [Respostas do Gate](#gate-responses)
    - [Interceptando Verificações do Gate](#intercepting-gate-checks)
    - [Autorização Inline](#inline-authorization)
- [Criando Policies](#creating-policies)
    - [Gerando Policies](#generating-policies)
    - [Registrando Policies](#registering-policies)
- [Escrevendo Policies](#writing-policies)
    - [Métodos de Policy](#policy-methods)
    - [Respostas de Policy](#policy-responses)
    - [Métodos Sem Modelos](#methods-without-models)
    - [Usuários Convidados](#guest-users)
    - [Filtros de Policy](#policy-filters)
- [Autorizando Ações Usando Policies](#authorizing-actions-using-policies)
    - [Por Meio do Modelo do Usuário](#via-the-user-model)
    - [Por Meio da Facade Gate](#via-the-gate-facade)
    - [Via Middleware](#via-middleware)
    - [Via Templates Blade](#via-blade-templates)
    - [Fornecendo Contexto Adicional](#supplying-additional-context)
- [Autorização & Inertia](#authorization-and-inertia)

<a name="introduction"></a>
## Introdução

Além de fornecer serviços de [autenticação](/docs/{{version}}/authentication) integrados, o Laravel também oferece uma maneira simples de autorizar ações do usuário para um determinado recurso. Por exemplo, mesmo que um usuário esteja autenticado, ele pode não estar autorizado a atualizar ou excluir determinados modelos Eloquent ou registros do banco de dados gerenciados pela sua aplicação. Os recursos de autorização do Laravel oferecem uma maneira fácil e organizada de gerenciar esses tipos de verificações de autorização.

O Laravel oferece duas maneiras principais de autorizar ações: [gates](#gates) e [policies](#creating-policies). Pense em gates e policies como rotas e controladores. Os gates oferecem uma abordagem simples, baseada em closures, para autorização, enquanto as policies, assim como os controladores, agrupam a lógica em torno de um modelo ou recurso específico. Nesta documentação, exploraremos primeiro os gates e depois examinaremos as policies.

Você não precisa escolher entre usar exclusivamente gates ou exclusivamente policies ao criar uma aplicação. A maioria das aplicações provavelmente conterá alguma mistura de gates e policies, e isso é perfeitamente aceitável! Os gates são mais aplicáveis a ações que não estão relacionadas a nenhum modelo ou recurso, como visualizar um painel de administração. Em contrapartida, as policies devem ser usadas quando você deseja autorizar uma ação para um modelo ou recurso específico.

<a name="gates"></a>
## Gates

<a name="writing-gates"></a>
### Definindo Gates

> [!WARNING]
> Os gates são uma ótima maneira de aprender os conceitos básicos dos recursos de autorização do Laravel; no entanto, ao criar aplicações Laravel robustas, você deve considerar usar [policies](#creating-policies) para organizar suas regras de autorização.

Os gates são simplesmente closures que determinam se um usuário está autorizado a realizar uma determinada ação. Normalmente, os gates são definidos dentro do método `boot` da classe `App\Providers\AppServiceProvider` usando a facade `Gate`. Os gates sempre recebem uma instância do usuário como primeiro argumento e podem opcionalmente receber argumentos adicionais, como um modelo Eloquent relevante.

Neste exemplo, definiremos um gate para determinar se um usuário pode atualizar um determinado modelo `App\Models\Post`. O gate fará isso comparando o `id` do usuário com o `user_id` do usuário que criou o post:

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Support\Facades\Gate;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Gate::define('update-post', function (User $user, Post $post) {
        return $user->id === $post->user_id;
    });
}
```

Como os controladores, os gates também podem ser definidos usando um array de callback de classe:

```php
use App\Policies\PostPolicy;
use Illuminate\Support\Facades\Gate;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Gate::define('update-post', [PostPolicy::class, 'update']);
}
```

<a name="authorizing-actions-via-gates"></a>
### Autorizando Ações

Para autorizar uma ação usando gates, você deve usar os métodos `allows` ou `denies` fornecidos pela facade `Gate`. Note que não é necessário passar o usuário atualmente autenticado para esses métodos. O Laravel cuidará automaticamente de passar o usuário para a closure do gate. É comum chamar os métodos de autorização do gate dentro dos controladores da sua aplicação antes de realizar uma ação que exige autorização:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class PostController extends Controller
{
    /**
     * Atualizar o post fornecido
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        if (! Gate::allows('update-post', $post)) {
            abort(403);
        }

        // Update the post...

        return redirect('/posts');
    }
}
```

Se você quiser determinar se um usuário diferente do atualmente autenticado está autorizado a realizar uma ação, você pode usar o método `forUser` na facade `Gate`:

```php
if (Gate::forUser($user)->allows('update-post', $post)) {
    // The user can update the post...
}

if (Gate::forUser($user)->denies('update-post', $post)) {
    // The user can't update the post...
}
```

Você pode autorizar várias ações ao mesmo tempo usando os métodos `any` ou `none`:

```php
if (Gate::any(['update-post', 'delete-post'], $post)) {
    // The user can update or delete the post...
}

if (Gate::none(['update-post', 'delete-post'], $post)) {
    // The user can't update or delete the post...
}
```

<a name="authorizing-or-throwing-exceptions"></a>
#### Autorizando ou Lançando Exceções

Se você quiser tentar autorizar uma ação e lançar automaticamente uma `Illuminate\Auth\Access\AuthorizationException` se o usuário não tiver permissão para realizar a ação, você pode usar o método `authorize` da facade `Gate`. As instâncias de `AuthorizationException` são automaticamente convertidas em uma resposta HTTP 403 pelo Laravel:

```php
Gate::authorize('update-post', $post);

// The action is authorized...
```

<a name="gates-supplying-additional-context"></a>
#### Fornecendo Contexto Adicional

Os métodos do gate para autorizar habilidades (`allows`, `denies`, `check`, `any`, `none`, `authorize`, `can`, `cannot`) e as [diretivas do Blade](#via-blade-templates) de autorização (`@can`, `@cannot`, `@canany`) podem receber um array como seu segundo argumento. Esses elementos do array são passados como parâmetros para a closure do gate e podem ser usados para contexto adicional ao tomar decisões de autorização:

```php
use App\Models\Category;
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::define('create-post', function (User $user, Category $category, bool $pinned) {
    if (! $user->canPublishToGroup($category->group)) {
        return false;
    } elseif ($pinned && ! $user->canPinPosts()) {
        return false;
    }

    return true;
});

if (Gate::check('create-post', [$category, $pinned])) {
    // The user can create the post...
}
```

<a name="gate-responses"></a>
### Respostas do Gate

Até agora, examinamos apenas gates que retornam valores booleanos simples. No entanto, às vezes você pode querer retornar uma resposta mais detalhada, incluindo uma mensagem de erro. Para isso, você pode retornar um `Illuminate\Auth\Access\Response` a partir do seu gate:

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::deny('You must be an administrator.');
});
```

Mesmo quando você retorna uma resposta de autorização a partir do seu gate, o método `Gate::allows` ainda retornará um valor booleano simples; no entanto, você pode usar o método `Gate::inspect` para obter a resposta de autorização completa retornada pelo gate:

```php
$response = Gate::inspect('edit-settings');

if ($response->allowed()) {
    // A ação está autorizada
} else {
    echo $response->message();
}
```

Ao usar o método `Gate::authorize`, que lança uma `AuthorizationException` se a ação não estiver autorizada, a mensagem de erro fornecida pela resposta de autorização será propagada para a resposta HTTP:

```php
Gate::authorize('edit-settings');

// The action is authorized...
```

<a name="customizing-gate-response-status"></a>
#### Personalizando o Status HTTP da Resposta

Quando uma ação é negada via um Gate, uma resposta HTTP `403` é retornada; no entanto, às vezes pode ser útil retornar um código de status HTTP alternativo. Você pode personalizar o código de status HTTP retornado para uma verificação de autorização com falha usando o construtor estático `denyWithStatus` da classe `Illuminate\Auth\Access\Response`:

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::denyWithStatus(404);
});
```

Como ocultar recursos por meio de uma resposta `404` é um padrão tão comum para aplicações web, o método `denyAsNotFound` é oferecido por conveniência:

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::denyAsNotFound();
});
```

<a name="intercepting-gate-checks"></a>
### Interceptando Verificações do Gate

Às vezes, você pode querer conceder todas as habilidades a um usuário específico. Você pode usar o método `before` para definir uma closure que é executada antes de todas as outras verificações de autorização:

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::before(function (User $user, string $ability) {
    if ($user->isAdministrator()) {
        return true;
    }
});
```

Se a closure `before` retornar um resultado não nulo, esse resultado será considerado o resultado da verificação de autorização.

Você pode usar o método `after` para definir uma closure a ser executada após todas as outras verificações de autorização:

```php
use App\Models\User;

Gate::after(function (User $user, string $ability, bool|null $result, mixed $arguments) {
    if ($user->isAdministrator()) {
        return true;
    }
});
```

Os valores retornados pelas closures `after` não substituirão o resultado da verificação de autorização, a menos que o gate ou a policy tenha retornado `null`.

<a name="inline-authorization"></a>
### Autorização Inline

Ocasionalmente, você pode querer determinar se o usuário atualmente autenticado está autorizado a realizar uma determinada ação sem escrever um gate dedicado que corresponda à ação. O Laravel permite realizar esses tipos de verificações de autorização "inline" por meio dos métodos `Gate::allowIf` e `Gate::denyIf`. A autorização inline não executa nenhum [hook de autorização "antes" ou "depois"](#intercepting-gate-checks) definido:

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::allowIf(fn (User $user) => $user->isAdministrator());

Gate::denyIf(fn (User $user) => $user->banned());
```

Se a ação não estiver autorizada ou se nenhum usuário estiver atualmente autenticado, o Laravel lançará automaticamente uma exceção `Illuminate\Auth\Access\AuthorizationException`. As instâncias de `AuthorizationException` são automaticamente convertidas em uma resposta HTTP 403 pelo manipulador de exceções do Laravel.

<a name="creating-policies"></a>
## Criando Policies

<a name="generating-policies"></a>
### Gerando Policies

As policies são classes que organizam a lógica de autorização em torno de um modelo ou recurso específico. Por exemplo, se sua aplicação for um blog, você pode ter um modelo `App\Models\Post` e uma `App\Policies\PostPolicy` correspondente para autorizar ações do usuário, como criar ou atualizar posts.

Você pode gerar uma policy usando o comando Artisan `make:policy`. A policy gerada será colocada no diretório `app/Policies`. Se esse diretório não existir na sua aplicação, o Laravel o criará para você:

```shell
php artisan make:policy PostPolicy
```

O comando `make:policy` gerará uma classe de policy vazia. Se você quiser gerar uma classe com métodos de policy de exemplo relacionados a visualizar, criar, atualizar e excluir o recurso, você pode fornecer uma opção `--model` ao executar o comando:

```shell
php artisan make:policy PostPolicy --model=Post
```

<a name="registering-policies"></a>
### Registrando Policies

<a name="policy-discovery"></a>
#### Descoberta de Policies

Por padrão, o Laravel descobre policies automaticamente, desde que o modelo e a policy sigam as convenções de nomenclatura padrão do Laravel. Especificamente, as policies devem estar em um diretório `Policies` no diretório que contém seus modelos ou acima dele. Assim, por exemplo, os modelos podem ser colocados no diretório `app/Models`, enquanto as policies podem ser colocadas no diretório `app/Policies`. Nessa situação, o Laravel verificará se há policies em `app/Models/Policies` e depois em `app/Policies`. Além disso, o nome da policy deve corresponder ao nome do modelo e ter um sufixo `Policy`. Portanto, um modelo `User` corresponderia a uma classe de policy `UserPolicy`.

Se você quiser definir sua própria lógica de descoberta de policies, você pode registrar um callback de descoberta de policies personalizado usando o método `Gate::guessPolicyNamesUsing`. Normalmente, esse método deve ser chamado a partir do método `boot` do `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\Gate;

Gate::guessPolicyNamesUsing(function (string $modelClass) {
    // Return the name of the policy class for the given model...
});
```

<a name="manually-registering-policies"></a>
#### Registrando Policies Manualmente

Usando a facade `Gate`, você pode registrar manualmente policies e seus modelos correspondentes dentro do método `boot` do `AppServiceProvider` da sua aplicação:

```php
use App\Models\Order;
use App\Policies\OrderPolicy;
use Illuminate\Support\Facades\Gate;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Gate::policy(Order::class, OrderPolicy::class);
}
```

Como alternativa, você pode colocar o atributo `UsePolicy` em uma classe de modelo para informar ao Laravel a policy correspondente do modelo:

```php
<?php

namespace App\Models;

use App\Policies\OrderPolicy;
use Illuminate\Database\Eloquent\Attributes\UsePolicy;
use Illuminate\Database\Eloquent\Model;

#[UsePolicy(OrderPolicy::class)]
class Order extends Model
{
    //
}
```

<a name="writing-policies"></a>
## Escrevendo Policies

<a name="policy-methods"></a>
### Métodos de Policy

Depois que a classe da policy for registrada, você pode adicionar métodos para cada ação que ela autoriza. Por exemplo, vamos definir um método `update` na nossa `PostPolicy` que determina se um determinado `App\Models\User` pode atualizar uma determinada instância de `App\Models\Post`.

O método `update` receberá uma instância de `User` e uma de `Post` como argumentos e deve retornar `true` ou `false` indicando se o usuário está autorizado a atualizar o `Post` em questão. Portanto, neste exemplo, verificaremos se o `id` do usuário corresponde ao `user_id` no post:

```php
<?php

namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    /**
     * Determinar se o post fornecido pode ser atualizado pelo usuário
     */
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->user_id;
    }
}
```

Você pode continuar definindo métodos adicionais na policy conforme necessário para as várias ações que ela autoriza. Por exemplo, você pode definir métodos `view` ou `delete` para autorizar várias ações relacionadas ao `Post`, mas lembre-se de que você pode dar aos métodos da sua policy qualquer nome que desejar.

Se você usou a opção `--model` ao gerar sua policy via console Artisan, ela já conterá métodos para as ações `viewAny`, `view`, `create`, `update`, `delete`, `restore` e `forceDelete`.

> [!NOTE]
> Todas as policies são resolvidas via [service container](/docs/{{version}}/container) do Laravel, permitindo que você declare o type-hint de qualquer dependência necessária no construtor da policy para que ela seja injetada automaticamente.

<a name="policy-responses"></a>
### Respostas de Policy

Até agora, examinamos apenas métodos de policy que retornam valores booleanos simples. No entanto, às vezes você pode querer retornar uma resposta mais detalhada, incluindo uma mensagem de erro. Para isso, você pode retornar uma instância de `Illuminate\Auth\Access\Response` a partir do seu método de policy:

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determinar se o post fornecido pode ser atualizado pelo usuário
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::deny('You do not own this post.');
}
```

Ao retornar uma resposta de autorização a partir da sua policy, o método `Gate::allows` ainda retornará um valor booleano simples; no entanto, você pode usar o método `Gate::inspect` para obter a resposta de autorização completa retornada pelo gate:

```php
use Illuminate\Support\Facades\Gate;

$response = Gate::inspect('update', $post);

if ($response->allowed()) {
    // A ação está autorizada
} else {
    echo $response->message();
}
```

Ao usar o método `Gate::authorize`, que lança uma `AuthorizationException` se a ação não estiver autorizada, a mensagem de erro fornecida pela resposta de autorização será propagada para a resposta HTTP:

```php
Gate::authorize('update', $post);

// The action is authorized...
```

<a name="customizing-policy-response-status"></a>
#### Personalizando o Status HTTP da Resposta

Quando uma ação é negada via um método de policy, uma resposta HTTP `403` é retornada; no entanto, às vezes pode ser útil retornar um código de status HTTP alternativo. Você pode personalizar o código de status HTTP retornado para uma verificação de autorização com falha usando o construtor estático `denyWithStatus` da classe `Illuminate\Auth\Access\Response`:

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determinar se o post fornecido pode ser atualizado pelo usuário
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::denyWithStatus(404);
}
```

Como ocultar recursos por meio de uma resposta `404` é um padrão tão comum para aplicações web, o método `denyAsNotFound` é oferecido por conveniência:

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determinar se o post fornecido pode ser atualizado pelo usuário
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::denyAsNotFound();
}
```

<a name="methods-without-models"></a>
### Métodos Sem Modelos

Alguns métodos de policy recebem apenas uma instância do usuário atualmente autenticado. Essa situação é mais comum ao autorizar ações `create`. Por exemplo, se você estiver criando um blog, pode querer determinar se um usuário está autorizado a criar posts. Nessas situações, seu método de policy deve esperar receber apenas uma instância do usuário:

```php
/**
 * Determine if the given user can create posts.
 */
public function create(User $user): bool
{
    return $user->role == 'writer';
}
```

<a name="guest-users"></a>
### Usuários Convidados

Por padrão, todos os gates e policies retornam automaticamente `false` se a requisição HTTP recebida não foi iniciada por um usuário autenticado. No entanto, você pode permitir que essas verificações de autorização sejam repassadas aos seus gates e policies declarando um type-hint "opcional" ou fornecendo um valor padrão `null` para a definição do argumento do usuário:

```php
<?php

namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    /**
     * Determinar se o post fornecido pode ser atualizado pelo usuário
     */
    public function update(?User $user, Post $post): bool
    {
        return $user?->id === $post->user_id;
    }
}
```

<a name="policy-filters"></a>
### Filtros de Policy

Para determinados usuários, você pode querer autorizar todas as ações dentro de uma determinada policy. Para isso, defina um método `before` na policy. O método `before` será executado antes de qualquer outro método na policy, dando a você a oportunidade de autorizar a ação antes que o método de policy em questão seja realmente chamado. Esse recurso é mais comumente usado para autorizar administradores da aplicação a executar qualquer ação:

```php
use App\Models\User;

/**
 * Perform pre-authorization checks.
 */
public function before(User $user, string $ability): bool|null
{
    if ($user->isAdministrator()) {
        return true;
    }

    return null;
}
```

Se você quiser negar todas as verificações de autorização para um determinado tipo de usuário, você pode retornar `false` a partir do método `before`. Se `null` for retornado, a verificação de autorização passará para o método de policy.

> [!WARNING]
> O método `before` de uma classe de policy não será chamado se a classe não contiver um método com um nome correspondente ao nome da habilidade sendo verificada.

<a name="authorizing-actions-using-policies"></a>
## Autorizando Ações Usando Policies

<a name="via-the-user-model"></a>
### Por Meio do Modelo do Usuário

O modelo `App\Models\User` incluído na sua aplicação Laravel traz dois métodos úteis para autorizar ações: `can` e `cannot`. Os métodos `can` e `cannot` recebem o nome da ação que você deseja autorizar e o modelo relevante. Por exemplo, vamos determinar se um usuário está autorizado a atualizar um determinado modelo `App\Models\Post`. Normalmente, isso será feito dentro de um método do controlador:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PostController extends Controller
{
    /**
     * Atualizar o post fornecido
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        if ($request->user()->cannot('update', $post)) {
            abort(403);
        }

        // Update the post...

        return redirect('/posts');
    }
}
```

Se uma [policy estiver registrada](#registering-policies) para o determinado modelo, o método `can` chamará automaticamente a policy apropriada e retornará o resultado booleano. Se nenhuma policy estiver registrada para o modelo, o método `can` tentará chamar o Gate baseado em closure correspondente ao nome da ação em questão.

<a name="user-model-actions-that-dont-require-models"></a>
#### Ações Que Não Exigem Modelos

Lembre-se: algumas ações podem corresponder a métodos de policy como `create` que não exigem uma instância de modelo. Nessas situações, você pode passar um nome de classe para o método `can`. O nome da classe será usado para determinar qual policy usar ao autorizar a ação:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PostController extends Controller
{
    /**
     * Create a post.
     */
    public function store(Request $request): RedirectResponse
    {
        if ($request->user()->cannot('create', Post::class)) {
            abort(403);
        }

        // Create the post...

        return redirect('/posts');
    }
}
```

<a name="via-the-gate-facade"></a>
### Via a Facade `Gate`

Além dos métodos úteis fornecidos ao modelo `App\Models\User`, você pode sempre autorizar ações por meio do método `authorize` da facade `Gate`.

Como o método `can`, esse método aceita o nome da ação que você deseja autorizar e o modelo relevante. Se a ação não estiver autorizada, o método `authorize` lançará uma exceção `Illuminate\Auth\Access\AuthorizationException` que o manipulador de exceções do Laravel converterá automaticamente em uma resposta HTTP com um código de status 403:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class PostController extends Controller
{
    /**
     * Atualizar o post de blog fornecido
     *
     * @throws \Illuminate\Auth\Access\AuthorizationException
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        Gate::authorize('update', $post);

        // O usuário atual pode atualizar o post de blog

        return redirect('/posts');
    }
}
```

<a name="controller-actions-that-dont-require-models"></a>
#### Ações Que Não Exigem Modelos

Como discutido anteriormente, alguns métodos de policy, como `create`, não exigem uma instância de modelo. Nessas situações, você deve passar um nome de classe para o método `authorize`. O nome da classe será usado para determinar qual policy usar ao autorizar a ação:

```php
use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

/**
 * Criar um novo post de blog
 *
 * @throws \Illuminate\Auth\Access\AuthorizationException
 */
public function create(Request $request): RedirectResponse
{
    Gate::authorize('create', Post::class);

    // O usuário atual pode criar posts de blog

    return redirect('/posts');
}
```

<a name="via-middleware"></a>
### Via Middleware

O Laravel inclui um middleware que pode autorizar ações antes mesmo que a requisição recebida chegue às suas rotas ou controladores. Por padrão, o middleware `Illuminate\Auth\Middleware\Authorize` pode ser anexado a uma rota usando o [alias de middleware](/docs/{{version}}/middleware#middleware-aliases) `can`, que é registrado automaticamente pelo Laravel. Vamos explorar um exemplo de uso do middleware `can` para autorizar um usuário a atualizar um post:

```php
use App\Models\Post;

Route::put('/post/{post}', function (Post $post) {
    // The current user may update the post...
})->middleware('can:update,post');
```

Neste exemplo, estamos passando ao middleware `can` dois argumentos. O primeiro é o nome da ação que desejamos autorizar e o segundo é o parâmetro da rota que desejamos passar para o método de policy. Nesse caso, como estamos usando [model binding implícito](/docs/{{version}}/routing#implicit-binding), um modelo `App\Models\Post` será passado para o método de policy. Se o usuário não estiver autorizado a realizar a ação em questão, o middleware retornará uma resposta HTTP com um código de status 403.

Por conveniência, você também pode anexar o middleware `can` à sua rota usando o método `can`:

```php
use App\Models\Post;

Route::put('/post/{post}', function (Post $post) {
    // The current user may update the post...
})->can('update', 'post');
```

Se você estiver usando [atributos de middleware em controladores](/docs/{{version}}/controllers#middleware-attributes), poderá aplicar o middleware `can` por meio do atributo `Authorize`:

```php
use Illuminate\Routing\Attributes\Controllers\Authorize;

#[Authorize('update', 'post')]
public function update(Post $post)
{
    // The current user may update the post...
}
```

<a name="middleware-actions-that-dont-require-models"></a>
#### Ações Que Não Exigem Modelos

Novamente, alguns métodos de policy, como `create`, não exigem uma instância de modelo. Nessas situações, você pode passar um nome de classe para o middleware. O nome da classe será usado para determinar qual policy usar ao autorizar a ação:

```php
Route::post('/post', function () {
    // The current user may create posts...
})->middleware('can:create,App\Models\Post');
```

Especificar o nome completo da classe dentro de uma definição de middleware em string pode se tornar complicado. Por isso, você pode optar por anexar o middleware `can` à sua rota usando o método `can`:

```php
use App\Models\Post;

Route::post('/post', function () {
    // The current user may create posts...
})->can('create', Post::class);
```

<a name="via-blade-templates"></a>
### Via Templates Blade

Ao escrever templates Blade, você pode querer exibir uma parte da página somente se o usuário estiver autorizado a realizar uma determinada ação. Por exemplo, você pode querer mostrar um formulário de atualização para um post de blog somente se o usuário realmente puder atualizar o post. Nessa situação, você pode usar as diretivas `@can` e `@cannot`:

```blade
@can('update', $post)
    <!-- The current user can update the post... -->
@elsecan('create', App\Models\Post::class)
    <!-- The current user can create new posts... -->
@else
    <!-- ... -->
@endcan

@cannot('update', $post)
    <!-- The current user cannot update the post... -->
@elsecannot('create', App\Models\Post::class)
    <!-- The current user cannot create new posts... -->
@endcannot
```

Essas diretivas são atalhos convenientes para escrever instruções `@if` e `@unless`. As instruções `@can` e `@cannot` acima são equivalentes às seguintes instruções:

```blade
@if (Auth::user()->can('update', $post))
    <!-- The current user can update the post... -->
@endif

@unless (Auth::user()->can('update', $post))
    <!-- The current user cannot update the post... -->
@endunless
```

Você também pode determinar se um usuário está autorizado a realizar qualquer ação a partir de um determinado array de ações. Para isso, use a diretiva `@canany`:

```blade
@canany(['update', 'view', 'delete'], $post)
    <!-- The current user can update, view, or delete the post... -->
@elsecanany(['create'], \App\Models\Post::class)
    <!-- The current user can create a post... -->
@endcanany
```

<a name="blade-actions-that-dont-require-models"></a>
#### Ações Que Não Exigem Modelos

Como a maioria dos outros métodos de autorização, você pode passar um nome de classe para as diretivas `@can` e `@cannot` se a ação não exigir uma instância de modelo:

```blade
@can('create', App\Models\Post::class)
    <!-- The current user can create posts... -->
@endcan

@cannot('create', App\Models\Post::class)
    <!-- The current user can't create posts... -->
@endcannot
```

<a name="supplying-additional-context"></a>
### Fornecendo Contexto Adicional

Ao autorizar ações usando policies, você pode passar um array como o segundo argumento para as várias funções de autorização e funções auxiliares. O primeiro elemento do array será usado para determinar qual policy deve ser invocada, enquanto o restante dos elementos do array é passado como parâmetros para o método de policy e pode ser usado para contexto adicional ao tomar decisões de autorização. Por exemplo, considere a seguinte definição de método `PostPolicy` que contém um parâmetro `$category` adicional:

```php
/**
 * Determine if the given post can be updated by the user.
 */
public function update(User $user, Post $post, int $category): bool
{
    return $user->id === $post->user_id &&
           $user->canUpdateCategory($category);
}
```

Ao tentar determinar se o usuário autenticado pode atualizar um determinado post, podemos invocar esse método de policy assim:

```php
/**
 * Update the given blog post.
 *
 * @throws \Illuminate\Auth\Access\AuthorizationException
 */
public function update(Request $request, Post $post): RedirectResponse
{
    Gate::authorize('update', [$post, $request->category]);

    // O usuário atual pode atualizar o post de blog

    return redirect('/posts');
}
```

<a name="authorization-and-inertia"></a>
## Autorização & Inertia

Embora a autorização deva sempre ser tratada no servidor, muitas vezes pode ser conveniente fornecer à sua aplicação frontend dados de autorização para renderizar corretamente a UI da sua aplicação. O Laravel não define uma convenção obrigatória para expor informações de autorização a um frontend baseado em Inertia.

No entanto, se você estiver usando um dos [kits iniciais](/docs/{{version}}/starter-kits) baseados em Inertia do Laravel, sua aplicação já contém um middleware `HandleInertiaRequests`. Dentro do método `share` desse middleware, você pode retornar dados compartilhados que serão fornecidos a todas as páginas Inertia da sua aplicação. Esses dados compartilhados podem servir como um local conveniente para definir informações de autorização para o usuário:

```php
<?php

namespace App\Http\Middleware;

use App\Models\Post;
use Illuminate\Http\Request;
use Inertia\Middleware;

class HandleInertiaRequests extends Middleware
{
    // ...

    /**
     * Definir as props compartilhadas por padrão
     *
     * @return array<string, mixed>
     */
    public function share(Request $request)
    {
        return [
            ...parent::share($request),
            'auth' => [
                'user' => $request->user(),
                'permissions' => [
                    'post' => [
                        'create' => $request->user()->can('create', Post::class),
                    ],
                ],
            ],
        ];
    }
}
```
