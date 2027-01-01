# Banco de Dados: Construtor de Consultas

- [Introdução](#introduction)
- [Executando Consultas no Banco de Dados](#running-database-queries)
    - [Processamento em Blocos de Resultados](#chunking-results)
    - [Streaming Preguiçoso de Resultados](#streaming-results-lazily)
    - [Agregações](#aggregates)
- [Instruções Select](#select-statements)
- [Expressões Raw](#raw-expressions)
- [Joins](#joins)
- [Unions](#unions)
- [Cláusulas Where Básicas](#basic-where-clauses)
    - [Cláusulas Where](#where-clauses)
    - [Cláusulas Or Where](#or-where-clauses)
    - [Cláusulas Where Not](#where-not-clauses)
    - [Cláusulas Where Any / All / None](#where-any-all-none-clauses)
    - [Cláusulas Where JSON](#json-where-clauses)
    - [Cláusulas Where Adicionais](#additional-where-clauses)
    - [Agrupamento Lógico](#logical-grouping)
- [Cláusulas Where Avançadas](#advanced-where-clauses)
    - [Cláusulas Where Exists](#where-exists-clauses)
    - [Cláusulas Where de Subquery](#subquery-where-clauses)
    - [Cláusulas Where de Texto Completo](#full-text-where-clauses)
    - [Cláusulas de Similaridade de Vetores](#vector-similarity-clauses)
- [Ordenação, Agrupamento, Limit e Offset](#ordering-grouping-limit-and-offset)
    - [Ordenação](#ordering)
    - [Agrupamento](#grouping)
    - [Limit e Offset](#limit-and-offset)
- [Cláusulas Condicionais](#conditional-clauses)
- [Instruções Insert](#insert-statements)
    - [Upserts](#upserts)
- [Instruções Update](#update-statements)
    - [Atualizando Colunas JSON](#updating-json-columns)
    - [Incremento e Decremento](#increment-and-decrement)
- [Instruções Delete](#delete-statements)
- [Bloqueio Pessimista](#pessimistic-locking)
- [Componentes de Consulta Reutilizáveis](#reusable-query-components)
- [Depuração](#debugging)

<a name="introduction"></a>
## Introdução

O construtor de consultas do banco de dados do Laravel fornece uma interface fluente e conveniente para criar e executar consultas no banco de dados. Ele pode ser usado para realizar a maioria das operações de banco de dados na sua aplicação e funciona perfeitamente com todos os sistemas de banco de dados suportados pelo Laravel.

O construtor de consultas do Laravel usa o binding de parâmetros do PDO para proteger sua aplicação contra ataques de injeção de SQL. Não é necessário limpar ou sanitizar as strings passadas ao construtor de consultas como bindings de consulta.

> [!WARNING]
> O PDO não oferece suporte ao binding de nomes de colunas. Portanto, você nunca deve permitir que a entrada do usuário dite os nomes de colunas referenciados pelas suas consultas, incluindo as colunas do "order by".

> [!WARNING]
> Apenas o valor de uma cláusula where é vinculado como um parâmetro de consulta. Ao passar a entrada do usuário para um método que aceita um operador e um valor, como `whereNot`, `whereRelation` ou `wherePivot`, você deve sempre especificar o operador explicitamente. Por exemplo, use `whereNot('email', '=', $email)` em vez de `whereNot('email', $email)`. Quando o operador é omitido, esses métodos podem interpretar um valor como `<>` como o operador.

<a name="running-database-queries"></a>
## Executando Consultas no Banco de Dados

<a name="retrieving-all-rows-from-a-table"></a>
#### Recuperando Todas as Linhas de uma Tabela

Você pode usar o método `table` fornecido pela facade `DB` para iniciar uma consulta. O método `table` retorna uma instância fluente do construtor de consultas para a tabela indicada, permitindo encadear mais restrições à consulta e, por fim, recuperar os resultados da consulta usando o método `get`:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Mostre uma lista de todos os usuários da aplicação
     */
    public function index(): View
    {
        $users = DB::table('users')->get();

        return view('user.index', ['users' => $users]);
    }
}
```

O método `get` retorna uma instância `Illuminate\Support\Collection` contendo os resultados da consulta, em que cada resultado é uma instância do objeto PHP `stdClass`. Você pode acessar o valor de cada coluna acessando a coluna como uma propriedade do objeto:

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')->get();

foreach ($users as $user) {
    echo $user->name;
}
```

> [!NOTE]
> As coleções do Laravel fornecem uma variedade de métodos extremamente poderosos para mapear e reduzir dados. Para mais informações sobre as coleções do Laravel, consulte a [documentação de coleções](/docs/{{version}}/collections).

<a name="retrieving-a-single-row-column-from-a-table"></a>
#### Recuperando uma Única Linha / Coluna de uma Tabela

Se você precisar apenas recuperar uma única linha de uma tabela do banco de dados, poderá usar o método `first` da facade `DB`. Esse método retorna um único objeto `stdClass`:

```php
$user = DB::table('users')->where('name', 'John')->first();

return $user->email;
```

Se você quiser recuperar uma única linha de uma tabela do banco de dados, mas gerar uma exceção `Illuminate\Database\RecordNotFoundException` quando nenhuma linha correspondente for encontrada, poderá usar o método `firstOrFail`. Se a `RecordNotFoundException` não for capturada, uma resposta HTTP 404 será enviada automaticamente de volta ao cliente:

```php
$user = DB::table('users')->where('name', 'John')->firstOrFail();
```

Se não precisar de uma linha inteira, você pode extrair um único valor de um registro usando o método `value`. Esse método retorna o valor da coluna diretamente:

```php
$email = DB::table('users')->where('name', 'John')->value('email');
```

O método `soleValue` recupera o valor da coluna somente se exatamente uma linha corresponder à consulta. Se nenhuma linha correspondente for encontrada, uma exceção `Illuminate\Database\RecordsNotFoundException` será lançada. Se mais de uma linha corresponder, uma exceção `Illuminate\Database\MultipleRecordsFoundException` será lançada:

```php
$email = DB::table('users')->where('name', 'John')->soleValue('email');
```

Para recuperar uma única linha pelo valor de sua coluna `id`, use o método `find`:

```php
$user = DB::table('users')->find(3);
```

<a name="retrieving-a-list-of-column-values"></a>
#### Recuperando uma Lista de Valores de Colunas

Se você quiser recuperar uma instância `Illuminate\Support\Collection` contendo os valores de uma única coluna, poderá usar o método `pluck`. Neste exemplo, recuperaremos uma coleção de títulos de usuários:

```php
use Illuminate\Support\Facades\DB;

$titles = DB::table('users')->pluck('title');

foreach ($titles as $title) {
    echo $title;
}
```

Você pode especificar a coluna que a coleção resultante deve usar como suas chaves fornecendo um segundo argumento ao método `pluck`:

```php
$titles = DB::table('users')->pluck('title', 'name');

foreach ($titles as $name => $title) {
    echo $title;
}
```

<a name="chunking-results"></a>
### Processamento em Blocos de Resultados

Se você precisar trabalhar com milhares de registros do banco de dados, considere usar o método `chunk` fornecido pela facade `DB`. Esse método recupera um pequeno bloco de resultados por vez e passa cada bloco para um closure para processamento. Por exemplo, vamos recuperar toda a tabela `users` em blocos de 100 registros por vez:

```php
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\DB;

DB::table('users')->orderBy('id')->chunk(100, function (Collection $users) {
    foreach ($users as $user) {
        // ...
    }
});
```

Você pode interromper o processamento de novos blocos retornando `false` do closure:

```php
DB::table('users')->orderBy('id')->chunk(100, function (Collection $users) {
    // Process the records...

    return false;
});
```

Se você estiver atualizando registros do banco de dados enquanto processa os resultados em blocos, seus resultados em blocos poderão mudar de maneiras inesperadas. Se planeja atualizar os registros recuperados durante o processamento em blocos, é sempre melhor usar o método `chunkById`. Esse método paginará automaticamente os resultados com base na chave primária do registro:

```php
DB::table('users')->where('active', false)
    ->chunkById(100, function (Collection $users) {
        foreach ($users as $user) {
            DB::table('users')
                ->where('id', $user->id)
                ->update(['active' => true]);
        }
    });
```

Como os métodos `chunkById` e `lazyById` adicionam suas próprias condições "where" à consulta em execução, você normalmente deve [agrupar logicamente](#logical-grouping) suas próprias condições dentro de um closure:

```php
DB::table('users')->where(function ($query) {
    $query->where('credits', 1)->orWhere('credits', 2);
})->chunkById(100, function (Collection $users) {
    foreach ($users as $user) {
        DB::table('users')
            ->where('id', $user->id)
            ->update(['credits' => 3]);
    }
});
```

> [!WARNING]
> Ao atualizar ou excluir registros dentro do callback de bloco, quaisquer alterações na chave primária ou nas chaves estrangeiras poderão afetar a consulta em blocos. Isso poderá fazer com que alguns registros não sejam incluídos nos resultados processados em blocos.

<a name="streaming-results-lazily"></a>
### Streaming Preguiçoso de Resultados

O método `lazy` funciona de maneira semelhante ao [método chunk](#chunking-results), pois executa a consulta em blocos. No entanto, em vez de passar cada bloco para um callback, o método `lazy()` retorna uma [LazyCollection](/docs/{{version}}/collections#lazy-collections), que permite interagir com os resultados como um único stream:

```php
use Illuminate\Support\Facades\DB;

DB::table('users')->orderBy('id')->lazy()->each(function (object $user) {
    // ...
});
```

Mais uma vez, se você planeja atualizar os registros recuperados enquanto itera sobre eles, é melhor usar os métodos `lazyById` ou `lazyByIdDesc`. Esses métodos paginarão automaticamente os resultados com base na chave primária do registro:

```php
DB::table('users')->where('active', false)
    ->lazyById()->each(function (object $user) {
        DB::table('users')
            ->where('id', $user->id)
            ->update(['active' => true]);
    });
```

> [!WARNING]
> Ao atualizar ou excluir registros enquanto itera sobre eles, quaisquer alterações na chave primária ou nas chaves estrangeiras poderão afetar a consulta em blocos. Isso poderá fazer com que alguns registros não sejam incluídos nos resultados.

<a name="aggregates"></a>
### Agregações

O construtor de consultas também fornece uma variedade de métodos para recuperar valores agregados como `count`, `max`, `min`, `avg` e `sum`. Você pode chamar qualquer um desses métodos após construir sua consulta:

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')->count();

$price = DB::table('orders')->max('price');
```

Claro, você pode combinar esses métodos com outras cláusulas para ajustar como seu valor agregado é calculado:

```php
$price = DB::table('orders')
    ->where('finalized', 1)
    ->avg('price');
```

<a name="determining-if-records-exist"></a>
#### Determinando Se Existem Registros

Em vez de usar o método `count` para determinar se existe algum registro que corresponda às restrições da sua consulta, você pode usar os métodos `exists` e `doesntExist`:

```php
if (DB::table('orders')->where('finalized', 1)->exists()) {
    // ...
}

if (DB::table('orders')->where('finalized', 1)->doesntExist()) {
    // ...
}
```

<a name="select-statements"></a>
## Instruções Select

<a name="specifying-a-select-clause"></a>
#### Especificando uma Cláusula Select

Você nem sempre vai querer selecionar todas as colunas de uma tabela do banco de dados. Usando o método `select`, você pode especificar uma cláusula "select" personalizada para a consulta:

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')
    ->select('name', 'email as user_email')
    ->get();
```

O método `distinct` permite forçar a consulta a retornar resultados distintos:

```php
$users = DB::table('users')->distinct()->get();
```

Se você já tiver uma instância do construtor de consultas e quiser adicionar uma coluna à sua cláusula select existente, poderá usar o método `addSelect`:

```php
$query = DB::table('users')->select('name');

$users = $query->addSelect('age')->get();
```

<a name="raw-expressions"></a>
## Expressões Raw

Às vezes, você pode precisar inserir uma string arbitrária em uma consulta. Para criar uma expressão de string bruta, você pode usar o método `raw` fornecido pela facade `DB`:

```php
$users = DB::table('users')
    ->select(DB::raw('count(*) as user_count, status'))
    ->where('status', '<>', 1)
    ->groupBy('status')
    ->get();
```

> [!WARNING]
> Instruções raw serão injetadas na consulta como strings, então você deve ter extremo cuidado para evitar criar vulnerabilidades de injeção de SQL.

<a name="raw-methods"></a>
### Métodos Raw

Em vez de usar o método `DB::raw`, você também pode usar os métodos a seguir para inserir uma expressão raw em várias partes da sua consulta. **Lembre-se: o Laravel não pode garantir que nenhuma consulta que use expressões raw esteja protegida contra vulnerabilidades de injeção de SQL.**

<a name="selectraw"></a>
#### `selectRaw`

O método `selectRaw` pode ser usado no lugar de `addSelect(DB::raw(/* ... */))`. Esse método aceita um array opcional de bindings como seu segundo argumento:

```php
$orders = DB::table('orders')
    ->selectRaw('price * ? as price_with_tax', [1.0825])
    ->get();
```

<a name="whereraw-orwhereraw"></a>
#### `whereRaw / orWhereRaw`

Os métodos `whereRaw` e `orWhereRaw` podem ser usados para injetar uma cláusula "where" raw na sua consulta. Esses métodos aceitam um array opcional de vinculações como seu segundo argumento:

```php
$orders = DB::table('orders')
    ->whereRaw('price > IF(state = "TX", ?, 100)', [200])
    ->get();
```

<a name="havingraw-orhavingraw"></a>
#### `havingRaw / orHavingRaw`

Os métodos `havingRaw` e `orHavingRaw` podem ser usados para fornecer uma string raw como o valor da cláusula "having". Esses métodos aceitam um array opcional de vinculações como seu segundo argumento:

```php
$orders = DB::table('orders')
    ->select('department', DB::raw('SUM(price) as total_sales'))
    ->groupBy('department')
    ->havingRaw('SUM(price) > ?', [2500])
    ->get();
```

<a name="orderbyraw"></a>
#### `orderByRaw`

O método `orderByRaw` pode ser usado para fornecer uma string raw como o valor da cláusula "order by":

```php
$orders = DB::table('orders')
    ->orderByRaw('updated_at - created_at DESC')
    ->get();
```

<a name="groupbyraw"></a>
#### `groupByRaw`

O método `groupByRaw` pode ser usado para fornecer uma string raw como o valor da cláusula `group by`:

```php
$orders = DB::table('orders')
    ->select('city', 'state')
    ->groupByRaw('city, state')
    ->get();
```

<a name="joins"></a>
## Joins

<a name="inner-join-clause"></a>
#### Cláusula Inner Join

O construtor de consultas também pode ser usado para adicionar cláusulas join às suas consultas. Para realizar um "inner join" básico, você pode usar o método `join` em uma instância do construtor de consultas. O primeiro argumento passado ao método `join` é o nome da tabela com a qual você precisa fazer join, enquanto os argumentos restantes especificam as restrições de coluna para o join. Você pode até fazer join de várias tabelas em uma única consulta:

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')
    ->join('contacts', 'users.id', '=', 'contacts.user_id')
    ->join('orders', 'users.id', '=', 'orders.user_id')
    ->select('users.*', 'contacts.phone', 'orders.price')
    ->get();
```

<a name="left-join-right-join-clause"></a>
#### Cláusula Left Join / Right Join

Se quiser realizar um "left join" ou "right join" em vez de um "inner join", use os métodos `leftJoin` ou `rightJoin`. Esses métodos têm a mesma assinatura do método `join`:

```php
$users = DB::table('users')
    ->leftJoin('posts', 'users.id', '=', 'posts.user_id')
    ->get();

$users = DB::table('users')
    ->rightJoin('posts', 'users.id', '=', 'posts.user_id')
    ->get();
```

<a name="cross-join-clause"></a>
#### Cláusula Cross Join

Você pode usar o método `crossJoin` para realizar um "cross join". Cross joins geram um produto cartesiano entre a primeira tabela e a tabela unida:

```php
$sizes = DB::table('sizes')
    ->crossJoin('colors')
    ->get();
```

<a name="advanced-join-clauses"></a>
#### Cláusulas Join Avançadas

Você também pode especificar cláusulas join mais avançadas. Para começar, passe um closure como segundo argumento para o método `join`. O closure receberá uma instância `Illuminate\Database\Query\JoinClause`, que permite especificar restrições na cláusula "join":

```php
DB::table('users')
    ->join('contacts', function (JoinClause $join) {
        $join->on('users.id', '=', 'contacts.user_id')->orOn(/* ... */);
    })
    ->get();
```

Se quiser usar uma cláusula "where" nos seus joins, você pode usar os métodos `where` e `orWhere` fornecidos pela instância `JoinClause`. Em vez de comparar duas colunas, esses métodos compararão a coluna com um valor:

```php
DB::table('users')
    ->join('contacts', function (JoinClause $join) {
        $join->on('users.id', '=', 'contacts.user_id')
            ->where('contacts.user_id', '>', 5);
    })
    ->get();
```

<a name="subquery-joins"></a>
#### Joins de Subquery

Você pode usar os métodos `joinSub`, `leftJoinSub` e `rightJoinSub` para fazer join de uma consulta com uma subquery. Cada um desses métodos recebe três argumentos: a subquery, seu alias de tabela e um closure que define as colunas relacionadas. Neste exemplo, recuperaremos uma coleção de usuários em que cada registro de usuário também contém o timestamp `created_at` da postagem de blog publicada mais recentemente pelo usuário:

```php
$latestPosts = DB::table('posts')
    ->select('user_id', DB::raw('MAX(created_at) as last_post_created_at'))
    ->where('is_published', true)
    ->groupBy('user_id');

$users = DB::table('users')
    ->joinSub($latestPosts, 'latest_posts', function (JoinClause $join) {
        $join->on('users.id', '=', 'latest_posts.user_id');
    })->get();
```

<a name="lateral-joins"></a>
#### Joins Laterais

> [!WARNING]
> Joins laterais atualmente são suportados pelo PostgreSQL, MySQL >= 8.0.14 e SQL Server.

Você pode usar os métodos `joinLateral` e `leftJoinLateral` para realizar um "lateral join" com uma subquery. Cada um desses métodos recebe dois argumentos: a subquery e seu alias de tabela. A condição do join deve ser especificada dentro da cláusula `where` da subquery informada. Joins laterais são avaliados para cada linha e podem referenciar colunas fora da subquery.

Neste exemplo, recuperaremos uma coleção de usuários, bem como as três postagens de blog mais recentes do usuário. Cada usuário pode produzir até três linhas no conjunto de resultados: uma para cada uma de suas postagens de blog mais recentes. A condição do join é especificada com uma cláusula `whereColumn` dentro da subquery, referenciando a linha atual do usuário:

```php
$latestPosts = DB::table('posts')
    ->select('id as post_id', 'title as post_title', 'created_at as post_created_at')
    ->whereColumn('user_id', 'users.id')
    ->orderBy('created_at', 'desc')
    ->limit(3);

$users = DB::table('users')
    ->joinLateral($latestPosts, 'latest_posts')
    ->get();
```

<a name="unions"></a>
## Unions

O construtor de consultas também fornece um método conveniente para "union" de duas ou mais consultas. Por exemplo, você pode criar uma consulta inicial e usar o método `union` para uni-la a mais consultas:

```php
use Illuminate\Support\Facades\DB;

$usersWithoutFirstName = DB::table('users')
    ->whereNull('first_name');

$users = DB::table('users')
    ->whereNull('last_name')
    ->union($usersWithoutFirstName)
    ->get();
```

Além do método `union`, o construtor de consultas fornece um método `unionAll`. Consultas combinadas usando o método `unionAll` não terão seus resultados duplicados removidos. O método `unionAll` tem a mesma assinatura de método que o método `union`.

<a name="basic-where-clauses"></a>
## Cláusulas Where Básicas

<a name="where-clauses"></a>
### Cláusulas Where

Você pode usar o método `where` do construtor de consultas para adicionar cláusulas "where" à consulta. A chamada mais básica ao método `where` requer três argumentos. O primeiro argumento é o nome da coluna. O segundo argumento é um operador, que pode ser qualquer um dos operadores suportados pelo banco de dados. O terceiro argumento é o valor a ser comparado com o valor da coluna.

Por exemplo, a consulta a seguir recupera usuários em que o valor da coluna `votes` é igual a `100` e o valor da coluna `age` é maior que `35`:

```php
$users = DB::table('users')
    ->where('votes', '=', 100)
    ->where('age', '>', 35)
    ->get();
```

Por conveniência, se quiser verificar se uma coluna é igual (`=`) a um determinado valor, você pode passar o valor como segundo argumento para o método `where`. O Laravel presumirá que você deseja usar o operador `=`:

```php
$users = DB::table('users')->where('votes', 100)->get();
```

Você também pode fornecer um array associativo ao método `where` para consultar rapidamente várias colunas:

```php
$users = DB::table('users')->where([
    'first_name' => 'Jane',
    'last_name' => 'Doe',
])->get();
```

Como mencionado anteriormente, você pode usar qualquer operador que seja suportado pelo seu sistema de banco de dados:

```php
$users = DB::table('users')
    ->where('votes', '>=', 100)
    ->get();

$users = DB::table('users')
    ->where('votes', '<>', 100)
    ->get();

$users = DB::table('users')
    ->where('name', 'like', 'T%')
    ->get();
```

Você também pode passar um array de condições para a função `where`. Cada elemento do array deve ser um array contendo os três argumentos normalmente passados ao método `where`:

```php
$users = DB::table('users')->where([
    ['status', '=', '1'],
    ['subscribed', '<>', '1'],
])->get();
```

> [!WARNING]
> O PDO não oferece suporte à vinculação de nomes de colunas. Portanto, você nunca deve permitir que a entrada do usuário dite os nomes de colunas referenciados pelas suas consultas, incluindo as colunas do "order by".

> [!WARNING]
> O MySQL e o MariaDB convertem automaticamente strings em inteiros em comparações de string-número. Nesse processo, strings não numéricas são convertidas em `0`, o que pode levar a resultados inesperados. Por exemplo, se a sua tabela tiver uma coluna `secret` com o valor `aaa` e você executar `User::where('secret', 0)`, essa linha será retornada. Para evitar isso, garanta que todos os valores sejam convertidos para os tipos apropriados antes de usá-los em consultas.

<a name="or-where-clauses"></a>
### Cláusulas Or Where

Ao encadear chamadas ao método `where` do construtor de consultas, as cláusulas "where" serão unidas usando o operador `and`. No entanto, você pode usar o método `orWhere` para unir uma cláusula à consulta usando o operador `or`. O método `orWhere` aceita os mesmos argumentos que o método `where`:

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhere('name', 'John')
    ->get();
```

Se precisar agrupar uma condição "or" entre parênteses, você pode passar um closure como primeiro argumento para o método `orWhere`:

```php
use Illuminate\Database\Query\Builder;

$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhere(function (Builder $query) {
        $query->where('name', 'Abigail')
            ->where('votes', '>', 50);
        })
    ->get();
```

O exemplo acima produzirá o seguinte SQL:

```sql
select * from users where votes > 100 or (name = 'Abigail' and votes > 50)
```

> [!WARNING]
> Você deve sempre agrupar as chamadas a `orWhere` para evitar comportamento inesperado quando escopos globais são aplicados.

<a name="where-not-clauses"></a>
### Cláusulas Where Not

Os métodos `whereNot` e `orWhereNot` podem ser usados para negar um determinado grupo de restrições de consulta. Por exemplo, a consulta a seguir exclui produtos que estão em liquidação ou que têm um preço menor que dez:

```php
$products = DB::table('products')
    ->whereNot(function (Builder $query) {
        $query->where('clearance', true)
            ->orWhere('price', '<', 10);
        })
    ->get();
```

Os métodos `whereNot` e `orWhereNot` também aceitam uma coluna, um operador e um valor:

```php
$users = DB::table('users')
    ->whereNot('email', '=', $email)
    ->get();
```

<a name="where-any-all-none-clauses"></a>
### Cláusulas Where Any / All / None

Às vezes, você pode precisar aplicar as mesmas restrições de consulta a várias colunas. Por exemplo, você pode querer recuperar todos os registros em que qualquer coluna de uma lista determinada seja `LIKE` de um determinado valor. Você pode fazer isso usando o método `whereAny`:

```php
$users = DB::table('users')
    ->where('active', true)
    ->whereAny([
        'name',
        'email',
        'phone',
    ], 'like', 'Example%')
    ->get();
```

A consulta acima resultará no seguinte SQL:

```sql
SELECT *
FROM users
WHERE active = true AND (
    name LIKE 'Example%' OR
    email LIKE 'Example%' OR
    phone LIKE 'Example%'
)
```

Da mesma forma, o método `whereAll` pode ser usado para recuperar registros em que todas as colunas informadas correspondam a uma determinada restrição:

```php
$posts = DB::table('posts')
    ->where('published', true)
    ->whereAll([
        'title',
        'content',
    ], 'like', '%Laravel%')
    ->get();
```

A consulta acima resultará no seguinte SQL:

```sql
SELECT *
FROM posts
WHERE published = true AND (
    title LIKE '%Laravel%' AND
    content LIKE '%Laravel%'
)
```

O método `whereNone` pode ser usado para recuperar registros em que nenhuma das colunas informadas corresponda a uma determinada restrição:

```php
$albums = DB::table('albums')
    ->where('published', true)
    ->whereNone([
        'title',
        'lyrics',
        'tags',
    ], 'like', '%explicit%')
    ->get();
```

A consulta acima resultará no seguinte SQL:

```sql
SELECT *
FROM albums
WHERE published = true AND NOT (
    title LIKE '%explicit%' OR
    lyrics LIKE '%explicit%' OR
    tags LIKE '%explicit%'
)
```

<a name="json-where-clauses"></a>
### Cláusulas Where JSON

O Laravel também suporta consultar tipos de coluna JSON em bancos de dados que oferecem suporte a tipos de coluna JSON. Atualmente, isso inclui MariaDB 10.3+, MySQL 8.0+, PostgreSQL 12.0+, SQL Server 2017+ e SQLite 3.39.0+. Para consultar uma coluna JSON, use o operador `->`:

```php
$users = DB::table('users')
    ->where('preferences->dining->meal', 'salad')
    ->get();

$users = DB::table('users')
    ->whereIn('preferences->dining->meal', ['pasta', 'salad', 'sandwiches'])
    ->get();
```

Você pode usar os métodos `whereJsonContains` e `whereJsonDoesntContain` para consultar arrays JSON:

```php
$users = DB::table('users')
    ->whereJsonContains('options->languages', 'en')
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContain('options->languages', 'en')
    ->get();
```

Se a sua aplicação usar os bancos de dados MariaDB, MySQL ou PostgreSQL, você pode passar um array de valores para os métodos `whereJsonContains` e `whereJsonDoesntContain`:

```php
$users = DB::table('users')
    ->whereJsonContains('options->languages', ['en', 'de'])
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContain('options->languages', ['en', 'de'])
    ->get();
```

Além disso, você pode usar os métodos `whereJsonContainsKey` ou `whereJsonDoesntContainKey` para recuperar os resultados que incluem ou não incluem uma chave JSON:

```php
$users = DB::table('users')
    ->whereJsonContainsKey('preferences->dietary_requirements')
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContainKey('preferences->dietary_requirements')
    ->get();
```

Por fim, você pode usar o método `whereJsonLength` para consultar arrays JSON pelo seu comprimento:

```php
$users = DB::table('users')
    ->whereJsonLength('options->languages', 0)
    ->get();

$users = DB::table('users')
    ->whereJsonLength('options->languages', '>', 1)
    ->get();
```

<a name="additional-where-clauses"></a>
### Cláusulas Where Adicionais

**whereLike / orWhereLike / whereNotLike / orWhereNotLike**

O método `whereLike` permite adicionar cláusulas "LIKE" à sua consulta para correspondência de padrões. Esses métodos fornecem uma maneira independente do banco de dados de executar consultas de correspondência de strings, com a capacidade de alternar a sensibilidade a maiúsculas e minúsculas. Por padrão, a correspondência de strings não diferencia maiúsculas de minúsculas:

```php
$users = DB::table('users')
    ->whereLike('name', '%John%')
    ->get();
```

Você pode ativar uma busca sensível a maiúsculas e minúsculas por meio do argumento `caseSensitive`:

```php
$users = DB::table('users')
    ->whereLike('name', '%John%', caseSensitive: true)
    ->get();
```

O método `orWhereLike` permite adicionar uma cláusula "or" com uma condição LIKE:

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhereLike('name', '%John%')
    ->get();
```

O método `whereNotLike` permite adicionar cláusulas "NOT LIKE" à sua consulta:

```php
$users = DB::table('users')
    ->whereNotLike('name', '%John%')
    ->get();
```

Da mesma forma, você pode usar `orWhereNotLike` para adicionar uma cláusula "or" com uma condição NOT LIKE:

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhereNotLike('name', '%John%')
    ->get();
```

> [!WARNING]
> A opção de busca sensível a maiúsculas e minúsculas do `whereLike` atualmente não é suportada no SQL Server.

**whereIn / whereNotIn / orWhereIn / orWhereNotIn**

O método `whereIn` verifica se o valor de uma determinada coluna está contido no array informado:

```php
$users = DB::table('users')
    ->whereIn('id', [1, 2, 3])
    ->get();
```

O método `whereNotIn` verifica se o valor da coluna informada não está contido no array:

```php
$users = DB::table('users')
    ->whereNotIn('id', [1, 2, 3])
    ->get();
```

Você também pode fornecer um objeto de consulta como segundo argumento do método `whereIn`:

```php
$activeUsers = DB::table('users')->select('id')->where('is_active', 1);

$comments = DB::table('comments')
    ->whereIn('user_id', $activeUsers)
    ->get();
```

O exemplo acima produzirá o seguinte SQL:

```sql
select * from comments where user_id in (
    select id
    from users
    where is_active = 1
)
```

> [!NOTE]
> Se você estiver adicionando um grande array de bindings de inteiros à sua consulta, os métodos `whereIntegerInRaw` ou `whereIntegerNotInRaw` podem ser usados para reduzir bastante o uso de memória.

**whereBetween / orWhereBetween**

O método `whereBetween` verifica se o valor de uma coluna está entre dois valores:

```php
$users = DB::table('users')
    ->whereBetween('votes', [1, 100])
    ->get();
```

**whereNotBetween / orWhereNotBetween**

O método `whereNotBetween` verifica se o valor de uma coluna está fora do intervalo entre dois valores:

```php
$users = DB::table('users')
    ->whereNotBetween('votes', [1, 100])
    ->get();
```

**whereBetweenColumns / whereNotBetweenColumns / orWhereBetweenColumns / orWhereNotBetweenColumns**

O método `whereBetweenColumns` verifica se o valor de uma coluna está entre os dois valores de duas colunas na mesma linha da tabela:

```php
$patients = DB::table('patients')
    ->whereBetweenColumns('weight', ['minimum_allowed_weight', 'maximum_allowed_weight'])
    ->get();
```

O método `whereNotBetweenColumns` verifica se o valor de uma coluna está fora dos dois valores de duas colunas na mesma linha da tabela:

```php
$patients = DB::table('patients')
    ->whereNotBetweenColumns('weight', ['minimum_allowed_weight', 'maximum_allowed_weight'])
    ->get();
```

**whereValueBetween / whereValueNotBetween / orWhereValueBetween / orWhereValueNotBetween**

O método `whereValueBetween` verifica se um determinado valor está entre os valores de duas colunas do mesmo tipo na mesma linha da tabela:

```php
$products = DB::table('products')
    ->whereValueBetween(100, ['min_price', 'max_price'])
    ->get();
```

O método `whereValueNotBetween` verifica se um determinado valor está fora dos valores de duas colunas na mesma linha da tabela:

```php
$products = DB::table('products')
    ->whereValueNotBetween(100, ['min_price', 'max_price'])
    ->get();
```

**whereNull / whereNotNull / orWhereNull / orWhereNotNull**

O método `whereNull` verifica se o valor da coluna informada é `NULL`:

```php
$users = DB::table('users')
    ->whereNull('updated_at')
    ->get();
```

O método `whereNotNull` verifica se o valor da coluna não é `NULL`:

```php
$users = DB::table('users')
    ->whereNotNull('updated_at')
    ->get();
```

**whereNullSafeEquals / orWhereNullSafeEquals**

Os métodos `whereNullSafeEquals` e `orWhereNullSafeEquals` podem ser usados para comparar o valor de uma coluna com um determinado valor, tratando dois valores `NULL` como iguais:

```php
$lastLoginIp = $request->input('last_login_ip');

$users = DB::table('users')
    ->whereNullSafeEquals('last_login_ip', $lastLoginIp)
    ->get();
```

**whereDate / whereMonth / whereDay / whereYear / whereTime**

O método `whereDate` pode ser usado para comparar o valor de uma coluna com uma data:

```php
$users = DB::table('users')
    ->whereDate('created_at', '2016-12-31')
    ->get();
```

O método `whereMonth` pode ser usado para comparar o valor de uma coluna com um mês específico:

```php
$users = DB::table('users')
    ->whereMonth('created_at', '12')
    ->get();
```

O método `whereDay` pode ser usado para comparar o valor de uma coluna com um dia específico do mês:

```php
$users = DB::table('users')
    ->whereDay('created_at', '31')
    ->get();
```

O método `whereYear` pode ser usado para comparar o valor de uma coluna com um ano específico:

```php
$users = DB::table('users')
    ->whereYear('created_at', '2016')
    ->get();
```

O método `whereTime` pode ser usado para comparar o valor de uma coluna com um horário específico:

```php
$users = DB::table('users')
    ->whereTime('created_at', '=', '11:20:45')
    ->get();
```

**wherePast / whereFuture / whereToday / whereBeforeToday / whereAfterToday**

Os métodos `wherePast` e `whereFuture` podem ser usados para determinar se o valor de uma coluna está no passado ou no futuro:

```php
$invoices = DB::table('invoices')
    ->wherePast('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereFuture('due_at')
    ->get();
```

Os métodos `whereNowOrPast` e `whereNowOrFuture` podem ser usados para determinar se o valor de uma coluna está no passado ou no futuro, incluindo a data e a hora atuais:

```php
$invoices = DB::table('invoices')
    ->whereNowOrPast('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereNowOrFuture('due_at')
    ->get();
```

Os métodos `whereToday`, `whereBeforeToday` e `whereAfterToday` podem ser usados para determinar se o valor de uma coluna é hoje, antes de hoje ou depois de hoje, respectivamente:

```php
$invoices = DB::table('invoices')
    ->whereToday('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereBeforeToday('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereAfterToday('due_at')
    ->get();
```

Da mesma forma, os métodos `whereTodayOrBefore` e `whereTodayOrAfter` podem ser usados para determinar se o valor de uma coluna está antes de hoje ou depois de hoje, incluindo a data de hoje:

```php
$invoices = DB::table('invoices')
    ->whereTodayOrBefore('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereTodayOrAfter('due_at')
    ->get();
```

**whereColumn / orWhereColumn**

O método `whereColumn` pode ser usado para verificar se duas colunas são iguais:

```php
$users = DB::table('users')
    ->whereColumn('first_name', 'last_name')
    ->get();
```

Você também pode passar um operador de comparação para o método `whereColumn`:

```php
$users = DB::table('users')
    ->whereColumn('updated_at', '>', 'created_at')
    ->get();
```

Você também pode passar um array de comparações de colunas para o método `whereColumn`. Essas condições serão unidas usando o operador `and`:

```php
$users = DB::table('users')
    ->whereColumn([
        ['first_name', '=', 'last_name'],
        ['updated_at', '>', 'created_at'],
    ])->get();
```

<a name="logical-grouping"></a>
### Agrupamento Lógico

Às vezes, você pode precisar agrupar várias cláusulas "where" entre parênteses para alcançar o agrupamento lógico desejado da sua consulta. Na verdade, em geral você deve sempre agrupar as chamadas ao método `orWhere` entre parênteses para evitar comportamento inesperado da consulta. Para fazer isso, você pode passar um closure para o método `where`:

```php
$users = DB::table('users')
    ->where('name', '=', 'John')
    ->where(function (Builder $query) {
        $query->where('votes', '>', 100)
            ->orWhere('title', '=', 'Admin');
    })
    ->get();
```

Como você pode ver, passar um closure para o método `where` instrui o construtor de consultas a iniciar um grupo de restrições. O closure receberá uma instância do construtor de consultas que você pode usar para definir as restrições que devem estar contidas no grupo entre parênteses. O exemplo acima produzirá o seguinte SQL:

```sql
select * from users where name = 'John' and (votes > 100 or title = 'Admin')
```

> [!WARNING]
> Você deve sempre agrupar as chamadas a `orWhere` para evitar comportamento inesperado quando escopos globais são aplicados.

<a name="advanced-where-clauses"></a>
## Cláusulas Where Avançadas

<a name="where-exists-clauses"></a>
### Cláusulas Where Exists

O método `whereExists` permite escrever cláusulas SQL "where exists". O método `whereExists` aceita um closure que receberá uma instância do construtor de consultas, permitindo definir a consulta que deve ser colocada dentro da cláusula "exists":

```php
$users = DB::table('users')
    ->whereExists(function (Builder $query) {
        $query->select(DB::raw(1))
            ->from('orders')
            ->whereColumn('orders.user_id', 'users.id');
    })
    ->get();
```

Como alternativa, você pode fornecer um objeto de consulta ao método `whereExists` em vez de um closure:

```php
$orders = DB::table('orders')
    ->select(DB::raw(1))
    ->whereColumn('orders.user_id', 'users.id');

$users = DB::table('users')
    ->whereExists($orders)
    ->get();
```

Ambos os exemplos acima produzirão o seguinte SQL:

```sql
select * from users
where exists (
    select 1
    from orders
    where orders.user_id = users.id
)
```

<a name="subquery-where-clauses"></a>
### Cláusulas Where de Subquery

Às vezes, você pode precisar construir uma cláusula "where" que compare os resultados de uma subquery com um determinado valor. Você pode fazer isso passando um closure e um valor para o método `where`. Por exemplo, a consulta a seguir recuperará todos os usuários que tenham uma "membership" recente de um determinado tipo;

```php
use App\Models\User;
use Illuminate\Database\Query\Builder;

$users = User::where(function (Builder $query) {
    $query->select('type')
        ->from('membership')
        ->whereColumn('membership.user_id', 'users.id')
        ->orderByDesc('membership.start_date')
        ->limit(1);
}, 'Pro')->get();
```

Ou, você pode precisar construir uma cláusula "where" que compare uma coluna com os resultados de uma subquery. Você pode fazer isso passando uma coluna, um operador e um closure para o método `where`. Por exemplo, a consulta a seguir recuperará todos os registros de renda em que o valor é menor que a média;

```php
use App\Models\Income;
use Illuminate\Database\Query\Builder;

$incomes = Income::where('amount', '<', function (Builder $query) {
    $query->selectRaw('avg(i.amount)')->from('incomes as i');
})->get();
```

<a name="full-text-where-clauses"></a>
### Cláusulas Where de Texto Completo

> [!WARNING]
> Cláusulas where de texto completo atualmente são suportadas pelo MariaDB, MySQL e PostgreSQL.

Os métodos `whereFullText` e `orWhereFullText` podem ser usados para adicionar cláusulas "where" de texto completo a uma consulta para colunas que tenham [índices de texto completo](/docs/{{version}}/migrations#available-index-types). Esses métodos serão transformados pelo Laravel no SQL apropriado para o sistema de banco de dados subjacente. Por exemplo, uma cláusula `MATCH AGAINST` será gerada para aplicações que utilizam MariaDB ou MySQL:

```php
$users = DB::table('users')
    ->whereFullText('bio', 'web developer')
    ->get();
```

<a name="vector-similarity-clauses"></a>
### Cláusulas de Similaridade de Vetores

> [!NOTE]
> Cláusulas de similaridade de vetores atualmente são suportadas em conexões PostgreSQL usando a extensão `pgvector` e no MariaDB 11.7 ou posterior. Para informações sobre como definir colunas de vetor e índices, consulte a [documentação de migrações](/docs/{{version}}/migrations#available-column-types).

O método `whereVectorSimilarTo` filtra os resultados pela similaridade de cosseno com um determinado vetor e ordena os resultados por relevância. O limite `minSimilarity` deve ser um valor entre `0.0` e `1.0`, em que `1.0` indica resultados idênticos:

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

Quando uma string simples é informada como argumento de vetor, o Laravel gerará automaticamente embeddings para ela usando o [Laravel AI SDK](/docs/{{version}}/ai-sdk#embeddings):

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', 'Best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

Por padrão, `whereVectorSimilarTo` também ordena os resultados por distância (os mais semelhantes primeiro). Você pode desativar essa ordenação passando `false` como argumento `order`:

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4, order: false)
    ->orderBy('created_at', 'desc')
    ->limit(10)
    ->get();
```

Se precisar de mais controle, você pode usar os métodos `selectVectorDistance`, `whereVectorDistanceLessThan` e `orderByVectorDistance` de forma independente:

```php
$documents = DB::table('documents')
    ->select('*')
    ->selectVectorDistance('embedding', $queryEmbedding, as: 'distance')
    ->whereVectorDistanceLessThan('embedding', $queryEmbedding, maxDistance: 0.3)
    ->orderByVectorDistance('embedding', $queryEmbedding)
    ->limit(10)
    ->get();
```

Ao utilizar o PostgreSQL, a extensão `pgvector` deve ser carregada antes que colunas `vector` possam ser criadas:

```php
Schema::ensureVectorExtensionExists();
```

<a name="ordering-grouping-limit-and-offset"></a>
## Ordenação, Agrupamento, Limit e Offset

<a name="ordering"></a>
### Ordenação

<a name="orderby"></a>
#### O Método `orderBy`

O método `orderBy` permite ordenar os resultados da consulta por uma determinada coluna. O primeiro argumento aceito pelo método `orderBy` deve ser a coluna pela qual você deseja ordenar, enquanto o segundo argumento determina a direção da ordenação e pode ser `asc` ou `desc`:

```php
$users = DB::table('users')
    ->orderBy('name', 'desc')
    ->get();
```

Para ordenar por várias colunas, você pode simplesmente invocar `orderBy` quantas vezes for necessário:

```php
$users = DB::table('users')
    ->orderBy('name', 'desc')
    ->orderBy('email', 'asc')
    ->get();
```

A direção da ordenação é opcional e é crescente por padrão. Se quiser ordenar em ordem decrescente, você pode especificar o segundo parâmetro para o método `orderBy`, ou simplesmente usar `orderByDesc`:

```php
$users = DB::table('users')
    ->orderByDesc('verified_at')
    ->get();
```

Por fim, usando o operador `->`, os resultados podem ser ordenados por um valor dentro de uma coluna JSON:

```php
$corporations = DB::table('corporations')
    ->where('country', 'US')
    ->orderBy('location->state')
    ->get();
```

<a name="latest-oldest"></a>
#### Os Métodos `latest` e `oldest`

Os métodos `latest` e `oldest` permitem ordenar facilmente os resultados por data. Por padrão, o resultado será ordenado pela coluna `created_at` da tabela. Ou, você pode passar o nome da coluna pela qual deseja ordenar:

```php
$user = DB::table('users')
    ->latest()
    ->first();
```

<a name="sequence-ordering"></a>
#### Ordenação por Sequência

O método `inOrderOf` permite ordenar os resultados da consulta usando uma sequência de valores, como strings ou enums:

```php
$orders = DB::table('orders')
    ->inOrderOf('status', [OrderStatus::Shipped, OrderStatus::Delivered, OrderStatus::Cancelled])
    ->get();
```

<a name="random-ordering"></a>
#### Ordenação Aleatória

O método `inRandomOrder` pode ser usado para ordenar os resultados da consulta aleatoriamente. Por exemplo, você pode usar esse método para buscar um usuário aleatório:

```php
$randomUser = DB::table('users')
    ->inRandomOrder()
    ->first();
```

<a name="removing-existing-orderings"></a>
#### Removendo Ordenações Existentes

O método `reorder` remove todas as cláusulas "order by" que foram aplicadas anteriormente à consulta:

```php
$query = DB::table('users')->orderBy('name');

$unorderedUsers = $query->reorder()->get();
```

Você pode passar uma coluna e uma direção ao chamar o método `reorder` para remover todas as cláusulas "order by" existentes e aplicar uma ordem inteiramente nova à consulta:

```php
$query = DB::table('users')->orderBy('name');

$usersOrderedByEmail = $query->reorder('email', 'desc')->get();
```

Por conveniência, você pode usar o método `reorderDesc` para reordenar os resultados da consulta em ordem decrescente:

```php
$query = DB::table('users')->orderBy('name');

$usersOrderedByEmail = $query->reorderDesc('email')->get();
```

<a name="grouping"></a>
### Agrupamento

<a name="groupby-having"></a>
#### Os Métodos `groupBy` e `having`

Como você pode esperar, os métodos `groupBy` e `having` podem ser usados para agrupar os resultados da consulta. A assinatura do método `having` é semelhante à do método `where`:

```php
$users = DB::table('users')
    ->groupBy('account_id')
    ->having('account_id', '>', 100)
    ->get();
```

Você pode usar o método `havingBetween` para filtrar os resultados dentro de um determinado intervalo:

```php
$report = DB::table('orders')
    ->selectRaw('count(id) as number_of_orders, customer_id')
    ->groupBy('customer_id')
    ->havingBetween('number_of_orders', [5, 15])
    ->get();
```

Você pode passar vários argumentos para o método `groupBy` para agrupar por várias colunas:

```php
$users = DB::table('users')
    ->groupBy('first_name', 'status')
    ->having('account_id', '>', 100)
    ->get();
```

Para construir instruções `having` mais avançadas, consulte o método [havingRaw](#raw-methods).

<a name="limit-and-offset"></a>
### Limit e Offset

Você pode usar os métodos `limit` e `offset` para limitar o número de resultados retornados da consulta ou para pular um determinado número de resultados na consulta:

```php
$users = DB::table('users')
    ->offset(10)
    ->limit(5)
    ->get();
```

<a name="conditional-clauses"></a>
## Cláusulas Condicionais

Às vezes, você pode querer que determinadas cláusulas de consulta sejam aplicadas a uma consulta com base em outra condição. Por exemplo, você pode querer aplicar uma instrução `where` apenas se um determinado valor de entrada estiver presente na requisição HTTP recebida. Você pode fazer isso usando o método `when`:

```php
$role = $request->input('role');

$users = DB::table('users')
    ->when($role, function (Builder $query, string $role) {
        $query->where('role_id', $role);
    })
    ->get();
```

O método `when` executa o closure informado apenas quando o primeiro argumento é `true`. Se o primeiro argumento for `false`, o closure não será executado. Assim, no exemplo acima, o closure passado para o método `when` só será invocado se o campo `role` estiver presente na requisição recebida e for avaliado como `true`.

Você pode passar outro closure como terceiro argumento para o método `when`. Esse closure só será executado se o primeiro argumento for avaliado como `false`. Para ilustrar como esse recurso pode ser usado, vamos usá-lo para configurar a ordenação padrão de uma consulta:

```php
$sortByVotes = $request->boolean('sort_by_votes');

$users = DB::table('users')
    ->when($sortByVotes, function (Builder $query, bool $sortByVotes) {
        $query->orderBy('votes');
    }, function (Builder $query) {
        $query->orderBy('name');
    })
    ->get();
```

<a name="insert-statements"></a>
## Instruções Insert

O construtor de consultas também fornece um método `insert` que pode ser usado para inserir registros na tabela do banco de dados. O método `insert` aceita um array de nomes de colunas e valores:

```php
DB::table('users')->insert([
    'email' => 'kayla@example.com',
    'votes' => 0
]);
```

Você pode inserir vários registros de uma vez passando um array de arrays. Cada array representa um registro que deve ser inserido na tabela:

```php
DB::table('users')->insert([
    ['email' => 'picard@example.com', 'votes' => 0],
    ['email' => 'janeway@example.com', 'votes' => 0],
]);
```

O método `insertOrIgnore` ignorará erros ao inserir registros no banco de dados. Ao usar esse método, você deve saber que erros de registro duplicado serão ignorados e outros tipos de erros também poderão ser ignorados, dependendo do mecanismo do banco de dados. Por exemplo, `insertOrIgnore` irá [contornar o modo estrito do MySQL](https://dev.mysql.com/doc/refman/en/sql-mode.html#ignore-effect-on-execution):

```php
DB::table('users')->insertOrIgnore([
    ['id' => 1, 'email' => 'sisko@example.com'],
    ['id' => 2, 'email' => 'archer@example.com'],
]);
```

O método `insertUsing` inserirá novos registros na tabela usando uma subquery para determinar os dados que devem ser inseridos:

```php
DB::table('pruned_users')->insertUsing([
    'id', 'name', 'email', 'email_verified_at'
], DB::table('users')->select(
    'id', 'name', 'email', 'email_verified_at'
)->where('updated_at', '<=', now()->minus(months: 1)));
```

<a name="auto-incrementing-ids"></a>
#### IDs com Incremento Automático

Se a tabela tiver um id com incremento automático, use o método `insertGetId` para inserir um registro e, em seguida, recuperar o ID:

```php
$id = DB::table('users')->insertGetId(
    ['email' => 'john@example.com', 'votes' => 0]
);
```

> [!WARNING]
> Ao usar o PostgreSQL, o método `insertGetId` espera que a coluna com incremento automático se chame `id`. Se quiser recuperar o ID de uma "sequência" diferente, você pode passar o nome da coluna como segundo parâmetro para o método `insertGetId`.

<a name="upserts"></a>
### Upserts

O método `upsert` inserirá registros que não existem e atualizará os registros que já existem com novos valores que você pode especificar. O primeiro argumento do método consiste nos valores a serem inseridos ou atualizados, enquanto o segundo argumento lista a(s) coluna(s) que identificam exclusivamente os registros dentro da tabela associada. O terceiro e último argumento do método é um array de colunas que devem ser atualizadas se um registro correspondente já existir no banco de dados:

```php
DB::table('flights')->upsert(
    [
        ['departure' => 'Oakland', 'destination' => 'San Diego', 'price' => 99],
        ['departure' => 'Chicago', 'destination' => 'New York', 'price' => 150]
    ],
    ['departure', 'destination'],
    ['price']
);
```

No exemplo acima, o Laravel tentará inserir dois registros. Se um registro já existir com os mesmos valores das colunas `departure` e `destination`, o Laravel atualizará a coluna `price` desse registro.

> [!WARNING]
> Todos os bancos de dados, exceto o SQL Server, exigem que as colunas no segundo argumento do método `upsert` tenham um índice "primary" ou "unique". Além disso, os drivers de banco de dados MariaDB e MySQL ignoram o segundo argumento do método `upsert` e sempre usam os índices "primary" e "unique" da tabela para detectar registros existentes.

<a name="update-statements"></a>
## Instruções Update

Além de inserir registros no banco de dados, o construtor de consultas também pode atualizar registros existentes usando o método `update`. O método `update`, como o método `insert`, aceita um array de pares de coluna e valor indicando as colunas a serem atualizadas. O método `update` retorna o número de linhas afetadas. Você pode restringir a consulta `update` usando cláusulas `where`:

```php
$affected = DB::table('users')
    ->where('id', 1)
    ->update(['votes' => 1]);
```

<a name="update-or-insert"></a>
#### Atualizar ou Inserir

Às vezes, você pode querer atualizar um registro existente no banco de dados ou criá-lo se nenhum registro correspondente existir. Nesse cenário, o método `updateOrInsert` pode ser usado. O método `updateOrInsert` aceita dois argumentos: um array de condições pelas quais encontrar o registro e um array de pares de coluna e valor indicando as colunas a serem atualizadas.

O método `updateOrInsert` tentará localizar um registro correspondente no banco de dados usando os pares de coluna e valor do primeiro argumento. Se o registro existir, ele será atualizado com os valores do segundo argumento. Se o registro não puder ser encontrado, um novo registro será inserido com os atributos combinados de ambos os argumentos:

```php
DB::table('users')
    ->updateOrInsert(
        ['email' => 'john@example.com', 'name' => 'John'],
        ['votes' => '2']
    );
```

Você pode fornecer um closure ao método `updateOrInsert` para personalizar os atributos que são atualizados ou inseridos no banco de dados com base na existência de um registro correspondente:

```php
DB::table('users')->updateOrInsert(
    ['user_id' => $user_id],
    fn ($exists) => $exists ? [
        'name' => $data['name'],
        'email' => $data['email'],
    ] : [
        'name' => $data['name'],
        'email' => $data['email'],
        'marketable' => true,
    ],
);
```

<a name="updating-json-columns"></a>
### Atualizando Colunas JSON

Ao atualizar uma coluna JSON, você deve usar a sintaxe `->` para atualizar a chave apropriada no objeto JSON. Essa operação é suportada no MariaDB 10.3+, MySQL 5.7+ e PostgreSQL 9.5+:

```php
$affected = DB::table('users')
    ->where('id', 1)
    ->update(['options->enabled' => true]);
```

<a name="increment-and-decrement"></a>
### Incremento e Decremento

O construtor de consultas também fornece métodos convenientes para incrementar ou decrementar o valor de uma determinada coluna. Ambos os métodos aceitam pelo menos um argumento: a coluna a ser modificada. Um segundo argumento pode ser fornecido para especificar a quantidade pela qual a coluna deve ser incrementada ou decrementada:

```php
DB::table('users')->increment('votes');

DB::table('users')->increment('votes', 5);

DB::table('users')->decrement('votes');

DB::table('users')->decrement('votes', 5);
```

Se necessário, você também pode especificar colunas adicionais a serem atualizadas durante a operação de incremento ou decremento:

```php
DB::table('users')->increment('votes', 1, ['name' => 'John']);
```

Além disso, você pode incrementar ou decrementar várias colunas de uma vez usando os métodos `incrementEach` e `decrementEach`:

```php
DB::table('users')->incrementEach([
    'votes' => 5,
    'balance' => 100,
]);
```

<a name="delete-statements"></a>
## Instruções Delete

O método `delete` do construtor de consultas pode ser usado para excluir registros da tabela. O método `delete` retorna o número de linhas afetadas. Você pode restringir instruções `delete` adicionando cláusulas "where" antes de chamar o método `delete`:

```php
$deleted = DB::table('users')->delete();

$deleted = DB::table('users')->where('votes', '>', 100)->delete();
```

<a name="pessimistic-locking"></a>
## Bloqueio Pessimista

O construtor de consultas também inclui algumas funções para ajudar você a alcançar o "bloqueio pessimista" ao executar suas instruções `select`. Para executar uma instrução com um "lock compartilhado", você pode chamar o método `sharedLock`. Um lock compartilhado impede que as linhas selecionadas sejam modificadas até que sua transação seja confirmada:

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->sharedLock()
    ->get();
```

Como alternativa, você pode usar o método `lockForUpdate`. Um bloqueio "for update" impede que os registros selecionados sejam modificados ou selecionados com outro bloqueio compartilhado:

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->lockForUpdate()
    ->get();
```

Ao usar PostgreSQL, você pode usar o método `lockForNoKeyUpdate` para adquirir um bloqueio "for no key update" mais fraco. Esse bloqueio ainda impede que os registros selecionados sejam modificados, mas não impede inserções em outras tabelas cujas chaves estrangeiras fazem referência a esses registros. Em outros bancos de dados, esse método se comporta da mesma forma que `lockForUpdate`:

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->lockForNoKeyUpdate()
    ->get();
```

Embora não seja obrigatório, é recomendável envolver os bloqueios pessimistas em uma [transação](/docs/{{version}}/database#database-transactions). Isso garante que os dados recuperados permaneçam inalterados no banco de dados até que toda a operação seja concluída. Em caso de falha, a transação reverterá quaisquer alterações e liberará os bloqueios automaticamente:

```php
DB::transaction(function () {
    $sender = DB::table('users')
        ->lockForUpdate()
        ->find(1);

    $receiver = DB::table('users')
        ->lockForUpdate()
        ->find(2);

    if ($sender->balance < 100) {
        throw new RuntimeException('Balance too low.');
    }

    DB::table('users')
        ->where('id', $sender->id)
        ->update([
            'balance' => $sender->balance - 100
        ]);

    DB::table('users')
        ->where('id', $receiver->id)
        ->update([
            'balance' => $receiver->balance + 100
        ]);
});
```

<a name="reusable-query-components"></a>
## Componentes de Consulta Reutilizáveis

Se você tiver uma lógica de consulta repetida em toda a sua aplicação, poderá extrair a lógica para objetos reutilizáveis usando os métodos `tap` e `pipe` do construtor de consultas. Imagine que você tenha essas duas consultas diferentes na sua aplicação:

```php
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\DB;

$destination = $request->query('destination');

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) {
        $query->where('destination', $destination);
    })
    ->orderByDesc('price')
    ->get();

// ...

$destination = $request->query('destination');

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) {
        $query->where('destination', $destination);
    })
    ->where('user', $request->user()->id)
    ->orderBy('destination')
    ->get();
```

Você pode extrair o filtro de destino que é comum entre as consultas para um objeto reutilizável:

```php
<?php

namespace App\Scopes;

use Illuminate\Database\Query\Builder;

class DestinationFilter
{
    public function __construct(
        private ?string $destination,
    ) {
        //
    }

    public function __invoke(Builder $query): void
    {
        $query->when($this->destination, function (Builder $query) {
            $query->where('destination', $this->destination);
        });
    }
}
```

Em seguida, você pode usar o método `tap` do construtor de consultas para aplicar a lógica do objeto à consulta:

```php
use App\Scopes\DestinationFilter;
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\DB;

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) { // [tl! remove]
        $query->where('destination', $destination); // [tl! remove]
    }) // [tl! remove]
    ->tap(new DestinationFilter($destination)) // [tl! add]
    ->orderByDesc('price')
    ->get();

// ...

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) { // [tl! remove]
        $query->where('destination', $destination); // [tl! remove]
    }) // [tl! remove]
    ->tap(new DestinationFilter($destination)) // [tl! add]
    ->where('user', $request->user()->id)
    ->orderBy('destination')
    ->get();
```

<a name="query-pipes"></a>
#### Pipes de Consulta

O método `tap` sempre retornará o construtor de consultas. Se quiser extrair um objeto que executa a consulta e retorna outro valor, você pode usar o método `pipe`.

Considere o objeto de consulta a seguir, que contém a lógica compartilhada de [paginação](/docs/{{version}}/pagination) usada em toda uma aplicação. Ao contrário do `DestinationFilter`, que aplica condições à consulta, o objeto `Paginate` executa a consulta e retorna uma instância de paginador:

```php
<?php

namespace App\Scopes;

use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Database\Query\Builder;

class Paginate
{
    public function __construct(
        private string $sortBy = 'timestamp',
        private string $sortDirection = 'desc',
        private int $perPage = 25,
    ) {
        //
    }

    public function __invoke(Builder $query): LengthAwarePaginator
    {
        return $query->orderBy($this->sortBy, $this->sortDirection)
            ->paginate($this->perPage, pageName: 'p');
    }
}
```

Usando o método `pipe` do construtor de consultas, podemos aproveitar este objeto para aplicar nossa lógica de paginação compartilhada:

```php
$flights = DB::table('flights')
    ->tap(new DestinationFilter($destination))
    ->pipe(new Paginate);
```

<a name="debugging"></a>
## Depuração

Você pode usar os métodos `dd` e `dump` enquanto constrói uma consulta para despejar os bindings atuais da consulta e o SQL. O método `dd` exibirá as informações de depuração e, em seguida, interromperá a execução da requisição. O método `dump` exibirá as informações de depuração, mas permitirá que a execução continue:

```php
DB::table('users')->where('votes', '>', 100)->dd();

DB::table('users')->where('votes', '>', 100)->dump();
```

Os métodos `dumpRawSql` e `ddRawSql` podem ser invocados em uma consulta para despejar o SQL da consulta com todos os bindings de parâmetros devidamente substituídos:

```php
DB::table('users')->where('votes', '>', 100)->dumpRawSql();

DB::table('users')->where('votes', '>', 100)->ddRawSql();
```
