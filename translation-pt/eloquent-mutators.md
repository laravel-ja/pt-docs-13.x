# Eloquent: Mutadores e Conversão de Atributos

- [Introdução](#introduction)
- [Acessores e Mutadores](#accessors-and-mutators)
    - [Definindo um Acessor](#defining-an-accessor)
    - [Definindo um Mutador](#defining-a-mutator)
- [Conversão de Atributos](#attribute-casting)
    - [Conversão para Array e JSON](#array-and-json-casting)
    - [Conversão de Vetores](#vector-casting)
    - [Conversão Binária](#binary-casting)
    - [Conversão de Datas](#date-casting)
    - [Conversão de Enums](#enum-casting)
    - [Conversão Criptografada](#encrypted-casting)
    - [Conversão no Momento da Consulta](#query-time-casting)
- [Conversões Personalizadas](#custom-casts)
    - [Conversão de Objetos de Valor](#value-object-casting)
    - [Serialização de Array / JSON](#array-json-serialization)
    - [Conversão de Entrada](#inbound-casting)
    - [Parâmetros de Conversão](#cast-parameters)
    - [Comparando Valores Convertidos](#comparing-cast-values)
    - [Castables](#castables)

<a name="introduction"></a>
## Introdução

Acessores, mutadores e a conversão de atributos permitem transformar os valores de atributos do Eloquent ao recuperá-los ou defini-los em instâncias de modelo. Por exemplo, você pode usar o [encrypter do Laravel](/docs/{{version}}/encryption) para criptografar um valor enquanto ele é armazenado no banco de dados e, em seguida, descriptografar automaticamente o atributo ao acessá-lo em um modelo Eloquent. Ou você pode converter uma string JSON armazenada no seu banco de dados em um array quando ela é acessada por meio do seu modelo Eloquent.

<a name="accessors-and-mutators"></a>
## Acessores e Mutadores

<a name="defining-an-accessor"></a>
### Definindo um Acessor

Um acessor transforma o valor de um atributo do Eloquent quando ele é acessado. Para definir um acessor, crie um método protegido no seu modelo para representar o atributo acessível. Quando aplicável, o nome desse método deve corresponder à representação em "camel case" do atributo real do modelo subjacente / da coluna do banco de dados.

Neste exemplo, definiremos um acessor para o atributo `first_name`. O acessor será chamado automaticamente pelo Eloquent ao tentar recuperar o valor do atributo `first_name`. Todos os métodos de acessor / mutador de atributos devem declarar um type-hint de retorno de `Illuminate\Database\Eloquent\Casts\Attribute`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Get the user's first name.
     */
    protected function firstName(): Attribute
    {
        return Attribute::make(
            get: fn (string $value) => ucfirst($value),
        );
    }
}
```

Todos os métodos de acessor retornam uma instância de `Attribute`, que define como o atributo será acessado e, opcionalmente, mutado. Neste exemplo, estamos definindo apenas como o atributo será acessado. Para isso, fornecemos o argumento `get` ao construtor da classe `Attribute`.

Como você pode ver, o valor original da coluna é passado ao acessor, permitindo que você manipule e retorne esse valor. Para acessar o valor do acessor, basta acessar o atributo `first_name` em uma instância de modelo:

```php
use App\Models\User;

$user = User::find(1);

$firstName = $user->first_name;
```

> [!NOTE]
> Se você quiser que esses valores calculados sejam adicionados às representações em array / JSON do seu modelo, [você precisará anexá-los](/docs/{{version}}/eloquent-serialization#appending-values-to-json).

<a name="building-value-objects-from-multiple-attributes"></a>
#### Construindo Objetos de Valor a Partir de Vários Atributos

Às vezes, o seu acessor pode precisar transformar vários atributos do modelo em um único "objeto de valor". Para isso, o seu closure `get` pode aceitar um segundo argumento `$attributes`, que será fornecido automaticamente ao closure e conterá um array com todos os atributos atuais do modelo:

```php
use App\Support\Address;
use Illuminate\Database\Eloquent\Casts\Attribute;

/**
 * Interaja com o endereço do usuário
 */
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
    );
}
```

<a name="accessor-caching"></a>
#### Cache de Acessores

Ao retornar objetos de valor a partir de acessores, quaisquer alterações feitas no objeto de valor serão sincronizadas automaticamente de volta para o modelo antes que o modelo seja salvo. Isso é possível porque o Eloquent retém as instâncias retornadas pelos acessores, de modo que pode retornar a mesma instância toda vez que o acessor é invocado:

```php
use App\Models\User;

$user = User::find(1);

$user->address->lineOne = 'Updated Address Line 1 Value';
$user->address->lineTwo = 'Updated Address Line 2 Value';

$user->save();
```

No entanto, às vezes você pode querer ativar o cache para valores primitivos como strings e booleanos, principalmente se exigirem muito processamento. Para isso, você pode invocar o método `shouldCache` ao definir o seu acessor:

```php
protected function hash(): Attribute
{
    return Attribute::make(
        get: fn (string $value) => bcrypt(gzuncompress($value)),
    )->shouldCache();
}
```

Se você quiser desativar o comportamento de cache de objetos dos atributos, você pode invocar o método `withoutObjectCaching` ao definir o atributo:

```php
/**
 * Interaja com o endereço do usuário
 */
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
    )->withoutObjectCaching();
}
```

<a name="defining-a-mutator"></a>
### Definindo um Mutador

Um mutador transforma o valor de um atributo do Eloquent quando ele é definido. Para definir um mutador, você pode fornecer o argumento `set` ao definir o seu atributo. Vamos definir um mutador para o atributo `first_name`. Esse mutador será chamado automaticamente quando tentarmos definir o valor do atributo `first_name` no modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Interact with the user's first name.
     */
    protected function firstName(): Attribute
    {
        return Attribute::make(
            get: fn (string $value) => ucfirst($value),
            set: fn (string $value) => strtolower($value),
        );
    }
}
```

O closure do mutador receberá o valor que está sendo definido para o atributo, permitindo que você manipule esse valor e retorne o valor manipulado. Para usar o nosso mutador, basta definir o atributo `first_name` em um modelo Eloquent:

```php
use App\Models\User;

$user = User::find(1);

$user->first_name = 'Sally';
```

Neste exemplo, o callback `set` será chamado com o valor `Sally`. O mutador aplicará então a função `strtolower` ao nome e atribuirá o valor resultante ao array interno `$attributes` do modelo.

<a name="mutating-multiple-attributes"></a>
#### Mutando Vários Atributos

Às vezes, o seu mutador pode precisar definir vários atributos no modelo subjacente. Para isso, você pode retornar um array a partir do closure `set`. Cada chave no array deve corresponder a um atributo subjacente / coluna do banco de dados associada ao modelo:

```php
use App\Support\Address;
use Illuminate\Database\Eloquent\Casts\Attribute;

/**
 * Interaja com o endereço do usuário
 */
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
        set: fn (Address $value) => [
            'address_line_one' => $value->lineOne,
            'address_line_two' => $value->lineTwo,
        ],
    );
}
```

<a name="attribute-casting"></a>
## Conversão de Atributos

A conversão de atributos fornece funcionalidades semelhantes às dos acessores e mutadores sem exigir que você defina métodos adicionais no seu modelo. Em vez disso, o método `casts` do seu modelo oferece uma maneira conveniente de converter atributos para tipos de dados comuns.

O método `casts` deve retornar um array em que a chave é o nome do atributo que está sendo convertido e o valor é o tipo para o qual você deseja converter a coluna. Os tipos de conversão suportados são:

<div class="content-list" markdown="1">

- `array`
- `AsFluent::class`
- `AsStringable::class`
- `AsUri::class`
- `AsVector::class`
- `boolean`
- `collection`
- `date`
- `datetime`
- `immutable_date`
- `immutable_datetime`
- <code>decimal:&lt;precision&gt;</code>
- `double`
- `encrypted`
- `encrypted:array`
- `encrypted:collection`
- `encrypted:object`
- `float`
- `hashed`
- `integer`
- `object`
- `real`
- `string`
- `timestamp`

</div>

Para demonstrar a conversão de atributos, vamos converter o atributo `is_admin`, que é armazenado no nosso banco de dados como um inteiro (`0` ou `1`), em um valor booleano:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Obtenha os atributos que devem ser convertidos
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'is_admin' => 'boolean',
        ];
    }
}
```

Após definir a conversão, o atributo `is_admin` sempre será convertido para um booleano quando você acessá-lo, mesmo que o valor subjacente seja armazenado no banco de dados como um inteiro:

```php
$user = App\Models\User::find(1);

if ($user->is_admin) {
    // ...
}
```

Se você precisar adicionar uma nova conversão temporária em tempo de execução, você pode usar o método `mergeCasts`. Essas definições de conversão serão adicionadas a quaisquer conversões já definidas no modelo:

```php
$user->mergeCasts([
    'is_admin' => 'integer',
    'options' => 'object',
]);
```

> [!WARNING]
> Atributos que são `null` não serão convertidos. Além disso, você nunca deve definir uma conversão (ou um atributo) com o mesmo nome de um relacionamento, nem atribuir uma conversão à chave primária do modelo.

<a name="stringable-casting"></a>
#### Conversão para Stringable

Você pode usar a classe de conversão `Illuminate\Database\Eloquent\Casts\AsStringable` para converter um atributo do modelo em um [objeto fluente Illuminate\Support\Stringable](/docs/{{version}}/strings#fluent-strings-method-list):

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\AsStringable;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Obtenha os atributos que devem ser convertidos
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'directory' => AsStringable::class,
        ];
    }
}
```

<a name="array-and-json-casting"></a>
### Conversão para Array e JSON

A conversão `array` é especialmente útil ao trabalhar com colunas armazenadas como JSON serializado. Por exemplo, se o seu banco de dados tiver um tipo de campo `JSON` ou `TEXT` que contenha JSON serializado, adicionar a conversão `array` a esse atributo desserializará automaticamente o atributo em um array PHP quando você acessá-lo no seu modelo Eloquent:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Obtenha os atributos que devem ser convertidos
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'options' => 'array',
        ];
    }
}
```

Uma vez definida a conversão, você pode acessar o atributo `options` e ele será desserializado automaticamente do JSON em um array PHP. Quando você definir o valor do atributo `options`, o array fornecido será serializado automaticamente de volta em JSON para armazenamento:

```php
use App\Models\User;

$user = User::find(1);

$options = $user->options;

$options['key'] = 'value';

$user->options = $options;

$user->save();
```

Para atualizar um único campo de um atributo JSON com uma sintaxe mais enxuta, você pode [tornar o atributo passível de atribuição em massa](/docs/{{version}}/eloquent#mass-assignment-json-columns) e usar o operador `->` ao chamar o método `update`:

```php
$user = User::find(1);

$user->update(['options->key' => 'value']);
```

<a name="json-and-unicode"></a>
#### JSON e Unicode

Se você quiser armazenar um atributo de array como JSON com caracteres Unicode não escapados, você pode usar a conversão `json:unicode`:

```php
/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => 'json:unicode',
    ];
}
```

<a name="array-object-and-collection-casting"></a>
#### Conversão para ArrayObject e Collection

Embora a conversão `array` padrão seja suficiente para muitas aplicações, ela tem algumas desvantagens. Como a conversão `array` retorna um tipo primitivo, não é possível modificar um offset do array diretamente. Por exemplo, o código a seguir acionará um erro do PHP:

```php
$user = User::find(1);

$user->options['key'] = $value;
```

Para resolver isso, o Laravel oferece uma conversão `AsArrayObject` que converte o seu atributo JSON em uma classe [ArrayObject](https://www.php.net/manual/en/class.arrayobject.php). Esse recurso é implementado com base na [conversão personalizada](#custom-casts) do Laravel, que permite ao Laravel armazenar em cache e transformar o objeto mutado de forma inteligente, de modo que offsets individuais possam ser modificados sem acionar um erro do PHP. Para usar a conversão `AsArrayObject`, basta atribuí-la a um atributo:

```php
use Illuminate\Database\Eloquent\Casts\AsArrayObject;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsArrayObject::class,
    ];
}
```

Da mesma forma, o Laravel oferece uma conversão `AsCollection` que converte o seu atributo JSON em uma instância de [Collection](/docs/{{version}}/collections) do Laravel:

```php
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::class,
    ];
}
```

Por padrão, atribuir `null` a um atributo convertido com `AsArrayObject` ou `AsCollection` armazenará o valor JSON `null` no banco de dados. Se você quiser que valores `null` sejam armazenados como valores `NULL` nativos do SQL, você pode invocar o método `nullable` ao definir a conversão:

```php
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::nullable(),
    ];
}
```

O método `nullable` também pode ser combinado com uma classe de coleção personalizada:

```php
'options' => AsCollection::nullable(OptionCollection::class),
```

A conversão `AsArrayObject` também fornece um método `nullable` com o mesmo comportamento.

Se você quiser que a conversão `AsCollection` instancie uma classe de coleção personalizada em vez da classe de coleção base do Laravel, você pode fornecer o nome da classe da coleção como argumento de conversão:

```php
use App\Collections\OptionCollection;
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Obtenha os atributos que devem ser convertidos
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::using(OptionCollection::class),
    ];
}
```

O método `of` pode ser usado para indicar que os itens da coleção devem ser mapeados para uma determinada classe por meio do método [mapInto da coleção](/docs/{{version}}/collections#method-mapinto):

```php
use App\ValueObjects\Option;
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Obtenha os atributos que devem ser convertidos
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::of(Option::class)
    ];
}
```

Ao mapear coleções para objetos, o objeto deve implementar as interfaces `Illuminate\Contracts\Support\Arrayable` e `JsonSerializable` para definir como suas instâncias devem ser serializadas no banco de dados como JSON:

```php
<?php

