# Eloquent: Coleções

- [Introdução](#introduction)
- [Métodos Disponíveis](#available-methods)
- [Coleções Personalizadas](#custom-collections)

<a name="introduction"></a>
## Introdução

Todos os métodos do Eloquent que retornam mais de um resultado de modelo retornarão instâncias da classe `Illuminate\Database\Eloquent\Collection`, incluindo resultados obtidos pelo método `get` ou acessados por meio de um relacionamento. O objeto de coleção do Eloquent estende a [coleção base](/docs/{{version}}/collections) do Laravel, então herda naturalmente dezenas de métodos usados para trabalhar de forma fluente com o array subjacente de modelos do Eloquent. Não deixe de consultar a documentação das coleções do Laravel para aprender tudo sobre esses métodos úteis!

Todas as coleções também servem como iteradores, permitindo percorrê-las como se fossem arrays simples do PHP:

```php
use App\Models\User;

$users = User::where('active', 1)->get();

foreach ($users as $user) {
    echo $user->name;
}
```

No entanto, como mencionado anteriormente, as coleções são muito mais poderosas que arrays e expõem uma variedade de operações de mapeamento/redução que podem ser encadeadas usando uma interface intuitiva. Por exemplo, podemos remover todos os modelos inativos e, em seguida, reunir o primeiro nome de cada usuário restante:

```php
$names = User::all()->reject(function (User $user) {
    return $user->active === false;
})->map(function (User $user) {
    return $user->name;
});
```

<a name="eloquent-collection-conversion"></a>
#### Conversão de Coleção do Eloquent

Enquanto a maioria dos métodos de coleção do Eloquent retorna uma nova instância de uma coleção do Eloquent, os métodos `collapse`, `flatten`, `flip`, `keys`, `pluck` e `zip` retornam uma instância de [coleção base](/docs/{{version}}/collections). Da mesma forma, se uma operação `map` retornar uma coleção que não contém nenhum modelo do Eloquent, ela será convertida em uma instância de coleção base.

<a name="available-methods"></a>
## Métodos Disponíveis

Todas as coleções do Eloquent estendem o objeto de [coleção base](/docs/{{version}}/collections#available-methods) do Laravel; portanto, herdam todos os métodos poderosos fornecidos pela classe da coleção base.

Além disso, a classe `Illuminate\Database\Eloquent\Collection` fornece um superconjunto de métodos para auxiliar no gerenciamento de suas coleções de modelos. A maioria dos métodos retorna instâncias de `Illuminate\Database\Eloquent\Collection`; no entanto, alguns métodos, como `pluck`, retornam uma instância de `Illuminate\Support\Collection`.

<style>
    .collection-method-list > p {
        columns: 14.4em 1; -moz-columns: 14.4em 1; -webkit-columns: 14.4em 1;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

    .collection-method code {
        font-size: 14px;
    }

    .collection-method:not(.first-collection-method) {
        margin-top: 50px;
    }
</style>

<div class="collection-method-list" markdown="1">

[append](#method-append)
[contains](#method-contains)
[diff](#method-diff)
[except](#method-except)
[find](#method-find)
[findOrFail](#method-find-or-fail)
[fresh](#method-fresh)
[intersect](#method-intersect)
[load](#method-load)
[loadMissing](#method-loadMissing)
[modelKeys](#method-modelKeys)
[makeVisible](#method-makeVisible)
[makeHidden](#method-makeHidden)
[mergeVisible](#method-mergeVisible)
[mergeHidden](#method-mergeHidden)
[only](#method-only)
[partition](#method-partition)
[setAppends](#method-setAppends)
[setVisible](#method-setVisible)
[setHidden](#method-setHidden)
[toQuery](#method-toquery)
[unique](#method-unique)
[withoutAppends](#method-withoutAppends)

</div>

<a name="method-append"></a>
#### `append($attributes)` {.collection-method .first-collection-method}

O método `append` pode ser usado para indicar que um atributo deve ser [acrescentado](/docs/{{version}}/eloquent-serialization#appending-values-to-json) para cada modelo na coleção. Esse método aceita um array de atributos ou um único atributo:

```php
$users->append('team');

$users->append(['team', 'is_admin']);
```

<a name="method-contains"></a>
#### `contains($key, $operator = null, $value = null)` {.collection-method}

O método `contains` pode ser usado para determinar se uma determinada instância de modelo está contida na coleção. Esse método aceita uma chave primária ou uma instância de modelo:

```php
$users->contains(1);

$users->contains(User::find(1));
```

<a name="method-diff"></a>
#### `diff($items)` {.collection-method}

O método `diff` retorna todos os modelos que não estão presentes na coleção fornecida:

```php
use App\Models\User;

$users = $users->diff(User::whereIn('id', [1, 2, 3])->get());
```

<a name="method-except"></a>
#### `except($keys)` {.collection-method}

O método `except` retorna todos os modelos que não possuem as chaves primárias fornecidas:

```php
$users = $users->except([1, 2, 3]);
```

<a name="method-find"></a>
#### `find($key)` {.collection-method}

O método `find` retorna o modelo que possui uma chave primária correspondente à chave fornecida. Se `$key` for uma instância de modelo, `find` tentará retornar um modelo correspondente à chave primária. Se `$key` for um array de chaves, `find` retornará todos os modelos que possuem uma chave primária presente no array fornecido:

```php
$users = User::all();

$user = $users->find(1);
```

<a name="method-find-or-fail"></a>
#### `findOrFail($key)` {.collection-method}

O método `findOrFail` retorna o modelo que possui uma chave primária correspondente à chave fornecida ou lança uma exceção `Illuminate\Database\Eloquent\ModelNotFoundException` se nenhum modelo correspondente puder ser encontrado na coleção:

```php
$users = User::all();

$user = $users->findOrFail(1);
```

<a name="method-fresh"></a>
#### `fresh($with = [])` {.collection-method}

O método `fresh` recupera uma nova instância de cada modelo na coleção a partir do banco de dados. Além disso, quaisquer relacionamentos especificados serão carregados antecipadamente:

```php
$users = $users->fresh();

$users = $users->fresh('comments');
```

<a name="method-intersect"></a>
#### `intersect($items)` {.collection-method}

O método `intersect` retorna todos os modelos que também estão presentes na coleção fornecida:

```php
use App\Models\User;

$users = $users->intersect(User::whereIn('id', [1, 2, 3])->get());
```

<a name="method-load"></a>
#### `load($relations)` {.collection-method}

O método `load` carrega antecipadamente os relacionamentos fornecidos para todos os modelos na coleção:

```php
$users->load(['comments', 'posts']);

$users->load('comments.author');

$users->load(['comments', 'posts' => fn ($query) => $query->where('active', 1)]);
```

<a name="method-loadMissing"></a>
#### `loadMissing($relations)` {.collection-method}

O método `loadMissing` carrega antecipadamente os relacionamentos fornecidos para todos os modelos na coleção se os relacionamentos ainda não estiverem carregados:

```php
$users->loadMissing(['comments', 'posts']);

$users->loadMissing('comments.author');

$users->loadMissing(['comments', 'posts' => fn ($query) => $query->where('active', 1)]);
```

<a name="method-modelKeys"></a>
#### `modelKeys()` {.collection-method}

O método `modelKeys` retorna as chaves primárias de todos os modelos na coleção:

```php
$users->modelKeys();

// [1, 2, 3, 4, 5]
```

<a name="method-makeVisible"></a>
#### `makeVisible($attributes)` {.collection-method}

O método `makeVisible` [torna atributos visíveis](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json) que normalmente são "ocultos" em cada modelo na coleção:

```php
$users = $users->makeVisible(['address', 'phone_number']);
```

<a name="method-makeHidden"></a>
#### `makeHidden($attributes)` {.collection-method}

O método `makeHidden` [oculta atributos](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json) que normalmente são "visíveis" em cada modelo na coleção:

```php
$users = $users->makeHidden(['address', 'phone_number']);
```

<a name="method-mergeVisible"></a>
#### `mergeVisible($attributes)` {.collection-method}

O método `mergeVisible` [torna atributos adicionais visíveis](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json) mantendo os atributos visíveis existentes:

```php
$users = $users->mergeVisible(['middle_name']);
```

<a name="method-mergeHidden"></a>
#### `mergeHidden($attributes)` {.collection-method}

O método `mergeHidden` [oculta atributos adicionais](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json) mantendo os atributos ocultos existentes:

```php
$users = $users->mergeHidden(['last_login_at']);
```

<a name="method-only"></a>
#### `only($keys)` {.collection-method}

O método `only` retorna todos os modelos que possuem as chaves primárias fornecidas:

```php
$users = $users->only([1, 2, 3]);
```

<a name="method-partition"></a>
#### `partition` {.collection-method}

O método `partition` retorna uma instância de `Illuminate\Support\Collection` contendo instâncias de coleção `Illuminate\Database\Eloquent\Collection`:

```php
$partition = $users->partition(fn ($user) => $user->age > 18);

dump($partition::class);    // Illuminate\Support\Collection
dump($partition[0]::class); // Illuminate\Database\Eloquent\Collection
dump($partition[1]::class); // Illuminate\Database\Eloquent\Collection
```

<a name="method-setAppends"></a>
#### `setAppends($attributes)` {.collection-method}

O método `setAppends` substitui temporariamente todos os [atributos acrescentados](/docs/{{version}}/eloquent-serialization#appending-values-to-json) em cada modelo na coleção:

```php
$users = $users->setAppends(['is_admin']);
```

<a name="method-setVisible"></a>
#### `setVisible($attributes)` {.collection-method}

O método `setVisible` [substitui temporariamente](/docs/{{version}}/eloquent-serialization#temporarily-modifying-attribute-visibility) todos os atributos visíveis em cada modelo na coleção:

```php
$users = $users->setVisible(['id', 'name']);
```

<a name="method-setHidden"></a>
#### `setHidden($attributes)` {.collection-method}

O método `setHidden` [substitui temporariamente](/docs/{{version}}/eloquent-serialization#temporarily-modifying-attribute-visibility) todos os atributos ocultos em cada modelo na coleção:

```php
$users = $users->setHidden(['email', 'password', 'remember_token']);
```

<a name="method-toquery"></a>
#### `toQuery()` {.collection-method}

O método `toQuery` retorna uma instância do construtor de consultas do Eloquent contendo uma restrição `whereIn` sobre as chaves primárias do modelo da coleção:

```php
use App\Models\User;

$users = User::where('status', 'VIP')->get();

$users->toQuery()->update([
    'status' => 'Administrator',
]);
```

<a name="method-unique"></a>
#### `unique($key = null, $strict = false)` {.collection-method}

O método `unique` retorna todos os modelos únicos na coleção. Quaisquer modelos que possuam a mesma chave primária que a de outro modelo na coleção serão removidos:

```php
$users = $users->unique();
```

<a name="method-withoutAppends"></a>
#### `withoutAppends()` {.collection-method}

O método `withoutAppends` remove temporariamente todos os [atributos acrescentados](/docs/{{version}}/eloquent-serialization#appending-values-to-json) em cada modelo na coleção:

```php
$users = $users->withoutAppends();
```

<a name="custom-collections"></a>
## Coleções Personalizadas

Se você quiser usar um objeto `Collection` personalizado ao interagir com um determinado modelo, pode adicionar o atributo `CollectedBy` ao seu modelo:

```php
<?php

namespace App\Models;

use App\Support\UserCollection;
use Illuminate\Database\Eloquent\Attributes\CollectedBy;
use Illuminate\Database\Eloquent\Model;

#[CollectedBy(UserCollection::class)]
class User extends Model
{
    // ...
}
```

Como alternativa, você pode definir um método `newCollection` no seu modelo:

```php
<?php

namespace App\Models;

use App\Support\UserCollection;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Crie uma nova instância de Collection do Eloquent
     *
     * @param  array<int, \Illuminate\Database\Eloquent\Model>  $models
     * @return \Illuminate\Database\Eloquent\Collection<int, \Illuminate\Database\Eloquent\Model>
     */
    public function newCollection(array $models = []): Collection
    {
        $collection = new UserCollection($models);

        if (Model::isAutomaticallyEagerLoadingRelationships()) {
            $collection->withRelationshipAutoloading();
        }

        return $collection;
    }
}
```

Depois de definir um método `newCollection` ou adicionar o atributo `CollectedBy` ao seu modelo, você receberá uma instância da sua coleção personalizada sempre que o Eloquent normalmente retornaria uma instância de `Illuminate\Database\Eloquent\Collection`.

Se você quiser usar uma coleção personalizada para todos os modelos da sua aplicação, deve definir o método `newCollection` em uma classe de modelo base que seja estendida por todos os modelos da sua aplicação.
