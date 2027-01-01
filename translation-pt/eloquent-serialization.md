# Eloquent: Serialização

- [Introdução](#introduction)
- [Serializando Modelos e Coleções](#serializing-models-and-collections)
    - [Serializando para Arrays](#serializing-to-arrays)
    - [Serializando para JSON](#serializing-to-json)
- [Ocultando Atributos do JSON](#hiding-attributes-from-json)
- [Acrescentando Valores ao JSON](#appending-values-to-json)
- [Serialização de Datas](#date-serialization)

<a name="introduction"></a>
## Introdução

Ao criar APIs usando o Laravel, você frequentemente precisará converter seus modelos e relacionamentos em arrays ou JSON. O Eloquent inclui métodos convenientes para fazer essas conversões, bem como para controlar quais atributos são incluídos na representação serializada dos seus modelos.

> [!NOTE]
> Para uma maneira ainda mais robusta de lidar com a serialização JSON de modelos e coleções do Eloquent, consulte a documentação sobre [recursos de API do Eloquent](/docs/{{version}}/eloquent-resources).

<a name="serializing-models-and-collections"></a>
## Serializando Modelos e Coleções

<a name="serializing-to-arrays"></a>
### Serializando para Arrays

Para converter um modelo e seus [relacionamentos](/docs/{{version}}/eloquent-relationships) carregados para um array, você deve usar o método `toArray`. Esse método é recursivo, portanto todos os atributos e todos os relacionamentos (incluindo os relacionamentos dos relacionamentos) serão convertidos para arrays:

```php
use App\Models\User;

$user = User::with('roles')->first();

return $user->toArray();
```

O método `attributesToArray` pode ser usado para converter os atributos de um modelo para um array, mas não seus relacionamentos:

```php
$user = User::first();

return $user->attributesToArray();
```

Você também pode converter [coleções](/docs/{{version}}/eloquent-collections) inteiras de modelos para arrays chamando o método `toArray` na instância da coleção:

```php
$users = User::all();

return $users->toArray();
```

<a name="serializing-to-json"></a>
### Serializando para JSON

Para converter um modelo para JSON, você deve usar o método `toJson`. Como o `toArray`, o método `toJson` é recursivo, portanto todos os atributos e relacionamentos serão convertidos para JSON. Você também pode especificar quaisquer opções de codificação JSON que sejam [suportadas pelo PHP](https://secure.php.net/manual/en/function.json-encode.php):

```php
use App\Models\User;

$user = User::find(1);

return $user->toJson();

return $user->toJson(JSON_PRETTY_PRINT);
```

Como alternativa, você pode converter um modelo ou uma coleção para string, o que chamará automaticamente o método `toJson` no modelo ou na coleção:

```php
return (string) User::find(1);
```

Como os modelos e as coleções são convertidos para JSON quando convertidos para string, você pode retornar objetos do Eloquent diretamente das rotas ou dos controladores da sua aplicação. O Laravel serializará automaticamente seus modelos e coleções do Eloquent para JSON quando eles forem retornados de rotas ou controladores:

```php
Route::get('/users', function () {
    return User::all();
});
```

<a name="relationships"></a>
#### Relacionamentos

Quando um modelo do Eloquent é convertido para JSON, seus relacionamentos carregados serão incluídos automaticamente como atributos no objeto JSON. Além disso, embora os métodos de relacionamento do Eloquent sejam definidos usando nomes de métodos em "camel case", o atributo JSON de um relacionamento será em "snake case".

<a name="hiding-attributes-from-json"></a>
## Ocultando Atributos do JSON

Às vezes, você pode querer limitar os atributos, como senhas, incluídos na representação em array ou JSON do seu modelo. Para fazer isso, você pode usar o atributo `Hidden` no seu modelo. Os atributos listados no atributo `Hidden` não serão incluídos na representação serializada do seu modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Hidden;
use Illuminate\Database\Eloquent\Model;

#[Hidden(['password'])]
class User extends Model
{
    // ...
}
```


> [!NOTE]
> Para ocultar relacionamentos, adicione o nome do método do relacionamento ao atributo `Hidden` do modelo do Eloquent.

Como alternativa, você pode usar o atributo `Visible` para definir uma lista de "permissão" (allow) de atributos que devem ser incluídos na representação em array e JSON do seu modelo. Todos os atributos que não estiverem presentes no atributo `Visible` serão ocultados quando o modelo for convertido para array ou JSON:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Visible;
use Illuminate\Database\Eloquent\Model;

#[Visible(['first_name', 'last_name'])]
class User extends Model
{
    // ...
}
```

<a name="temporarily-modifying-attribute-visibility"></a>
#### Modificando Temporariamente a Visibilidade dos Atributos

Se você quiser tornar alguns atributos normalmente ocultos visíveis em uma determinada instância de modelo, você pode usar os métodos `makeVisible` ou `mergeVisible`. O método `makeVisible` retorna a instância do modelo:

```php
return $user->makeVisible('attribute')->toArray();

return $user->mergeVisible(['name', 'email'])->toArray();
```

Da mesma forma, se você quiser ocultar alguns atributos normalmente visíveis, você pode usar os métodos `makeHidden` ou `mergeHidden`:

```php
return $user->makeHidden('attribute')->toArray();

return $user->mergeHidden(['name', 'email'])->toArray();
```

Se você quiser substituir temporariamente todos os atributos visíveis ou ocultos, você pode usar os métodos `setVisible` e `setHidden`, respectivamente:

```php
return $user->setVisible(['id', 'name'])->toArray();

return $user->setHidden(['email', 'password', 'remember_token'])->toArray();
```

<a name="appending-values-to-json"></a>
## Acrescentando Valores ao JSON

Ocasionalmente, ao converter modelos para arrays ou JSON, você pode querer adicionar atributos que não tenham uma coluna correspondente no seu banco de dados. Para fazer isso, primeiro defina um [acessor](/docs/{{version}}/eloquent-mutators) para o valor:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Determine se o usuário é um administrador
     */
    protected function isAdmin(): Attribute
    {
        return new Attribute(
            get: fn () => 'yes',
        );
    }
}
```

Se você quiser que o acessor seja sempre acrescentado às representações em array e JSON do seu modelo, você pode usar o atributo `Appends` no seu modelo. Observe que os nomes dos atributos normalmente são referenciados usando sua representação serializada em "snake case", mesmo que o método PHP do acessor seja definido usando "camel case":

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Appends;
use Illuminate\Database\Eloquent\Model;

#[Appends(['is_admin'])]
class User extends Model
{
    // ...
}
```

Uma vez que o atributo tenha sido adicionado à lista `appends`, ele será incluído tanto na representação em array quanto na JSON do modelo. Os atributos no array `appends` também respeitarão as configurações `visible` e `hidden` definidas no modelo.

<a name="appending-at-run-time"></a>
#### Acrescentando em Tempo de Execução

Em tempo de execução, você pode instruir uma instância de modelo a acrescentar atributos adicionais usando os métodos `append` ou `mergeAppends`. Ou você pode usar o método `setAppends` para substituir todo o array de propriedades acrescentadas de uma determinada instância de modelo:

```php
return $user->append('is_admin')->toArray();

return $user->mergeAppends(['is_admin', 'status'])->toArray();

return $user->setAppends(['is_admin'])->toArray();
```

Da mesma forma, se você quiser remover todas as propriedades acrescentadas de um modelo, você pode usar o método `withoutAppends`:

```php
return $user->withoutAppends()->toArray();
```

<a name="date-serialization"></a>
## Serialização de Datas

<a name="customizing-the-default-date-format"></a>
#### Personalizando o Formato de Data Padrão

Você pode personalizar o formato de serialização padrão substituindo o método `serializeDate`. Esse método não afeta como suas datas são formatadas para armazenamento no banco de dados:

```php
/**
 * Prepare uma data para serialização em array / JSON
 */
protected function serializeDate(DateTimeInterface $date): string
{
    return $date->format('Y-m-d');
}
```

<a name="customizing-the-date-format-per-attribute"></a>
#### Personalizando o Formato de Data por Atributo

Você pode personalizar o formato de serialização de atributos de data individuais do Eloquent especificando o formato de data nas [declarações de conversão](/docs/{{version}}/eloquent-mutators#attribute-casting) do modelo:

```php
protected function casts(): array
{
    return [
        'birthday' => 'date:Y-m-d',
        'joined_at' => 'datetime:Y-m-d H:00',
    ];
}
```