namespace App\ValueObjects;

use Illuminate\Contracts\Support\Arrayable;
use JsonSerializable;

class Option implements Arrayable, JsonSerializable
{
    public string $name;
    public mixed $value;
    public bool $isLocked;

    /**
     * Crie uma nova instância de Option
     */
    public function __construct(array $data)
    {
        $this->name = $data['name'];
        $this->value = $data['value'];
        $this->isLocked = $data['is_locked'];
    }

    /**
     * Obtenha a instância como um array
     *
     * @return array{name: string, data: string, is_locked: bool}
     */
    public function toArray(): array
    {
        return [
            'name' => $this->name,
            'value' => $this->value,
            'is_locked' => $this->isLocked,
        ];
    }

    /**
     * Especifique os dados que devem ser serializados para JSON
     *
     * @return array{name: string, data: string, is_locked: bool}
     */
    public function jsonSerialize(): array
    {
        return $this->toArray();
    }
}
```

<a name="vector-casting"></a>
### Conversão de Vetores

Você pode usar a classe de conversão `Illuminate\Database\Eloquent\Casts\AsVector` para converter uma coluna de vetor do banco de dados em um array PHP e vice-versa:

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

/**
 * Obtenha os atributos que devem ser convertidos
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

Ao definir o atributo, a conversão aceita um array PHP ou uma instância `Arrayable`, como uma coleção do Laravel. Ao recuperar o atributo, a conversão retorna um array de floats.

<a name="binary-casting"></a>
### Conversão Binária

Se o seu modelo Eloquent tiver uma coluna `uuid` ou `ulid` do tipo [binário](/docs/{{version}}/migrations#column-method-binary), além da coluna de ID com incremento automático do seu modelo, você pode usar a conversão `AsBinary` para converter automaticamente o valor para sua representação binária e vice-versa:

```php
use Illuminate\Database\Eloquent\Casts\AsBinary;

