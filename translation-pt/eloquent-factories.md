# Eloquent: Factories

- [Introdução](#introduction)
- [Definindo Factories de Modelos](#defining-model-factories)
    - [Gerando Factories](#generating-factories)
    - [Estados de Factory](#factory-states)
    - [Callbacks de Factory](#factory-callbacks)
- [Criando Models Usando Factories](#creating-models-using-factories)
    - [Instanciando Models](#instantiating-models)
    - [Persistindo Models](#persisting-models)
    - [Sequências](#sequences)
- [Relacionamentos de Factory](#factory-relationships)
    - [Relacionamentos Has Many](#has-many-relationships)
    - [Relacionamentos Belongs To](#belongs-to-relationships)
    - [Relacionamentos Muitos para Muitos](#many-to-many-relationships)
    - [Relacionamentos Polimórficos](#polymorphic-relationships)
    - [Definindo Relacionamentos Dentro de Factories](#defining-relationships-within-factories)
    - [Reciclando um Model Existente para Relacionamentos](#recycling-an-existing-model-for-relationships)

<a name="introduction"></a>
## Introdução

Ao testar sua aplicação ou popular seu banco de dados com dados (seeding), talvez você precise inserir alguns registros no seu banco de dados. Em vez de especificar manualmente o valor de cada coluna, o Laravel permite definir um conjunto de atributos padrão para cada um dos seus [models do Eloquent](/docs/{{version}}/eloquent) usando factories de modelos.

Para ver um exemplo de como escrever uma factory, consulte o arquivo `database/factories/UserFactory.php` na sua aplicação. Essa factory é incluída em todas as novas aplicações Laravel e contém a seguinte definição de factory:

```php
namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;

/**
 * @extends \Illuminate\Database\Eloquent\Factories\Factory<\App\Models\User>
 */
class UserFactory extends Factory
{
    /**
     * The current password being used by the factory.
     */
    protected static ?string $password;

    /**
     * Define the model's default state.
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'name' => fake()->name(),
            'email' => fake()->unique()->safeEmail(),
            'email_verified_at' => now(),
            'password' => static::$password ??= Hash::make('password'),
            'remember_token' => Str::random(10),
        ];
    }

    /**
     * Indicate that the model's email address should be unverified.
     */
    public function unverified(): static
    {
        return $this->state(fn (array $attributes) => [
            'email_verified_at' => null,
        ]);
    }
}
```

Como você pode ver, em sua forma mais básica, as factories são classes que estendem a classe factory base do Laravel e definem um método `definition`. O método `definition` retorna o conjunto padrão de valores de atributos que devem ser aplicados ao criar um model usando a factory.

Por meio da função auxiliar `fake`, as factories têm acesso à biblioteca PHP [Faker](https://github.com/FakerPHP/Faker), que permite gerar convenientemente vários tipos de dados aleatórios para testes e seeding.

> [!NOTE]
> Você pode alterar o locale do Faker da sua aplicação atualizando a opção `faker_locale` no arquivo de configuração `config/app.php`.

<a name="defining-model-factories"></a>
## Definindo Factories de Modelos

<a name="generating-factories"></a>
### Gerando Factories

Para criar uma factory, execute o [comando Artisan](/docs/{{version}}/artisan) `make:factory`:

```shell
php artisan make:factory PostFactory
```

A nova classe factory será colocada no diretório `database/factories` da sua aplicação.

<a name="factory-and-model-discovery-conventions"></a>
#### Convenções de Descoberta de Modelos e Factories

Depois de definir suas factories, você pode usar o método estático `factory` fornecido aos seus models pela trait `Illuminate\Database\Eloquent\Factories\HasFactory` para criar uma instância de factory para esse model.

O método `factory` da trait `HasFactory` usará convenções para determinar a factory adequada para o model ao qual a trait é atribuída. Especificamente, o método procurará uma factory no namespace `Database\Factories` que tenha um nome de classe correspondente ao nome do model e seja sufixado com `Factory`. Se essas convenções não se aplicarem à sua aplicação ou factory em particular, você pode adicionar o atributo `UseFactory` ao model para especificar manualmente a factory do model:

```php
use Illuminate\Database\Eloquent\Attributes\UseFactory;
use Database\Factories\Administration\FlightFactory;

#[UseFactory(FlightFactory::class)]
class Flight extends Model
{
    // ...
}
```

Como alternativa, você pode sobrescrever o método `newFactory` no seu model para retornar diretamente uma instância da factory correspondente ao model:

```php
use Database\Factories\Administration\FlightFactory;

/**
 * Create a new factory instance for the model.
 */
protected static function newFactory()
{
    return FlightFactory::new();
}
```

Em seguida, use o atributo `UseModel` na factory correspondente para especificar o model:

```php
use App\Administration\Flight;
use Illuminate\Database\Eloquent\Factories\Attributes\UseModel;
use Illuminate\Database\Eloquent\Factories\Factory;

#[UseModel(Flight::class)]
class FlightFactory extends Factory
{
    // ...
}
```

<a name="factory-states"></a>
### Estados de Factory

Os métodos de manipulação de estado permitem definir modificações discretas que podem ser aplicadas às suas factories de modelos em qualquer combinação. Por exemplo, sua factory `Database\Factories\UserFactory` pode conter um método de estado `suspended` que modifica um de seus valores de atributo padrão.

Os métodos de transformação de estado geralmente chamam o método `state` fornecido pela classe factory base do Laravel. O método `state` aceita um closure que receberá o array de atributos brutos definidos para a factory e deve retornar um array de atributos a serem modificados:

```php
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * Indicate that the user is suspended.
 */
public function suspended(): Factory
{
    return $this->state(function (array $attributes) {
        return [
            'account_status' => 'suspended',
        ];
    });
}
```

<a name="trashed-state"></a>
#### Estado "Trashed"

Se o seu model do Eloquent pode ser [excluído temporariamente (soft delete)](/docs/{{version}}/eloquent#soft-deleting), você pode invocar o método de estado integrado `trashed` para indicar que o model criado já deve estar "excluído temporariamente". Você não precisa definir manualmente o estado `trashed`, pois ele está disponível automaticamente para todas as factories:

```php
use App\Models\User;

$user = User::factory()->trashed()->create();
```

<a name="factory-callbacks"></a>
### Callbacks de Factory

Os callbacks de factory são registrados usando os métodos `afterMaking` e `afterCreating` e permitem executar tarefas adicionais depois da instanciação em memória (making) ou da criação no banco de dados (creating) de um model. Você deve registrar esses callbacks definindo um método `configure` na classe da sua factory. Esse método será chamado automaticamente pelo Laravel quando a factory for instanciada:

```php
namespace Database\Factories;

use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

class UserFactory extends Factory
{
    /**
     * Configure the model factory.
     */
    public function configure(): static
    {
        return $this->afterMaking(function (User $user) {
            // ...
        })->afterCreating(function (User $user) {
            // ...
        });
    }

    // ...
}
```

Você também pode registrar callbacks de factory dentro de métodos de estado para executar tarefas adicionais específicas de um determinado estado:

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * Indicate that the user is suspended.
 */
public function suspended(): Factory
{
    return $this->state(function (array $attributes) {
        return [
            'account_status' => 'suspended',
        ];
    })->afterMaking(function (User $user) {
        // ...
    })->afterCreating(function (User $user) {
        // ...
    });
}
```

<a name="creating-models-using-factories"></a>
## Criando Models Usando Factories

<a name="instantiating-models"></a>
### Instanciando Models

Depois de definir suas factories, você pode usar o método estático `factory` fornecido aos seus models pela trait `Illuminate\Database\Eloquent\Factories\HasFactory` para criar uma instância de factory para esse model. Vamos analisar alguns exemplos de criação de models. Primeiro, usaremos o método `make` para criar models sem persistí-los no banco de dados:

```php
use App\Models\User;

$user = User::factory()->make();
```

Você pode criar uma coleção de muitos models usando o método `count`:

```php
$users = User::factory()->count(3)->make();
```

<a name="applying-states"></a>
#### Aplicando Estados

Você também pode aplicar qualquer um dos seus [estados](#factory-states) aos models. Se quiser aplicar várias transformações de estado aos models, basta chamar os métodos de transformação de estado diretamente:

```php
$users = User::factory()->count(5)->suspended()->make();
```

<a name="overriding-attributes"></a>
#### Substituindo Atributos

Se quiser substituir alguns dos valores padrão dos seus models, você pode passar um array de valores para o método `make`. Apenas os atributos especificados serão substituídos, enquanto o restante dos atributos permanecerá com seus valores padrão, conforme especificado pela factory:

```php
$user = User::factory()->make([
    'name' => 'Abigail Otwell',
]);
```

Como alternativa, o método `state` pode ser chamado diretamente na instância da factory para executar uma transformação de estado inline:

```php
$user = User::factory()->state([
    'name' => 'Abigail Otwell',
])->make();
```

> [!NOTE]
> A [proteção contra atribuição em massa](/docs/{{version}}/eloquent#mass-assignment) é desativada automaticamente ao criar models usando factories.

<a name="persisting-models"></a>
### Persistindo Models

O método `create` cria instâncias de model e as persiste no banco de dados usando o método `save` do Eloquent:

```php
use App\Models\User;

// Create a single App\Models\User instance...
$user = User::factory()->create();

// Create three App\Models\User instances...
$users = User::factory()->count(3)->create();
```

Você pode substituir os atributos padrão do model da factory passando um array de atributos para o método `create`:

```php
$user = User::factory()->create([
    'name' => 'Abigail',
]);
```

<a name="sequences"></a>
### Sequências

Às vezes, você pode querer alternar o valor de um atributo específico do model para cada model criado. Você pode fazer isso definindo uma transformação de estado como uma sequência. Por exemplo, você pode querer alternar o valor de uma coluna `admin` entre `Y` e `N` para cada usuário criado:

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Sequence;

$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        ['admin' => 'Y'],
        ['admin' => 'N'],
    ))
    ->create();
```

Neste exemplo, cinco usuários serão criados com um valor de `admin` igual a `Y` e cinco usuários serão criados com um valor de `admin` igual a `N`.

Se necessário, você pode incluir um closure como valor de sequência. O closure será invocado sempre que a sequência precisar de um novo valor:

```php
use Illuminate\Database\Eloquent\Factories\Sequence;

$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        fn (Sequence $sequence) => ['role' => UserRoles::all()->random()],
    ))
    ->create();
```

Dentro de um closure de sequência, você pode acessar a propriedade `$index` na instância de sequência que é injetada no closure. A propriedade `$index` contém o número de iterações realizadas na sequência até o momento:

```php
$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        fn (Sequence $sequence) => ['name' => 'Name '.$sequence->index],
    ))
    ->create();
```

Para maior conveniência, as sequências também podem ser aplicadas usando o método `sequence`, que simplesmente invoca o método `state` internamente. O método `sequence` aceita um closure ou arrays de atributos sequenciados:

```php
$users = User::factory()
    ->count(2)
    ->sequence(
        ['name' => 'First User'],
        ['name' => 'Second User'],
    )
    ->create();
```

<a name="factory-relationships"></a>
## Relacionamentos de Factory

<a name="has-many-relationships"></a>
### Relacionamentos Has Many

Em seguida, vamos explorar como construir relacionamentos entre models do Eloquent usando os métodos fluentes das factories do Laravel. Primeiro, vamos supor que nossa aplicação tenha um model `App\Models\User` e um model `App\Models\Post`. Além disso, vamos supor que o model `User` defina um relacionamento `hasMany` com `Post`. Podemos criar um usuário que tenha três posts usando o método `has` fornecido pelas factories do Laravel. O método `has` aceita uma instância de factory:

```php
use App\Models\Post;
use App\Models\User;

$user = User::factory()
    ->has(Post::factory()->count(3))
    ->create();
```

Por convenção, ao passar um model `Post` para o método `has`, o Laravel presumirá que o model `User` deve ter um método `posts` que define o relacionamento. Se necessário, você pode especificar explicitamente o nome do relacionamento que deseja manipular:

```php
$user = User::factory()
    ->has(Post::factory()->count(3), 'posts')
    ->create();
```

É claro que você pode executar manipulações de estado nos models relacionados. Além disso, você pode passar uma transformação de estado baseada em closure se a alteração de estado exigir acesso ao model pai:

```php
$user = User::factory()
    ->has(
        Post::factory()
            ->count(3)
            ->state(function (array $attributes, User $user) {
                return ['user_type' => $user->type];
            })
    )
    ->create();
```

<a name="has-many-relationships-using-magic-methods"></a>
#### Usando Métodos Mágicos

Para maior conveniência, você pode usar os métodos mágicos de relacionamento de factory do Laravel para construir relacionamentos. Por exemplo, o exemplo a seguir usará a convenção para determinar que os models relacionados devem ser criados por meio de um método de relacionamento `posts` no model `User`:

```php
$user = User::factory()
    ->hasPosts(3)
    ->create();
```

Ao usar métodos mágicos para criar relacionamentos de factory, você pode passar um array de atributos para substituir nos models relacionados:

```php
$user = User::factory()
    ->hasPosts(3, [
        'published' => false,
    ])
    ->create();
```

Você também pode passar vários arrays de atributos para criar models relacionados com estado por model. O Laravel aplicará cada array em sequência:

```php
$user = User::factory()
    ->hasPosts(
        ['title' => 'First Post'],
        ['title' => 'Second Post'],
        ['title' => 'Third Post'],
    )
    ->create();
```

Você pode fornecer uma transformação de estado baseada em closure se a alteração de estado exigir acesso ao model pai:

```php
$user = User::factory()
    ->hasPosts(3, function (array $attributes, User $user) {
        return ['user_type' => $user->type];
    })
    ->create();
```

<a name="belongs-to-relationships"></a>
### Relacionamentos Belongs To

Agora que exploramos como construir relacionamentos "has many" usando factories, vamos explorar o inverso do relacionamento. O método `for` pode ser usado para definir o model pai ao qual os models criados pela factory pertencem. Por exemplo, podemos criar três instâncias do model `App\Models\Post` que pertencem a um único usuário:

```php
use App\Models\Post;
use App\Models\User;

$posts = Post::factory()
    ->count(3)
    ->for(User::factory()->state([
        'name' => 'Jessica Archer',
    ]))
    ->create();
```

Se você já tiver uma instância de model pai que deve ser associada aos models que está criando, você pode passar a instância do model para o método `for`:

```php
$user = User::factory()->create();

$posts = Post::factory()
    ->count(3)
    ->for($user)
    ->create();
```

<a name="belongs-to-relationships-using-magic-methods"></a>
#### Usando Métodos Mágicos

Para maior conveniência, você pode usar os métodos mágicos de relacionamento de factory do Laravel para definir relacionamentos "belongs to". Por exemplo, o exemplo a seguir usará a convenção para determinar que os três posts devem pertencer ao relacionamento `user` no model `Post`:

```php
$posts = Post::factory()
    ->count(3)
    ->forUser([
        'name' => 'Jessica Archer',
    ])
    ->create();
```

<a name="many-to-many-relationships"></a>
### Relacionamentos Muitos para Muitos

Como os [relacionamentos has many](#has-many-relationships), os relacionamentos "many to many" podem ser criados usando o método `has`:

```php
use App\Models\Role;
use App\Models\User;

$user = User::factory()
    ->has(Role::factory()->count(3))
    ->create();
```

<a name="pivot-table-attributes"></a>
#### Atributos da Tabela Pivot

Se você precisar definir atributos que devem ser definidos na tabela pivot / intermediária que liga os models, você pode usar o método `hasAttached`. Esse método aceita um array de nomes e valores de atributos da tabela pivot como seu segundo argumento:

```php
use App\Models\Role;
use App\Models\User;

$user = User::factory()
    ->hasAttached(
        Role::factory()->count(3),
        ['active' => true]
    )
    ->create();
```

Você pode fornecer uma transformação de estado baseada em closure se a alteração de estado exigir acesso ao model relacionado:

```php
$user = User::factory()
    ->hasAttached(
        Role::factory()
            ->count(3)
            ->state(function (array $attributes, User $user) {
                return ['name' => $user->name.' Role'];
            }),
        ['active' => true]
    )
    ->create();
```

Você também pode passar um array de arrays pivot para fornecer dados pivot únicos para cada model relacionado:

```php
$user = User::factory()
    ->hasAttached(
        Role::factory(),
        [
            ['active' => true],
            ['active' => false],
        ]
    )
    ->create();
```

Se você já tiver instâncias de model que gostaria de anexar aos models que está criando, você pode passar as instâncias de model para o método `hasAttached`. Neste exemplo, os mesmos três papéis serão anexados aos três usuários:

```php
$roles = Role::factory()->count(3)->create();

$users = User::factory()
    ->count(3)
    ->hasAttached($roles, ['active' => true])
    ->create();
```

<a name="many-to-many-relationships-using-magic-methods"></a>
#### Usando Métodos Mágicos

Para maior conveniência, você pode usar os métodos mágicos de relacionamento de factory do Laravel para definir relacionamentos muitos para muitos. Por exemplo, o exemplo a seguir usará a convenção para determinar que os models relacionados devem ser criados por meio de um método de relacionamento `roles` no model `User`:

```php
$user = User::factory()
    ->hasRoles(1, [
        'name' => 'Editor'
    ])
    ->create();
```

<a name="polymorphic-relationships"></a>
### Relacionamentos Polimórficos

[Relacionamentos polimórficos](/docs/{{version}}/eloquent-relationships#polymorphic-relationships) também podem ser criados usando factories. Os relacionamentos polimórficos "morph many" são criados da mesma forma que os relacionamentos típicos "has many". Por exemplo, se um model `App\Models\Post` tiver um relacionamento `morphMany` com um model `App\Models\Comment`:

```php
use App\Models\Post;

$post = Post::factory()->hasComments(3)->create();
```

<a name="morph-to-relationships"></a>
#### Relacionamentos Morph To

Os métodos mágicos não podem ser usados para criar relacionamentos `morphTo`. Em vez disso, o método `for` deve ser usado diretamente e o nome do relacionamento deve ser fornecido explicitamente. Por exemplo, imagine que o model `Comment` tenha um método `commentable` que define um relacionamento `morphTo`. Nessa situação, podemos criar três comentários que pertencem a um único post usando o método `for` diretamente:

```php
$comments = Comment::factory()->count(3)->for(
    Post::factory(), 'commentable'
)->create();
```

<a name="polymorphic-many-to-many-relationships"></a>
#### Relacionamentos Polimórficos Muitos para Muitos

Os relacionamentos polimórficos "many to many" (`morphToMany` / `morphedByMany`) podem ser criados da mesma forma que os relacionamentos "many to many" não polimórficos:

```php
use App\Models\Tag;
use App\Models\Video;

$video = Video::factory()
    ->hasAttached(
        Tag::factory()->count(3),
        ['public' => true]
    )
    ->create();
```

É claro que o método mágico `has` também pode ser usado para criar relacionamentos polimórficos "many to many":

```php
$video = Video::factory()
    ->hasTags(3, ['public' => true])
    ->create();
```

<a name="defining-relationships-within-factories"></a>
### Definindo Relacionamentos Dentro de Factories

Para definir um relacionamento dentro da sua factory de model, normalmente você atribui uma nova instância de factory à chave estrangeira do relacionamento. Isso normalmente é feito para os relacionamentos "inversos", como os relacionamentos `belongsTo` e `morphTo`. Por exemplo, se você quiser criar um novo usuário ao criar um post, você pode fazer o seguinte:

```php
use App\Models\User;

/**
 * Define the model's default state.
 *
 * @return array<string, mixed>
 */
public function definition(): array
{
    return [
        'user_id' => User::factory(),
        'title' => fake()->title(),
        'content' => fake()->paragraph(),
    ];
}
```

Se as colunas do relacionamento dependerem da factory que o define, você pode atribuir um closure a um atributo. O closure receberá o array de atributos avaliados da factory:

```php
/**
 * Define the model's default state.
 *
 * @return array<string, mixed>
 */
public function definition(): array
{
    return [
        'user_id' => User::factory(),
        'user_type' => function (array $attributes) {
            return User::find($attributes['user_id'])->type;
        },
        'title' => fake()->title(),
        'content' => fake()->paragraph(),
    ];
}
```

<a name="recycling-an-existing-model-for-relationships"></a>
### Reciclando um Model Existente para Relacionamentos

Se você tiver models que compartilham um relacionamento comum com outro model, você pode usar o método `recycle` para garantir que uma única instância do model relacionado seja reciclada para todos os relacionamentos criados pela factory.

Por exemplo, imagine que você tenha os models `Airline`, `Flight` e `Ticket`, em que o ticket pertence a uma companhia aérea e a um voo, e o voo também pertence a uma companhia aérea. Ao criar tickets, você provavelmente vai querer a mesma companhia aérea tanto para o ticket quanto para o voo, então você pode passar uma instância de companhia aérea para o método `recycle`:

```php
Ticket::factory()
    ->recycle(Airline::factory()->create())
    ->create();
```

Você pode achar o método `recycle` particularmente útil se tiver models pertencentes a um usuário ou equipe comum.

O método `recycle` também aceita uma coleção de models existentes. Quando uma coleção é fornecida ao método `recycle`, um model aleatório da coleção será escolhido quando a factory precisar de um model desse tipo:

```php
Ticket::factory()
    ->recycle($airlines)
    ->create();
```
