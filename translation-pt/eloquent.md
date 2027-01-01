# Eloquent: Primeiros Passos

- [Introdução](#introduction)
- [Gerando Classes de Model](#generating-model-classes)
- [Convenções de Models do Eloquent](#eloquent-model-conventions)
    - [Nomes de Tabelas](#table-names)
    - [Chaves Primárias](#primary-keys)
    - [Chaves UUID e ULID](#uuid-and-ulid-keys)
    - [Timestamps](#timestamps)
    - [Conexões com o Banco de Dados](#database-connections)
    - [Valores Padrão de Atributos](#default-attribute-values)
    - [Atualizando Atributos Após Escritas](#refreshing-attributes-after-writes)
    - [Configurando a Rigorosidade do Eloquent](#configuring-eloquent-strictness)
- [Recuperando Models](#retrieving-models)
    - [Coleções](#collections)
    - [Processamento em Blocos de Resultados](#chunking-results)
    - [Chunking Usando Coleções Preguiçosas](#chunking-using-lazy-collections)
    - [Cursores](#cursors)
    - [Subconsultas Avançadas](#advanced-subqueries)
- [Recuperando Models Únicos / Agregados](#retrieving-single-models)
    - [Recuperando ou Criando Models](#retrieving-or-creating-models)
    - [Recuperando Agregados](#retrieving-aggregates)
- [Inserindo e Atualizando Models](#inserting-and-updating-models)
    - [Inserções](#inserts)
    - [Atualizações](#updates)
    - [Mass Assignment](#mass-assignment)
    - [Upserts](#upserts)
- [Excluindo Models](#deleting-models)
    - [Soft Delete](#soft-deleting)
    - [Consultando Models Excluídos Temporariamente](#querying-soft-deleted-models)
- [Poda de Models](#pruning-models)
- [Replicando Models](#replicating-models)
- [Escopos de Consulta](#query-scopes)
    - [Escopos Globais](#global-scopes)
    - [Escopos Locais](#local-scopes)
    - [Atributos Pendentes](#pending-attributes)
    - [Callbacks Pós-Consulta](#after-query-callbacks)
- [Comparando Models](#comparing-models)
- [Eventos](#events)
    - [Usando Closures](#events-using-closures)
    - [Observers](#observers)
    - [Silenciando Eventos](#muting-events)

<a name="introduction"></a>
## Introdução

O Laravel inclui o Eloquent, um mapeador objeto-relacional (ORM) que torna agradável interagir com o seu banco de dados. Ao usar o Eloquent, cada tabela do banco de dados tem um "Model" correspondente que é usado para interagir com essa tabela. Além de recuperar registros da tabela do banco de dados, os models do Eloquent também permitem inserir, atualizar e excluir registros da tabela.

> [!NOTE]
> Antes de começar, certifique-se de configurar uma conexão com o banco de dados no arquivo de configuração `config/database.php` da sua aplicação. Para saber mais sobre como configurar o seu banco de dados, consulte [a documentação de configuração do banco de dados](/docs/{{version}}/database#configuration).

<a name="generating-model-classes"></a>
## Gerando Classes de Modelo

Para começar, vamos criar um model do Eloquent. Os models geralmente ficam no diretório `app\Models` e estendem a classe `Illuminate\Database\Eloquent\Model`. Você pode usar o [comando Artisan](/docs/{{version}}/artisan) `make:model` para gerar um novo model:

```shell
php artisan make:model Flight
```

Se você quiser gerar uma [migração de banco de dados](/docs/{{version}}/migrations) ao gerar o model, pode usar a opção `--migration` ou `-m`:

```shell
php artisan make:model Flight --migration
```

Você pode gerar vários outros tipos de classes ao gerar um model, como factories, seeders, policies, controladores (controllers) e requisições de formulário (form requests). Além disso, essas opções podem ser combinadas para criar várias classes de uma só vez:

```shell
# Generate a model and a FlightFactory class...
php artisan make:model Flight --factory
php artisan make:model Flight -f

# Generate a model and a FlightSeeder class...
php artisan make:model Flight --seed
php artisan make:model Flight -s

# Generate a model and a FlightController class...
php artisan make:model Flight --controller
php artisan make:model Flight -c

# Generate a model, FlightController resource class, and form request classes...
php artisan make:model Flight --controller --resource --requests
php artisan make:model Flight -crR

# Generate a model and a FlightPolicy class...
php artisan make:model Flight --policy

# Generate a model and a migration, factory, seeder, and controller...
php artisan make:model Flight -mfsc

# Shortcut to generate a model, migration, factory, seeder, policy, controller, and form requests...
php artisan make:model Flight --all
php artisan make:model Flight -a

# Generate a pivot model...
php artisan make:model Member --pivot
php artisan make:model Member -p
```

<a name="inspecting-models"></a>
#### Inspecionando Models

Às vezes, pode ser difícil determinar todos os atributos e relacionamentos disponíveis de um model apenas examinando rapidamente o seu código. Em vez disso, tente o comando Artisan `model:show`, que oferece uma visão geral prática de todos os atributos e relacionamentos do model:

```shell
php artisan model:show Flight
```

<a name="eloquent-model-conventions"></a>
## Convenções de Models do Eloquent

Os models gerados pelo comando `make:model` serão colocados no diretório `app/Models`. Vamos examinar uma classe de model básica e discutir algumas das convenções principais do Eloquent:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Flight extends Model
{
    // ...
}
```

<a name="table-names"></a>
### Nomes de Tabelas

Depois de olhar rapidamente o exemplo acima, você pode ter notado que não dissemos ao Eloquent qual tabela do banco de dados corresponde ao nosso model `Flight`. Por convenção, o nome da classe em "snake case", no plural, será usado como nome da tabela, a menos que outro nome seja especificado explicitamente. Assim, neste caso, o Eloquent presumirá que o model `Flight` armazena registros na tabela `flights`, enquanto um model `AirTrafficController` armazenaria registros em uma tabela `air_traffic_controllers`.

Se a tabela do banco de dados correspondente ao seu model não seguir essa convenção, você pode especificar manualmente o nome da tabela do model usando o atributo `Table`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table('my_flights')]
class Flight extends Model
{
    // ...
}
```


<a name="primary-keys"></a>
### Chaves Primárias

O Eloquent também presumirá que cada tabela do banco de dados correspondente ao model tem uma coluna de chave primária chamada `id`. Se necessário, você pode especificar uma coluna diferente para servir como chave primária do seu model usando o argumento `key` no atributo `Table`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(key: 'flight_id')]
class Flight extends Model
{
    // ...
}
```

Além disso, o Eloquent presume que a chave primária é um valor inteiro com auto-incremento, o que significa que o Eloquent converterá automaticamente a chave primária para um inteiro. Se você deseja usar uma chave primária não incrementável ou não numérica, deve especificar os argumentos `keyType` e `incrementing` no atributo `Table`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(key: 'uuid', keyType: 'string', incrementing: false)]
class Flight extends Model
{
    // ...
}
```

Se você só precisar desativar os IDs com auto-incremento, pode usar o atributo `WithoutIncrementing`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\WithoutIncrementing;
use Illuminate\Database\Eloquent\Model;

#[WithoutIncrementing]
class Flight extends Model
{
    // ...
}
```

<a name="composite-primary-keys"></a>
#### Chaves Primárias "Compostas"

O Eloquent exige que cada model tenha pelo menos um "ID" que o identifique de forma única e possa servir como sua chave primária. Chaves primárias "compostas" não são suportadas pelos models do Eloquent. No entanto, você pode adicionar índices únicos adicionais de várias colunas às suas tabelas do banco de dados, além da chave primária que identifica os registros da tabela de forma única.

<a name="uuid-and-ulid-keys"></a>
### Chaves UUID e ULID

Em vez de usar inteiros com auto-incremento como chaves primárias do seu model do Eloquent, você pode usar UUIDs. UUIDs são identificadores alfanuméricos universalmente únicos com 36 caracteres.

Se você quiser que um model use uma chave UUID em vez de uma chave inteira com auto-incremento, pode usar a trait `Illuminate\Database\Eloquent\Concerns\HasUuids` no model. É claro que você deve garantir que o model tenha uma [coluna de chave primária do tipo UUID](/docs/{{version}}/migrations#column-method-uuid):

```php
use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Model;

class Article extends Model
{
    use HasUuids;

    // ...
}

$article = Article::create(['title' => 'Traveling to Europe']);

$article->id; // "018f2b5c-6a7f-7b12-9d6f-2f8a4e0c9c11"
```

Por padrão, a trait `HasUuids` gerará identificadores [UUIDv7](/docs/{{version}}/strings#method-str-uuid7) para os seus models. Esses UUIDs são mais eficientes para armazenamento indexado no banco de dados porque podem ser ordenados lexicograficamente.

Você pode substituir o processo de geração de UUIDs para um determinado model definindo um método `newUniqueId` no model. Além disso, você pode especificar quais colunas devem receber UUIDs definindo um método `uniqueIds` no model:

```php
use Ramsey\Uuid\Uuid;

/**
 * Generate a new UUID for the model.
 */
public function newUniqueId(): string
{
    return (string) Uuid::uuid4();
}

/**
 * Obtenha as colunas que devem receber um identificador exclusivo
 *
 * @return array<int, string>
 */
public function uniqueIds(): array
{
    return ['id', 'discount_code'];
}
```

Se quiser, você pode usar "ULIDs" em vez de UUIDs. ULIDs são semelhantes aos UUIDs; no entanto, têm apenas 26 caracteres. Como os UUIDs ordenados, os ULIDs podem ser ordenados lexicograficamente para uma indexação eficiente no banco de dados. Para usar ULIDs, você deve usar a trait `Illuminate\Database\Eloquent\Concerns\HasUlids` no seu model. Você também deve garantir que o model tenha uma [coluna de chave primária equivalente em ULID](/docs/{{version}}/migrations#column-method-ulid):

```php
use Illuminate\Database\Eloquent\Concerns\HasUlids;
use Illuminate\Database\Eloquent\Model;

class Article extends Model
{
    use HasUlids;

    // ...
}

$article = Article::create(['title' => 'Traveling to Asia']);

$article->id; // "01gd4d3tgrrfqeda94gdbtdk5c"
```

<a name="timestamps"></a>
### Timestamps

Por padrão, o Eloquent espera que existam colunas `created_at` e `updated_at` na tabela do banco de dados correspondente ao seu model. O Eloquent define automaticamente os valores dessas colunas quando os models são criados ou atualizados. Se você não quiser que essas colunas sejam gerenciadas automaticamente pelo Eloquent, pode definir `timestamps` como `false` no atributo `Table` do seu model:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(timestamps: false)]
class Flight extends Model
{
    // ...
}
```

Se você só precisar desativar os timestamps, pode usar o atributo `WithoutTimestamps`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\WithoutTimestamps;
use Illuminate\Database\Eloquent\Model;

#[WithoutTimestamps]
class Flight extends Model
{
    // ...
}
```

Se você precisar personalizar o formato dos timestamps do seu model, pode usar o argumento `dateFormat` no atributo `Table`. Isso determina como os atributos de data são armazenados no banco de dados:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(dateFormat: 'U')]
class Flight extends Model
{
    // ...
}
```

Se você só precisar definir um formato de data, pode usar o atributo `DateFormat`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\DateFormat;
use Illuminate\Database\Eloquent\Model;

#[DateFormat('U')]
class Flight extends Model
{
    // ...
}
```

Se você precisar personalizar os nomes das colunas usadas para armazenar os timestamps, pode definir as constantes `CREATED_AT` e `UPDATED_AT` no seu model:

```php
<?php

class Flight extends Model
{
    /**
     * The name of the "created at" column.
     *
     * @var string|null
     */
    public const CREATED_AT = 'creation_date';

    /**
     * The name of the "updated at" column.
     *
     * @var string|null
     */
    public const UPDATED_AT = 'updated_date';
}
```

Se você quiser realizar operações no model sem que o timestamp `updated_at` do model seja modificado, pode operar no model dentro de uma closure passada ao método `withoutTimestamps`:

```php
Model::withoutTimestamps(fn () => $post->increment('reads'));
```

<a name="database-connections"></a>
### Conexões com o Banco de Dados

Por padrão, todos os models do Eloquent usarão a conexão padrão do banco de dados configurada para a sua aplicação. Se você quiser especificar uma conexão diferente que deve ser usada ao interagir com um determinado model, pode usar o atributo `Connection`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Connection;
use Illuminate\Database\Eloquent\Model;

#[Connection('mysql')]
class Flight extends Model
{
    // ...
}
```

<a name="default-attribute-values"></a>
### Valores Padrão de Atributos

Por padrão, um model recém-criado não conterá nenhum valor de atributo. Se você quiser definir os valores padrão para alguns atributos do seu model, pode definir uma propriedade `$attributes` no seu model. Os valores de atributos colocados no array `$attributes` devem estar no seu formato bruto e "armazenável", como se acabassem de ser lidos do banco de dados:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Flight extends Model
{
    /**
     * Os valores padrão do modelo para atributos
     *
     * @var array<string, mixed>
     */
    protected $attributes = [
        'options' => '[]',
        'delayed' => false,
    ];
}
```

<a name="refreshing-attributes-after-writes"></a>
### Atualizando Atributos Após Escritas

Se o seu banco de dados contiver colunas geradas, você pode configurar o Eloquent para atualizar atributos específicos após um model ser inserido ou atualizado. Para isso, defina o atributo `Refreshes` no seu model:

```php
use Illuminate\Database\Eloquent\Attributes\Refreshes;

#[Refreshes('name')]
class User extends Model
{
    // ...
}
```

Você pode especificar vários atributos como um array:

```php
#[Refreshes(['name', 'slug'])]
```

Depois que o model for gravado, os atributos configurados serão atualizados a partir do banco de dados.

<a name="configuring-eloquent-strictness"></a>
### Configurando a Rigorosidade do Eloquent

O Laravel oferece vários métodos que permitem configurar o comportamento e a "rigorosidade" do Eloquent em diversas situações.

Primeiro, o método `preventLazyLoading` aceita um argumento booleano opcional que indica se o carregamento preguiçoso (lazy loading) deve ser impedido. Por exemplo, talvez você queira desativar o lazy loading apenas em ambientes que não são de produção, para que o seu ambiente de produção continue funcionando normalmente mesmo se um relacionamento com carregamento preguiçoso estiver presente acidentalmente no código de produção. Normalmente, esse método deve ser invocado no método `boot` do `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Model::preventLazyLoading(! $this->app->isProduction());
}
```

Também, você pode instruir o Laravel a lançar uma exceção ao tentar preencher um atributo não preenchível invocando o método `preventSilentlyDiscardingAttributes`. Isso pode ajudar a evitar erros inesperados durante o desenvolvimento local ao tentar definir um atributo que não foi adicionado ao array `fillable` do model:

```php
Model::preventSilentlyDiscardingAttributes(! $this->app->isProduction());
```

<a name="retrieving-models"></a>
## Recuperando Models

Depois de criar um model e [sua tabela do banco de dados associada](/docs/{{version}}/migrations#generating-migrations), você está pronto para começar a recuperar dados do seu banco de dados. Você pode pensar em cada model do Eloquent como um poderoso [construtor de consultas](/docs/{{version}}/queries) que permite consultar fluentemente a tabela do banco de dados associada ao model. O método `all` do model recuperará todos os registros da tabela do banco de dados associada ao model:

```php
use App\Models\Flight;

foreach (Flight::all() as $flight) {
    echo $flight->name;
}
```

<a name="building-queries"></a>
#### Construindo Consultas

O método `all` do Eloquent retornará todos os resultados da tabela do model. No entanto, como cada model do Eloquent funciona como um [construtor de consultas](/docs/{{version}}/queries), você pode adicionar restrições adicionais às consultas e então invocar o método `get` para recuperar os resultados:

```php
$flights = Flight::where('active', 1)
    ->orderBy('name')
    ->limit(10)
    ->get();
```

> [!NOTE]
> Como os models do Eloquent são construtores de consultas (query builders), você deve revisar todos os métodos fornecidos pelo [construtor de consultas](/docs/{{version}}/queries) do Laravel. Você pode usar qualquer um desses métodos ao escrever suas consultas do Eloquent.

<a name="refreshing-models"></a>
#### Atualizando Models

Se você já tiver uma instância de um model do Eloquent que foi recuperada do banco de dados, pode "atualizar" o model usando os métodos `fresh` e `refresh`. O método `fresh` recuperará novamente o model do banco de dados. A instância existente do model não será afetada:

```php
$flight = Flight::where('number', 'FR 900')->first();

$freshFlight = $flight->fresh();
```

O método `refresh` reidratará o model existente usando dados atualizados do banco de dados. Além disso, todos os seus relacionamentos carregados também serão atualizados:

```php
$flight = Flight::where('number', 'FR 900')->first();

$flight->number = 'FR 456';

$flight->refresh();

$flight->number; // "FR 900"
```

Se você precisar atualizar um model e adquirir um bloqueio pessimista dentro de uma transação, pode usar o método `refreshForUpdate`. Esse método recarrega o model usando um bloqueio `FOR UPDATE`:

```php
DB::transaction(function () use ($flight) {
    $flight->refreshForUpdate();

    // Update the locked model...
});
```

<a name="collections"></a>
### Coleções

Como vimos, métodos do Eloquent como `all` e `get` recuperam vários registros do banco de dados. No entanto, esses métodos não retornam um array PHP simples. Em vez disso, uma instância de `Illuminate\Database\Eloquent\Collection` é retornada.

A classe `Collection` do Eloquent estende a classe base `Illuminate\Support\Collection` do Laravel, que fornece [uma variedade de métodos úteis](/docs/{{version}}/collections#available-methods) para interagir com coleções de dados. Por exemplo, o método `reject` pode ser usado para remover models de uma coleção com base nos resultados de uma closure invocada:

```php
$flights = Flight::where('destination', 'Paris')->get();

$flights = $flights->reject(function (Flight $flight) {
    return $flight->cancelled;
});
```

Além dos métodos fornecidos pela classe base de coleção do Laravel, a classe de coleção do Eloquent fornece [alguns métodos extras](/docs/{{version}}/eloquent-collections#available-methods) que são destinados especificamente a interagir com coleções de models do Eloquent.

Como todas as coleções do Laravel implementam as interfaces iteráveis do PHP, você pode percorrer coleções como se fossem um array:

```php
foreach ($flights as $flight) {
    echo $flight->name;
}
```

<a name="chunking-results"></a>
### Processamento em Blocos de Resultados

Sua aplicação pode ficar sem memória se você tentar carregar dezenas de milhares de registros do Eloquent por meio dos métodos `all` ou `get`. Em vez de usar esses métodos, o método `chunk` pode ser usado para processar um grande número de models com mais eficiência.

O método `chunk` recuperará um subconjunto de models do Eloquent, passando-os para uma closure para processamento. Como apenas o bloco atual de models do Eloquent é recuperado por vez, o método `chunk` proporcionará um uso de memória significativamente menor ao trabalhar com um grande número de models:

```php
use App\Models\Flight;
use Illuminate\Database\Eloquent\Collection;

Flight::chunk(200, function (Collection $flights) {
    foreach ($flights as $flight) {
        // ...
    }
});
```

O primeiro argumento passado ao método `chunk` é o número de registros que você deseja receber por "bloco" (chunk). A closure passada como segundo argumento será invocada para cada bloco recuperado do banco de dados. Uma consulta ao banco de dados será executada para recuperar cada bloco de registros passado para a closure.

Se você estiver filtrando os resultados do método `chunk` com base em uma coluna que também atualizará enquanto percorre os resultados, deve usar o método `chunkById`. Usar o método `chunk` nesses cenários pode levar a resultados inesperados e inconsistentes. Internamente, o método `chunkById` sempre recuperará models com uma coluna `id` maior que a do último model do bloco anterior:

```php
Flight::where('departed', true)
    ->chunkById(200, function (Collection $flights) {
        $flights->each->update(['departed' => false]);
    }, column: 'id');
```

Como os métodos `chunkById` e `lazyById` adicionam suas próprias condições "where" à consulta que está sendo executada, você normalmente deve [agrupar logicamente](/docs/{{version}}/queries#logical-grouping) suas próprias condições dentro de uma closure:

```php
Flight::where(function ($query) {
    $query->where('delayed', true)->orWhere('cancelled', true);
})->chunkById(200, function (Collection $flights) {
    $flights->each->update([
        'departed' => false,
        'cancelled' => true
    ]);
}, column: 'id');
```

<a name="chunking-using-lazy-collections"></a>
### Processamento em Blocos Usando Coleções Preguiçosas

O método `lazy` funciona de forma semelhante ao [método `chunk`](#chunking-results) no sentido de que, por trás dos panos, ele executa a consulta em blocos. No entanto, em vez de passar cada bloco diretamente para um callback como está, o método `lazy` retorna uma [LazyCollection](/docs/{{version}}/collections#lazy-collections) achatada de models do Eloquent, o que permite interagir com os resultados como um único fluxo (stream):

```php
use App\Models\Flight;

foreach (Flight::lazy() as $flight) {
    // ...
}
```

Se você estiver filtrando os resultados do método `lazy` com base em uma coluna que também atualizará enquanto percorre os resultados, deve usar o método `lazyById`. Internamente, o método `lazyById` sempre recuperará models com uma coluna `id` maior que a do último model do bloco anterior:

```php
Flight::where('departed', true)
    ->lazyById(200, column: 'id')
    ->each->update(['departed' => false]);
```

Você pode filtrar os resultados com base na ordem decrescente do `id` usando o método `lazyByIdDesc`.

<a name="cursors"></a>
### Cursores

De forma semelhante ao método `lazy`, o método `cursor` pode ser usado para reduzir significativamente o consumo de memória da sua aplicação ao percorrer dezenas de milhares de registros de models do Eloquent.

O método `cursor` executará apenas uma única consulta ao banco de dados; no entanto, os models individuais do Eloquent não serão hidratados até que sejam realmente percorridos. Portanto, apenas um model do Eloquent é mantido em memória por vez enquanto você percorre o cursor.

> [!WARNING]
> Como o método `cursor` mantém apenas um único model do Eloquent em memória por vez, ele não pode carregar relacionamentos antecipadamente (eager loading). Se você precisar carregar relacionamentos antecipadamente, considere usar [o método `lazy`](#chunking-using-lazy-collections) em vez disso.

Internamente, o método `cursor` usa [generators](https://www.php.net/manual/en/language.generators.overview.php) do PHP para implementar essa funcionalidade:

```php
use App\Models\Flight;

foreach (Flight::where('destination', 'Zurich')->cursor() as $flight) {
    // ...
}
```

O método `cursor` retorna uma instância de `Illuminate\Support\LazyCollection`. [Coleções preguiçosas](/docs/{{version}}/collections#lazy-collections) permitem que você use muitos dos métodos de coleção disponíveis nas coleções típicas do Laravel enquanto carrega apenas um model por vez na memória:

```php
use App\Models\User;

$users = User::cursor()->filter(function (User $user) {
    return $user->id > 500;
});

foreach ($users as $user) {
    echo $user->id;
}
```

Embora o método `cursor` use muito menos memória do que uma consulta normal (mantendo apenas um único model do Eloquent em memória por vez), ele ainda acabará ficando sem memória. Isso se deve ao fato de que [o driver PDO do PHP armazena internamente em cache todos os resultados brutos de consultas no seu buffer](https://www.php.net/manual/en/mysqlinfo.concepts.buffering.php). Se você estiver lidando com um número muito grande de registros do Eloquent, considere usar [o método `lazy`](#chunking-using-lazy-collections) em vez disso.

<a name="advanced-subqueries"></a>
### Subconsultas Avançadas

<a name="subquery-selects"></a>
#### Seleções em Subconsultas

O Eloquent também oferece suporte avançado a subconsultas, que permite recuperar informações de tabelas relacionadas em uma única consulta. Por exemplo, vamos imaginar que temos uma tabela de destinos de voos (`destinations`) e uma tabela de voos (`flights`) para esses destinos. A tabela `flights` contém uma coluna `arrived_at` que indica quando o voo chegou ao destino.

Usando a funcionalidade de subconsultas disponível nos métodos `select` e `addSelect` do construtor de consultas, podemos selecionar todos os `destinations` e o nome do voo que chegou mais recentemente àquele destino usando uma única consulta:

```php
use App\Models\Destination;
use App\Models\Flight;

return Destination::addSelect(['last_flight' => Flight::select('name')
    ->whereColumn('destination_id', 'destinations.id')
    ->orderByDesc('arrived_at')
    ->limit(1)
])->get();
```

<a name="subquery-ordering"></a>
#### Ordenação em Subconsultas

Além disso, a função `orderBy` do construtor de consultas suporta subconsultas. Continuando com o nosso exemplo de voos, podemos usar essa funcionalidade para ordenar todos os destinos com base em quando o último voo chegou àquele destino. Novamente, isso pode ser feito enquanto executa uma única consulta ao banco de dados:

```php
return Destination::orderByDesc(
    Flight::select('arrived_at')
        ->whereColumn('destination_id', 'destinations.id')
        ->orderByDesc('arrived_at')
        ->limit(1)
)->get();
```

<a name="retrieving-single-models"></a>
## Recuperando Models Únicos / Agregados

Além de recuperar todos os registros que correspondem a uma determinada consulta, você também pode recuperar registros únicos usando os métodos `find`, `first` ou `firstWhere`. Em vez de retornar uma coleção de models, esses métodos retornam uma única instância de model:

```php
use App\Models\Flight;

// Retrieve a model by its primary key...
$flight = Flight::find(1);

// Retrieve the first model matching the query constraints...
$flight = Flight::where('active', 1)->first();

// Alternative to retrieving the first model matching the query constraints...
$flight = Flight::firstWhere('active', 1);
```

Às vezes, você pode querer realizar outra ação se nenhum resultado for encontrado. Os métodos `findOr` e `firstOr` retornarão uma única instância de model ou, se nenhum resultado for encontrado, executarão a closure fornecida. O valor retornado pela closure será considerado o resultado do método:

```php
$flight = Flight::findOr(1, function () {
    // ...
});

$flight = Flight::where('legs', '>', 3)->firstOr(function () {
    // ...
});
```

<a name="retrieving-single-column-values"></a>
#### Recuperando Valores de uma Única Coluna

Se você não precisar de um model inteiro, pode recuperar o valor de uma única coluna do primeiro model que corresponde à consulta usando o método `value`. Se nenhum model correspondente for encontrado, `null` será retornado:

```php
$name = Flight::where('active', 1)->value('name');
```

O método `valueOrFail` se comporta como `value`; no entanto, se nenhum resultado for encontrado, um `Illuminate\Database\Eloquent\ModelNotFoundException` será lançado:

```php
$name = Flight::where('active', 1)->valueOrFail('name');
```

O método `soleValue` recupera o valor da coluna somente se exatamente um model corresponder à consulta. Se nenhum resultado for encontrado, um `Illuminate\Database\Eloquent\ModelNotFoundException` será lançado. Se mais de um model corresponder, um `Illuminate\Database\MultipleRecordsFoundException` será lançado:

```php
$name = Flight::where('number', 'FR 900')->soleValue('name');
```

<a name="not-found-exceptions"></a>
#### Exceções de Não Encontrado

Às vezes, você pode querer lançar uma exceção se um model não for encontrado. Isso é particularmente útil em rotas ou controladores (controllers). Os métodos `findOrFail` e `firstOrFail` recuperarão o primeiro resultado da consulta; no entanto, se nenhum resultado for encontrado, um `Illuminate\Database\Eloquent\ModelNotFoundException` será lançado:

```php
$flight = Flight::findOrFail(1);

$flight = Flight::where('legs', '>', 3)->firstOrFail();
```

Se o `ModelNotFoundException` não for capturado, uma resposta HTTP 404 será automaticamente enviada de volta ao cliente:

```php
use App\Models\Flight;

Route::get('/api/flights/{id}', function (string $id) {
    return Flight::findOrFail($id);
});
```

<a name="retrieving-or-creating-models"></a>
### Recuperando ou Criando Models

O método `firstOrCreate` tentará localizar um registro do banco de dados usando os pares coluna/valor fornecidos. Se o model não puder ser encontrado no banco de dados, um registro será inserido com os atributos resultantes da mesclagem do primeiro argumento em array com o segundo argumento em array opcional.

O método `firstOrNew`, como `firstOrCreate`, tentará localizar um registro no banco de dados que corresponda aos atributos fornecidos. No entanto, se um model não for encontrado, uma nova instância de model será retornada. Note que o model retornado por `firstOrNew` ainda não foi persistido no banco de dados. Você precisará chamar manualmente o método `save` para persistí-lo:

```php
use App\Models\Flight;

// Retrieve flight by name or create it if it doesn't exist...
$flight = Flight::firstOrCreate([
    'name' => 'London to Paris'
]);

// Retrieve flight by name or create it with the name, delayed, and arrival_time attributes...
$flight = Flight::firstOrCreate(
    ['name' => 'London to Paris'],
    ['delayed' => 1, 'arrival_time' => '11:30']
);

// Retrieve flight by name or instantiate a new Flight instance...
$flight = Flight::firstOrNew([
    'name' => 'London to Paris'
]);

// Retrieve flight by name or instantiate with the name, delayed, and arrival_time attributes...
$flight = Flight::firstOrNew(
    ['name' => 'Tokyo to Sydney'],
    ['delayed' => 1, 'arrival_time' => '11:30']
);
```

<a name="retrieving-aggregates"></a>
### Recuperando Agregados

Ao interagir com models do Eloquent, você também pode usar os métodos `count`, `sum`, `max` e outros [métodos de agregação](/docs/{{version}}/queries#aggregates) fornecidos pelo [construtor de consultas](/docs/{{version}}/queries) do Laravel. Como você pode imaginar, esses métodos retornam um valor escalar em vez de uma instância de model do Eloquent:

```php
$count = Flight::where('active', 1)->count();

$max = Flight::where('active', 1)->max('price');
```

<a name="inserting-and-updating-models"></a>
## Inserindo e Atualizando Models

<a name="inserts"></a>
### Inserções

É claro que, ao usar o Eloquent, não precisamos apenas recuperar models do banco de dados. Também precisamos inserir novos registros. Felizmente, o Eloquent torna isso simples. Para inserir um novo registro no banco de dados, você deve criar uma nova instância de model e definir atributos no model. Em seguida, chame o método `save` na instância do model:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Flight;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class FlightController extends Controller
{
    /**
     * Armazene um novo voo no banco de dados
     */
    public function store(Request $request): RedirectResponse
    {
        // Validate the request...

        $flight = new Flight;

        $flight->name = $request->name;

        $flight->save();

        return redirect('/flights');
    }
}
```

Neste exemplo, atribuímos o campo `name` da requisição HTTP de entrada ao atributo `name` da instância do model `App\Models\Flight`. Quando chamamos o método `save`, um registro será inserido no banco de dados. Os timestamps `created_at` e `updated_at` do model serão definidos automaticamente quando o método `save` for chamado, portanto não é necessário defini-los manualmente.

Se você quiser salvar o model dentro de uma transação do banco de dados, pode usar o método `saveOrFail`. Se uma exceção for lançada durante o salvamento, a transação será revertida automaticamente:

```php
$flight->saveOrFail();
```

Como alternativa, você pode usar o método `create` para "salvar" um novo model usando uma única instrução PHP. A instância do model inserido será retornada a você pelo método `create`:

```php
use App\Models\Flight;

$flight = Flight::create([
    'name' => 'London to Paris',
]);
```

No entanto, antes de usar o método `create`, você precisará especificar um atributo `Fillable` ou `Guarded` na sua classe de model. Esses atributos são necessários porque todos os models do Eloquent são protegidos contra vulnerabilidades de atribuição em massa (mass assignment) por padrão. Para saber mais sobre atribuição em massa (mass assignment), consulte a [documentação de atribuição em massa](#mass-assignment).

<a name="updates"></a>
### Atualizações

O método `save` também pode ser usado para atualizar models que já existem no banco de dados. Para atualizar um model, você deve recuperá-lo e definir quaisquer atributos que deseja atualizar. Em seguida, deve chamar o método `save` do model. Novamente, o timestamp `updated_at` será atualizado automaticamente, portanto não há necessidade de definir o seu valor manualmente:

```php
use App\Models\Flight;

$flight = Flight::find(1);

$flight->name = 'Paris to London';

$flight->save();
```

Se você quiser atualizar o model dentro de uma transação do banco de dados, pode usar o método `updateOrFail`. Se uma exceção for lançada durante a atualização, a transação será revertida automaticamente:

```php
$flight->updateOrFail(['name' => 'Paris to London']);
```

Ocasionalmente, você pode precisar atualizar um model existente ou criar um novo model se não existir nenhum model correspondente. Como o método `firstOrCreate`, o método `updateOrCreate` persiste o model, portanto não há necessidade de chamar manualmente o método `save`.

No exemplo abaixo, se existir um voo com um local de `departure` de `Oakland` e um local de `destination` de `San Diego`, suas colunas `price` e `discounted` serão atualizadas. Se tal voo não existir, um novo voo será criado com os atributos resultantes da mesclagem do array do primeiro argumento com o array do segundo argumento:

```php
$flight = Flight::updateOrCreate(
    ['departure' => 'Oakland', 'destination' => 'San Diego'],
    ['price' => 99, 'discounted' => 1]
);
```

Ao usar métodos como `firstOrCreate` ou `updateOrCreate`, você pode não saber se um novo model foi criado ou se um model existente foi atualizado. A propriedade `wasRecentlyCreated` indica se o model foi criado durante o seu ciclo de vida atual:

```php
$flight = Flight::updateOrCreate(
    // ...
);

if ($flight->wasRecentlyCreated) {
    // New flight record was inserted...
}
```

<a name="mass-updates"></a>
#### Atualizações em Massa

As atualizações também podem ser realizadas em models que correspondem a uma determinada consulta. Neste exemplo, todos os voos que são `active` e têm um `destination` de `San Diego` serão marcados como atrasados:

```php
Flight::where('active', 1)
    ->where('destination', 'San Diego')
    ->update(['delayed' => 1]);
```

O método `update` espera um array de pares coluna/valor que representam as colunas que devem ser atualizadas. O método `update` retorna o número de linhas afetadas.

> [!WARNING]
> Ao executar uma atualização em massa via Eloquent, os eventos de model `saving`, `saved`, `updating` e `updated` não serão despachados para os models atualizados. Isso ocorre porque os models nunca são realmente recuperados ao executar uma atualização em massa.

<a name="examining-attribute-changes"></a>
#### Examinando Alterações de Atributos

O Eloquent fornece os métodos `isDirty`, `isClean` e `wasChanged` para examinar o estado interno do seu model e determinar como seus atributos mudaram desde que o model foi recuperado originalmente.

O método `isDirty` determina se algum dos atributos do model foi alterado desde que o model foi recuperado. Você pode passar um nome de atributo específico ou um array de atributos para o método `isDirty` para determinar se algum dos atributos está "sujo" (dirty). O método `isClean` determinará se um atributo permaneceu inalterado desde que o model foi recuperado. Esse método também aceita um argumento de atributo opcional:

```php
use App\Models\User;

$user = User::create([
    'first_name' => 'Taylor',
    'last_name' => 'Otwell',
    'title' => 'Developer',
]);

$user->title = 'Painter';

$user->isDirty(); // true
$user->isDirty('title'); // true
$user->isDirty('first_name'); // false
$user->isDirty(['first_name', 'title']); // true

$user->isClean(); // false
$user->isClean('title'); // false
$user->isClean('first_name'); // true
$user->isClean(['first_name', 'title']); // false

$user->save();

$user->isDirty(); // false
$user->isClean(); // true
```

O método `wasChanged` determina se algum atributo foi alterado quando o model foi salvo pela última vez dentro do ciclo da requisição atual. Se necessário, você pode passar um nome de atributo para ver se um atributo específico foi alterado:

```php
$user = User::create([
    'first_name' => 'Taylor',
    'last_name' => 'Otwell',
    'title' => 'Developer',
]);

$user->title = 'Painter';

$user->save();

$user->wasChanged(); // true
$user->wasChanged('title'); // true
$user->wasChanged(['title', 'slug']); // true
$user->wasChanged('first_name'); // false
$user->wasChanged(['first_name', 'title']); // true
```

O método `getOriginal` retorna um array contendo os atributos originais do model, independentemente de quaisquer alterações feitas no model desde que ele foi recuperado. Se necessário, você pode passar um nome de atributo específico para obter o valor original de um atributo específico:

```php
$user = User::find(1);

$user->name; // John
$user->email; // john@example.com

$user->name = 'Jack';
$user->name; // Jack

$user->getOriginal('name'); // John
$user->getOriginal(); // Array de atributos originais
```

O método `getChanges` retorna um array contendo os atributos que mudaram quando o model foi salvo pela última vez, enquanto o método `getPrevious` retorna um array contendo os valores originais dos atributos antes de o model ser salvo pela última vez:

```php
$user = User::find(1);

$user->name; // John
$user->email; // john@example.com

$user->update([
    'name' => 'Jack',
    'email' => 'jack@example.com',
]);

$user->getChanges();

/*
    [
        'name' => 'Jack',
        'email' => 'jack@example.com',
    ]
*/

$user->getPrevious();

/*
    [
        'name' => 'John',
        'email' => 'john@example.com',
    ]
*/
```

<a name="mass-assignment"></a>
### Atribuição em Massa

Você pode usar o método `create` para "salvar" um novo model usando uma única instrução PHP. A instância do model inserido será retornada a você pelo método:

```php
use App\Models\Flight;

$flight = Flight::create([
    'name' => 'London to Paris',
]);
```

No entanto, antes de usar o método `create`, você precisará especificar um atributo `Fillable` ou `Guarded` na sua classe de model. Esses atributos são necessários porque todos os models do Eloquent são protegidos contra vulnerabilidades de mass assignment por padrão.

Uma vulnerabilidade de atribuição em massa ocorre quando um usuário passa um campo inesperado de uma requisição HTTP e esse campo altera uma coluna no seu banco de dados que você não esperava. Por exemplo, um usuário malicioso pode enviar um parâmetro `is_admin` por meio de uma requisição HTTP, que então é passado para o método `create` do seu model, permitindo que o usuário se eleve a administrador.

Assim, para começar, você deve definir quais atributos do model deseja tornar atribuíveis em massa. Você pode fazer isso usando o atributo `Fillable` no model. Por exemplo, vamos tornar o atributo `name` do nosso model `Flight` atribuível em massa:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Model;

#[Fillable(['name'])]
class Flight extends Model
{
    // ...
}
```

Depois de especificar quais atributos são atribuíveis em massa, você pode usar o método `create` para inserir um novo registro no banco de dados. O método `create` retorna a instância do model recém-criado:

```php
$flight = Flight::create(['name' => 'London to Paris']);
```

Se você já tiver uma instância de model, pode usar o método `fill` para preenchê-la com um array de atributos:

```php
$flight->fill(['name' => 'Amsterdam to Frankfurt']);
```

<a name="mass-assignment-json-columns"></a>
#### Mass Assignment e Colunas JSON

Ao atribuir colunas JSON, cada chave atribuível em massa de cada coluna deve ser especificada no atributo `Fillable` do seu model. Por segurança, o Laravel não suporta atualizar atributos JSON aninhados ao usar o atributo `Guarded`:

```php
use Illuminate\Database\Eloquent\Attributes\Fillable;

#[Fillable(['options->enabled'])]
class Flight extends Model
{
    // ...
}
```

<a name="allowing-mass-assignment"></a>
#### Permitindo Mass Assignment

Se você quiser tornar todos os seus atributos atribuíveis em massa, pode usar o atributo `Unguarded` no seu model. Se optar por desativar a proteção do seu model, deve tomar cuidado especial para sempre construir manualmente os arrays passados para os métodos `fill`, `create` e `update` do Eloquent:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Unguarded;
use Illuminate\Database\Eloquent\Model;

#[Unguarded]
class Flight extends Model
{
    // ...
}
```

<a name="mass-assignment-exceptions"></a>
#### Exceções de Mass Assignment

Por padrão, atributos que não estão incluídos no atributo `Fillable` são descartados silenciosamente ao realizar operações de mass assignment. Em produção, esse é o comportamento esperado; no entanto, durante o desenvolvimento local, isso pode gerar confusão sobre por que as alterações no model não estão surtindo efeito.

Se quiser, você pode instruir o Laravel a lançar uma exceção ao tentar preencher um atributo não preenchível invocando o método `preventSilentlyDiscardingAttributes`. Normalmente, esse método deve ser invocado no método `boot` da classe `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Model::preventSilentlyDiscardingAttributes($this->app->isLocal());
}
```

<a name="upserts"></a>
### Upserts

O método `upsert` do Eloquent pode ser usado para atualizar ou criar registros em uma única operação atômica. O primeiro argumento do método consiste nos valores a serem inseridos ou atualizados, enquanto o segundo argumento lista a(s) coluna(s) que identificam os registros de forma única dentro da tabela associada. O terceiro e último argumento do método é um array das colunas que devem ser atualizadas se um registro correspondente já existir no banco de dados. O método `upsert` definirá automaticamente os timestamps `created_at` e `updated_at` se os timestamps estiverem habilitados no model:

```php
Flight::upsert([
    ['departure' => 'Oakland', 'destination' => 'San Diego', 'price' => 99],
    ['departure' => 'Chicago', 'destination' => 'New York', 'price' => 150]
], uniqueBy: ['departure', 'destination'], update: ['price']);
```

> [!WARNING]
> Todos os bancos de dados, exceto o SQL Server, exigem que as colunas no segundo argumento do método `upsert` tenham um índice "primary" ou "unique". Além disso, os drivers de banco de dados MariaDB e MySQL ignoram o segundo argumento do método `upsert` e sempre usam os índices "primary" e "unique" da tabela para detectar registros existentes.

<a name="deleting-models"></a>
## Excluindo Models

Para excluir um model, você pode chamar o método `delete` na instância do model:

```php
use App\Models\Flight;

$flight = Flight::find(1);

$flight->delete();
```

Se você quiser excluir o model dentro de uma transação do banco de dados, pode usar o método `deleteOrFail`. Se uma exceção for lançada durante a exclusão, a transação será revertida automaticamente:

```php
$flight->deleteOrFail();
```

<a name="deleting-an-existing-model-by-its-primary-key"></a>
#### Excluindo um Model Existente pela sua Chave Primária

No exemplo acima, estamos recuperando o model do banco de dados antes de chamar o método `delete`. No entanto, se você conhecer a chave primária do model, pode excluir o model sem recuperá-lo explicitamente chamando o método `destroy`. Além de aceitar a chave primária única, o método `destroy` aceitará várias chaves primárias, um array de chaves primárias ou uma [coleção](/docs/{{version}}/collections) de chaves primárias:

```php
Flight::destroy(1);

Flight::destroy(1, 2, 3);

Flight::destroy([1, 2, 3]);

Flight::destroy(collect([1, 2, 3]));
```

Se você estiver utilizando [models com soft delete](#soft-deleting), pode excluir models permanentemente por meio do método `forceDestroy`:

```php
Flight::forceDestroy(1);
```

> [!NOTE]
> O método `destroy` carrega cada model individualmente e chama o método `delete` para que os eventos `deleting` e `deleted` sejam devidamente despachados para cada model.

<a name="deleting-models-using-queries"></a>
#### Excluindo Models Usando Consultas

É claro que você pode construir uma consulta do Eloquent para excluir todos os models que correspondem aos critérios da sua consulta. Neste exemplo, excluiremos todos os voos marcados como inativos. Como nas atualizações em massa, as exclusões em massa não despacham eventos de model para os models excluídos:

```php
$deleted = Flight::where('active', 0)->delete();
```

Para excluir todos os models em uma tabela, você deve executar uma consulta sem adicionar nenhuma condição:

```php
$deleted = Flight::query()->delete();
```

> [!WARNING]
> Ao executar uma instrução de exclusão em massa via Eloquent, os eventos de model `deleting` e `deleted` não serão despachados para os models excluídos. Isso ocorre porque os models nunca são realmente recuperados ao executar a instrução de exclusão.

<a name="soft-deleting"></a>
### Soft Delete

Além de realmente remover registros do seu banco de dados, o Eloquent também pode fazer "soft delete" de models. Quando os models sofrem soft delete, eles não são realmente removidos do seu banco de dados. Em vez disso, um atributo `deleted_at` é definido no model indicando a data e a hora em que o model foi "excluído". Para habilitar soft deletes para um model, adicione a trait `Illuminate\Database\Eloquent\SoftDeletes` ao model:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Flight extends Model
{
    use SoftDeletes;
}
```

> [!NOTE]
> A trait `SoftDeletes` converterá automaticamente o atributo `deleted_at` para uma instância de `DateTime` / `Carbon` para você.

Você também deve adicionar a coluna `deleted_at` à sua tabela do banco de dados. O [construtor de esquema](/docs/{{version}}/migrations) do Laravel contém um método auxiliar para criar essa coluna:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('flights', function (Blueprint $table) {
    $table->softDeletes();
});

Schema::table('flights', function (Blueprint $table) {
    $table->dropSoftDeletes();
});
```

Agora, quando você chama o método `delete` no model, a coluna `deleted_at` será definida com a data e a hora atuais. No entanto, o registro do model no banco de dados permanecerá na tabela. Ao consultar um model que usa soft deletes, os models excluídos temporariamente serão excluídos automaticamente de todos os resultados de consulta.

Para determinar se um determinado model foi excluído temporariamente, você pode usar o método `trashed`:

```php
if ($flight->trashed()) {
    // ...
}
```

<a name="restoring-soft-deleted-models"></a>
#### Restaurando Models Excluídos Temporariamente

Às vezes, você pode querer "desexcluir" um model que sofreu soft delete. Para restaurar um model excluído temporariamente, você pode chamar o método `restore` em uma instância de model. O método `restore` definirá a coluna `deleted_at` do model como `null`:

```php
$flight->restore();
```

Você também pode usar o método `restore` em uma consulta para restaurar vários models. Novamente, como em outras operações "em massa", isso não despachará nenhum evento de model para os models restaurados:

```php
Flight::withTrashed()
    ->where('airline_id', 1)
    ->restore();
```

O método `restore` também pode ser usado ao construir consultas de [relacionamento](/docs/{{version}}/eloquent-relationships):

```php
$flight->history()->restore();
```

<a name="permanently-deleting-models"></a>
#### Excluindo Models Permanentemente

Às vezes, você pode precisar remover realmente um model do seu banco de dados. Você pode usar o método `forceDelete` para remover permanentemente um model excluído temporariamente da tabela do banco de dados:

```php
$flight->forceDelete();
```

Você também pode usar o método `forceDelete` ao construir consultas de relacionamento do Eloquent:

```php
$flight->history()->forceDelete();
```

<a name="querying-soft-deleted-models"></a>
### Consultando Models Excluídos Temporariamente

<a name="including-soft-deleted-models"></a>
#### Incluindo Models Excluídos Temporariamente

Como observado acima, os models excluídos temporariamente serão excluídos automaticamente dos resultados de consulta. No entanto, você pode forçar que models excluídos temporariamente sejam incluídos nos resultados de uma consulta chamando o método `withTrashed` na consulta:

```php
use App\Models\Flight;

$flights = Flight::withTrashed()
    ->where('account_id', 1)
    ->get();
```

O método `withTrashed` também pode ser chamado ao construir uma consulta de [relacionamento](/docs/{{version}}/eloquent-relationships):

```php
$flight->history()->withTrashed()->get();
```

<a name="retrieving-only-soft-deleted-models"></a>
#### Recuperando Apenas Models Excluídos Temporariamente

O método `onlyTrashed` recuperará **apenas** models excluídos temporariamente:

```php
$flights = Flight::onlyTrashed()
    ->where('airline_id', 1)
    ->get();
```

<a name="pruning-models"></a>
## Poda de Models

Às vezes, você pode querer excluir periodicamente models que não são mais necessários. Para isso, você pode adicionar a trait `Illuminate\Database\Eloquent\Prunable` ou `Illuminate\Database\Eloquent\MassPrunable` aos models que deseja podar periodicamente. Depois de adicionar uma das traits ao model, implemente um método `prunable` que retorna um construtor de consultas (query builder) do Eloquent que determina os models que não são mais necessários:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Prunable;

class Flight extends Model
{
    use Prunable;

    /**
     * Get the prunable model query.
     */
    public function prunable(): Builder
    {
        return static::where('created_at', '<=', now()->minus(months: 1));
    }
}
```

Ao marcar models como `Prunable`, você também pode definir um método `pruning` no model. Esse método será chamado antes de o model ser excluído. Esse método pode ser útil para excluir quaisquer recursos adicionais associados ao model, como arquivos armazenados, antes que o model seja removido permanentemente do banco de dados:

```php
/**
 * Prepare the model for pruning.
 */
protected function pruning(): void
{
    // ...
}
```

Depois de configurar o seu model podável, você deve agendar o comando Artisan `model:prune` no arquivo `routes/console.php` da sua aplicação. Você pode escolher livremente o intervalo apropriado para executar esse comando:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('model:prune')->daily();
```

Por trás dos panos, o comando `model:prune` detectará automaticamente os models "Prunable" dentro do diretório `app/Models` da sua aplicação. Se os seus models estiverem em um local diferente, você pode usar a opção `--model` para especificar os nomes das classes de model:

```php
Schedule::command('model:prune', [
    '--model' => [Address::class, Flight::class],
])->daily();
```

Se você quiser excluir determinados models da poda enquanto poda todos os outros models detectados, pode usar a opção `--except`:

```php
Schedule::command('model:prune', [
    '--except' => [Address::class, Flight::class],
])->daily();
```

Você pode testar a sua consulta `prunable` executando o comando `model:prune` com a opção `--pretend`. Ao apenas simular, o comando `model:prune` simplesmente informará quantos registros seriam podados se o comando fosse realmente executado:

```shell
php artisan model:prune --pretend
```

> [!WARNING]
> Models com soft delete serão excluídos permanentemente (`forceDelete`) se corresponderem à consulta podável.

<a name="mass-pruning"></a>
#### Poda em Massa

Quando os models são marcados com a trait `Illuminate\Database\Eloquent\MassPrunable`, os models são excluídos do banco de dados usando consultas de exclusão em massa. Portanto, o método `pruning` não será invocado, nem os eventos de model `deleting` e `deleted` serão despachados. Isso ocorre porque os models nunca são realmente recuperados antes da exclusão, tornando o processo de poda muito mais eficiente:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\MassPrunable;

class Flight extends Model
{
    use MassPrunable;

    /**
     * Get the prunable model query.
     */
    public function prunable(): Builder
    {
        return static::where('created_at', '<=', now()->minus(months: 1));
    }
}
```

<a name="replicating-models"></a>
## Replicando Models

Você pode criar uma cópia não salva de uma instância de model existente usando o método `replicate`. Esse método é particularmente útil quando você tem instâncias de model que compartilham muitos dos mesmos atributos:

```php
use App\Models\Address;

$shipping = Address::create([
    'type' => 'shipping',
    'line_1' => '123 Example Street',
    'city' => 'Victorville',
    'state' => 'CA',
    'postcode' => '90001',
]);

$billing = $shipping->replicate()->fill([
    'type' => 'billing'
]);

$billing->save();
```

Para excluir um ou mais atributos de serem replicados no novo model, você pode passar um array para o método `replicate`:

```php
$flight = Flight::create([
    'destination' => 'LAX',
    'origin' => 'LHR',
    'last_flown' => '2020-03-04 11:00:00',
    'last_pilot_id' => 747,
]);

$flight = $flight->replicate([
    'last_flown',
    'last_pilot_id'
]);
```

<a name="query-scopes"></a>
## Escopos de Consulta

<a name="global-scopes"></a>
### Escopos Globais

Os escopos globais permitem adicionar restrições a todas as consultas de um determinado model. A própria funcionalidade de [soft delete](#soft-deleting) do Laravel utiliza escopos globais para recuperar apenas models "não excluídos" do banco de dados. Escrever seus próprios escopos globais pode oferecer uma maneira conveniente e fácil de garantir que toda consulta para um determinado model receba determinadas restrições.

<a name="generating-scopes"></a>
#### Gerando Escopos

Para gerar um novo escopo global, você pode invocar o comando Artisan `make:scope`, que colocará o escopo gerado no diretório `app/Models/Scopes` da sua aplicação:

```shell
php artisan make:scope AncientScope
```

<a name="writing-global-scopes"></a>
#### Escrevendo Escopos Globais

Escrever um escopo global é simples. Primeiro, use o comando `make:scope` para gerar uma classe que implementa a interface `Illuminate\Database\Eloquent\Scope`. A interface `Scope` exige que você implemente um método: `apply`. O método `apply` pode adicionar restrições `where` ou outros tipos de cláusulas à consulta conforme necessário:

```php
<?php

namespace App\Models\Scopes;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Scope;

class AncientScope implements Scope
{
    /**
     * Apply the scope to a given Eloquent query builder.
     */
    public function apply(Builder $builder, Model $model): void
    {
        $builder->where('created_at', '<', now()->minus(years: 2000));
    }
}
```

> [!NOTE]
> Se o seu escopo global estiver adicionando colunas à cláusula select da consulta, você deve usar o método `addSelect` em vez de `select`. Isso evitará a substituição não intencional da cláusula select existente da consulta.

<a name="applying-global-scopes"></a>
#### Aplicando Escopos Globais

Para atribuir um escopo global a um model, você pode simplesmente colocar o atributo `ScopedBy` no model:

```php
<?php

namespace App\Models;

use App\Models\Scopes\AncientScope;
use Illuminate\Database\Eloquent\Attributes\ScopedBy;

#[ScopedBy([AncientScope::class])]
class User extends Model
{
    //
}
```

Ou, você pode registrar manualmente o escopo global sobrescrevendo o método `booted` do model e invocando o método `addGlobalScope` do model. O método `addGlobalScope` aceita uma instância do seu escopo como seu único argumento:

```php
<?php

namespace App\Models;

use App\Models\Scopes\AncientScope;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * O método "booted" do modelo
     */
    protected static function booted(): void
    {
        static::addGlobalScope(new AncientScope);
    }
}
```

Depois de adicionar o escopo no exemplo acima ao model `App\Models\User`, uma chamada ao método `User::all()` executará a seguinte consulta SQL:

```sql
select * from `users` where `created_at` < 0021-02-18 00:00:00
```

<a name="anonymous-global-scopes"></a>
#### Escopos Globais Anônimos

O Eloquent também permite definir escopos globais usando closures, o que é particularmente útil para escopos simples que não justificam uma classe separada. Ao definir um escopo global usando uma closure, você deve fornecer um nome de escopo de sua escolha como primeiro argumento para o método `addGlobalScope`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * O método "booted" do modelo
     */
    protected static function booted(): void
    {
        static::addGlobalScope('ancient', function (Builder $builder) {
            $builder->where('created_at', '<', now()->minus(years: 2000));
        });
    }
}
```

<a name="removing-global-scopes"></a>
#### Removendo Escopos Globais

Se você quiser remover um escopo global de uma determinada consulta, pode usar o método `withoutGlobalScope`. Esse método aceita o nome da classe do escopo global como seu único argumento:

```php
User::withoutGlobalScope(AncientScope::class)->get();
```

Ou, se você definiu o escopo global usando uma closure, deve passar o nome em string que atribuiu ao escopo global:

```php
User::withoutGlobalScope('ancient')->get();
```

Se você quiser remover vários ou até mesmo todos os escopos globais da consulta, pode usar os métodos `withoutGlobalScopes` e `withoutGlobalScopesExcept`:

```php
// Remove all of the global scopes...
User::withoutGlobalScopes()->get();

// Remove some of the global scopes...
User::withoutGlobalScopes([
    FirstScope::class, SecondScope::class
])->get();

// Remove all global scopes except the given ones...
User::withoutGlobalScopesExcept([
    SecondScope::class,
])->get();
```

<a name="local-scopes"></a>
### Escopos Locais

Os escopos locais permitem definir conjuntos comuns de restrições de consulta que você pode reutilizar facilmente em toda a sua aplicação. Por exemplo, você pode precisar recuperar frequentemente todos os usuários considerados "populares". Para definir um escopo, adicione o atributo `Scope` a um método do Eloquent.

Os escopos devem sempre retornar a mesma instância do construtor de consultas ou `void`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Aplique escopo a uma consulta para incluir apenas usuários populares
     */
    #[Scope]
    protected function popular(Builder $query): void
    {
        $query->where('votes', '>', 100);
    }

    /**
     * Aplique escopo a uma consulta para incluir apenas usuários ativos
     */
    #[Scope]
    protected function active(Builder $query): void
    {
        $query->where('active', 1);
    }
}
```

<a name="utilizing-a-local-scope"></a>
#### Utilizando um Escopo Local

Depois que o escopo tiver sido definido, você pode chamar os métodos de escopo ao consultar o model. Você pode até encadear chamadas para vários escopos:

```php
use App\Models\User;

$users = User::popular()->active()->orderBy('created_at')->get();
```

Combinar vários escopos de model do Eloquent por meio de um operador de consulta `or` pode exigir o uso de closures para alcançar o [agrupamento lógico](/docs/{{version}}/queries#logical-grouping) correto:

```php
$users = User::popular()->orWhere(function (Builder $query) {
    $query->active();
})->get();
```

No entanto, como isso pode ser complicado, o Laravel fornece um método `orWhere` "de ordem superior" (higher order) que permite encadear escopos fluentemente sem o uso de closures:

```php
$users = User::popular()->orWhere->active()->get();
```

<a name="dynamic-scopes"></a>
#### Escopos Dinâmicos

Às vezes, você pode querer definir um escopo que aceita parâmetros. Para começar, basta adicionar os seus parâmetros adicionais à assinatura do método de escopo. Os parâmetros do escopo devem ser definidos após o parâmetro `$query`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Aplique escopo a uma consulta para incluir apenas usuários de um tipo fornecido
     */
    #[Scope]
    protected function ofType(Builder $query, string $type): void
    {
        $query->where('type', $type);
    }
}
```

Depois que os argumentos esperados tiverem sido adicionados à assinatura do método de escopo, você pode passar os argumentos ao chamar o escopo:

```php
$users = User::ofType('admin')->get();
```

Os métodos de escopo com atributos devem ser `protected`. Ao chamar um escopo com atributos a partir da classe do model, chame o escopo por meio de uma instância do construtor de consultas, como `static::query()->ofType('admin')`, para garantir que a chamada seja roteada pelo tratamento de escopos do Eloquent.

<a name="pending-attributes"></a>
### Atributos Pendentes

Se você quiser usar escopos para criar models que tenham os mesmos atributos usados para restringir o escopo, pode usar o método `withAttributes` ao construir a consulta do escopo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    /**
     * Restrinja a consulta para incluir apenas rascunhos
     */
    #[Scope]
    protected function draft(Builder $query): void
    {
        $query->withAttributes([
            'hidden' => true,
        ]);
    }
}
```

O método `withAttributes` adicionará condições `where` à consulta usando os atributos fornecidos e também adicionará os atributos fornecidos a quaisquer models criados por meio do escopo:

```php
$draft = Post::draft()->create(['title' => 'In Progress']);

$draft->hidden; // true
```

Para instruir o método `withAttributes` a não adicionar condições `where` à consulta, você pode definir o argumento `asConditions` como `false`:

```php
$query->withAttributes([
    'hidden' => true,
], asConditions: false);
```

<a name="after-query-callbacks"></a>
### Callbacks Pós-Consulta

O método `afterQuery` permite registrar uma closure que será invocada com os resultados da consulta depois que ela tiver sido executada. Isso é particularmente útil dentro de [escopos locais](#local-scopes), pois permite que o escopo modifique os models que recupera:

```php
#[Scope]
protected function matching(Builder $query, string $term): void
{
    // Adicione uma propriedade de trecho de post de blog em cada Post na coleção resultante
    $query->whereFullText('body', $term)->afterQuery(function (Collection $posts) use ($term) {
        $posts->each(fn (Post $post) => $post->excerpt = Str::excerpt($post->body, $term));
    });
}
```

<a name="comparing-models"></a>
## Comparando Models

Às vezes, você pode precisar determinar se dois models são "iguais" ou não. Os métodos `is` e `isNot` podem ser usados para verificar rapidamente se dois models têm a mesma chave primária, tabela e conexão com o banco de dados ou não:

```php
if ($post->is($anotherPost)) {
    // ...
}

if ($post->isNot($anotherPost)) {
    // ...
}
```

Os métodos `is` e `isNot` também estão disponíveis ao usar os [relacionamentos](/docs/{{version}}/eloquent-relationships) `belongsTo`, `hasOne`, `morphTo` e `morphOne`. Este método é particularmente útil quando você gostaria de comparar um model relacionado sem executar uma consulta para recuperar aquele model:

```php
if ($post->author()->is($user)) {
    // ...
}
```

<a name="events"></a>
## Eventos

> [!NOTE]
> Quer transmitir seus eventos do Eloquent diretamente para a sua aplicação do lado do cliente? Confira o [broadcasting de eventos de model](/docs/{{version}}/broadcasting#model-broadcasting) do Laravel.

Os models do Eloquent despacham vários eventos, permitindo que você se conecte aos seguintes momentos do ciclo de vida de um model: `retrieved`, `creating`, `created`, `updating`, `updated`, `saving`, `saved`, `deleting`, `deleted`, `trashed`, `forceDeleting`, `forceDeleted`, `restoring`, `restored` e `replicating`.

O evento `retrieved` será despachado quando um model existente for recuperado do banco de dados. Quando um novo model é salvo pela primeira vez, os eventos `creating` e `created` serão despachados. Os eventos `updating` / `updated` serão despachados quando um model existente for modificado e o método `save` for chamado. Os eventos `saving` / `saved` serão despachados quando um model for criado ou atualizado - mesmo que os atributos do model não tenham sido alterados. Nomes de eventos que terminam em `-ing` são despachados antes de qualquer alteração no model ser persistida, enquanto eventos que terminam em `-ed` são despachados depois que as alterações no model são persistidas.

Para começar a ouvir eventos de model, defina uma propriedade `$dispatchesEvents` no seu model do Eloquent. Essa propriedade mapeia vários pontos do ciclo de vida do model do Eloquent para suas próprias [classes de evento](/docs/{{version}}/events). Cada classe de evento de model deve esperar receber uma instância do model afetado por meio do seu construtor:

```php
<?php

namespace App\Models;

use App\Events\UserDeleted;
use App\Events\UserSaved;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * O mapa de eventos para o modelo
     *
     * @var array<string, string>
     */
    protected $dispatchesEvents = [
        'saved' => UserSaved::class,
        'deleted' => UserDeleted::class,
    ];
}
```

Depois de definir e mapear seus eventos do Eloquent, você pode usar [listeners de evento](/docs/{{version}}/events#defining-listeners) para tratar os eventos.

> [!WARNING]
> Ao emitir uma consulta de atualização ou exclusão em massa via Eloquent, os eventos de model `saved`, `updated`, `deleting` e `deleted` não serão despachados para os models afetados. Isso ocorre porque os models nunca são realmente recuperados ao realizar atualizações ou exclusões em massa.

<a name="events-using-closures"></a>
### Usando Closures

Em vez de usar classes de evento personalizadas, você pode registrar closures que são executadas quando vários eventos de model são despachados. Normalmente, você deve registrar essas closures no método `booted` do seu model:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * O método "booted" do modelo
     */
    protected static function booted(): void
    {
        static::created(function (User $user) {
            // ...
        });
    }
}
```

Se necessário, você pode utilizar [listeners anônimos de evento enfileiráveis](/docs/{{version}}/events#queueable-anonymous-event-listeners) ao registrar eventos de model. Isso instruirá o Laravel a executar o listener de evento de model em segundo plano usando a [fila](/docs/{{version}}/queues) da sua aplicação:

```php
use function Illuminate\Events\queueable;

static::created(queueable(function (User $user) {
    // ...
}));
```

<a name="observers"></a>
### Observers

<a name="defining-observers"></a>
#### Definindo Observers

Se você estiver ouvindo muitos eventos em um determinado model, pode usar observers para agrupar todos os seus listeners em uma única classe. As classes de observer têm nomes de métodos que refletem os eventos do Eloquent que você deseja ouvir. Cada um desses métodos recebe o model afetado como seu único argumento. O comando Artisan `make:observer` é a maneira mais fácil de criar uma nova classe de observer:

```shell
php artisan make:observer UserObserver --model=User
```

Esse comando colocará o novo observer no seu diretório `app/Observers`. Se esse diretório não existir, o Artisan o criará para você. Seu novo observer terá a seguinte aparência:

```php
<?php

namespace App\Observers;

use App\Models\User;

class UserObserver
{
    /**
     * Manipule o evento "created" de User
     */
    public function created(User $user): void
    {
        // ...
    }

    /**
     * Manipule o evento "updated" de User
     */
    public function updated(User $user): void
    {
        // ...
    }

    /**
     * Manipule o evento "deleted" de User
     */
    public function deleted(User $user): void
    {
        // ...
    }

    /**
     * Manipule o evento "restored" de User
     */
    public function restored(User $user): void
    {
        // ...
    }

    /**
     * Manipule o evento "forceDeleted" de User
     */
    public function forceDeleted(User $user): void
    {
        // ...
    }
}
```

Para registrar um observer, você pode colocar o atributo `ObservedBy` no model correspondente:

```php
use App\Observers\UserObserver;
use Illuminate\Database\Eloquent\Attributes\ObservedBy;

#[ObservedBy([UserObserver::class])]
class User extends Authenticatable
{
    //
}
```

Ou, você pode registrar manualmente um observer invocando o método `observe` no model que deseja observar. Você pode registrar observers no método `boot` da classe `AppServiceProvider` da sua aplicação:

```php
use App\Models\User;
use App\Observers\UserObserver;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    User::observe(UserObserver::class);
}
```

> [!NOTE]
> Existem eventos adicionais que um observer pode ouvir, como `saving` e `retrieved`. Esses eventos são descritos na documentação de [eventos](#events).

<a name="observers-and-database-transactions"></a>
#### Observers e Transações de Banco de Dados

Quando models são criados dentro de uma transação do banco de dados, você pode querer instruir um observer a executar seus manipuladores de evento apenas depois que a transação do banco de dados for confirmada (committed). Você pode fazer isso implementando a interface `ShouldHandleEventsAfterCommit` no seu observer. Se uma transação do banco de dados não estiver em andamento, os manipuladores de evento serão executados imediatamente:

```php
<?php

namespace App\Observers;

use App\Models\User;
use Illuminate\Contracts\Events\ShouldHandleEventsAfterCommit;

class UserObserver implements ShouldHandleEventsAfterCommit
{
    /**
     * Handle the User "created" event.
     */
    public function created(User $user): void
    {
        // ...
    }
}
```

<a name="muting-events"></a>
### Silenciando Eventos

Você ocasionalmente pode precisar "silenciar" temporariamente todos os eventos despachados por um model. Você pode fazer isso usando o método `withoutEvents`. O método `withoutEvents` aceita uma closure como seu único argumento. Qualquer código executado dentro dessa closure não despachará eventos de model, e qualquer valor retornado pela closure será retornado pelo método `withoutEvents`:

```php
use App\Models\User;

$user = User::withoutEvents(function () {
    User::findOrFail(1)->delete();

    return User::find(2);
});
```

<a name="saving-a-single-model-without-events"></a>
#### Salvando um Único Model Sem Eventos

Às vezes, você pode querer "salvar" um determinado model sem despachar nenhum evento. Você pode fazer isso usando o método `saveQuietly`:

```php
$user = User::findOrFail(1);

$user->name = 'Victoria Faith';

$user->saveQuietly();
```

Você também pode "atualizar", "excluir", "fazer soft delete", "restaurar" e "replicar" um determinado model sem despachar nenhum evento:

```php
$user->deleteQuietly();
$user->forceDeleteQuietly();
$user->restoreQuietly();
```
