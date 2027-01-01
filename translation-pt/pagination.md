# Banco de Dados: Paginação

- [Introdução](#introduction)
- [Uso Básico](#basic-usage)
    - [Paginando Resultados do Query Builder](#paginating-query-builder-results)
    - [Paginando Resultados do Eloquent](#paginating-eloquent-results)
    - [Paginação por Cursor](#cursor-pagination)
    - [Criando um Paginador Manualmente](#manually-creating-a-paginator)
    - [Personalizando URLs de Paginação](#customizing-pagination-urls)
- [Exibindo Resultados da Paginação](#displaying-pagination-results)
    - [Ajustando a Janela de Links de Paginação](#adjusting-the-pagination-link-window)
    - [Convertendo Resultados para JSON](#converting-results-to-json)
- [Personalizando a View de Paginação](#customizing-the-pagination-view)
    - [Usando o Bootstrap](#using-bootstrap)
- [Métodos de Instância do Paginator e do LengthAwarePaginator](#paginator-instance-methods)
- [Métodos de Instância do Cursor Paginator](#cursor-paginator-instance-methods)

<a name="introduction"></a>
## Introdução

Em outros frameworks, a paginação pode ser muito dolorosa. Esperamos que a abordagem do Laravel para paginação seja um sopro de ar fresco. O paginador do Laravel é integrado ao [construtor de consultas](/docs/{{version}}/queries) e ao [Eloquent ORM](/docs/{{version}}/eloquent) e oferece paginação de registros do banco de dados conveniente e fácil de usar, sem nenhuma configuração.

Por padrão, o HTML gerado pelo paginador é compatível com o [framework Tailwind CSS](https://tailwindcss.com/); no entanto, o suporte à paginação do Bootstrap também está disponível.

<a name="tailwind"></a>
#### Tailwind

Se você estiver usando as views de paginação padrão do Tailwind do Laravel com o Tailwind 4.x, o arquivo `resources/css/app.css` da sua aplicação já estará configurado corretamente com `@source` para as views de paginação do Laravel:

```css
@import 'tailwindcss';

@source '../../vendor/laravel/framework/src/Illuminate/Pagination/resources/views/*.blade.php';
```

<a name="basic-usage"></a>
## Uso Básico

<a name="paginating-query-builder-results"></a>
### Paginando Resultados do Query Builder

Há várias maneiras de paginar itens. A mais simples é usar o método `paginate` no [construtor de consultas](/docs/{{version}}/queries) ou em uma [query do Eloquent](/docs/{{version}}/eloquent). O método `paginate` cuida automaticamente de definir o "limit" e o "offset" da query com base na página atual que o usuário está visualizando. Por padrão, a página atual é detectada pelo valor do argumento `page` da query string na requisição HTTP. Esse valor é detectado automaticamente pelo Laravel e também é inserido automaticamente nos links gerados pelo paginador.

Neste exemplo, o único argumento passado ao método `paginate` é o número de itens que você gostaria de exibir "por página". Neste caso, vamos especificar que gostaríamos de exibir `15` itens por página:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Mostre todos os usuários da aplicação
     */
    public function index(): View
    {
        return view('user.index', [
            'users' => DB::table('users')->paginate(15)
        ]);
    }
}
```

<a name="simple-pagination"></a>
#### Paginação Simples

O método `paginate` conta o número total de registros correspondentes à query antes de recuperar os registros do banco de dados. Isso é feito para que o paginador saiba quantas páginas de registros existem no total. No entanto, se você não planeja mostrar o número total de páginas na interface da sua aplicação, a query de contagem de registros é desnecessária.

Portanto, se você só precisa exibir links simples de "Próximo" e "Anterior" na interface da sua aplicação, você pode usar o método `simplePaginate` para executar uma única query eficiente:

```php
$users = DB::table('users')->simplePaginate(15);
```

<a name="paginating-eloquent-results"></a>
### Paginando Resultados do Eloquent

Você também pode paginar consultas do [Eloquent](/docs/{{version}}/eloquent). Neste exemplo, vamos paginar o modelo `App\Models\User` e indicar que planejamos exibir 15 registros por página. Como você pode ver, a sintaxe é quase idêntica à de paginar resultados do construtor de consultas:

```php
use App\Models\User;

$users = User::paginate(15);
```

É claro que você pode chamar o método `paginate` depois de definir outras restrições na query, como cláusulas `where`:

```php
$users = User::where('votes', '>', 100)->paginate(15);
```

Você também pode usar o método `simplePaginate` ao paginar modelos Eloquent:

```php
$users = User::where('votes', '>', 100)->simplePaginate(15);
```

Da mesma forma, você pode usar o método `cursorPaginate` para paginar modelos Eloquent por cursor:

```php
$users = User::where('votes', '>', 100)->cursorPaginate(15);
```

<a name="multiple-paginator-instances-per-page"></a>
#### Várias Instâncias de Paginador por Página

Às vezes, você pode precisar renderizar dois paginadores separados em uma única tela renderizada pela sua aplicação. No entanto, se ambas as instâncias do paginador usarem o parâmetro `page` da query string para armazenar a página atual, os dois paginadores entrarão em conflito. Para resolver esse conflito, você pode passar o nome do parâmetro da query string que deseja usar para armazenar a página atual do paginador por meio do terceiro argumento fornecido aos métodos `paginate`, `simplePaginate` e `cursorPaginate`:

```php
use App\Models\User;

$users = User::where('votes', '>', 100)->paginate(
    $perPage = 15, $columns = ['*'], $pageName = 'users'
);
```

<a name="cursor-pagination"></a>
### Paginação por Cursor

Enquanto `paginate` e `simplePaginate` criam queries usando a cláusula SQL "offset", a paginação por cursor funciona construindo cláusulas "where" que comparam os valores das colunas ordenadas contidas na query, proporcionando o melhor desempenho de banco de dados entre todos os métodos de paginação do Laravel. Esse método de paginação é especialmente adequado para grandes conjuntos de dados e interfaces de usuário com rolagem "infinita".

Diferentemente da paginação baseada em offset, que inclui um número de página na query string das URLs geradas pelo paginador, a paginação baseada em cursor coloca uma string "cursor" na query string. O cursor é uma string codificada que contém o local a partir do qual a próxima query paginada deve começar e a direção da paginação:

```text
http://localhost/users?cursor=eyJpZCI6MTUsIl9wb2ludHNUb05leHRJdGVtcyI6dHJ1ZX0
```

Você pode criar uma instância de paginador baseada em cursor por meio do método `cursorPaginate` oferecido pelo construtor de consultas. Esse método retorna uma instância de `Illuminate\Pagination\CursorPaginator`:

```php
$users = DB::table('users')->orderBy('id')->cursorPaginate(15);
```

Depois de recuperar uma instância do paginador por cursor, você pode [exibir os resultados da paginação](#displaying-pagination-results) como normalmente faria ao usar os métodos `paginate` e `simplePaginate`. Para obter mais informações sobre os métodos de instância oferecidos pelo paginador por cursor, consulte a [documentação dos métodos de instância do paginador por cursor](#cursor-paginator-instance-methods).

> [!WARNING]
> Sua query precisa conter uma cláusula "order by" para poder aproveitar a paginação por cursor. Além disso, as colunas pelas quais a query é ordenada precisam pertencer à tabela que você está paginando.

<a name="cursor-vs-offset-pagination"></a>
#### Paginação por Cursor vs. Offset

Para ilustrar as diferenças entre a paginação por offset e a paginação por cursor, vamos examinar algumas consultas SQL de exemplo. Ambas as consultas a seguir exibirão a "segunda página" de resultados de uma tabela `users` ordenada por `id`:

```sql
# Offset Pagination...
select * from users order by id asc limit 15 offset 15;

# Cursor Pagination...
select * from users where id > 15 order by id asc limit 15;
```

A query de paginação por cursor oferece as seguintes vantagens em relação à paginação por offset:

- Para grandes conjuntos de dados, a paginação por cursor oferecerá melhor desempenho se as colunas "order by" forem indexadas. Isso ocorre porque a cláusula "offset" percorre todos os dados correspondentes anteriores.
- Para conjuntos de dados com escritas frequentes, a paginação por offset pode pular registros ou mostrar duplicatas se os resultados tiverem sido adicionados ou excluídos recentemente da página que um usuário está visualizando atualmente.

No entanto, a paginação por cursor tem as seguintes limitações:

- Como `simplePaginate`, a paginação por cursor só pode ser usada para exibir links de "Próximo" e "Anterior" e não oferece suporte à geração de links com números de página.
- Ela exige que a ordenação seja baseada em pelo menos uma coluna única ou em uma combinação de colunas únicas. Colunas com valores `null` não são suportadas.
- Expressões de query em cláusulas "order by" são suportadas apenas se tiverem um alias e também forem adicionadas à cláusula "select".
- Expressões de query com parâmetros não são suportadas.

<a name="manually-creating-a-paginator"></a>
### Criando um Paginador Manualmente

Às vezes, você pode querer criar uma instância de paginação manualmente, passando a ela um array de itens que você já tem em memória. Você pode fazer isso criando uma instância de `Illuminate\Pagination\Paginator`, `Illuminate\Pagination\LengthAwarePaginator` ou `Illuminate\Pagination\CursorPaginator`, dependendo das suas necessidades.

As classes `Paginator` e `CursorPaginator` não precisam saber o número total de itens no conjunto de resultados; no entanto, por causa disso, essas classes não possuem métodos para recuperar o índice da última página. O `LengthAwarePaginator` aceita quase os mesmos argumentos que o `Paginator`; no entanto, ele exige uma contagem do número total de itens no conjunto de resultados.

Em outras palavras, o `Paginator` corresponde ao método `simplePaginate` do construtor de consultas, o `CursorPaginator` corresponde ao método `cursorPaginate` e o `LengthAwarePaginator` corresponde ao método `paginate`.

> [!WARNING]
> Ao criar manualmente uma instância de paginador, você deve "fatiar" manualmente o array de resultados que passa para o paginador. Se você não tiver certeza de como fazer isso, confira a função PHP [array_slice](https://secure.php.net/manual/en/function.array-slice.php).

<a name="customizing-pagination-urls"></a>
### Personalizando URLs de Paginação

Por padrão, os links gerados pelo paginador corresponderão à URI da requisição atual. No entanto, o método `withPath` do paginador permite personalizar a URI usada pelo paginador ao gerar links. Por exemplo, se você quiser que o paginador gere links como `http://example.com/admin/users?page=N`, você deve passar `/admin/users` para o método `withPath`:

```php
use App\Models\User;

Route::get('/users', function () {
    $users = User::paginate(15);

    $users->withPath('/admin/users');

    // ...
});
```

<a name="appending-query-string-values"></a>
#### Acrescentando Valores à Query String

Você pode acrescentar à query string dos links de paginação usando o método `appends`. Por exemplo, para acrescentar `sort=votes` a cada link de paginação, você deve fazer a seguinte chamada a `appends`:

```php
use App\Models\User;

Route::get('/users', function () {
    $users = User::paginate(15);

    $users->appends(['sort' => 'votes']);

    // ...
});
```

Você pode usar o método `withQueryString` se quiser acrescentar todos os valores da query string da requisição atual aos links de paginação:

```php
$users = User::paginate(15)->withQueryString();
```

<a name="appending-hash-fragments"></a>
#### Acrescentando Fragmentos Hash

Se você precisar acrescentar um "fragmento hash" às URLs geradas pelo paginador, você pode usar o método `fragment`. Por exemplo, para acrescentar `#users` ao final de cada link de paginação, você deve invocar o método `fragment` da seguinte maneira:

```php
$users = User::paginate(15)->fragment('users');
```

<a name="displaying-pagination-results"></a>
## Exibindo Resultados da Paginação

Ao chamar o método `paginate`, você receberá uma instância de `Illuminate\Pagination\LengthAwarePaginator`, enquanto chamar o método `simplePaginate` retorna uma instância de `Illuminate\Pagination\Paginator`. E, por fim, chamar o método `cursorPaginate` retorna uma instância de `Illuminate\Pagination\CursorPaginator`.

Esses objetos fornecem vários métodos que descrevem o conjunto de resultados. Além desses métodos auxiliares, as instâncias do paginador são iteradores e podem ser percorridas como um array. Portanto, depois de recuperar os resultados, você pode exibir os resultados e renderizar os links de página usando [Blade](/docs/{{version}}/blade):

```blade
<div class="container">
    @foreach ($users as $user)
        {{ $user->name }}
    @endforeach
</div>

{{ $users->links() }}
```

O método `links` renderizará os links para as demais páginas do conjunto de resultados. Cada um desses links já conterá a variável `page` adequada da query string. Lembre-se: o HTML gerado pelo método `links` é compatível com o [framework Tailwind CSS](https://tailwindcss.com).

<a name="adjusting-the-pagination-link-window"></a>
### Ajustando a Janela de Links de Paginação

Quando o paginador exibe os links de paginação, o número da página atual é exibido, bem como links para as três páginas antes e depois da página atual. Usando o método `onEachSide`, você pode controlar quantos links adicionais são exibidos de cada lado da página atual dentro da janela deslizante central de links gerada pelo paginador:

```blade
{{ $users->onEachSide(5)->links() }}
```

<a name="converting-results-to-json"></a>
### Convertendo Resultados para JSON

As classes de paginador do Laravel implementam o contrato da interface `Illuminate\Contracts\Support\Jsonable` e expõem o método `toJson`, então é muito fácil converter seus resultados de paginação para JSON. Você também pode converter uma instância de paginador para JSON retornando-a de uma rota ou de uma ação do controlador:

```php
use App\Models\User;

Route::get('/users', function () {
    return User::paginate();
});
```

O JSON do paginador incluirá metadados como `total`, `current_page`, `last_page` e mais. Os registros de resultados estão disponíveis pela chave `data` no array JSON. Aqui está um exemplo do JSON criado ao retornar uma instância de paginador de uma rota:

```json
{
   "total": 50,
   "per_page": 15,
   "current_page": 1,
   "last_page": 4,
   "first_page_url": "http://laravel.app?page=1",
   "last_page_url": "http://laravel.app?page=4",
   "next_page_url": "http://laravel.app?page=2",
   "prev_page_url": null,
   "path": "http://laravel.app",
   "from": 1,
   "to": 15,
   "data":[
        {
            // Record...
        },
        {
            // Record...
        }
   ]
}
```

<a name="customizing-the-pagination-view"></a>
## Personalizando a View de Paginação

Por padrão, as views renderizadas para exibir os links de paginação são compatíveis com o framework [Tailwind CSS](https://tailwindcss.com). No entanto, se você não estiver usando o Tailwind, você pode definir suas próprias views para renderizar esses links. Ao chamar o método `links` em uma instância de paginador, você pode passar o nome da view como primeiro argumento do método:

```blade
{{ $paginator->links('view.name') }}

<!-- Passing additional data to the view... -->
{{ $paginator->links('view.name', ['foo' => 'bar']) }}
```

No entanto, a maneira mais fácil de personalizar as views de paginação é exportá-las para o diretório `resources/views/vendor` da sua aplicação usando o comando `vendor:publish`:

```shell
php artisan vendor:publish --tag=laravel-pagination
```

Esse comando colocará as views no diretório `resources/views/vendor/pagination` da sua aplicação. O arquivo `tailwind.blade.php` dentro desse diretório corresponde à view de paginação padrão. Você pode editar esse arquivo para modificar o HTML de paginação.

Se você quiser designar um arquivo diferente como a view de paginação padrão, você pode invocar os métodos `defaultView` e `defaultSimpleView` do paginador dentro do método `boot` da sua classe `App\Providers\AppServiceProvider`:

```php
<?php

namespace App\Providers;

use Illuminate\Pagination\Paginator;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        Paginator::defaultView('view-name');

        Paginator::defaultSimpleView('view-name');
    }
}
```

<a name="using-bootstrap"></a>
### Usando o Bootstrap

O Laravel inclui views de paginação criadas usando [Bootstrap CSS](https://getbootstrap.com/). Para usar essas views em vez das views padrão do Tailwind, você pode chamar os métodos `useBootstrapFour` ou `useBootstrapFive` do paginador dentro do método `boot` da sua classe `App\Providers\AppServiceProvider`:

```php
use Illuminate\Pagination\Paginator;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Paginator::useBootstrapFive();
    Paginator::useBootstrapFour();
}
```

<a name="paginator-instance-methods"></a>
## Métodos de Instância do Paginator / LengthAwarePaginator

Cada instância de paginador fornece informações adicionais de paginação por meio dos seguintes métodos:

<div class="overflow-auto">

| Método                                  | Descrição                                                                                                  |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `$paginator->count()`                   | Obter o número de itens da página atual. |
| `$paginator->currentPage()`             | Obter o número da página atual. |
| `$paginator->firstItem()`               | Obter o número do resultado do primeiro item nos resultados. |
| `$paginator->getOptions()`              | Obter as opções do paginador. |
| `$paginator->getUrlRange($start, $end)` | Criar um intervalo de URLs de paginação. |
| `$paginator->hasPages()`                | Determinar se há itens suficientes para dividir em várias páginas. |
| `$paginator->hasMorePages()`            | Determinar se há mais itens no armazenamento de dados. |
| `$paginator->items()`                   | Obter os itens da página atual. |
| `$paginator->lastItem()`                | Obter o número do resultado do último item nos resultados. |
| `$paginator->lastPage()`                | Obter o número da página da última página disponível. (Não disponível ao usar `simplePaginate`). |
| `$paginator->nextPageUrl()`             | Obter a URL da próxima página. |
| `$paginator->onFirstPage()`             | Determinar se o paginador está na primeira página. |
| `$paginator->onLastPage()`              | Determinar se o paginador está na última página. |
| `$paginator->perPage()`                 | O número de itens a serem mostrados por página. |
| `$paginator->previousPageUrl()`         | Obter a URL da página anterior. |
| `$paginator->total()`                   | Determinar o número total de itens correspondentes no armazenamento de dados. (Não disponível ao usar `simplePaginate`). |
| `$paginator->url($page)`                | Obter a URL para um determinado número de página. |
| `$paginator->getPageName()`             | Obter a variável da query string usada para armazenar a página. |
| `$paginator->setPageName($name)`        | Definir a variável da query string usada para armazenar a página. |
| `$paginator->through($callback)`        | Transformar cada item usando um callback. |

</div>

<a name="cursor-paginator-instance-methods"></a>
## Métodos de Instância do Cursor Paginator

Cada instância de paginador por cursor fornece informações adicionais de paginação por meio dos seguintes métodos:

<div class="overflow-auto">

| Método                          | Descrição                                                       |
| ------------------------------- | ----------------------------------------------------------------- |
| `$paginator->count()`           | Obter o número de itens da página atual. |
| `$paginator->cursor()`          | Obter a instância atual do cursor. |
| `$paginator->getOptions()`      | Obter as opções do paginador. |
| `$paginator->hasPages()`        | Determinar se há itens suficientes para dividir em várias páginas. |
| `$paginator->hasMorePages()`    | Determinar se há mais itens no armazenamento de dados. |
| `$paginator->getCursorName()`   | Obter a variável da query string usada para armazenar o cursor. |
| `$paginator->items()`           | Obter os itens da página atual. |
| `$paginator->nextCursor()`      | Obter a instância do cursor para o próximo conjunto de itens. |
| `$paginator->nextPageUrl()`     | Obter a URL da próxima página. |
| `$paginator->onFirstPage()`     | Determinar se o paginador está na primeira página. |
| `$paginator->onLastPage()`      | Determinar se o paginador está na última página. |
| `$paginator->perPage()`         | O número de itens a serem mostrados por página. |
| `$paginator->previousCursor()`  | Obter a instância do cursor para o conjunto anterior de itens. |
| `$paginator->previousPageUrl()` | Obter a URL da página anterior. |
| `$paginator->setCursorName()`   | Definir a variável da query string usada para armazenar o cursor. |
| `$paginator->url($cursor)`      | Obter a URL para uma determinada instância de cursor. |

</div>
