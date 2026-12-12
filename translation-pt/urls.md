# Geração de URLs

- [Introdução](#introduction)
- [O Básico](#the-basics)
    - [Gerando URLs](#generating-urls)
    - [Acessando a URL Atual](#accessing-the-current-url)
- [URLs para Rotas Nomeadas](#urls-for-named-routes)
    - [URLs Assinadas](#signed-urls)
- [URLs para Ações do Controlador](#urls-for-controller-actions)
- [Objetos URI Fluentes](#fluent-uri-objects)
- [Valores Padrão](#default-values)

<a name="introduction"></a>
## Introdução

O Laravel oferece várias funções auxiliares para ajudá-lo a gerar URLs para a sua aplicação. Essas funções auxiliares são principalmente úteis ao construir links em seus templates e respostas de API, ou ao gerar respostas de redirecionamento para outra parte da sua aplicação.

<a name="the-basics"></a>
## O Básico

<a name="generating-urls"></a>
### Gerando URLs

A função auxiliar `url` pode ser usada para gerar URLs arbitrárias para a sua aplicação. A URL gerada usará automaticamente o esquema (HTTP ou HTTPS) e o host da requisição atual que está sendo tratada pela aplicação:

```php
$post = App\Models\Post::find(1);

echo url("/posts/{$post->id}");

// http://example.com/posts/1
```

Para gerar uma URL com parâmetros de query string, você pode usar o método `query`:

```php
echo url()->query('/posts', ['search' => 'Laravel']);

// https://example.com/posts?search=Laravel

echo url()->query('/posts?sort=latest', ['search' => 'Laravel']);

// http://example.com/posts?sort=latest&search=Laravel
```

Fornecer parâmetros de query string que já existem no caminho sobrescreverá seu valor existente:

```php
echo url()->query('/posts?sort=latest', ['sort' => 'oldest']);

// http://example.com/posts?sort=oldest
```

Arrays de valores também podem ser passados como parâmetros de consulta. Esses valores serão devidamente indexados e codificados na URL gerada:

```php
echo $url = url()->query('/posts', ['columns' => ['title', 'body']]);

// http://example.com/posts?columns%5B0%5D=title&columns%5B1%5D=body

echo urldecode($url);

// http://example.com/posts?columns[0]=title&columns[1]=body
```

<a name="accessing-the-current-url"></a>
### Acessando a URL Atual

Se nenhum caminho for fornecido à função auxiliar `url`, uma instância de `Illuminate\Routing\UrlGenerator` será retornada, permitindo que você acesse informações sobre a URL atual:

```php
// Get the current URL without the query string...
echo url()->current();

// Get the current URL including the query string...
echo url()->full();
```

Cada um desses métodos também pode ser acessado pela [facade](/docs/{{version}}/facades) `URL`:

```php
use Illuminate\Support\Facades\URL;

echo URL::current();
```

<a name="accessing-the-previous-url"></a>
#### Acessando a URL Anterior

Às vezes, é útil saber qual foi a URL anterior que o usuário estava visitando. Você pode acessar a URL anterior pelos métodos `previous` e `previousPath` do auxiliar `url`:

```php
// Get the full URL for the previous request...
echo url()->previous();

// Get the path for the previous request...
echo url()->previousPath();
```

Ou, pela [sessão](/docs/{{version}}/session), você pode acessar a URL anterior como uma instância [URI fluente](#fluent-uri-objects):

```php
use Illuminate\Http\Request;

Route::post('/users', function (Request $request) {
    $previousUri = $request->session()->previousUri();

    // ...
});
```

Também é possível recuperar, pela sessão, o nome da rota da URL visitada anteriormente:

```php
$previousRoute = $request->session()->previousRoute();
```

<a name="urls-for-named-routes"></a>
## URLs para Rotas Nomeadas

O auxiliar `route` pode ser usado para gerar URLs para [rotas nomeadas](/docs/{{version}}/routing#named-routes). As rotas nomeadas permitem gerar URLs sem estar acoplado à URL real definida na rota. Portanto, se a URL da rota mudar, nenhuma alteração precisará ser feita nas suas chamadas à função `route`. Por exemplo, imagine que sua aplicação contenha uma rota definida assim:

```php
Route::get('/post/{post}', function (Post $post) {
    // ...
})->name('post.show');
```

Para gerar uma URL para essa rota, você pode usar o auxiliar `route` assim:

```php
echo route('post.show', ['post' => 1]);

// http://example.com/post/1
```

Claro, o auxiliar `route` também pode ser usado para gerar URLs para rotas com vários parâmetros:

```php
Route::get('/post/{post}/comment/{comment}', function (Post $post, Comment $comment) {
    // ...
})->name('comment.show');

echo route('comment.show', ['post' => 1, 'comment' => 3]);

// http://example.com/post/1/comment/3
```

Quaisquer elementos adicionais do array que não correspondam aos parâmetros de definição da rota serão adicionados à query string da URL:

```php
echo route('post.show', ['post' => 1, 'search' => 'rocket']);

// http://example.com/post/1?search=rocket
```

<a name="eloquent-models"></a>
#### Modelos Eloquent

Você frequentemente gerará URLs usando a chave da rota (normalmente a chave primária) de [modelos Eloquent](/docs/{{version}}/eloquent). Por esse motivo, você pode passar modelos Eloquent como valores de parâmetros. A função auxiliar `route` extrairá automaticamente a chave da rota do modelo:

```php
echo route('post.show', ['post' => $post]);
```

<a name="signed-urls"></a>
### URLs Assinadas

O Laravel permite criar facilmente URLs "assinadas" para rotas nomeadas. Essas URLs têm um hash de "assinatura" anexado à query string, o que permite ao Laravel verificar se a URL não foi modificada desde sua criação. As URLs assinadas são especialmente úteis para rotas publicamente acessíveis que, ainda assim, precisam de uma camada de proteção contra manipulação de URL.

Por exemplo, você pode usar URLs assinadas para implementar um link público de "cancelar assinatura" enviado por e-mail aos seus clientes. Para criar uma URL assinada para uma rota nomeada, use o método `signedRoute` da facade `URL`:

```php
use Illuminate\Support\Facades\URL;

return URL::signedRoute('unsubscribe', ['user' => 1]);
```

Você pode excluir o domínio do hash da URL assinada fornecendo o argumento `absolute` ao método `signedRoute`:

```php
return URL::signedRoute('unsubscribe', ['user' => 1], absolute: false);
```

Se você quiser gerar uma URL assinada temporária para uma rota que expira após um período determinado, você pode usar o método `temporarySignedRoute`. Quando o Laravel valida uma URL assinada temporária de rota, ele garantirá que o timestamp de expiração codificado na URL assinada ainda não tenha passado:

```php
use Illuminate\Support\Facades\URL;

return URL::temporarySignedRoute(
    'unsubscribe', now()->plus(minutes: 30), ['user' => 1]
);
```

<a name="validating-signed-route-requests"></a>
#### Validando Requisições de Rotas Assinadas

Para verificar se uma requisição recebida tem uma assinatura válida, você deve chamar o método `hasValidSignature` na instância `Illuminate\Http\Request` recebida:

```php
use Illuminate\Http\Request;

Route::get('/unsubscribe/{user}', function (Request $request) {
    if (! $request->hasValidSignature()) {
        abort(401);
    }

    // ...
})->name('unsubscribe');
```

Às vezes, você pode precisar permitir que o frontend da sua aplicação anexe dados a uma URL assinada, como ao realizar a paginação no lado do cliente. Portanto, você pode especificar parâmetros de query string da requisição que devem ser ignorados ao validar uma URL assinada usando o método `hasValidSignatureWhileIgnoring`. Lembre-se: ignorar parâmetros permite que qualquer pessoa modifique esses parâmetros na requisição:

```php
if (! $request->hasValidSignatureWhileIgnoring(['page', 'order'])) {
    abort(401);
}
```

Em vez de validar URLs assinadas usando a instância da requisição recebida, você pode atribuir o [middleware](/docs/{{version}}/middleware) `signed` (`Illuminate\Routing\Middleware\ValidateSignature`) à rota. Se a requisição recebida não tiver uma assinatura válida, o middleware retornará automaticamente uma resposta HTTP `403`:

```php
Route::post('/unsubscribe/{user}', function (Request $request) {
    // ...
})->name('unsubscribe')->middleware('signed');
```

Se suas URLs assinadas não incluírem o domínio no hash da URL, você deve fornecer o argumento `relative` ao middleware:

```php
Route::post('/unsubscribe/{user}', function (Request $request) {
    // ...
})->name('unsubscribe')->middleware('signed:relative');
```

> [!WARNING]
> Uma assinatura cobre apenas o caminho da URL e a query string. Qualquer outra entrada da requisição, como um corpo de requisição de formulário ou JSON, não é assinada e pode ser livremente modificada pelo usuário. Como o Laravel mescla essas fontes de entrada e dá precedência ao corpo da requisição sobre a query string, recuperar a entrada com qualquer método diferente de `query`, como `input`, `all` ou uma propriedade dinâmica da requisição, pode retornar valores não assinados que substituirão os valores da sua query string assinada. Portanto, você deve sempre recuperar valores assinados usando o método `query`, como `$request->query('email')`. Isso inclui requisições `GET`, pois uma requisição `GET` especialmente elaborada ainda pode conter um corpo de requisição JSON.

<a name="responding-to-invalid-signed-routes"></a>
#### Respondendo a Rotas Assinadas Inválidas

Quando alguém visita uma URL assinada que expirou, receberá uma página de erro genérica para o código de status HTTP `403`. No entanto, você pode personalizar esse comportamento definindo uma closure "render" personalizada para a exceção `InvalidSignatureException` no arquivo `bootstrap/app.php` da sua aplicação:

```php
use Illuminate\Routing\Exceptions\InvalidSignatureException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (InvalidSignatureException $e) {
        return response()->view('errors.link-expired', status: 403);
    });
})
```

<a name="urls-for-controller-actions"></a>
## URLs para Ações do Controlador

A função `action` gera uma URL para a ação de controlador informada:

```php
use App\Http\Controllers\HomeController;

$url = action([HomeController::class, 'index']);
```

Se o método do controlador aceitar parâmetros de rota, você pode passar um array associativo de parâmetros de rota como segundo argumento da função:

```php
$url = action([UserController::class, 'profile'], ['id' => 1]);
```

<a name="fluent-uri-objects"></a>
## Objetos URI Fluentes

A classe `Uri` do Laravel oferece uma interface conveniente e fluente para criar e manipular URIs por meio de objetos. Essa classe encapsula a funcionalidade fornecida pelo pacote League URI subjacente e se integra perfeitamente ao sistema de roteamento do Laravel.

Você pode criar uma instância de `Uri` facilmente usando métodos estáticos:

```php
use App\Http\Controllers\UserController;
use App\Http\Controllers\InvokableController;
use Illuminate\Support\Uri;

// Generate a URI instance from the given string...
$uri = Uri::of('https://example.com/path');

// Generate URI instances to paths, named routes, or controller actions...
$uri = Uri::to('/dashboard');
$uri = Uri::route('users.show', ['user' => 1]);
$uri = Uri::signedRoute('users.show', ['user' => 1]);
$uri = Uri::temporarySignedRoute('user.index', now()->plus(minutes: 5));
$uri = Uri::action([UserController::class, 'index']);
$uri = Uri::action(InvokableController::class);

// Generate a URI instance from the current request URL...
$uri = $request->uri();

// Generate a URI instance from the previous request URL...
$uri = $request->session()->previousUri();
```

Depois de ter uma instância de URI, você pode modificá-la de forma fluente:

```php
$uri = Uri::of('https://example.com')
    ->withScheme('http')
    ->withHost('test.com')
    ->withPort(8000)
    ->withPath('/users')
    ->withQuery(['page' => 2])
    ->withFragment('section-1');
```

Para mais informações sobre como trabalhar com objetos URI fluentes, consulte a [documentação de URI](/docs/{{version}}/helpers#uri).

<a name="default-values"></a>
## Valores Padrão

Para algumas aplicações, você pode desejar especificar valores padrão para toda a requisição para determinados parâmetros de URL. Por exemplo, imagine que muitas das suas rotas definam um parâmetro `{locale}`:

```php
Route::get('/{locale}/posts', function () {
    // ...
})->name('post.index');
```

É trabalhoso passar o `locale` toda vez que você chama a função auxiliar `route`. Portanto, você pode usar o método `URL::defaults` para definir um valor padrão para esse parâmetro que será sempre aplicado durante a requisição atual. Você pode querer chamar esse método a partir de um [middleware de rota](/docs/{{version}}/middleware#assigning-middleware-to-routes) para ter acesso à requisição atual:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\URL;
use Symfony\Component\HttpFoundation\Response;

class SetDefaultLocaleForUrls
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        URL::defaults(['locale' => $request->user()->locale]);

        return $next($request);
    }
}
```

Depois que o valor padrão do parâmetro `locale` for definido, você não precisará mais passar seu valor ao gerar URLs pelo auxiliar `route`.

<a name="url-defaults-middleware-priority"></a>
#### Valores Padrão de URL e Prioridade do Middleware

Definir valores padrão de URL pode interferir no tratamento de bindings implícitos de modelo pelo Laravel. Portanto, você deve [priorizar seu middleware](/docs/{{version}}/middleware#sorting-middleware) que define valores padrão de URL, para que ele seja executado antes do próprio middleware `SubstituteBindings` do Laravel. Você pode fazer isso usando o método `priority` do middleware no arquivo `bootstrap/app.php` da sua aplicação:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->prependToPriorityList(
        before: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        prepend: \App\Http\Middleware\SetDefaultLocaleForUrls::class,
    );
})
```