/**
 * Obtenha os atributos que devem ser convertidos
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'uuid' => AsBinary::uuid(),
        'ulid' => AsBinary::ulid(),
    ];
}
```

Uma vez definida a conversão no modelo, você pode definir o valor do atributo UUID / ULID como uma instância de objeto ou uma string. O Eloquent converterá automaticamente o valor para a sua representação binária. Ao recuperar o valor do atributo, você sempre receberá uma string em texto simples:

```php
use Illuminate\Support\Str;

$user->uuid = Str::uuid();

return $user->uuid;

// "6e8cdeed-2f32-40bd-b109-1e4405be2140"
```

<a name="date-casting"></a>
### Conversão de Datas

Por padrão, o Eloquent converterá as colunas `created_at` e `updated_at` em instâncias de [Carbon](https://github.com/briannesbitt/Carbon), que estende a classe `DateTime` do PHP e fornece uma variedade de métodos úteis. Você pode converter atributos de data adicionais definindo conversões de data adicionais dentro do método `casts` do seu modelo. Normalmente, as datas devem ser convertidas usando os tipos de conversão `datetime` ou `immutable_datetime`.

Ao definir uma conversão `date` ou `datetime`, você também pode especificar o formato da data. Esse formato será usado quando o [modelo for serializado em um array ou JSON](/docs/{{version}}/eloquent-serialization):

```php
/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'created_at' => 'datetime:Y-m-d',
    ];
}
```

Quando uma coluna é convertida como data, você pode definir o valor do atributo correspondente do modelo como um timestamp UNIX, uma string de data (`Y-m-d`), uma string de data e hora ou uma instância de `DateTime` / `Carbon`. O valor da data será convertido corretamente e armazenado no seu banco de dados.

Você pode personalizar o formato de serialização padrão de todas as datas do seu modelo definindo um método `serializeDate` no seu modelo. Esse método não afeta como as suas datas são formatadas para armazenamento no banco de dados:

```php
/**
 * Prepare uma data para serialização em array / JSON
 */
