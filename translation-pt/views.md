# Views

- [Introdução](#introduction)
    - [Escrevendo Views em React / Svelte / Vue](#writing-views-in-react-svelte-or-vue)
- [Criando e Renderizando Views](#creating-and-rendering-views)
    - [Diretórios de Views Aninhados](#nested-view-directories)
    - [Criando a Primeira View Disponível](#creating-the-first-available-view)
    - [Determinando se uma View Existe](#determining-if-a-view-exists)
- [Passando Dados para Views](#passing-data-to-views)
    - [Compartilhando Dados com Todas as Views](#sharing-data-with-all-views)
- [View Composers](#view-composers)
    - [View Creators](#view-creators)
- [Otimizando Views](#optimizing-views)

<a name="introduction"></a>
## Introdução

Claro que não é prático retornar strings de documentos HTML inteiros diretamente das suas rotas e controladores. Felizmente, as views fornecem uma maneira conveniente de colocar todo o nosso HTML em arquivos separados.

As views separam a lógica do seu controlador / da sua aplicação da lógica de apresentação e são armazenadas no diretório `resources/views`. Ao usar o Laravel, os templates de view geralmente são escritos usando a [linguagem de templates Blade](/docs/{{version}}/blade). Uma view simples pode ser algo assim:

```blade
<!-- View stored in resources/views/greeting.blade.php -->

<html>
    <body>
        <h1>Hello, {{ $name }}</h1>
    </body>
</html>
```

Como essa view é armazenada em `resources/views/greeting.blade.php`, podemos retorná-la usando a função auxiliar global `view` da seguinte forma:

```php
Route::get('/', function () {
    return view('greeting', ['name' => 'James']);
});
```

> [!NOTE]
> Buscando mais informações sobre como escrever templates Blade? Confira a [documentação completa do Blade](/docs/{{version}}/blade) para começar.

<a name="writing-views-in-react-svelte-or-vue"></a>
### Escrevendo Views em React / Svelte / Vue

Em vez de escrever seus templates de frontend em PHP via Blade, muitos desenvolvedores passaram a preferir escrever seus templates usando React, Svelte ou Vue. O Laravel torna isso indolor graças ao [Inertia](https://inertiajs.com/), uma biblioteca que facilita conectar seu frontend em React / Svelte / Vue ao seu backend em Laravel sem as complexidades típicas de construir uma SPA.

Nossos [kits iniciais de aplicações React, Svelte e Vue](/docs/{{version}}/starter-kits) oferecem um excelente ponto de partida para sua próxima aplicação Laravel com Inertia.

<a name="creating-and-rendering-views"></a>
## Criando e Renderizando Views

Você pode criar uma view colocando um arquivo com a extensão `.blade.php` no diretório `resources/views` da sua aplicação ou usando o comando Artisan `make:view`:

```shell
php artisan make:view greeting
```

A extensão `.blade.php` informa ao framework que o arquivo contém um [template Blade](/docs/{{version}}/blade). Os templates Blade contêm HTML, bem como diretivas Blade que permitem exibir facilmente valores, criar instruções "if", iterar sobre dados e muito mais.

Depois de criar uma view, você pode retorná-la de uma das rotas ou controladores da sua aplicação usando a função auxiliar global `view`:

```php
Route::get('/', function () {
    return view('greeting', ['name' => 'James']);
});
```

As views também podem ser retornadas usando a facade `View`:

```php
use Illuminate\Support\Facades\View;

return View::make('greeting', ['name' => 'James']);
```

Como você pode ver, o primeiro argumento passado à função auxiliar `view` corresponde ao nome do arquivo da view no diretório `resources/views`. O segundo argumento é um array de dados que deve ser disponibilizado para a view. Neste caso, estamos passando a variável `name`, que é exibida na view usando a [sintaxe Blade](/docs/{{version}}/blade).

<a name="nested-view-directories"></a>
### Diretórios de Views Aninhados

As views também podem ser aninhadas em subdiretórios do diretório `resources/views`. A notação com "ponto" pode ser usada para referenciar views aninhadas. Por exemplo, se sua view estiver armazenada em `resources/views/admin/profile.blade.php`, você pode retorná-la de uma das rotas / controladores da sua aplicação da seguinte forma:

```php
return view('admin.profile', $data);
```

> [!WARNING]
> Os nomes dos diretórios de views não devem conter o caractere `.`.

<a name="creating-the-first-available-view"></a>
### Criando a Primeira View Disponível

Usando o método `first` da facade `View`, você pode criar a primeira view que existe em um determinado array de views. Isso pode ser útil se sua aplicação ou pacote permitir que as views sejam personalizadas ou sobrescritas:

```php
use Illuminate\Support\Facades\View;

return View::first(['custom.admin', 'admin'], $data);
```

<a name="determining-if-a-view-exists"></a>
### Determinando se uma View Existe

Se você precisar determinar se uma view existe, pode usar a facade `View`. O método `exists` retornará `true` se a view existir:

```php
use Illuminate\Support\Facades\View;

if (View::exists('admin.profile')) {
    // ...
}
```

<a name="passing-data-to-views"></a>
## Passando Dados para Views

Como você viu nos exemplos anteriores, você pode passar um array de dados para as views para disponibilizar esses dados à view:

```php
return view('greetings', ['name' => 'Victoria']);
```

Ao passar informações dessa maneira, os dados devem ser um array com pares chave / valor. Depois de fornecer os dados a uma view, você pode acessar cada valor dentro da sua view usando as chaves dos dados, como `<?php echo $name; ?>`.

Como alternativa a passar um array completo de dados para a função auxiliar `view`, você pode usar o método `with` para adicionar dados individuais à view. O método `with` retorna uma instância do objeto da view para que você possa continuar encadeando métodos antes de retornar a view:

```php
return view('greeting')
    ->with('name', 'Victoria')
    ->with('occupation', 'Astronaut');
```

<a name="sharing-data-with-all-views"></a>
### Compartilhando Dados com Todas as Views

Ocasionalmente, você pode precisar compartilhar dados com todas as views renderizadas pela sua aplicação. Você pode fazer isso usando o método `share` da facade `View`. Normalmente, você deve colocar as chamadas ao método `share` dentro do método `boot` de um service provider. Você pode adicioná-las à classe `App\Providers\AppServiceProvider` ou gerar um service provider separado para abrigá-las:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\View;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Registrar quaisquer serviços da aplicação
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        View::share('key', 'value');
    }
}
```

<a name="view-composers"></a>
## View Composers

View composers são callbacks ou métodos de classe chamados quando uma view é renderizada. Se você tiver dados que deseja vincular a uma view sempre que ela for renderizada, um view composer pode ajudar a organizar essa lógica em um único local. Os view composers podem ser particularmente úteis se a mesma view for retornada por várias rotas ou controladores da sua aplicação e sempre precisar de um dado específico.

Normalmente, os view composers serão registrados em um dos [service providers](/docs/{{version}}/providers) da sua aplicação. Neste exemplo, presumiremos que a classe `App\Providers\AppServiceProvider` abrigará essa lógica.

Usaremos o método `composer` da facade `View` para registrar o view composer. O Laravel não inclui um diretório padrão para view composers baseados em classe, então você pode organizá-los como desejar. Por exemplo, você poderia criar um diretório `app/View/Composers` para abrigar todos os view composers da sua aplicação:

```php
<?php

namespace App\Providers;

use App\View\Composers\ProfileComposer;
use Illuminate\Support\Facades;
use Illuminate\Support\ServiceProvider;
use Illuminate\View\View;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Registrar quaisquer serviços da aplicação
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        // Usando compositores baseados em classes
        Facades\View::composer('profile', ProfileComposer::class);

        // Using closure-based composers...
        Facades\View::composer('welcome', function (View $view) {
            // ...
        });

        Facades\View::composer('dashboard', function (View $view) {
            // ...
        });
    }
}
```

Agora que registramos o composer, o método `compose` da classe `App\View\Composers\ProfileComposer` será executado sempre que a view `profile` estiver sendo renderizada. Vejamos um exemplo da classe composer:

```php
<?php

namespace App\View\Composers;

use App\Repositories\UserRepository;
use Illuminate\View\View;

class ProfileComposer
{
    /**
     * Create a new profile composer.
     */
    public function __construct(
        protected UserRepository $users,
    ) {}

    /**
     * Vincular dados à view
     */
    public function compose(View $view): void
    {
        $view->with('count', $this->users->count());
    }
}
```

Como você pode ver, todos os view composers são resolvidos via [service container](/docs/{{version}}/container), então você pode declarar o type-hint de quaisquer dependências de que precise dentro do construtor de um composer.

<a name="attaching-a-composer-to-multiple-views"></a>
#### Anexando um Composer a Várias Views

Você pode anexar um view composer a várias views de uma só vez passando um array de views como primeiro argumento do método `composer`:

```php
use App\Views\Composers\MultiComposer;
use Illuminate\Support\Facades\View;

View::composer(
    ['profile', 'dashboard'],
    MultiComposer::class
);
```

O método `composer` também aceita o caractere `*` como curinga, permitindo anexar um composer a todas as views:

```php
use Illuminate\Support\Facades;
use Illuminate\View\View;

Facades\View::composer('*', function (View $view) {
    // ...
});
```

<a name="view-creators"></a>
### View Creators

Os "creators" de view são muito semelhantes aos view composers; no entanto, eles são executados imediatamente após a view ser instanciada, em vez de esperar até que a view esteja prestes a ser renderizada. Para registrar um view creator, use o método `creator`:

```php
use App\View\Creators\ProfileCreator;
use Illuminate\Support\Facades\View;

View::creator('profile', ProfileCreator::class);
```

<a name="optimizing-views"></a>
## Otimizando Views

Por padrão, as views com templates Blade são compiladas sob demanda. Quando uma requisição é executada e renderiza uma view, o Laravel determinará se uma versão compilada da view existe. Se o arquivo existir, o Laravel determinará então se a view não compilada foi modificada mais recentemente do que a view compilada. Se a view compilada não existir, ou se a view não compilada tiver sido modificada, o Laravel recompilará a view.

Compilar views durante a requisição pode ter um pequeno impacto negativo no desempenho, então o Laravel fornece o comando Artisan `view:cache` para pré-compilar todas as views utilizadas pela sua aplicação. Para um desempenho maior, você pode executar este comando como parte do seu processo de implantação:

```shell
php artisan view:cache
```

Você pode usar o comando `view:clear` para limpar o cache da view:

```shell
php artisan view:clear
```
