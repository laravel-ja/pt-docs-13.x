# Laravel Folio

- [Introdução](#introduction)
- [Instalação](#installation)
    - [Caminhos de Página / URIs](#page-paths-uris)
    - [Roteamento de Subdomínio](#subdomain-routing)
- [Criando Rotas](#creating-routes)
    - [Rotas Aninhadas](#nested-routes)
    - [Rotas de Índice](#index-routes)
- [Parâmetros de Rota](#route-parameters)
- [Binding de Modelos de Rota](#route-model-binding)
    - [Modelos Excluídos Temporariamente (Soft Deleted)](#soft-deleted-models)
- [Hooks de Renderização](#render-hooks)
- [Rotas Nomeadas](#named-routes)
- [Middleware](#middleware)
- [Cache de Rotas](#route-caching)

<a name="introduction"></a>
## Introdução

[Laravel Folio](https://github.com/laravel/folio) é um roteador poderoso baseado em páginas, projetado para simplificar o roteamento em aplicações Laravel. Com o Laravel Folio, gerar uma rota se torna tão fácil quanto criar um template Blade dentro do diretório `resources/views/pages` da sua aplicação.

Por exemplo, para criar uma página acessível na URL `/greeting`, basta criar um arquivo `greeting.blade.php` no diretório `resources/views/pages` da sua aplicação:

```blade
<div>
    Hello World
</div>
```

<a name="installation"></a>
## Instalação

Para começar, instale o Folio no seu projeto usando o gerenciador de pacotes Composer:

```shell
composer require laravel/folio
```

Depois de instalar o Folio, você pode executar o comando Artisan `folio:install`, que instalará o service provider do Folio na sua aplicação. Esse service provider registra o diretório onde o Folio procurará rotas / páginas:

```shell
php artisan folio:install
```

<a name="page-paths-uris"></a>
### Caminhos de Página / URIs

Por padrão, o Folio serve páginas a partir do diretório `resources/views/pages` da sua aplicação, mas você pode personalizar esses diretórios no método `boot` do service provider do Folio.

Por exemplo, às vezes pode ser conveniente especificar vários caminhos do Folio na mesma aplicação Laravel. Talvez você deseje ter um diretório separado de páginas do Folio para a área "admin" da sua aplicação, usando outro diretório para o restante das páginas da sua aplicação.

Você pode fazer isso usando os métodos `Folio::path` e `Folio::uri`. O método `path` registra um diretório que o Folio verificará em busca de páginas ao rotear requisições HTTP recebidas, enquanto o método `uri` especifica a "URI base" desse diretório de páginas:

```php
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages/guest'))->uri('/');

Folio::path(resource_path('views/pages/admin'))
    ->uri('/admin')
    ->middleware([
        '*' => [
            'auth',
            'verified',

            // ...
        ],
    ]);
```

<a name="subdomain-routing"></a>
### Roteamento de Subdomínio

Você também pode rotear para páginas com base no subdomínio da requisição recebida. Por exemplo, talvez você deseje rotear requisições de `admin.example.com` para um diretório de páginas diferente do restante das suas páginas do Folio. Você pode fazer isso invocando o método `domain` depois de invocar o método `Folio::path`:

```php
use Laravel\Folio\Folio;

Folio::domain('admin.example.com')
    ->path(resource_path('views/pages/admin'));
```

O método `domain` também permite capturar partes do domínio ou do subdomínio como parâmetros. Esses parâmetros serão injetados no template da sua página:

```php
use Laravel\Folio\Folio;

Folio::domain('{account}.example.com')
    ->path(resource_path('views/pages/admin'));
```

<a name="creating-routes"></a>
## Criando Rotas

Você pode criar uma rota do Folio colocando um template Blade em qualquer um dos diretórios montados pelo Folio. Por padrão, o Folio monta o diretório `resources/views/pages`, mas você pode personalizar esses diretórios no método `boot` do service provider do Folio.

Depois que um template Blade for colocado em um diretório montado pelo Folio, você poderá acessá-lo imediatamente pelo navegador. Por exemplo, uma página colocada em `pages/schedule.blade.php` poderá ser acessada no navegador em `http://example.com/schedule`.

Para ver rapidamente uma lista de todas as suas páginas / rotas do Folio, você pode invocar o comando Artisan `folio:list`:

```shell
php artisan folio:list
```

<a name="nested-routes"></a>
### Rotas Aninhadas

Você pode criar uma rota aninhada criando um ou mais diretórios dentro de um dos diretórios do Folio. Por exemplo, para criar uma página acessível via `/user/profile`, crie um template `profile.blade.php` dentro do diretório `pages/user`:

```shell
php artisan folio:page user/profile

# pages/user/profile.blade.php → /user/profile
```

<a name="index-routes"></a>
### Rotas de Índice

Às vezes, você pode desejar tornar uma determinada página o "index" de um diretório. Ao colocar um template `index.blade.php` dentro de um diretório do Folio, qualquer requisição à raiz desse diretório será roteada para essa página:

```shell
php artisan folio:page index
# pages/index.blade.php → /

php artisan folio:page users/index
# pages/users/index.blade.php → /users
```

<a name="route-parameters"></a>
## Parâmetros de Rota

Frequentemente, você precisará que segmentos da URL da requisição recebida sejam injetados na sua página para poder interagir com eles. Por exemplo, talvez você precise acessar o "ID" do usuário cujo perfil está sendo exibido. Para fazer isso, você pode encapsular um segmento do nome de arquivo da página entre colchetes:

```shell
php artisan folio:page "users/[id]"

# pages/users/[id].blade.php → /users/1
```

Os segmentos capturados podem ser acessados como variáveis dentro do seu template Blade:

```html
<div>
    User {{ $id }}
</div>
```

Para capturar vários segmentos, você pode prefixar o segmento encapsulado com três pontos `...`:

```shell
php artisan folio:page "users/[...ids]"

# pages/users/[...ids].blade.php → /users/1/2/3
```

Ao capturar vários segmentos, os segmentos capturados serão injetados na página como um array:

```html
<ul>
    @foreach ($ids as $id)
        <li>User {{ $id }}</li>
    @endforeach
</ul>
```

<a name="route-model-binding"></a>
## Binding de Modelos de Rota

Se um segmento curinga do nome de arquivo do template da sua página corresponder a um dos modelos Eloquent da sua aplicação, o Folio aproveitará automaticamente os recursos de binding de modelos de rota do Laravel e tentará injetar a instância do modelo resolvida na sua página:

```shell
php artisan folio:page "users/[User]"

# pages/users/[User].blade.php → /users/1
```

Os modelos capturados podem ser acessados como variáveis dentro do seu template Blade. O nome da variável do modelo será convertido para "camel case":

```html
<div>
    User {{ $user->id }}
</div>
```

#### Personalizando a Chave

Às vezes, você pode desejar resolver modelos Eloquent vinculados usando uma coluna diferente de `id`. Para fazer isso, você pode especificar a coluna no nome de arquivo da página. Por exemplo, uma página com o nome de arquivo `[Post:slug].blade.php` tentará resolver o modelo vinculado pela coluna `slug` em vez da coluna `id`.

No Windows, você deve usar `-` para separar o nome do modelo da chave: `[Post-slug].blade.php`.

#### Localização do Modelo

Por padrão, o Folio procurará seu modelo dentro do diretório `app/Models` da sua aplicação. No entanto, se necessário, você pode especificar o nome de classe totalmente qualificado do modelo no nome de arquivo do seu template:

```shell
php artisan folio:page "users/[.App.Models.User]"

# pages/users/[.App.Models.User].blade.php → /users/1
```

<a name="soft-deleted-models"></a>
### Modelos Excluídos Temporariamente (Soft Deleted)

Por padrão, modelos que foram excluídos temporariamente não são recuperados ao resolver bindings implícitos de modelo. No entanto, se desejar, você pode instruir o Folio a recuperar modelos excluídos temporariamente invocando a função `withTrashed` dentro do template da página:

```php
<?php

use function Laravel\Folio\{withTrashed};

withTrashed();

?>

<div>
    User {{ $user->id }}
</div>
```

<a name="render-hooks"></a>
## Hooks de Renderização

Por padrão, o Folio retornará o conteúdo do template Blade da página como a resposta à requisição recebida. No entanto, você pode personalizar a resposta invocando a função `render` dentro do template da página.

A função `render` aceita uma closure que receberá a instância de `View` sendo renderizada pelo Folio, permitindo que você adicione dados adicionais à view ou personalize toda a resposta. Além de receber a instância de `View`, quaisquer parâmetros de rota ou bindings de modelo adicionais também serão fornecidos à closure de `render`:

```php
<?php

use App\Models\Post;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\View;

use function Laravel\Folio\render;

render(function (View $view, Post $post) {
    if (! Auth::user()->can('view', $post)) {
        return response('Unauthorized', 403);
    }

    return $view->with('photos', $post->author->photos);
}); ?>

<div>
    {{ $post->content }}
</div>

<div>
    This author has also taken {{ count($photos) }} photos.
</div>
```

<a name="named-routes"></a>
## Rotas Nomeadas

Você pode especificar um nome para a rota de uma determinada página usando a função `name`:

```php
<?php

use function Laravel\Folio\name;

name('users.index');
```

Assim como as rotas nomeadas do Laravel, você pode usar a função `route` para gerar URLs para páginas do Folio às quais foi atribuído um nome:

```blade
<a href="{{ route('users.index') }}">
    All Users
</a>
```

Se a página tiver parâmetros, basta passar seus valores para a função `route`:

```php
route('users.show', ['user' => $user]);
```

<a name="middleware"></a>
## Middleware

Você pode aplicar middleware a uma página específica invocando a função `middleware` dentro do template da página:

```php
<?php

use function Laravel\Folio\{middleware};

middleware(['auth', 'verified']);

?>

<div>
    Dashboard
</div>
```

Ou, para atribuir middleware a um grupo de páginas, você pode encadear o método `middleware` depois de invocar o método `Folio::path`.

Para especificar quais páginas devem receber o middleware, o array de middleware pode ser indexado usando os padrões de URL correspondentes das páginas às quais ele deve ser aplicado. O caractere `*` pode ser usado como caractere curinga:

```php
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages'))->middleware([
    'admin/*' => [
        'auth',
        'verified',

        // ...
    ],
]);
```

Você pode incluir closures no array de middleware para definir um middleware inline e anônimo:

```php
use Closure;
use Illuminate\Http\Request;
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages'))->middleware([
    'admin/*' => [
        'auth',
        'verified',

        function (Request $request, Closure $next) {
            // ...

            return $next($request);
        },
    ],
]);
```

<a name="route-caching"></a>
## Cache de Rotas

Ao usar o Folio, você deve sempre aproveitar os [recursos de cache de rotas do Laravel](/docs/{{version}}/routing#route-caching). O Folio escuta o comando Artisan `route:cache` para garantir que as definições de páginas do Folio e os nomes de rotas sejam devidamente armazenados em cache para o máximo desempenho.