protected function serializeDate(DateTimeInterface $date): string
{
    return $date->format('Y-m-d');
}
```

Para especificar o formato que deve ser usado ao armazenar as datas de um modelo no seu banco de dados, você deve usar o argumento `dateFormat` no atributo `Table` do seu modelo:

```php
use Illuminate\Database\Eloquent\Attributes\Table;

#[Table(dateFormat: 'U')]
class Flight extends Model
{
    // ...
}
```

<a name="date-casting-and-timezones"></a>
#### Conversão de Datas, Serialização e Fusos Horários

Por padrão, as conversões `date` e `datetime` serializarão as datas em uma string de data ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SS.uuuuuuZ`), independentemente do fuso horário especificado na opção de configuração `timezone` da sua aplicação. Recomendamos fortemente que você sempre use esse formato de serialização, assim como armazenar as datas da sua aplicação no fuso horário UTC, sem alterar a opção de configuração `timezone` da sua aplicação em relação ao seu valor padrão `UTC`. Usar consistentemente o fuso horário UTC em toda a sua aplicação fornecerá o máximo nível de interoperabilidade com outras bibliotecas de manipulação de datas escritas em PHP e JavaScript.

Se um formato personalizado for aplicado à conversão `date` ou `datetime`, como `datetime:Y-m-d H:i:s`, o fuso horário interno da instância Carbon será usado durante a serialização da data. Normalmente, esse será o fuso horário especificado na opção de configuração `timezone` da sua aplicação. No entanto, é importante observar que colunas `timestamp`, como `created_at` e `updated_at`, não seguem esse comportamento e são sempre formatadas em UTC, independentemente da configuração de fuso horário da aplicação.

<a name="enum-casting"></a>
### Conversão de Enums

O Eloquent também permite converter os valores dos seus atributos em [Enums](https://www.php.net/manual/en/language.enumerations.backed.php) do PHP. Para isso, você pode especificar o atributo e o enum que deseja converter no método `casts` do seu modelo:

```php
use App\Enums\ServerStatus;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'status' => ServerStatus::class,
    ];
}
```

Uma vez definida a conversão no seu modelo, o atributo especificado será automaticamente convertido para um enum e vice-versa quando você interagir com ele:

```php
if ($server->status == ServerStatus::Provisioned) {
    $server->status = ServerStatus::Ready;

    $server->save();
}
```

<a name="casting-arrays-of-enums"></a>
#### Convertendo Arrays de Enums

Às vezes, você pode precisar que o seu modelo armazene um array de valores de enum em uma única coluna. Para isso, você pode utilizar as conversões `AsEnumArrayObject` ou `AsEnumCollection` fornecidas pelo Laravel:

```php
use App\Enums\ServerStatus;
use Illuminate\Database\Eloquent\Casts\AsEnumCollection;

/**
 * Obtenha os atributos que devem ser convertidos
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'statuses' => AsEnumCollection::of(ServerStatus::class),
    ];
}
```

<a name="encrypted-casting"></a>
### Conversão Criptografada

A conversão `encrypted` criptografará o valor de um atributo do modelo usando os recursos de [criptografia](/docs/{{version}}/encryption) integrados do Laravel. Além disso, as conversões `encrypted:array`, `encrypted:collection`, `encrypted:object`, `AsEncryptedArrayObject` e `AsEncryptedCollection` funcionam como suas contrapartes não criptografadas; no entanto, como você pode esperar, o valor subjacente é criptografado quando armazenado no seu banco de dados.

Como o comprimento final do texto criptografado não é previsível e é mais longo do que seu equivalente em texto simples, certifique-se de que a coluna associada do banco de dados seja do tipo `TEXT` ou maior. Além disso, como os valores são criptografados no banco de dados, você não poderá consultar nem pesquisar valores de atributos criptografados.

<a name="key-rotation"></a>
#### Rotação de Chaves

Como você pode saber, o Laravel criptografa strings usando o valor de configuração `key` especificado no arquivo de configuração `app` da sua aplicação. Normalmente, esse valor corresponde ao valor da variável de ambiente `APP_KEY`. Se você precisar rotacionar a chave de criptografia da sua aplicação, você pode [fazê-lo de forma gradual](/docs/{{version}}/encryption#gracefully-rotating-encryption-keys).

<a name="query-time-casting"></a>
### Conversão no Momento da Consulta

Às vezes, você pode precisar aplicar conversões ao executar uma consulta, como ao selecionar um valor bruto de uma tabela. Por exemplo, considere a seguinte consulta:

```php
use App\Models\Post;
use App\Models\User;

$users = User::select([
    'users.*',
    'last_posted_at' => Post::selectRaw('MAX(created_at)')
        ->whereColumn('user_id', 'users.id')
])->get();
```

O atributo `last_posted_at` nos resultados dessa consulta será uma string simples. Seria maravilhoso se pudéssemos aplicar uma conversão `datetime` a esse atributo ao executar a consulta. Felizmente, podemos fazer isso usando o método `withCasts`:

```php
$users = User::select([
    'users.*',
    'last_posted_at' => Post::selectRaw('MAX(created_at)')
        ->whereColumn('user_id', 'users.id')
])->withCasts([
    'last_posted_at' => 'datetime'
])->get();
```

<a name="custom-casts"></a>
## Conversões Personalizadas

O Laravel tem uma variedade de tipos de conversão integrados e úteis; no entanto, ocasionalmente você pode precisar definir seus próprios tipos de conversão. Para criar uma conversão, execute o comando Artisan `make:cast`. A nova classe de conversão será colocada no seu diretório `app/Casts`:

```shell
php artisan make:cast AsJson
```

Todas as classes de conversão personalizadas implementam a interface `CastsAttributes`. As classes que implementam essa interface devem definir um método `get` e um método `set`. O método `get` é responsável por transformar um valor bruto do banco de dados em um valor convertido, enquanto o método `set` deve transformar um valor convertido em um valor bruto que possa ser armazenado no banco de dados. Como exemplo, reimplementaremos o tipo de conversão `json` integrado como um tipo de conversão personalizado:

```php
<?php

namespace App\Casts;

use Illuminate\Contracts\Database\Eloquent\CastsAttributes;
use Illuminate\Database\Eloquent\Model;

class AsJson implements CastsAttributes
{
    /**
     * Converta o valor fornecido
     *
     * @param  array<string, mixed>  $attributes
     * @return array<string, mixed>
     */
    public function get(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): array {
        return json_decode($value, true);
    }

    /**
     * Prepare o valor fornecido para armazenamento
     *
     * @param  array<string, mixed>  $attributes
     */
    public function set(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): string {
        return json_encode($value);
    }
}
```

Uma vez definido um tipo de conversão personalizado, você pode anexá-lo a um atributo do modelo usando o nome da sua classe:

```php
<?php

namespace App\Models;

use App\Casts\AsJson;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Obtenha os atributos que devem ser convertidos
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'options' => AsJson::class,
        ];
    }
}
```

<a name="value-object-casting"></a>
### Conversão de Objetos de Valor

Você não está limitado a converter valores para tipos primitivos. Você também pode converter valores para objetos. Definir conversões personalizadas que convertem valores para objetos é muito semelhante à conversão para tipos primitivos; no entanto, se o seu objeto de valor abranger mais de uma coluna do banco de dados, o método `set` deve retornar um array de pares chave / valor que serão usados para definir valores brutos e armazenáveis no modelo. Se o seu objeto de valor afetar apenas uma única coluna, você deve simplesmente retornar o valor armazenável.

Como exemplo, definiremos uma classe de conversão personalizada que converte vários valores do modelo em um único objeto de valor `Address`. Assumiremos que o objeto de valor `Address` tem duas propriedades públicas: `lineOne` e `lineTwo`:

```php
<?php

namespace App\Casts;

use App\ValueObjects\Address;
use Illuminate\Contracts\Database\Eloquent\CastsAttributes;
use Illuminate\Database\Eloquent\Model;
use InvalidArgumentException;

class AsAddress implements CastsAttributes
{
    /**
     * Converta o valor fornecido
     *
     * @param  array<string, mixed>  $attributes
     */
    public function get(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): Address {
        return new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two']
        );
    }

    /**
     * Prepare o valor fornecido para armazenamento
     *
     * @param  array<string, mixed>  $attributes
     * @return array<string, string>
     */
    public function set(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): array {
        if (! $value instanceof Address) {
            throw new InvalidArgumentException('The given value is not an Address instance.');
        }

        return [
            'address_line_one' => $value->lineOne,
            'address_line_two' => $value->lineTwo,
        ];
    }
}
```

Ao converter para objetos de valor, quaisquer alterações feitas no objeto de valor serão sincronizadas automaticamente de volta para o modelo antes que o modelo seja salvo:

```php
use App\Models\User;

$user = User::find(1);

$user->address->lineOne = 'Updated Address Value';

$user->save();
```

> [!NOTE]
> Se você planeja serializar seus modelos Eloquent contendo objetos de valor em JSON ou arrays, você deve implementar as interfaces `Illuminate\Contracts\Support\Arrayable` e `JsonSerializable` no objeto de valor.

<a name="value-object-caching"></a>
#### Cache de Objetos de Valor

Quando atributos que são convertidos para objetos de valor são resolvidos, eles são armazenados em cache pelo Eloquent. Portanto, a mesma instância de objeto será retornada se o atributo for acessado novamente.

Se você quiser desativar o comportamento de cache de objetos das classes de conversão personalizadas, você pode declarar uma propriedade pública `withoutObjectCaching` na sua classe de conversão personalizada:

```php
class AsAddress implements CastsAttributes
{
    public bool $withoutObjectCaching = true;

    // ...
}
```

<a name="array-json-serialization"></a>
### Serialização de Array / JSON

Ao converter um modelo Eloquent em um array ou JSON usando os métodos `toArray` e `toJson`, seus objetos de valor de conversão personalizada normalmente também serão serializados, desde que implementem as interfaces `Illuminate\Contracts\Support\Arrayable` e `JsonSerializable`. No entanto, ao usar objetos de valor fornecidos por bibliotecas de terceiros, você pode não ter a capacidade de adicionar essas interfaces ao objeto.

Portanto, você pode especificar que sua classe de conversão personalizada será responsável por serializar o objeto de valor. Para isso, sua classe de conversão personalizada deve implementar a interface `Illuminate\Contracts\Database\Eloquent\SerializesCastableAttributes`. Essa interface determina que sua classe deve conter um método `serialize` que deve retornar a forma serializada do seu objeto de valor:

```php
/**
 * Get the serialized representation of the value.
 *
 * @param  array<string, mixed>  $attributes
 */
public function serialize(
    Model $model,
    string $key,
    mixed $value,
    array $attributes,
): string {
    return (string) $value;
}
```

<a name="inbound-casting"></a>
### Conversão de Entrada

Ocasionalmente, você pode precisar escrever uma classe de conversão personalizada que transforme apenas os valores que estão sendo definidos no modelo e não execute nenhuma operação quando os atributos são recuperados do modelo.

Conversões personalizadas somente de entrada devem implementar a interface `CastsInboundAttributes`, que exige apenas a definição de um método `set`. O comando Artisan `make:cast` pode ser invocado com a opção `--inbound` para gerar uma classe de conversão somente de entrada:

```shell
php artisan make:cast AsHash --inbound
```

Um exemplo clássico de conversão somente de entrada é uma conversão de "hashing". Por exemplo, podemos definir uma conversão que aplica hash a valores de entrada por meio de um determinado algoritmo:

```php
<?php

namespace App\Casts;

use Illuminate\Contracts\Database\Eloquent\CastsInboundAttributes;
use Illuminate\Database\Eloquent\Model;

class AsHash implements CastsInboundAttributes
{
    /**
     * Crie uma nova instância da classe de conversão
     */
    public function __construct(
        protected string|null $algorithm = null,
    ) {}

    /**
     * Prepare o valor fornecido para armazenamento
     *
     * @param  array<string, mixed>  $attributes
     */
    public function set(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): string {
        return is_null($this->algorithm)
            ? bcrypt($value)
            : hash($this->algorithm, $value);
    }
}
```

<a name="cast-parameters"></a>
### Parâmetros de Conversão

Ao anexar uma conversão personalizada a um modelo, os parâmetros de conversão podem ser especificados separando-os do nome da classe usando um caractere `:` e delimitando vários parâmetros por vírgulas. Os parâmetros serão passados ao construtor da classe de conversão:

```php
/**
 * Obtenha os atributos que devem ser convertidos
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'secret' => AsHash::class.':sha256',
    ];
}
```

<a name="comparing-cast-values"></a>
### Comparando Valores Convertidos

Se você quiser definir como dois valores convertidos devem ser comparados para determinar se foram alterados, sua classe de conversão personalizada pode implementar a interface `Illuminate\Contracts\Database\Eloquent\ComparesCastableAttributes`. Isso permite que você tenha controle granular sobre quais valores o Eloquent considera alterados e, portanto, salva no banco de dados quando um modelo é atualizado.

Essa interface determina que sua classe deve conter um método `compare` que deve retornar `true` se os valores fornecidos forem considerados iguais:

```php
/**
 * Determine if the given values are equal.
 *
 * @param  \Illuminate\Database\Eloquent\Model  $model
 * @param  string  $key
 * @param  mixed  $firstValue
 * @param  mixed  $secondValue
 * @return bool
 */
public function compare(
    Model $model,
    string $key,
    mixed $firstValue,
    mixed $secondValue
): bool {
    return $firstValue === $secondValue;
}
```

<a name="castables"></a>
### Castables

Você pode querer permitir que os objetos de valor da sua aplicação definam suas próprias classes de conversão personalizadas. Em vez de anexar a classe de conversão personalizada ao seu modelo, você pode, alternativamente, anexar uma classe de objeto de valor que implementa a interface `Illuminate\Contracts\Database\Eloquent\Castable`:

```php
use App\ValueObjects\Address;

protected function casts(): array
{
    return [
        'address' => Address::class,
    ];
}
```

Objetos que implementam a interface `Castable` devem definir um método `castUsing` que retorna o nome da classe de conversão personalizada responsável por converter de e para a classe `Castable`:

```php
<?php

namespace App\ValueObjects;

use Illuminate\Contracts\Database\Eloquent\Castable;
use App\Casts\AsAddress;

class Address implements Castable
{
    /**
     * Get the name of the caster class to use when casting from / to this cast target.
     *
     * @param  array<string, mixed>  $arguments
     */
    public static function castUsing(array $arguments): string
    {
        return AsAddress::class;
    }
}
```

Ao usar classes `Castable`, você ainda pode fornecer argumentos na definição do método `casts`. Os argumentos serão passados ao método `castUsing`:

```php
use App\ValueObjects\Address;

protected function casts(): array
{
    return [
        'address' => Address::class.':argument',
    ];
}
```

<a name="anonymous-cast-classes"></a>
#### Castables e Classes de Conversão Anônimas

Ao combinar "castables" com as [classes anônimas](https://www.php.net/manual/en/language.oop5.anonymous.php) do PHP, você pode definir um objeto de valor e sua lógica de conversão como um único objeto castable. Para isso, retorne uma classe anônima a partir do método `castUsing` do seu objeto de valor. A classe anônima deve implementar a interface `CastsAttributes`:

```php
<?php

namespace App\ValueObjects;

use Illuminate\Contracts\Database\Eloquent\Castable;
use Illuminate\Contracts\Database\Eloquent\CastsAttributes;

class Address implements Castable
{
    // ...

    /**
     * Get the caster class to use when casting from / to this cast target.
     *
     * @param  array<string, mixed>  $arguments
     */
    public static function castUsing(array $arguments): CastsAttributes
    {
        return new class implements CastsAttributes
        {
            public function get(
                Model $model,
                string $key,
                mixed $value,
                array $attributes,
            ): Address {
                return new Address(
                    $attributes['address_line_one'],
                    $attributes['address_line_two']
                );
            }

            public function set(
                Model $model,
                string $key,
                mixed $value,
                array $attributes,
            ): array {
                return [
                    'address_line_one' => $value->lineOne,
                    'address_line_two' => $value->lineTwo,
                ];
            }
        };
    }
}
```
