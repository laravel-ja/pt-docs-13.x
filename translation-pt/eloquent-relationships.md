# Eloquent: Relacionamentos

- [Introdução](#introduction)
- [Definindo Relacionamentos](#defining-relationships)
    - [Um para Um / Has One](#one-to-one)
    - [Um para Muitos / Has Many](#one-to-many)
    - [Um para Muitos (Inverso) / Belongs To](#one-to-many-inverse)
    - [Has One of Many](#has-one-of-many)
    - [Has One Through](#has-one-through)
    - [Has Many Through](#has-many-through)
- [Relacionamentos com Escopo](#scoped-relationships)
- [Relacionamentos Muitos para Muitos](#many-to-many)
    - [Recuperando Colunas da Tabela Intermediária](#retrieving-intermediate-table-columns)
    - [Filtrando Consultas por Meio de Colunas da Tabela Intermediária](#filtering-queries-via-intermediate-table-columns)
    - [Ordenando Consultas por Meio de Colunas da Tabela Intermediária](#ordering-queries-via-intermediate-table-columns)
    - [Definindo Models Personalizados de Tabela Intermediária](#defining-custom-intermediate-table-models)
        - [Hidratação Automática de Relacionamentos Pivot](#automatically-hydrating-pivot-relationships)
- [Relacionamentos Polimórficos](#polymorphic-relationships)
    - [Um para Um](#one-to-one-polymorphic-relations)
    - [Um para Muitos](#one-to-many-polymorphic-relations)
    - [Um de Muitos](#one-of-many-polymorphic-relations)
    - [Muitos para Muitos](#many-to-many-polymorphic-relations)
    - [Tipos Polimórficos Personalizados](#custom-polymorphic-types)
- [Relacionamentos Dinâmicos](#dynamic-relationships)
- [Consultando Relacionamentos](#querying-relations)
    - [Métodos de Relacionamento vs. Propriedades Dinâmicas](#relationship-methods-vs-dynamic-properties)
    - [Consultando a Existência de Relacionamentos](#querying-relationship-existence)
    - [Consultando a Ausência de Relacionamentos](#querying-relationship-absence)
    - [Consultando Relacionamentos Morph To](#querying-morph-to-relationships)
- [Agregando Models Relacionados](#aggregating-related-models)
    - [Contando Models Relacionados](#counting-related-models)
    - [Outras Funções Agregadas](#other-aggregate-functions)
    - [Contando Models Relacionados em Relacionamentos Morph To](#counting-related-models-on-morph-to-relationships)
- [Carregamento Antecipado](#eager-loading)
    - [Restringindo Carregamentos Antecipados](#constraining-eager-loads)
    - [Carregamento Antecipado Preguiçoso](#lazy-eager-loading)
    - [Carregamento Antecipado Automático](#automatic-eager-loading)
    - [Impedindo o Carregamento Preguiçoso](#preventing-lazy-loading)
- [Inserindo e Atualizando Models Relacionados](#inserting-and-updating-related-models)
    - [O Método `save`](#the-save-method)
    - [O Método `create`](#the-create-method)
    - [Relacionamentos Belongs To](#updating-belongs-to-relationships)
    - [Relacionamentos Muitos para Muitos](#updating-many-to-many-relationships)
- [Atualizando Timestamps do Model Pai](#touching-parent-timestamps)

<a name="introduction"></a>
## Introdução

Tabelas de banco de dados costumam estar relacionadas umas às outras. Por exemplo, uma postagem de blog pode ter muitos comentários ou um pedido pode estar relacionado ao usuário que o fez. O Eloquent torna o gerenciamento e o trabalho com esses relacionamentos fáceis e oferece suporte a uma variedade de relacionamentos comuns:

<div class="content-list" markdown="1">

- [Um para Um](#one-to-one)
- [Um para Muitos](#one-to-many)
- [Muitos para Muitos](#many-to-many)
- [Has One Through](#has-one-through)
- [Has Many Through](#has-many-through)
- [Um para Um (Polimórfico)](#one-to-one-polymorphic-relations)
- [Um para Muitos (Polimórfico)](#one-to-many-polymorphic-relations)
- [Muitos para Muitos (Polimórfico)](#many-to-many-polymorphic-relations)

</div>

<a name="defining-relationships"></a>
## Definindo Relacionamentos

Os relacionamentos do Eloquent são definidos como métodos nas classes de model Eloquent da sua aplicação. Como os relacionamentos também servem como [construtores de consultas](/docs/{{version}}/queries) poderosos, definir relacionamentos como métodos oferece recursos poderosos de encadeamento de métodos e de consulta. Por exemplo, podemos encadear restrições de consulta adicionais a este relacionamento `posts`:

```php
$user->posts()->where('active', 1)->get();
```

Mas, antes de nos aprofundarmos demais no uso de relacionamentos, vamos aprender como definir cada tipo de relacionamento oferecido pelo Eloquent.

<a name="one-to-one"></a>
### Um para Um / Has One

Um relacionamento um para um é um tipo muito básico de relacionamento de banco de dados. Por exemplo, um model `User` pode estar associado a um model `Phone`. Para definir esse relacionamento, colocaremos um método `phone` no model `User`. O método `phone` deve chamar o método `hasOne` e retornar seu resultado. O método `hasOne` está disponível para o seu model por meio da classe base `Illuminate\Database\Eloquent\Model` do model:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasOne;

class User extends Model
{
    /**
     * Get the phone associated with the user.
     */
    public function phone(): HasOne
    {
        return $this->hasOne(Phone::class);
    }
}
```

O primeiro argumento passado ao método `hasOne` é o nome da classe do model relacionado. Depois que o relacionamento for definido, podemos recuperar o registro relacionado usando as propriedades dinâmicas do Eloquent. As propriedades dinâmicas permitem acessar métodos de relacionamento como se fossem propriedades definidas no model:

```php
$phone = User::find(1)->phone;
```

O Eloquent determina a chave estrangeira do relacionamento com base no nome do model pai. Nesse caso, presume-se automaticamente que o model `Phone` tenha uma chave estrangeira `user_id`. Se você quiser substituir essa convenção, pode passar um segundo argumento ao método `hasOne`:

```php
return $this->hasOne(Phone::class, 'foreign_key');
```

Além disso, o Eloquent presume que a chave estrangeira deve ter um valor correspondente à coluna de chave primária do pai. Em outras palavras, o Eloquent procurará o valor da coluna `id` do usuário na coluna `user_id` do registro `Phone`. Se você quiser que o relacionamento use um valor de chave primária diferente de `id` ou da chave primária do seu model, pode passar um terceiro argumento ao método `hasOne`:

```php
return $this->hasOne(Phone::class, 'foreign_key', 'local_key');
```

<a name="one-to-one-defining-the-inverse-of-the-relationship"></a>
#### Definindo o Inverso do Relacionamento

Então, podemos acessar o model `Phone` a partir do nosso model `User`. Em seguida, vamos definir um relacionamento no model `Phone` que nos permita acessar o usuário dono do telefone. Podemos definir o inverso de um relacionamento `hasOne` usando o método `belongsTo`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Phone extends Model
{
    /**
     * Get the user that owns the phone.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

Ao invocar o método `user`, o Eloquent tentará encontrar um model `User` que tenha um `id` correspondente à coluna `user_id` do model `Phone`.

O Eloquent determina o nome da chave estrangeira examinando o nome do método de relacionamento e acrescentando o sufixo `_id` ao nome do método. Portanto, nesse caso, o Eloquent presume que o model `Phone` tenha uma coluna `user_id`. No entanto, se a chave estrangeira no model `Phone` não for `user_id`, você pode passar um nome de chave personalizado como segundo argumento ao método `belongsTo`:

```php
/**
 * Get the user that owns the phone.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class, 'foreign_key');
}
```

Se o model pai não usar `id` como chave primária, ou se você quiser encontrar o model associado usando uma coluna diferente, pode passar um terceiro argumento ao método `belongsTo` especificando a chave personalizada da tabela pai:

```php
/**
 * Obtenha o usuário que possui o telefone
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class, 'foreign_key', 'owner_key');
}
```

<a name="one-to-many"></a>
### Um para Muitos / Has Many

Um relacionamento um para muitos é usado para definir relacionamentos nos quais um único model é o pai de um ou mais models filhos. Por exemplo, uma postagem de blog pode ter um número infinito de comentários. Como todos os outros relacionamentos do Eloquent, os relacionamentos um para muitos são definidos criando um método no seu model Eloquent:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Post extends Model
{
    /**
     * Obtenha os comentários do post do blog
     */
    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class);
    }
}
```

Lembre-se: o Eloquent determinará automaticamente a coluna de chave estrangeira correta para o model `Comment`. Por convenção, o Eloquent pegará o nome em "snake case" do model pai e acrescentará o sufixo `_id`. Portanto, neste exemplo, o Eloquent presumirá que a coluna de chave estrangeira do model `Comment` é `post_id`.

Depois que o método de relacionamento tiver sido definido, podemos acessar a [coleção](/docs/{{version}}/eloquent-collections) de comentários relacionados acessando a propriedade `comments`. Lembre-se: como o Eloquent oferece "propriedades dinâmicas de relacionamento", podemos acessar métodos de relacionamento como se tivessem sido definidos como propriedades no model:

```php
use App\Models\Post;

$comments = Post::find(1)->comments;

foreach ($comments as $comment) {
    // ...
}
```

Como todos os relacionamentos também servem como construtores de consultas, você pode adicionar mais restrições à consulta de relacionamento chamando o método `comments` e continuando a encadear condições na consulta:

```php
$comment = Post::find(1)->comments()
    ->where('title', 'foo')
    ->first();
```

Assim como no método `hasOne`, você também pode substituir as chaves estrangeira e local passando argumentos adicionais ao método `hasMany`:

```php
return $this->hasMany(Comment::class, 'foreign_key');

return $this->hasMany(Comment::class, 'foreign_key', 'local_key');
```

<a name="automatically-hydrating-parent-models-on-children"></a>
#### Hidratação Automática de Models Pais em Models Filhos

Mesmo ao utilizar o carregamento antecipado do Eloquent, problemas de consulta "N + 1" podem surgir se você tentar acessar o model pai a partir de um model filho enquanto percorre os models filhos:

```php
$posts = Post::with('comments')->get();

foreach ($posts as $post) {
    foreach ($post->comments as $comment) {
        echo $comment->post->title;
    }
}
```

No exemplo acima, foi introduzido um problema de consulta "N + 1" porque, mesmo que os comentários tenham sido carregados antecipadamente para cada model `Post`, o Eloquent não hidrata automaticamente o `Post` pai em cada model `Comment` filho.

Se você quiser que o Eloquent hidrate automaticamente models pais nos seus filhos, pode invocar o método `chaperone` ao definir um relacionamento `hasMany`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Post extends Model
{
    /**
     * Obtenha os comentários do post do blog
     */
    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class)->chaperone();
    }
}
```

Ou, se você quiser optar pela hidratação automática do pai em tempo de execução, pode invocar o `chaperone` ao carregar antecipadamente o relacionamento:

```php
use App\Models\Post;

$posts = Post::with([
    'comments' => fn ($comments) => $comments->chaperone(),
])->get();
```

<a name="one-to-many-inverse"></a>
### Um para Muitos (Inverso) / Belongs To

Agora que podemos acessar todos os comentários de uma postagem, vamos definir um relacionamento que permita a um comentário acessar sua postagem pai. Para definir o inverso de um relacionamento `hasMany`, defina um método de relacionamento no model filho que chame o método `belongsTo`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Comment extends Model
{
    /**
     * Obtenha o post que possui o comentário
     */
    public function post(): BelongsTo
    {
        return $this->belongsTo(Post::class);
    }
}
```

Depois que o relacionamento tiver sido definido, podemos recuperar a postagem pai de um comentário acessando a propriedade dinâmica de relacionamento `post`:

```php
use App\Models\Comment;

$comment = Comment::find(1);

return $comment->post->title;
```

No exemplo acima, o Eloquent tentará encontrar um model `Post` que tenha um `id` correspondente à coluna `post_id` do model `Comment`.

O Eloquent determina o nome padrão da chave estrangeira examinando o nome do método de relacionamento e acrescentando ao nome do método um `_` seguido pelo nome da coluna de chave primária do model pai. Portanto, neste exemplo, o Eloquent presumirá que a chave estrangeira do model `Post` na tabela `comments` é `post_id`.

No entanto, se a chave estrangeira do seu relacionamento não seguir essas convenções, você pode passar um nome de chave estrangeira personalizado como segundo argumento ao método `belongsTo`:

```php
/**
 * Get the post that owns the comment.
 */
public function post(): BelongsTo
{
    return $this->belongsTo(Post::class, 'foreign_key');
}
```

Se o seu model pai não usar `id` como chave primária, ou se você quiser encontrar o model associado usando uma coluna diferente, pode passar um terceiro argumento ao método `belongsTo` especificando a chave personalizada da sua tabela pai:

```php
/**
 * Obtenha o post que possui o comentário
 */
public function post(): BelongsTo
{
    return $this->belongsTo(Post::class, 'foreign_key', 'owner_key');
}
```

<a name="default-models"></a>
#### Models Padrão

Os relacionamentos `belongsTo`, `hasOne`, `hasOneThrough` e `morphOne` permitem definir um model padrão que será retornado se o relacionamento informado for `null`. Esse padrão é frequentemente chamado de [padrão Null Object](https://en.wikipedia.org/wiki/Null_Object_pattern) e pode ajudar a remover verificações condicionais do seu código. No exemplo a seguir, o relacionamento `user` retornará um model `App\Models\User` vazio se nenhum usuário estiver anexado ao model `Post`:

```php
/**
 * Obtenha o autor do post
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault();
}
```

Para preencher o model padrão com atributos, você pode passar um array ou um closure ao método `withDefault`:

```php
/**
 * Obtenha o autor do post
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault([
        'name' => 'Guest Author',
    ]);
}

/**
 * Get the author of the post.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault(function (User $user, Post $post) {
        $user->name = 'Guest Author';
    });
}
```

<a name="querying-belongs-to-relationships"></a>
#### Consultando Relacionamentos Belongs To

Ao consultar os filhos de um relacionamento "belongs to", você pode construir manualmente a cláusula `where` para recuperar os models Eloquent correspondentes:

```php
use App\Models\Post;

$posts = Post::where('user_id', $user->id)->get();
```

No entanto, você pode achar mais conveniente usar o método `whereBelongsTo`, que determinará automaticamente o relacionamento e a chave estrangeira corretos para o model informado:

```php
$posts = Post::whereBelongsTo($user)->get();
```

Você também pode fornecer uma instância de [coleção](/docs/{{version}}/eloquent-collections) ao método `whereBelongsTo`. Ao fazer isso, o Laravel recuperará os models que pertencem a qualquer um dos models pais dentro da coleção:

```php
$users = User::where('vip', true)->get();

$posts = Post::whereBelongsTo($users)->get();
```

Por padrão, o Laravel determinará o relacionamento associado ao model informado com base no nome da classe do model; no entanto, você pode especificar o nome do relacionamento manualmente fornecendo-o como segundo argumento ao método `whereBelongsTo`:

```php
$posts = Post::whereBelongsTo($user, 'author')->get();
```

<a name="has-one-of-many"></a>
### Has One of Many

Às vezes, um model pode ter muitos models relacionados, mas você quer recuperar facilmente o model relacionado "mais recente" ou "mais antigo" do relacionamento. Por exemplo, um model `User` pode estar relacionado a muitos models `Order`, mas você quer definir uma maneira conveniente de interagir com o pedido mais recente feito pelo usuário. Você pode conseguir isso usando o tipo de relacionamento `hasOne` combinado com os métodos `ofMany`:

```php
/**
 * Get the user's most recent order.
 */
public function latestOrder(): HasOne
{
    return $this->hasOne(Order::class)->latestOfMany();
}
```

Da mesma forma, você pode definir um método para recuperar o model relacionado "mais antigo", ou primeiro, de um relacionamento:

```php
/**
 * Get the user's oldest order.
 */
public function oldestOrder(): HasOne
{
    return $this->hasOne(Order::class)->oldestOfMany();
}
```

Por padrão, os métodos `latestOfMany` e `oldestOfMany` recuperarão o model relacionado mais recente ou mais antigo com base na chave primária do model, que deve ser ordenável. No entanto, às vezes você pode querer recuperar um único model de um relacionamento maior usando um critério de ordenação diferente.

Por exemplo, usando o método `ofMany`, você pode recuperar o pedido mais caro do usuário. O método `ofMany` aceita a coluna ordenável como primeiro argumento e qual função agregada (`min` ou `max`) aplicar ao consultar o model relacionado:

```php
/**
 * Get the user's largest order.
 */
public function largestOrder(): HasOne
{
    return $this->hasOne(Order::class)->ofMany('price', 'max');
}
```

> [!WARNING]
> Porque o PostgreSQL não oferece suporte à execução da função `MAX` em colunas UUID, atualmente não é possível usar relacionamentos um de muitos em combinação com colunas UUID do PostgreSQL.

<a name="converting-many-relationships-to-has-one-relationships"></a>
#### Convertendo Relacionamentos "Many" para Relacionamentos Has One

Muitas vezes, ao recuperar um único model usando os métodos `latestOfMany`, `oldestOfMany` ou `ofMany`, você já tem um relacionamento "has many" definido para o mesmo model. Para maior conveniência, o Laravel permite converter facilmente esse relacionamento em um relacionamento "has one" invocando o método `one` no relacionamento:

```php
/**
 * Obtenha os pedidos do usuário
 */
public function orders(): HasMany
{
    return $this->hasMany(Order::class);
}

/**
 * Obtenha o maior pedido do usuário
 */
public function largestOrder(): HasOne
{
    return $this->orders()->one()->ofMany('price', 'max');
}
```

Você também pode usar o método `one` para converter relacionamentos `HasManyThrough` em relacionamentos `HasOneThrough`:

```php
public function latestDeployment(): HasOneThrough
{
    return $this->deployments()->one()->latestOfMany();
}
```

<a name="advanced-has-one-of-many-relationships"></a>
#### Relacionamentos Has One of Many Avançados

É possível construir relacionamentos "has one of many" mais avançados. Por exemplo, um model `Product` pode ter muitos models `Price` associados que são mantidos no sistema mesmo depois que um novo preço é publicado. Além disso, novos dados de preço do produto podem ser publicados com antecedência para entrarem em vigor em uma data futura por meio de uma coluna `published_at`.

Então, resumindo, precisamos recuperar o preço publicado mais recente cuja data de publicação não esteja no futuro. Além disso, se dois preços tiverem a mesma data de publicação, preferiremos o preço com o maior ID. Para conseguir isso, devemos passar um array ao método `ofMany` contendo as colunas ordenáveis que determinam o preço mais recente. Além disso, um closure será fornecido como segundo argumento ao método `ofMany`. Esse closure será responsável por adicionar restrições adicionais de data de publicação à consulta de relacionamento:

```php
/**
 * Get the current pricing for the product.
 */
public function currentPricing(): HasOne
{
    return $this->hasOne(Price::class)->ofMany([
        'published_at' => 'max',
        'id' => 'max',
    ], function (Builder $query) {
        $query->where('published_at', '<', now());
    });
}
```

<a name="has-one-through"></a>
### Has One Through

O relacionamento "has-one-through" define um relacionamento um para um com outro model. No entanto, esse relacionamento indica que o model declarante pode ser associado a uma instância de outro model prosseguindo _por meio_ de um terceiro model.

Por exemplo, em uma aplicação de oficina mecânica de veículos, cada model `Mechanic` pode estar associado a um model `Car`, e cada model `Car` pode estar associado a um model `Owner`. Embora o mecânico e o proprietário não tenham relacionamento direto no banco de dados, o mecânico pode acessar o proprietário _por meio_ do model `Car`. Vamos analisar as tabelas necessárias para definir esse relacionamento:

```text
mechanics
    id - integer
    name - string

cars
    id - integer
    model - string
    mechanic_id - integer

owners
    id - integer
    name - string
    car_id - integer
```

Agora que examinamos a estrutura da tabela do relacionamento, vamos definir o relacionamento no model `Mechanic`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasOneThrough;

class Mechanic extends Model
{
    /**
     * Obtenha o proprietário do carro
     */
    public function carOwner(): HasOneThrough
    {
        return $this->hasOneThrough(Owner::class, Car::class);
    }
}
```

O primeiro argumento passado ao método `hasOneThrough` é o nome do model final que desejamos acessar, enquanto o segundo argumento é o nome do model intermediário.

Ou, se os relacionamentos relevantes já tiverem sido definidos em todos os models envolvidos no relacionamento, você pode definir fluentemente um relacionamento "has-one-through" invocando o método `through` e fornecendo os nomes desses relacionamentos. Por exemplo, se o model `Mechanic` tiver um relacionamento `cars` e o model `Car` tiver um relacionamento `owner`, você pode definir um relacionamento "has-one-through" conectando o mecânico e o proprietário assim:

```php
// Sintaxe baseada em string
return $this->through('cars')->has('owner');

// Dynamic syntax...
return $this->throughCars()->hasOwner();
```

<a name="has-one-through-key-conventions"></a>
#### Convenções de Chaves

As convenções típicas de chave estrangeira do Eloquent serão usadas ao executar as consultas do relacionamento. Se você quiser personalizar as chaves do relacionamento, pode passá-las como terceiro e quarto argumentos ao método `hasOneThrough`. O terceiro argumento é o nome da chave estrangeira no model intermediário. O quarto argumento é o nome da chave estrangeira no model final. O quinto argumento é a chave local, enquanto o sexto argumento é a chave local do model intermediário:

```php
class Mechanic extends Model
{
    /**
     * Obtenha o proprietário do carro
     */
    public function carOwner(): HasOneThrough
    {
        return $this->hasOneThrough(
            Owner::class,
            Car::class,
            'mechanic_id', // Chave estrangeira na tabela cars
            'car_id', // Foreign key on the owners table...
            'id', // Local key on the mechanics table...
            'id' // Local key on the cars table...
        );
    }
}
```

Ou, como discutido anteriormente, se os relacionamentos relevantes já tiverem sido definidos em todos os models envolvidos no relacionamento, você pode definir fluentemente um relacionamento "has-one-through" invocando o método `through` e fornecendo os nomes desses relacionamentos. Essa abordagem oferece a vantagem de reutilizar as convenções de chaves já definidas nos relacionamentos existentes:

```php
// Sintaxe baseada em string
return $this->through('cars')->has('owner');

// Dynamic syntax...
return $this->throughCars()->hasOwner();
```

<a name="has-many-through"></a>
### Has Many Through

O relacionamento "has-many-through" oferece uma maneira conveniente de acessar relacionamentos distantes por meio de um relacionamento intermediário. Por exemplo, vamos supor que estamos construindo uma plataforma de implantação como o [Laravel Cloud](https://cloud.laravel.com). Um model `Application` pode acessar muitos models `Deployment` por meio de um model intermediário `Environment`. Usando esse exemplo, você poderia facilmente reunir todas as implantações de uma determinada aplicação. Vamos analisar as tabelas necessárias para definir esse relacionamento:

```text
applications
    id - integer
    name - string

environments
    id - integer
    application_id - integer
    name - string

deployments
    id - integer
    environment_id - integer
    commit_hash - string
```

Agora que examinamos a estrutura da tabela do relacionamento, vamos definir o relacionamento no model `Application`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasManyThrough;

class Application extends Model
{
    /**
     * Obtenha todas as implantações da aplicação
     */
    public function deployments(): HasManyThrough
    {
        return $this->hasManyThrough(Deployment::class, Environment::class);
    }
}
```

O primeiro argumento passado ao método `hasManyThrough` é o nome do model final que desejamos acessar, enquanto o segundo argumento é o nome do model intermediário.

Ou, se os relacionamentos relevantes já tiverem sido definidos em todos os models envolvidos no relacionamento, você pode definir fluentemente um relacionamento "has-many-through" invocando o método `through` e fornecendo os nomes desses relacionamentos. Por exemplo, se o model `Application` tiver um relacionamento `environments` e o model `Environment` tiver um relacionamento `deployments`, você pode definir um relacionamento "has-many-through" conectando a aplicação e as implantações assim:

```php
// Sintaxe baseada em string
return $this->through('environments')->has('deployments');

// Dynamic syntax...
return $this->throughEnvironments()->hasDeployments();
```

Embora a tabela do model `Deployment` não contenha uma coluna `application_id`, o relacionamento `hasManyThrough` oferece acesso às implantações de uma aplicação por meio de `$application->deployments`. Para recuperar esses models, o Eloquent inspeciona a coluna `application_id` na tabela do model intermediário `Environment`. Após encontrar os IDs de ambiente relevantes, eles são usados para consultar a tabela do model `Deployment`.

<a name="has-many-through-key-conventions"></a>
#### Convenções de Chaves

As convenções típicas de chave estrangeira do Eloquent serão usadas ao executar as consultas do relacionamento. Se você quiser personalizar as chaves do relacionamento, pode passá-las como terceiro e quarto argumentos ao método `hasManyThrough`. O terceiro argumento é o nome da chave estrangeira no model intermediário. O quarto argumento é o nome da chave estrangeira no model final. O quinto argumento é a chave local, enquanto o sexto argumento é a chave local do model intermediário:

```php
class Application extends Model
{
    public function deployments(): HasManyThrough
    {
        return $this->hasManyThrough(
            Deployment::class,
            Environment::class,
            'application_id', // Chave estrangeira na tabela environments
            'environment_id', // Foreign key on the deployments table...
            'id', // Local key on the applications table...
            'id' // Local key on the environments table...
        );
    }
}
```

Ou, como discutido anteriormente, se os relacionamentos relevantes já tiverem sido definidos em todos os models envolvidos no relacionamento, você pode definir fluentemente um relacionamento "has-many-through" invocando o método `through` e fornecendo os nomes desses relacionamentos. Essa abordagem oferece a vantagem de reutilizar as convenções de chaves já definidas nos relacionamentos existentes:

```php
// Sintaxe baseada em string
return $this->through('environments')->has('deployments');

// Dynamic syntax...
return $this->throughEnvironments()->hasDeployments();
```

<a name="scoped-relationships"></a>
### Relacionamentos com Escopo

É comum adicionar métodos adicionais aos models que restringem relacionamentos. Por exemplo, você pode adicionar um método `featuredPosts` a um model `User` que restrinja o relacionamento mais amplo `posts` com uma restrição `where` adicional:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class User extends Model
{
    /**
     * Obtenha os posts do usuário
     */
    public function posts(): HasMany
    {
        return $this->hasMany(Post::class)->latest();
    }

    /**
     * Obtenha os posts em destaque do usuário
     */
    public function featuredPosts(): HasMany
    {
        return $this->posts()->where('featured', true);
    }
}
```

No entanto, se você tentar criar um model por meio do método `featuredPosts`, seu atributo `featured` não será definido como `true`. Se você quiser criar models por meio de métodos de relacionamento e também especificar atributos que devem ser adicionados a todos os models criados por meio desse relacionamento, pode usar o método `withAttributes` ao construir a consulta de relacionamento:

```php
/**
 * Get the user's featured posts.
 */
public function featuredPosts(): HasMany
{
    return $this->posts()->withAttributes(['featured' => true]);
}
```

O método `withAttributes` adicionará condições `where` à consulta usando os atributos informados e também adicionará os atributos informados a quaisquer models criados por meio do método de relacionamento:

```php
$post = $user->featuredPosts()->create(['title' => 'Featured Post']);

$post->featured; // true
```

Para instruir o método `withAttributes` a não adicionar condições `where` à consulta, você pode definir o argumento `asConditions` como `false`:

```php
return $this->posts()->withAttributes(['featured' => true], asConditions: false);
```

<a name="many-to-many"></a>
## Relacionamentos Muitos para Muitos

Os relacionamentos muitos para muitos são um pouco mais complicados do que os relacionamentos `hasOne` e `hasMany`. Um exemplo de relacionamento muitos para muitos é um usuário que tem muitas funções e essas funções também são compartilhadas por outros usuários na aplicação. Por exemplo, um usuário pode receber a função de "Author" e "Editor"; no entanto, essas funções também podem ser atribuídas a outros usuários. Portanto, um usuário tem muitas funções e uma função tem muitos usuários.

<a name="many-to-many-table-structure"></a>
#### Estrutura da Tabela

Para definir esse relacionamento, são necessárias três tabelas de banco de dados: `users`, `roles` e `role_user`. A tabela `role_user` é derivada da ordem alfabética dos nomes dos models relacionados e contém as colunas `user_id` e `role_id`. Essa tabela é usada como tabela intermediária ligando os usuários e as funções.

Lembre-se: como uma função pode pertencer a muitos usuários, não podemos simplesmente colocar uma coluna `user_id` na tabela `roles`. Isso significaria que uma função poderia pertencer a apenas um único usuário. Para oferecer suporte à atribuição de funções a vários usuários, a tabela `role_user` é necessária. Podemos resumir a estrutura da tabela do relacionamento assim:

```text
users
    id - integer
    name - string

roles
    id - integer
    name - string

role_user
    user_id - integer
    role_id - integer
```

<a name="many-to-many-model-structure"></a>
#### Estrutura do Model

Os relacionamentos muitos para muitos são definidos escrevendo um método que retorna o resultado do método `belongsToMany`. O método `belongsToMany` é fornecido pela classe base `Illuminate\Database\Eloquent\Model`, usada por todos os models Eloquent da sua aplicação. Por exemplo, vamos definir um método `roles` no nosso model `User`. O primeiro argumento passado a esse método é o nome da classe do model relacionado:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class User extends Model
{
    /**
     * The roles that belong to the user.
     */
    public function roles(): BelongsToMany
    {
        return $this->belongsToMany(Role::class);
    }
}
```

Depois que o relacionamento for definido, você pode acessar as funções do usuário usando a propriedade dinâmica de relacionamento `roles`:

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->roles as $role) {
    // ...
}
```

Como todos os relacionamentos também servem como construtores de consultas, você pode adicionar mais restrições à consulta de relacionamento chamando o método `roles` e continuando a encadear condições na consulta:

```php
$roles = User::find(1)->roles()->orderBy('name')->get();
```

Para determinar o nome da tabela intermediária do relacionamento, o Eloquent juntará os dois nomes de models relacionados em ordem alfabética. No entanto, você pode substituir essa convenção. Você pode fazer isso passando um segundo argumento ao método `belongsToMany`:

```php
return $this->belongsToMany(Role::class, 'role_user');
```

Além de personalizar o nome da tabela intermediária, você também pode personalizar os nomes das colunas das chaves na tabela passando argumentos adicionais ao método `belongsToMany`. O terceiro argumento é o nome da chave estrangeira do model em que você está definindo o relacionamento, enquanto o quarto argumento é o nome da chave estrangeira do model ao qual você está se juntando:

```php
return $this->belongsToMany(Role::class, 'role_user', 'user_id', 'role_id');
```

<a name="many-to-many-defining-the-inverse-of-the-relationship"></a>
#### Definindo o Inverso do Relacionamento

Para definir o "inverso" de um relacionamento muitos para muitos, você deve definir um método no model relacionado que também retorne o resultado do método `belongsToMany`. Para completar nosso exemplo de usuário / função, vamos definir o método `users` no model `Role`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Role extends Model
{
    /**
     * The users that belong to the role.
     */
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class);
    }
}
```

Como você pode ver, o relacionamento é definido exatamente da mesma forma que seu equivalente no model `User`, com a exceção de referenciar o model `App\Models\User`. Como estamos reutilizando o método `belongsToMany`, todas as opções usuais de personalização de tabela e chave estão disponíveis ao definir o "inverso" de relacionamentos muitos para muitos.

<a name="retrieving-intermediate-table-columns"></a>
### Recuperando Colunas da Tabela Intermediária

Como você já aprendeu, trabalhar com relacionamentos muitos para muitos requer a presença de uma tabela intermediária. O Eloquent oferece algumas maneiras muito úteis de interagir com essa tabela. Por exemplo, vamos supor que nosso model `User` tenha muitos models `Role` aos quais está relacionado. Depois de acessar esse relacionamento, podemos acessar a tabela intermediária usando o atributo `pivot` nos models:

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->roles as $role) {
    echo $role->pivot->created_at;
}
```

Observe que cada model `Role` que recuperamos recebe automaticamente um atributo `pivot`. Esse atributo contém um model que representa a tabela intermediária.

Por padrão, apenas as chaves do model estarão presentes no model `pivot`. Se sua tabela intermediária contiver atributos extras, você deve especificá-los ao definir o relacionamento:

```php
return $this->belongsToMany(Role::class)->withPivot('active', 'created_by');
```

Se você quiser que sua tabela intermediária tenha timestamps `created_at` e `updated_at` mantidos automaticamente pelo Eloquent, chame o método `withTimestamps` ao definir o relacionamento:

```php
return $this->belongsToMany(Role::class)->withTimestamps();
```

> [!WARNING]
> Tabelas intermediárias que utilizam os timestamps mantidos automaticamente pelo Eloquent devem ter as colunas de timestamp `created_at` e `updated_at`.

<a name="customizing-the-pivot-attribute-name"></a>
#### Personalizando o Nome do Atributo `pivot`

Como observado anteriormente, os atributos da tabela intermediária podem ser acessados nos models por meio do atributo `pivot`. No entanto, você pode personalizar o nome desse atributo para refletir melhor seu propósito dentro da sua aplicação.

Por exemplo, se sua aplicação contiver usuários que podem assinar podcasts, você provavelmente tem um relacionamento muitos para muitos entre usuários e podcasts. Nesse caso, você pode querer renomear seu atributo de tabela intermediária para `subscription` em vez de `pivot`. Isso pode ser feito usando o método `as` ao definir o relacionamento:

```php
return $this->belongsToMany(Podcast::class)
    ->as('subscription')
    ->withTimestamps();
```

Depois que o atributo personalizado da tabela intermediária tiver sido especificado, você pode acessar os dados da tabela intermediária usando o nome personalizado:

```php
$users = User::with('podcasts')->get();

foreach ($users->flatMap->podcasts as $podcast) {
    echo $podcast->subscription->created_at;
}
```

<a name="filtering-queries-via-intermediate-table-columns"></a>
### Filtrando Consultas por Meio de Colunas da Tabela Intermediária

Você também pode filtrar os resultados retornados pelas consultas de relacionamento `belongsToMany` usando os métodos `wherePivot`, `wherePivotIn`, `wherePivotNotIn`, `wherePivotBetween`, `wherePivotNotBetween`, `wherePivotNull` e `wherePivotNotNull` ao definir o relacionamento:

```php
return $this->belongsToMany(Role::class)
    ->wherePivot('approved', 1);

return $this->belongsToMany(Role::class)
    ->wherePivotIn('priority', [1, 2]);

return $this->belongsToMany(Role::class)
    ->wherePivotNotIn('priority', [1, 2]);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotBetween('created_at', ['2020-01-01 00:00:00', '2020-12-31 00:00:00']);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNotBetween('created_at', ['2020-01-01 00:00:00', '2020-12-31 00:00:00']);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNull('expired_at');

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNotNull('expired_at');
```

> [!NOTE]
> Ao filtrar por um valor pivot proveniente da entrada do usuário, você deve sempre especificar o operador explicitamente: `->wherePivot('invite_code', '=', $code)`.

O `wherePivot` adiciona uma restrição de cláusula where à consulta, mas não adiciona o valor especificado ao criar novos models por meio do relacionamento definido. Se você precisar consultar e criar relacionamentos com um determinado valor pivot, pode usar o método `withPivotValue`:

```php
return $this->belongsToMany(Role::class)
    ->withPivotValue('approved', 1);
```

<a name="ordering-queries-via-intermediate-table-columns"></a>
### Ordenando Consultas por Meio de Colunas da Tabela Intermediária

Você pode ordenar os resultados retornados pelas consultas de relacionamento `belongsToMany` usando os métodos `orderByPivot` e `orderByPivotDesc`. No exemplo a seguir, recuperaremos todos os badges mais recentes do usuário:

```php
return $this->belongsToMany(Badge::class)
    ->where('rank', 'gold')
    ->orderByPivotDesc('created_at');
```

<a name="defining-custom-intermediate-table-models"></a>
### Definindo Models Personalizados de Tabela Intermediária

Se você quiser definir um model personalizado para representar a tabela intermediária do seu relacionamento muitos para muitos, pode chamar o método `using` ao definir o relacionamento. Models pivot personalizados oferecem a oportunidade de definir comportamento adicional no model pivot, como métodos e casts.

Models pivot personalizados de relacionamentos muitos para muitos devem estender a classe `Illuminate\Database\Eloquent\Relations\Pivot`, enquanto models pivot personalizados polimórficos de relacionamentos muitos para muitos devem estender a classe `Illuminate\Database\Eloquent\Relations\MorphPivot`. Por exemplo, podemos definir um model `Role` que usa um model pivot personalizado `RoleUser`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Role extends Model
{
    /**
     * The users that belong to the role.
     */
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class)->using(RoleUser::class);
    }
}
```

Ao definir o model `RoleUser`, você deve estender a classe `Illuminate\Database\Eloquent\Relations\Pivot`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Relations\Pivot;

class RoleUser extends Pivot
{
    // ...
}
```

> [!WARNING]
> Models pivot não podem usar a trait `SoftDeletes`. Se você precisar excluir temporariamente registros pivot, considere converter seu model pivot em um model Eloquent real.

<a name="custom-pivot-models-and-incrementing-ids"></a>
#### Models Pivot Personalizados e IDs com Incremento Automático

Se você tiver definido um relacionamento muitos para muitos que usa um model pivot personalizado, e esse model pivot tiver uma chave primária com incremento automático, você deve garantir que sua classe de model pivot personalizado use o atributo `Table` com `incrementing` definido como `true`:

```php
use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Relations\Pivot;

#[Table(incrementing: true)]
class RoleUser extends Pivot
{
    // ...
}
```

<a name="automatically-hydrating-pivot-relationships"></a>
#### Hidratação Automática de Relacionamentos Pivot

Quando um model pivot personalizado define relacionamentos `belongsTo` para os models declarante e relacionado, você pode invocar `chaperone` para hidratar automaticamente esses relacionamentos em cada model pivot. Isso evita consultas adicionais ao acessar os models por meio do pivot:

```php
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Database\Eloquent\Relations\Pivot;

class RoleUser extends Pivot
{
    public function role(): BelongsTo
    {
        return $this->belongsTo(Role::class);
    }

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}

class Role extends Model
{
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class)
            ->using(RoleUser::class)
            ->chaperone();
    }
}
```

O Eloquent tentará inferir os nomes dos relacionamentos pivot. Se o seu model pivot usar nomes não padrão, passe os nomes dos relacionamentos declarante e relacionado ao `chaperone`:

```php
return $this->belongsToMany(User::class)
    ->using(RoleUser::class)
    ->chaperone(declaring: 'role', related: 'user');
```

<a name="polymorphic-relationships"></a>
## Relacionamentos Polimórficos

Um relacionamento polimórfico permite que o model filho pertença a mais de um tipo de model usando uma única associação. Por exemplo, imagine que você está construindo uma aplicação que permite aos usuários compartilhar postagens de blog e vídeos. Nessa aplicação, um model `Comment` pode pertencer tanto ao model `Post` quanto ao model `Video`.

<a name="one-to-one-polymorphic-relations"></a>
### Um para Um (Polimórfico)

<a name="one-to-one-polymorphic-table-structure"></a>
#### Estrutura da Tabela

Um relacionamento polimórfico um para um é semelhante a um relacionamento típico um para um; no entanto, o model filho pode pertencer a mais de um tipo de model usando uma única associação. Por exemplo, um `Post` de blog e um `User` podem compartilhar um relacionamento polimórfico com um model `Image`. Usar um relacionamento polimórfico um para um permite ter uma única tabela de imagens únicas que podem ser associadas a postagens e usuários. Primeiro, vamos examinar a estrutura da tabela:

```text
posts
    id - integer
    name - string

users
    id - integer
    name - string

images
    id - integer
    url - string
    imageable_type - string
    imageable_id - integer
```

Observe as colunas `imageable_id` e `imageable_type` na tabela `images`. A coluna `imageable_id` conterá o valor de ID da postagem ou do usuário, enquanto a coluna `imageable_type` conterá o nome da classe do model pai. A coluna `imageable_type` é usada pelo Eloquent para determinar qual "tipo" de model pai retornar ao acessar o relacionamento `imageable`. Nesse caso, a coluna conteria `App\Models\Post` ou `App\Models\User`.

<a name="one-to-one-polymorphic-model-structure"></a>
#### Estrutura do Model

Agora, vamos examinar as definições de models necessárias para construir esse relacionamento:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class Image extends Model
{
    /**
     * Get the parent imageable model (user or post).
     */
    public function imageable(): MorphTo
    {
        return $this->morphTo();
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphOne;

class Post extends Model
{
    /**
     * Obtenha a imagem do post
     */
    public function image(): MorphOne
    {
        return $this->morphOne(Image::class, 'imageable');
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphOne;

class User extends Model
{
    /**
     * Obtenha a imagem do usuário
     */
    public function image(): MorphOne
    {
        return $this->morphOne(Image::class, 'imageable');
    }
}
```

<a name="one-to-one-polymorphic-retrieving-the-relationship"></a>
#### Recuperando o Relacionamento

Depois que sua tabela de banco de dados e seus models estiverem definidos, você pode acessar os relacionamentos por meio dos seus models. Por exemplo, para recuperar a imagem de uma postagem, podemos acessar a propriedade dinâmica de relacionamento `image`:

```php
use App\Models\Post;

$post = Post::find(1);

$image = $post->image;
```

Você pode recuperar o pai do model polimórfico acessando o nome do método que executa a chamada a `morphTo`. Nesse caso, é o método `imageable` no model `Image`. Portanto, acessaremos esse método como uma propriedade dinâmica de relacionamento:

```php
use App\Models\Image;

$image = Image::find(1);

$imageable = $image->imageable;
```

O relacionamento `imageable` no model `Image` retornará uma instância de `Post` ou de `User`, dependendo de qual tipo de model é o dono da imagem.

<a name="morph-one-to-one-key-conventions"></a>
#### Convenções de Chaves

Se necessário, você pode especificar o nome das colunas "id" e "type" utilizadas pelo seu model filho polimórfico. Se fizer isso, garanta que você sempre passe o nome do relacionamento como primeiro argumento ao método `morphTo`. Normalmente, esse valor deve corresponder ao nome do método, portanto você pode usar a constante `__FUNCTION__` do PHP:

```php
/**
 * Get the model that the image belongs to.
 */
public function imageable(): MorphTo
{
    return $this->morphTo(__FUNCTION__, 'imageable_type', 'imageable_id');
}
```

<a name="one-to-many-polymorphic-relations"></a>
### Um para Muitos (Polimórfico)

<a name="one-to-many-polymorphic-table-structure"></a>
#### Estrutura da Tabela

Um relacionamento polimórfico um para muitos é semelhante a um relacionamento típico um para muitos; no entanto, o model filho pode pertencer a mais de um tipo de model usando uma única associação. Por exemplo, imagine que os usuários da sua aplicação podem "comentar" em postagens e vídeos. Usando relacionamentos polimórficos, você pode usar uma única tabela `comments` para conter comentários tanto de postagens quanto de vídeos. Primeiro, vamos examinar a estrutura da tabela necessária para construir esse relacionamento:

```text
posts
    id - integer
    title - string
    body - text

videos
    id - integer
    title - string
    url - string

comments
    id - integer
    body - text
    commentable_type - string
    commentable_id - integer
```

<a name="one-to-many-polymorphic-model-structure"></a>
#### Estrutura do Model

Agora, vamos examinar as definições de models necessárias para construir esse relacionamento:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class Comment extends Model
{
    /**
     * Obtenha o modelo commentable pai (post ou vídeo)
     */
    public function commentable(): MorphTo
    {
        return $this->morphTo();
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphMany;

class Post extends Model
{
    /**
     * Obtenha todos os comentários do post
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphMany;

class Video extends Model
{
    /**
     * Obtenha todos os comentários do vídeo
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}
```

<a name="one-to-many-polymorphic-retrieving-the-relationship"></a>
#### Recuperando o Relacionamento

Depois que sua tabela de banco de dados e seus models estiverem definidos, você pode acessar os relacionamentos por meio das propriedades dinâmicas de relacionamento do seu model. Por exemplo, para acessar todos os comentários de uma postagem, podemos usar a propriedade dinâmica `comments`:

```php
use App\Models\Post;

$post = Post::find(1);

foreach ($post->comments as $comment) {
    // ...
}
```

Você também pode recuperar o pai de um model filho polimórfico acessando o nome do método que executa a chamada a `morphTo`. Nesse caso, é o método `commentable` no model `Comment`. Portanto, acessaremos esse método como uma propriedade dinâmica de relacionamento para acessar o model pai do comentário:

```php
use App\Models\Comment;

$comment = Comment::find(1);

$commentable = $comment->commentable;
```

O relacionamento `commentable` no model `Comment` retornará uma instância de `Post` ou de `Video`, dependendo de qual tipo de model é o pai do comentário.

<a name="polymorphic-automatically-hydrating-parent-models-on-children"></a>
#### Hidratação Automática de Models Pais em Models Filhos

Mesmo ao utilizar o carregamento antecipado do Eloquent, problemas de consulta "N + 1" podem surgir se você tentar acessar o model pai a partir de um model filho enquanto percorre os models filhos:

```php
$posts = Post::with('comments')->get();

foreach ($posts as $post) {
    foreach ($post->comments as $comment) {
        echo $comment->commentable->title;
    }
}
```

No exemplo acima, foi introduzido um problema de consulta "N + 1" porque, mesmo que os comentários tenham sido carregados antecipadamente para cada model `Post`, o Eloquent não hidrata automaticamente o `Post` pai em cada model `Comment` filho.

Se você quiser que o Eloquent hidrate automaticamente models pais nos seus filhos, pode invocar o método `chaperone` ao definir um relacionamento `morphMany`:

```php
class Post extends Model
{
    /**
     * Get all of the post's comments.
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable')->chaperone();
    }
}
```

Ou, se você quiser optar pela hidratação automática do pai em tempo de execução, pode invocar o `chaperone` ao carregar antecipadamente o relacionamento:

```php
use App\Models\Post;

$posts = Post::with([
    'comments' => fn ($comments) => $comments->chaperone(),
])->get();
```

<a name="one-of-many-polymorphic-relations"></a>
### Um de Muitos (Polimórfico)

Às vezes, um model pode ter muitos models relacionados, mas você quer recuperar facilmente o model relacionado "mais recente" ou "mais antigo" do relacionamento. Por exemplo, um model `User` pode estar relacionado a muitos models `Image`, mas você quer definir uma maneira conveniente de interagir com a imagem mais recente enviada pelo usuário. Você pode conseguir isso usando o tipo de relacionamento `morphOne` combinado com os métodos `ofMany`:

```php
/**
 * Get the user's most recent image.
 */
public function latestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->latestOfMany();
}
```

Da mesma forma, você pode definir um método para recuperar o model relacionado "mais antigo", ou primeiro, de um relacionamento:

```php
/**
 * Get the user's oldest image.
 */
public function oldestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->oldestOfMany();
}
```

Por padrão, os métodos `latestOfMany` e `oldestOfMany` recuperarão o model relacionado mais recente ou mais antigo com base na chave primária do model, que deve ser ordenável. No entanto, às vezes você pode querer recuperar um único model de um relacionamento maior usando um critério de ordenação diferente.

Por exemplo, usando o método `ofMany`, você pode recuperar a imagem mais "curtida" do usuário. O método `ofMany` aceita a coluna ordenável como primeiro argumento e qual função agregada (`min` ou `max`) aplicar ao consultar o model relacionado:

```php
/**
 * Get the user's most popular image.
 */
public function bestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->ofMany('likes', 'max');
}
```

> [!NOTE]
> É possível construir relacionamentos "um de muitos" mais avançados. Para mais informações, consulte a [documentação de has one of many](#advanced-has-one-of-many-relationships).

<a name="many-to-many-polymorphic-relations"></a>
### Muitos para Muitos (Polimórfico)

<a name="many-to-many-polymorphic-table-structure"></a>
#### Estrutura da Tabela

As relações polimórficas muitos para muitos são um pouco mais complicadas do que os relacionamentos "morph one" e "morph many". Por exemplo, um model `Post` e um model `Video` poderiam compartilhar uma relação polimórfica com um model `Tag`. Usar uma relação polimórfica muitos para muitos nessa situação permitiria à sua aplicação ter uma única tabela de tags únicas que podem ser associadas a postagens ou vídeos. Primeiro, vamos examinar a estrutura da tabela necessária para construir esse relacionamento:

```text
posts
    id - integer
    name - string

videos
    id - integer
    name - string

tags
    id - integer
    name - string

taggables
    tag_id - integer
    taggable_type - string
    taggable_id - integer
```

> [!NOTE]
> Antes de se aprofundar nos relacionamentos polimórficos muitos para muitos, pode ser útil ler a documentação sobre [relacionamentos muitos para muitos](#many-to-many) típicos.

<a name="many-to-many-polymorphic-model-structure"></a>
#### Estrutura do Model

Agora, estamos prontos para definir os relacionamentos nos models. Os models `Post` e `Video` conterão ambos um método `tags` que chama o método `morphToMany` fornecido pela classe base do model Eloquent.

O método `morphToMany` aceita o nome do model relacionado bem como o "nome do relacionamento". Com base no nome que atribuímos à nossa tabela intermediária e às chaves que ela contém, nos referiremos ao relacionamento como "taggable":

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Post extends Model
{
    /**
     * Obtenha todas as tags do post
     */
    public function tags(): MorphToMany
    {
        return $this->morphToMany(Tag::class, 'taggable');
    }
}
```

<a name="many-to-many-polymorphic-defining-the-inverse-of-the-relationship"></a>
#### Definindo o Inverso do Relacionamento

Agora, no model `Tag`, você deve definir um método para cada um dos seus possíveis models pais. Portanto, neste exemplo, definiremos um método `posts` e um método `videos`. Ambos os métodos devem retornar o resultado do método `morphedByMany`.

O método `morphedByMany` aceita o nome do model relacionado bem como o "nome do relacionamento". Com base no nome que atribuímos à nossa tabela intermediária e às chaves que ela contém, referiremos o relacionamento como "taggable":

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Tag extends Model
{
    /**
     * Obtenha todos os posts atribuídos a esta tag
     */
    public function posts(): MorphToMany
    {
        return $this->morphedByMany(Post::class, 'taggable');
    }

    /**
     * Obtenha todos os vídeos atribuídos a esta tag
     */
    public function videos(): MorphToMany
    {
        return $this->morphedByMany(Video::class, 'taggable');
    }
}
```

<a name="many-to-many-polymorphic-retrieving-the-relationship"></a>
#### Recuperando o Relacionamento

Depois que sua tabela de banco de dados e seus models estiverem definidos, você pode acessar os relacionamentos por meio dos seus models. Por exemplo, para acessar todas as tags de uma postagem, você pode usar a propriedade dinâmica de relacionamento `tags`:

```php
use App\Models\Post;

$post = Post::find(1);

foreach ($post->tags as $tag) {
    // ...
}
```

Você pode recuperar o pai de uma relação polimórfica a partir do model filho polimórfico acessando o nome do método que executa a chamada a `morphedByMany`. Nesse caso, são os métodos `posts` ou `videos` no model `Tag`:

```php
use App\Models\Tag;

$tag = Tag::find(1);

foreach ($tag->posts as $post) {
    // ...
}

foreach ($tag->videos as $video) {
    // ...
}
```

<a name="custom-polymorphic-types"></a>
### Tipos Polimórficos Personalizados

Por padrão, o Laravel usará o nome de classe totalmente qualificado para armazenar o "tipo" do model relacionado. Por exemplo, dado o exemplo de relacionamento um para muitos acima, em que um model `Comment` pode pertencer a um model `Post` ou a um model `Video`, o `commentable_type` padrão seria `App\Models\Post` ou `App\Models\Video`, respectivamente. No entanto, você pode querer desacoplar esses valores da estrutura interna da sua aplicação.

Por exemplo, em vez de usar os nomes dos models como "tipo", podemos usar strings simples como `post` e `video`. Ao fazer isso, os valores da coluna "tipo" polimórfica no nosso banco de dados permanecerão válidos mesmo se os models forem renomeados:

```php
use Illuminate\Database\Eloquent\Relations\Relation;

Relation::enforceMorphMap([
    'post' => 'App\Models\Post',
    'video' => 'App\Models\Video',
]);
```

Você pode chamar o método `enforceMorphMap` no método `boot` da sua classe `App\Providers\AppServiceProvider` ou criar um service provider separado, se quiser.

Você pode determinar o alias morph de um determinado model em tempo de execução usando o método `getMorphClass` do model. Inversamente, você pode determinar o nome de classe totalmente qualificado associado a um alias morph usando o método `Relation::getMorphedModel`:

```php
use Illuminate\Database\Eloquent\Relations\Relation;

$alias = $post->getMorphClass();

$class = Relation::getMorphedModel($alias);
```

> [!WARNING]
> Ao adicionar um "mapa morph" à sua aplicação existente, todo valor de coluna `*_type` morfável no seu banco de dados que ainda contenha uma classe totalmente qualificada precisará ser convertido para o nome do seu "mapa".

<a name="dynamic-relationships"></a>
### Relacionamentos Dinâmicos

Você pode usar o método `resolveRelationUsing` para definir relações entre models Eloquent em tempo de execução. Embora normalmente não seja recomendado para o desenvolvimento normal de aplicações, isso pode ocasionalmente ser útil ao desenvolver pacotes do Laravel.

O método `resolveRelationUsing` aceita o nome desejado do relacionamento como primeiro argumento. O segundo argumento passado ao método deve ser um closure que aceita a instância do model e retorna uma definição de relacionamento Eloquent válida. Normalmente, você deve configurar relacionamentos dinâmicos dentro do método boot de um [service provider](/docs/{{version}}/providers):

```php
use App\Models\Order;
use App\Models\Customer;

Order::resolveRelationUsing('customer', function (Order $orderModel) {
    return $orderModel->belongsTo(Customer::class, 'customer_id');
});
```

> [!WARNING]
> Ao definir relacionamentos dinâmicos, forneça sempre argumentos explícitos de nome de chave aos métodos de relacionamento do Eloquent.

<a name="querying-relations"></a>
## Consultando Relacionamentos

Como todos os relacionamentos Eloquent são definidos por meio de métodos, você pode chamar esses métodos para obter uma instância do relacionamento sem executar realmente uma consulta para carregar os models relacionados. Além disso, todos os tipos de relacionamentos Eloquent também servem como [construtores de consultas](/docs/{{version}}/queries), permitindo que você continue encadeando restrições na consulta de relacionamento antes de finalmente executar a consulta SQL no seu banco de dados.

Por exemplo, imagine uma aplicação de blog na qual um model `User` tem muitos models `Post` associados:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class User extends Model
{
    /**
     * Obtenha todos os posts do usuário
     */
    public function posts(): HasMany
    {
        return $this->hasMany(Post::class);
    }
}
```

Você pode consultar o relacionamento `posts` e adicionar restrições adicionais ao relacionamento assim:

```php
use App\Models\User;

$user = User::find(1);

$user->posts()->where('active', 1)->get();
```

Você pode usar qualquer um dos métodos do [construtor de consultas](/docs/{{version}}/queries) do Laravel no relacionamento, portanto, certifique-se de explorar a documentação do construtor de consultas para conhecer todos os métodos disponíveis para você.

<a name="chaining-orwhere-clauses-after-relationships"></a>
#### Encadeando Cláusulas `orWhere` Após Relacionamentos

Como demonstrado no exemplo acima, você pode adicionar restrições adicionais aos relacionamentos ao consultá-los. No entanto, tenha cuidado ao encadear cláusulas `orWhere` em um relacionamento, pois as cláusulas `orWhere` serão agrupadas logicamente no mesmo nível da restrição do relacionamento:

```php
$user->posts()
    ->where('active', 1)
    ->orWhere('votes', '>=', 100)
    ->get();
```

O exemplo acima gerará o seguinte SQL. Como você pode ver, a cláusula `or` instrui a consulta a retornar _qualquer_ postagem com mais de 100 votos. A consulta não está mais restrita a um usuário específico:

```sql
select *
from posts
where user_id = ? and active = 1 or votes >= 100
```

Na maioria das situações, você deve usar [grupos lógicos](/docs/{{version}}/queries#logical-grouping) para agrupar as verificações condicionais entre parênteses:

```php
use Illuminate\Database\Eloquent\Builder;

$user->posts()
    ->where(function (Builder $query) {
        return $query->where('active', 1)
            ->orWhere('votes', '>=', 100);
    })
    ->get();
```

O exemplo acima produzirá o seguinte SQL. Observe que o agrupamento lógico agrupou corretamente as restrições e a consulta permanece restrita a um usuário específico:

```sql
select *
from posts
where user_id = ? and (active = 1 or votes >= 100)
```

<a name="relationship-methods-vs-dynamic-properties"></a>
### Métodos de Relacionamento vs. Propriedades Dinâmicas

Se você não precisar adicionar restrições adicionais a uma consulta de relacionamento Eloquent, pode acessar o relacionamento como se fosse uma propriedade. Por exemplo, continuando a usar nossos models de exemplo `User` e `Post`, podemos acessar todas as postagens de um usuário assim:

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->posts as $post) {
    // ...
}
```

As propriedades dinâmicas de relacionamento executam "carregamento preguiçoso", ou seja, só carregarão os dados do relacionamento quando você realmente acessá-las. Por causa disso, os desenvolvedores frequentemente usam o [carregamento antecipado](#eager-loading) para pré-carregar relacionamentos que sabem que serão acessados depois que o model for carregado. O carregamento antecipado oferece uma redução significativa nas consultas SQL que devem ser executadas para carregar os relacionamentos de um model.

<a name="querying-relationship-existence"></a>
### Consultando a Existência de Relacionamentos

Ao recuperar registros de models, você pode querer limitar seus resultados com base na existência de um relacionamento. Por exemplo, imagine que você quer recuperar todas as postagens de blog que tenham pelo menos um comentário. Para isso, você pode passar o nome do relacionamento aos métodos `has` e `orHas`:

```php
use App\Models\Post;

// Retrieve all posts that have at least one comment...
$posts = Post::has('comments')->get();
```

Você também pode especificar um operador e um valor de contagem para personalizar ainda mais a consulta:

```php
// Retrieve all posts that have three or more comments...
$posts = Post::has('comments', '>=', 3)->get();
```

As instruções `has` aninhadas podem ser construídas usando notação "ponto". Por exemplo, você pode recuperar todas as postagens que tenham pelo menos um comentário que tenha pelo menos uma imagem:

```php
// Retrieve posts that have at least one comment with images...
$posts = Post::has('comments.images')->get();
```

Se você precisar de ainda mais poder, pode usar os métodos `whereHas` e `orWhereHas` para definir restrições de consulta adicionais às suas consultas `has`, como inspecionar o conteúdo de um comentário:

```php
use Illuminate\Database\Eloquent\Builder;

// Retrieve posts with at least one comment containing words like code%...
$posts = Post::whereHas('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
})->get();

// Retrieve posts with at least ten comments containing words like code%...
$posts = Post::whereHas('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
}, '>=', 10)->get();
```

> [!WARNING]
> O Eloquent atualmente não oferece suporte à consulta da existência de relacionamentos entre bancos de dados. Os relacionamentos devem existir dentro do mesmo banco de dados.

<a name="many-to-many-relationship-existence-queries"></a>
#### Consultas de Existência de Relacionamentos Muitos para Muitos

O método `whereAttachedTo` pode ser usado para consultar models que têm um vínculo muitos para muitos com um model ou uma coleção de models:

```php
$users = User::whereAttachedTo($role)->get();
```

Você também pode fornecer uma instância de [coleção](/docs/{{version}}/eloquent-collections) ao método `whereAttachedTo`. Ao fazer isso, o Laravel recuperará os models anexados a qualquer um dos models dentro da coleção:

```php
$tags = Tag::whereLike('name', '%laravel%')->get();

$posts = Post::whereAttachedTo($tags)->get();
```

<a name="inline-relationship-existence-queries"></a>
#### Consultas de Existência de Relacionamentos Inline

Se você quiser consultar a existência de um relacionamento com uma única condição where simples anexada à consulta de relacionamento, pode achar mais conveniente usar os métodos `whereRelation`, `orWhereRelation`, `whereMorphRelation` e `orWhereMorphRelation`. Por exemplo, podemos consultar todas as postagens que tenham comentários não aprovados:

```php
use App\Models\Post;

$posts = Post::whereRelation('comments', 'is_approved', false)->get();
```

Você também pode especificar um operador:

```php
$posts = Post::whereRelation(
    'comments', 'created_at', '>=', now()->minus(hours: 1)
)->get();
```

Ao contrário do método `where` do construtor de consultas, quando o operador é omitido, os métodos `whereRelation`, `orWhereRelation`, `whereDoesntHaveRelation`, `orWhereDoesntHaveRelation`, `whereMorphRelation`, `orWhereMorphRelation`, `whereMorphDoesntHaveRelation` e `orWhereMorphDoesntHaveRelation` podem interpretar um valor como `<>` como o operador. Quando o valor vem da entrada do usuário, você deve sempre especificar o operador explicitamente:

```php
$posts = Post::whereRelation('comments', 'author_id', '=', $request->input('author'))->get();
```

<a name="querying-relationship-absence"></a>
### Consultando a Ausência de Relacionamentos

Ao recuperar registros de models, você pode querer limitar seus resultados com base na ausência de um relacionamento. Por exemplo, imagine que você quer recuperar todas as postagens de blog que **não** tenham comentários. Para isso, você pode passar o nome do relacionamento aos métodos `doesntHave` e `orDoesntHave`:

```php
use App\Models\Post;

$posts = Post::doesntHave('comments')->get();
```

Se você precisar de ainda mais poder, pode usar os métodos `whereDoesntHave` e `orWhereDoesntHave` para adicionar restrições de consulta adicionais às suas consultas `doesntHave`, como inspecionar o conteúdo de um comentário:

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::whereDoesntHave('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
})->get();
```

Você pode usar a notação "ponto" para executar uma consulta em um relacionamento aninhado. Por exemplo, a consulta a seguir recuperará todas as postagens que não tenham comentários, bem como postagens que tenham comentários em que nenhum dos comentários seja de usuários banidos:

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::whereDoesntHave('comments.author', function (Builder $query) {
    $query->where('banned', 1);
})->get();
```

<a name="querying-morph-to-relationships"></a>
### Consultando Relacionamentos Morph To

Para consultar a existência de relacionamentos "morph to", você pode usar os métodos `whereHasMorph` e `whereDoesntHaveMorph`. Esses métodos aceitam o nome do relacionamento como primeiro argumento. Em seguida, os métodos aceitam os nomes dos models relacionados que você deseja incluir na consulta. Por fim, você pode fornecer um closure que personaliza a consulta de relacionamento:

```php
use App\Models\Comment;
use App\Models\Post;
use App\Models\Video;
use Illuminate\Database\Eloquent\Builder;

// Recupere comentários associados a posts ou vídeos com um título como code%
$comments = Comment::whereHasMorph(
    'commentable',
    [Post::class, Video::class],
    function (Builder $query) {
        $query->where('title', 'like', 'code%');
    }
)->get();

// Retrieve comments associated to posts with a title not like code%...
$comments = Comment::whereDoesntHaveMorph(
    'commentable',
    Post::class,
    function (Builder $query) {
        $query->where('title', 'like', 'code%');
    }
)->get();
```

Você pode ocasionalmente precisar adicionar restrições de consulta com base no "tipo" do model polimórfico relacionado. O closure passado ao método `whereHasMorph` pode receber um valor `$type` como segundo argumento. Esse argumento permite inspecionar o "tipo" da consulta que está sendo construída:

```php
use Illuminate\Database\Eloquent\Builder;

$comments = Comment::whereHasMorph(
    'commentable',
    [Post::class, Video::class],
    function (Builder $query, string $type) {
        $column = $type === Post::class ? 'content' : 'title';

        $query->where($column, 'like', 'code%');
    }
)->get();
```

Às vezes você pode querer consultar os filhos do pai de um relacionamento "morph to". Você pode conseguir isso usando os métodos `whereMorphedTo` e `whereNotMorphedTo`, que determinarão automaticamente o mapeamento de tipo morph correto para o model informado. Esses métodos aceitam o nome do relacionamento `morphTo` como primeiro argumento e o model pai relacionado como segundo argumento:

```php
$comments = Comment::whereMorphedTo('commentable', $post)
    ->orWhereMorphedTo('commentable', $video)
    ->get();
```

<a name="querying-all-morph-to-related-models"></a>
#### Consultando Todos os Models Relacionados

Em vez de passar um array de possíveis models polimórficos, você pode fornecer `*` como valor curinga. Isso instruirá o Laravel a recuperar todos os tipos polimórficos possíveis no banco de dados. O Laravel executará uma consulta adicional para realizar essa operação:

```php
use Illuminate\Database\Eloquent\Builder;

$comments = Comment::whereHasMorph('commentable', '*', function (Builder $query) {
    $query->where('title', 'like', 'foo%');
})->get();
```

<a name="aggregating-related-models"></a>
## Agregando Models Relacionados

<a name="counting-related-models"></a>
### Contando Models Relacionados

Às vezes você pode querer contar o número de models relacionados de um determinado relacionamento sem realmente carregar os models. Para conseguir isso, você pode usar o método `withCount`. O método `withCount` colocará um atributo `{relation}_count` nos models resultantes:

```php
use App\Models\Post;

$posts = Post::withCount('comments')->get();

foreach ($posts as $post) {
    echo $post->comments_count;
}
```

Ao passar um array ao método `withCount`, você pode adicionar as "contagens" de várias relações, bem como adicionar restrições adicionais às consultas:

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::withCount(['votes', 'comments' => function (Builder $query) {
    $query->where('content', 'like', 'code%');
}])->get();

echo $posts[0]->votes_count;
echo $posts[0]->comments_count;
```

Você também pode criar um alias para o resultado da contagem do relacionamento, permitindo várias contagens no mesmo relacionamento:

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::withCount([
    'comments',
    'comments as pending_comments_count' => function (Builder $query) {
        $query->where('approved', false);
    },
])->get();

echo $posts[0]->comments_count;
echo $posts[0]->pending_comments_count;
```

<a name="deferred-count-loading"></a>
#### Carregamento Diferido de Contagem

Usando o método `loadCount`, você pode carregar uma contagem de relacionamento depois que o model pai já tiver sido recuperado:

```php
$book = Book::first();

$book->loadCount('genres');
```

Se você precisar definir restrições de consulta adicionais na consulta de contagem, pode passar um array indexado pelos relacionamentos que deseja contar. Os valores do array devem ser closures que recebem a instância do construtor de consultas:

```php
$book->loadCount(['reviews' => function (Builder $query) {
    $query->where('rating', 5);
}]);
```

<a name="relationship-counting-and-custom-select-statements"></a>
#### Contagem de Relacionamento e Instruções Select Personalizadas

Se você estiver combinando `withCount` com uma instrução `select`, garanta que chamará `withCount` depois do método `select`:

```php
$posts = Post::select(['title', 'body'])
    ->withCount('comments')
    ->get();
```

<a name="other-aggregate-functions"></a>
### Outras Funções Agregadas

Além do método `withCount`, o Eloquent oferece os métodos `withMin`, `withMax`, `withAvg`, `withSum` e `withExists`. Esses métodos colocarão um atributo `{relation}_{function}_{column}` nos seus models resultantes:

```php
use App\Models\Post;

$posts = Post::withSum('comments', 'votes')->get();

foreach ($posts as $post) {
    echo $post->comments_sum_votes;
}
```

Se você quiser acessar o resultado da função agregada usando outro nome, pode especificar seu próprio alias:

```php
$posts = Post::withSum('comments as total_comments', 'votes')->get();

foreach ($posts as $post) {
    echo $post->total_comments;
}
```

Como o método `loadCount`, também estão disponíveis versões diferidas desses métodos. Essas operações agregadas adicionais podem ser executadas em models Eloquent que já tenham sido recuperados:

```php
$post = Post::first();

$post->loadSum('comments', 'votes');
```

Se você estiver combinando esses métodos agregados com uma instrução `select`, garanta que chamará os métodos agregados depois do método `select`:

```php
$posts = Post::select(['title', 'body'])
    ->withExists('comments')
    ->get();
```

<a name="counting-related-models-on-morph-to-relationships"></a>
### Contando Models Relacionados em Relacionamentos Morph To

Se você quiser carregar antecipadamente um relacionamento "morph to", bem como contagens de models relacionados para as várias entidades que esse relacionamento pode retornar, pode utilizar o método `with` em combinação com o método `morphWithCount` do relacionamento `morphTo`.

Neste exemplo, vamos supor que os models `Photo` e `Post` podem criar models `ActivityFeed`. Assumiremos que o model `ActivityFeed` define um relacionamento "morph to" chamado `parentable` que nos permite recuperar o model pai `Photo` ou `Post` para uma determinada instância de `ActivityFeed`. Além disso, vamos supor que models `Photo` "têm muitos" models `Tag` e models `Post` "têm muitos" models `Comment`.

Agora, vamos imaginar que queremos recuperar instâncias de `ActivityFeed` e carregar antecipadamente os models pais `parentable` de cada instância de `ActivityFeed`. Além disso, queremos recuperar o número de tags associadas a cada foto pai e o número de comentários associados a cada postagem pai:

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$activities = ActivityFeed::with([
    'parentable' => function (MorphTo $morphTo) {
        $morphTo->morphWithCount([
            Photo::class => ['tags'],
            Post::class => ['comments'],
        ]);
    }])->get();
```

<a name="morph-to-deferred-count-loading"></a>
#### Carregamento Diferido de Contagem

Vamos supor que já recuperamos um conjunto de models `ActivityFeed` e agora gostaríamos de carregar as contagens de relacionamentos aninhados para os vários models `parentable` associados aos feeds de atividade. Você pode usar o método `loadMorphCount` para conseguir isso:

```php
$activities = ActivityFeed::with('parentable')->get();

$activities->loadMorphCount('parentable', [
    Photo::class => ['tags'],
    Post::class => ['comments'],
]);
```

<a name="eager-loading"></a>
## Carregamento Antecipado

Ao acessar relacionamentos Eloquent como propriedades, os models relacionados são "carregados preguiçosamente". Isso significa que os dados do relacionamento não são realmente carregados até que você acesse a propriedade pela primeira vez. No entanto, o Eloquent pode "carregar antecipadamente" relacionamentos no momento em que você consulta o model pai. O carregamento antecipado alivia o problema de consulta "N + 1". Para ilustrar o problema de consulta N + 1, considere um model `Book` que "pertence a" um model `Author`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Book extends Model
{
    /**
     * Obtenha o autor que escreveu o livro
     */
    public function author(): BelongsTo
    {
        return $this->belongsTo(Author::class);
    }
}
```

Agora, vamos recuperar todos os livros e seus autores:

```php
use App\Models\Book;

$books = Book::all();

foreach ($books as $book) {
    echo $book->author->name;
}
```

Esse loop executará uma consulta para recuperar todos os livros dentro da tabela do banco de dados e, depois, outra consulta para cada livro a fim de recuperar o autor do livro. Portanto, se tivermos 25 livros, o código acima executará 26 consultas: uma para o livro original e 25 consultas adicionais para recuperar o autor de cada livro.

Felizmente, podemos usar o carregamento antecipado para reduzir essa operação para apenas duas consultas. Ao construir uma consulta, você pode especificar quais relacionamentos devem ser carregados antecipadamente usando o método `with`:

```php
$books = Book::with('author')->get();

foreach ($books as $book) {
    echo $book->author->name;
}
```

Para essa operação, apenas duas consultas serão executadas - uma consulta para recuperar todos os livros e uma consulta para recuperar todos os autores de todos os livros:

```sql
select * from books

select * from authors where id in (1, 2, 3, 4, 5, ...)
```

<a name="eager-loading-multiple-relationships"></a>
#### Carregamento Antecipado de Múltiplos Relacionamentos

Às vezes você pode precisar carregar antecipadamente vários relacionamentos diferentes. Para isso, basta passar um array de relacionamentos ao método `with`:

```php
$books = Book::with(['author', 'publisher'])->get();
```

<a name="nested-eager-loading"></a>
#### Carregamento Antecipado Aninhado

Para carregar antecipadamente os relacionamentos de um relacionamento, você pode usar a sintaxe "ponto". Por exemplo, vamos carregar antecipadamente todos os autores do livro e todos os contatos pessoais do autor:

```php
$books = Book::with('author.contacts')->get();
```

Como alternativa, você pode especificar relacionamentos aninhados com carregamento antecipado fornecendo um array aninhado ao método `with`, o que pode ser conveniente ao carregar antecipadamente vários relacionamentos aninhados:

```php
$books = Book::with([
    'author' => [
        'contacts',
        'publisher',
    ],
])->get();
```

<a name="nested-eager-loading-morphto-relationships"></a>
#### Carregamento Antecipado Aninhado de Relacionamentos `morphTo`

Se você quiser carregar antecipadamente um relacionamento `morphTo`, bem como relacionamentos aninhados nas várias entidades que esse relacionamento pode retornar, pode usar o método `with` em combinação com o método `morphWith` do relacionamento `morphTo`. Para ajudar a ilustrar esse método, considere o seguinte model:

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class ActivityFeed extends Model
{
    /**
     * Obtenha o pai do registro do feed de atividades
     */
    public function parentable(): MorphTo
    {
        return $this->morphTo();
    }
}
```

Neste exemplo, vamos supor que os models `Event`, `Photo` e `Post` podem criar models `ActivityFeed`. Além disso, vamos supor que models `Event` pertencem a um model `Calendar`, models `Photo` estão associados a models `Tag` e models `Post` pertencem a um model `Author`.

Usando essas definições de models e relacionamentos, podemos recuperar instâncias do model `ActivityFeed` e carregar antecipadamente todos os models `parentable` e seus respectivos relacionamentos aninhados:

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$activities = ActivityFeed::query()
    ->with(['parentable' => function (MorphTo $morphTo) {
        $morphTo->morphWith([
            Event::class => ['calendar'],
            Photo::class => ['tags'],
            Post::class => ['author'],
        ]);
    }])->get();
```

<a name="eager-loading-specific-columns"></a>
#### Carregamento Antecipado de Colunas Específicas

Nem sempre você precisa de todas as colunas dos relacionamentos que está recuperando. Por esse motivo, o Eloquent permite especificar quais colunas do relacionamento você gostaria de recuperar:

```php
$books = Book::with('author:id,name,book_id')->get();
```

> [!WARNING]
> Ao usar esse recurso, você deve sempre incluir a coluna `id` e quaisquer colunas de chave estrangeira relevantes na lista de colunas que deseja recuperar.

<a name="eager-loading-by-default"></a>
#### Carregamento Antecipado por Padrão

Às vezes você pode querer que alguns relacionamentos sejam sempre carregados ao recuperar um model. Para conseguir isso, você pode definir uma propriedade `$with` no model:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Book extends Model
{
    /**
     * Os relacionamentos que devem sempre ser carregados
     *
     * @var array
     */
    protected $with = ['author'];

    /**
     * Obtenha o autor que escreveu o livro
     */
    public function author(): BelongsTo
    {
        return $this->belongsTo(Author::class);
    }

    /**
     * Obtenha o gênero do livro
     */
    public function genre(): BelongsTo
    {
        return $this->belongsTo(Genre::class);
    }
}
```

Se você quiser remover um item da propriedade `$with` para uma única consulta, pode usar o método `without`:

```php
$books = Book::without('author')->get();
```

Se você quiser substituir todos os itens dentro da propriedade `$with` para uma única consulta, pode usar o método `withOnly`:

```php
$books = Book::withOnly('genre')->get();
```

<a name="constraining-eager-loads"></a>
### Restringindo Carregamentos Antecipados

Às vezes você pode querer carregar antecipadamente um relacionamento, mas também especificar condições de consulta adicionais para a consulta de carregamento antecipado. Você pode conseguir isso passando um array de relacionamentos ao método `with`, em que a chave do array é um nome de relacionamento e o valor do array é um closure que adiciona restrições adicionais à consulta de carregamento antecipado:

```php
use App\Models\User;

$users = User::with(['posts' => function ($query) {
    $query->where('title', 'like', '%code%');
}])->get();
```

Neste exemplo, o Eloquent carregará antecipadamente apenas postagens em que a coluna `title` da postagem contenha a palavra `code`. Você pode chamar outros métodos do [construtor de consultas](/docs/{{version}}/queries) para personalizar ainda mais a operação de carregamento antecipado:

```php
$users = User::with(['posts' => function ($query) {
    $query->orderBy('created_at', 'desc');
}])->get();
```

<a name="constraining-eager-loading-of-morph-to-relationships"></a>
#### Restringindo o Carregamento Antecipado de Relacionamentos `morphTo`

Se você estiver carregando antecipadamente um relacionamento `morphTo`, o Eloquent executará várias consultas para buscar cada tipo de model relacionado. Você pode adicionar restrições adicionais a cada uma dessas consultas usando o método `constrain` da relação `MorphTo`:

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$comments = Comment::with(['commentable' => function (MorphTo $morphTo) {
    $morphTo->constrain([
        Post::class => function ($query) {
            $query->whereNull('hidden_at');
        },
        Video::class => function ($query) {
            $query->where('type', 'educational');
        },
    ]);
}])->get();
```

Neste exemplo, o Eloquent carregará antecipadamente apenas postagens que não tenham sido ocultadas e vídeos que tenham um valor de `type` "educational".

<a name="constraining-eager-loads-with-relationship-existence"></a>
#### Restringindo Carregamentos Antecipados por Existência de Relacionamento

Às vezes, você pode precisar verificar a existência de um relacionamento ao mesmo tempo em que carrega o relacionamento com base nas mesmas condições. Por exemplo, você pode querer recuperar apenas models `User` que tenham models `Post` filhos correspondentes a uma determinada condição de consulta, ao mesmo tempo em que carrega antecipadamente as postagens correspondentes. Você pode conseguir isso usando o método `withWhereHas`:

```php
use App\Models\User;

$users = User::withWhereHas('posts', function ($query) {
    $query->where('featured', true);
})->get();
```

<a name="lazy-eager-loading"></a>
### Carregamento Antecipado Preguiçoso

Às vezes você pode precisar carregar antecipadamente um relacionamento depois que o model pai já tiver sido recuperado. Por exemplo, isso pode ser útil se você precisar decidir dinamicamente se deve carregar models relacionados:

```php
use App\Models\Book;

$books = Book::all();

if ($condition) {
    $books->load('author', 'publisher');
}
```

Se você precisar definir restrições de consulta adicionais na consulta de carregamento antecipado, pode passar um array indexado pelos relacionamentos que deseja carregar. Os valores do array devem ser instâncias de closure que recebem a instância da consulta:

```php
$author->load(['books' => function ($query) {
    $query->orderBy('published_date', 'asc');
}]);
```

Para carregar um relacionamento apenas quando ele ainda não tiver sido carregado, use o método `loadMissing`:

```php
$book->loadMissing('author');
```

<a name="nested-lazy-eager-loading-morphto"></a>
#### Carregamento Antecipado Preguiçoso Aninhado e `morphTo`

Se você quiser carregar antecipadamente um relacionamento `morphTo`, bem como relacionamentos aninhados nas várias entidades que esse relacionamento pode retornar, pode usar o método `loadMorph`.

Este método aceita o nome do relacionamento `morphTo` como primeiro argumento e um array de pares model / relacionamento como segundo argumento. Para ajudar a ilustrar este método, considere o seguinte model:

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class ActivityFeed extends Model
{
    /**
     * Obtenha o pai do registro do feed de atividades
     */
    public function parentable(): MorphTo
    {
        return $this->morphTo();
    }
}
```

Neste exemplo, vamos supor que os models `Event`, `Photo` e `Post` podem criar models `ActivityFeed`. Além disso, vamos supor que models `Event` pertencem a um model `Calendar`, models `Photo` estão associados a models `Tag` e models `Post` pertencem a um model `Author`.

Usando essas definições de models e relacionamentos, podemos recuperar instâncias do model `ActivityFeed` e carregar antecipadamente todos os models `parentable` e seus respectivos relacionamentos aninhados:

```php
$activities = ActivityFeed::with('parentable')
    ->get()
    ->loadMorph('parentable', [
        Event::class => ['calendar'],
        Photo::class => ['tags'],
        Post::class => ['author'],
    ]);
```

<a name="automatic-eager-loading"></a>
### Carregamento Antecipado Automático

Em muitos casos, o Laravel pode carregar antecipadamente automaticamente os relacionamentos que você acessa. Para ativar o carregamento antecipado automático, você deve invocar o método `Model::automaticallyEagerLoadRelationships` dentro do método `boot` do `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Model::automaticallyEagerLoadRelationships();
}
```

Quando esse recurso estiver ativado, o Laravel tentará carregar automaticamente quaisquer relacionamentos que você acesse e que não tenham sido carregados anteriormente. Por exemplo, considere o seguinte cenário:

```php
use App\Models\User;

$users = User::all();

foreach ($users as $user) {
    foreach ($user->posts as $post) {
        foreach ($post->comments as $comment) {
            echo $comment->content;
        }
    }
}
```

Normalmente, o código acima executaria uma consulta para cada usuário a fim de recuperar suas postagens, bem como uma consulta para cada postagem para recuperar seus comentários. No entanto, quando o recurso `automaticallyEagerLoadRelationships` tiver sido ativado, o Laravel fará automaticamente o carregamento antecipado preguiçoso ([carregamento antecipado preguiçoso](#lazy-eager-loading)) das postagens para todos os usuários na coleção de usuários quando você tentar acessar as postagens em qualquer um dos usuários recuperados. Da mesma forma, quando você tentar acessar os comentários de qualquer postagem recuperada, todos os comentários passarão pelo carregamento antecipado preguiçoso para todas as postagens originalmente recuperadas.

Se você não quiser ativar globalmente o carregamento antecipado automático, ainda pode ativar esse recurso para uma única instância de coleção Eloquent invocando o método `withRelationshipAutoloading` na coleção:

```php
$users = User::where('vip', true)->get();

return $users->withRelationshipAutoloading();
```

<a name="preventing-lazy-loading"></a>
### Impedindo o Carregamento Preguiçoso

Como discutido anteriormente, carregar antecipadamente relacionamentos muitas vezes pode oferecer benefícios de desempenho significativos para sua aplicação. Portanto, se você quiser, pode instruir o Laravel a sempre impedir o carregamento preguiçoso de relacionamentos. Para conseguir isso, você pode invocar o método `preventLazyLoading` oferecido pela classe base do model Eloquent. Normalmente, você deve chamar esse método dentro do método `boot` da sua classe `AppServiceProvider`.

O método `preventLazyLoading` aceita um argumento booleano opcional que indica se o carregamento preguiçoso deve ser impedido. Por exemplo, você pode querer desativar o carregamento preguiçoso apenas em ambientes que não sejam de produção, para que seu ambiente de produção continue funcionando normalmente mesmo se um relacionamento carregado preguiçosamente estiver acidentalmente presente no código de produção:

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

Depois de impedir o carregamento preguiçoso, o Eloquent lançará uma exceção `Illuminate\Database\LazyLoadingViolationException` quando sua aplicação tentar carregar preguiçosamente qualquer relacionamento Eloquent.

Você pode personalizar o comportamento de violações de carregamento preguiçoso usando o método `handleLazyLoadingViolationUsing`. Por exemplo, usando este método, você pode fazer com que as violações de carregamento preguiçoso sejam apenas registradas, em vez de interromper a execução da aplicação com exceções:

```php
Model::handleLazyLoadingViolationUsing(function (Model $model, string $relation) {
    $class = $model::class;

    info("Attempted to lazy load [{$relation}] on model [{$class}].");
});
```

<a name="inserting-and-updating-related-models"></a>
## Inserindo e Atualizando Models Relacionados

<a name="the-save-method"></a>
### O Método `save`

O Eloquent oferece métodos convenientes para adicionar novos models a relacionamentos. Por exemplo, talvez você precise adicionar um novo comentário a uma postagem. Em vez de definir manualmente o atributo `post_id` no model `Comment`, você pode inserir o comentário usando o método `save` do relacionamento:

```php
use App\Models\Comment;
use App\Models\Post;

$comment = new Comment(['message' => 'A new comment.']);

$post = Post::find(1);

$post->comments()->save($comment);
```

Observe que não acessamos o relacionamento `comments` como uma propriedade dinâmica. Em vez disso, chamamos o método `comments` para obter uma instância do relacionamento. O método `save` adicionará automaticamente o valor `post_id` apropriado ao novo model `Comment`.

Se você precisar salvar vários models relacionados, pode usar o método `saveMany`:

```php
$post = Post::find(1);

$post->comments()->saveMany([
    new Comment(['message' => 'A new comment.']),
    new Comment(['message' => 'Another new comment.']),
]);
```

Os métodos `save` e `saveMany` persistirão as instâncias de model informadas, mas não adicionarão os models recém-persistidos a quaisquer relacionamentos em memória já carregados no model pai. Se você planeja acessar o relacionamento depois de usar os métodos `save` ou `saveMany`, pode querer usar o método `refresh` para recarregar o model e seus relacionamentos:

```php
$post->comments()->save($comment);

$post->refresh();

// All comments, including the newly saved comment...
$post->comments;
```

<a name="the-push-method"></a>
#### Salvando Recursivamente Models e Relacionamentos

Se você quiser `save` seu model e todos os seus relacionamentos associados, pode usar o método `push`. Neste exemplo, o model `Post` será salvo, bem como seus comentários e os autores dos comentários:

```php
$post = Post::find(1);

$post->comments[0]->message = 'Message';
$post->comments[0]->author->name = 'Author Name';

$post->push();
```

O método `pushQuietly` pode ser usado para salvar um model e seus relacionamentos associados sem despachar nenhum evento:

```php
$post->pushQuietly();
```

<a name="the-create-method"></a>
### O Método `create`

Além dos métodos `save` e `saveMany`, você também pode usar o método `create`, que aceita um array de atributos, cria um model e o insere no banco de dados. A diferença entre `save` e `create` é que `save` aceita uma instância completa de model Eloquent, enquanto `create` aceita um `array` PHP simples. O model recém-criado será retornado pelo método `create`:

```php
use App\Models\Post;

$post = Post::find(1);

$comment = $post->comments()->create([
    'message' => 'A new comment.',
]);
```

Você pode usar o método `createMany` para criar vários models relacionados:

```php
$post = Post::find(1);

$post->comments()->createMany([
    ['message' => 'A new comment.'],
    ['message' => 'Another new comment.'],
]);
```

Os métodos `createQuietly` e `createManyQuietly` podem ser usados para criar um model (ou models) sem despachar nenhum evento:

```php
$user = User::find(1);

$user->posts()->createQuietly([
    'title' => 'Post title.',
]);

$user->posts()->createManyQuietly([
    ['title' => 'First post.'],
    ['title' => 'Second post.'],
]);
```

Você também pode usar os métodos `findOrNew`, `firstOrNew`, `firstOrCreate` e `updateOrCreate` para [criar e atualizar models em relacionamentos](/docs/{{version}}/eloquent#upserts).

> [!NOTE]
> Antes de usar o método `create`, certifique-se de revisar a documentação sobre [atribuição em massa](/docs/{{version}}/eloquent#mass-assignment).

<a name="updating-belongs-to-relationships"></a>
### Relacionamentos Belongs To

Se você quiser atribuir um model filho a um novo model pai, pode usar o método `associate`. Neste exemplo, o model `User` define um relacionamento `belongsTo` com o model `Account`. Este método `associate` definirá a chave estrangeira no model filho:

```php
use App\Models\Account;

$account = Account::find(10);

$user->account()->associate($account);

$user->save();
```

Para remover um model pai de um model filho, você pode usar o método `dissociate`. Este método definirá a chave estrangeira do relacionamento como `null`:

```php
$user->account()->dissociate();

$user->save();
```

<a name="updating-many-to-many-relationships"></a>
### Relacionamentos Muitos para Muitos

<a name="attaching-detaching"></a>
#### Anexando / Desanexando

O Eloquent também oferece métodos para tornar o trabalho com relacionamentos muitos para muitos mais conveniente. Por exemplo, vamos imaginar que um usuário pode ter muitas funções e uma função pode ter muitos usuários. Você pode usar o método `attach` para anexar uma função a um usuário inserindo um registro na tabela intermediária do relacionamento:

```php
use App\Models\User;

$user = User::find(1);

$user->roles()->attach($roleId);
```

Ao anexar um relacionamento a um model, você também pode passar um array de dados adicionais a serem inseridos na tabela intermediária:

```php
$user->roles()->attach($roleId, ['expires' => $expires]);
```

Às vezes pode ser necessário remover uma função de um usuário. Para remover um registro de relacionamento muitos para muitos, use o método `detach`. O método `detach` excluirá o registro apropriado da tabela intermediária; no entanto, ambos os models permanecerão no banco de dados:

```php
// Detach a single role from the user...
$user->roles()->detach($roleId);

// Detach all roles from the user...
$user->roles()->detach();
```

Por conveniência, `attach` e `detach` também aceitam arrays de IDs como entrada:

```php
$user = User::find(1);

$user->roles()->detach([1, 2, 3]);

$user->roles()->attach([
    1 => ['expires' => $expires],
    2 => ['expires' => $expires],
]);
```

<a name="syncing-associations"></a>
#### Sincronizando Associações

Você também pode usar o método `sync` para construir associações muitos para muitos. O método `sync` aceita um array de IDs a serem colocados na tabela intermediária. Quaisquer IDs que não estejam no array informado serão removidos da tabela intermediária. Portanto, após a conclusão dessa operação, apenas os IDs no array informado existirão na tabela intermediária:

```php
$user->roles()->sync([1, 2, 3]);
```

Você também pode passar valores adicionais da tabela intermediária junto com os IDs:

```php
$user->roles()->sync([1 => ['expires' => true], 2, 3]);
```

Se você quiser inserir os mesmos valores da tabela intermediária com cada um dos IDs de model sincronizados, pode usar o método `syncWithPivotValues`:

```php
$user->roles()->syncWithPivotValues([1, 2, 3], ['active' => true]);
```

Se você não quiser desanexar IDs existentes que estejam faltando no array informado, pode usar o método `syncWithoutDetaching`:

```php
$user->roles()->syncWithoutDetaching([1, 2, 3]);
```

<a name="toggling-associations"></a>
#### Alternando Associações

O relacionamento muitos para muitos também oferece um método `toggle` que "alterna" o status de anexação dos IDs de models relacionados informados. Se o ID informado estiver atualmente anexado, ele será desanexado. Da mesma forma, se estiver atualmente desanexado, ele será anexado:

```php
$user->roles()->toggle([1, 2, 3]);
```

Você também pode passar valores adicionais da tabela intermediária junto com os IDs:

```php
$user->roles()->toggle([
    1 => ['expires' => true],
    2 => ['expires' => true],
]);
```

<a name="transactional-pivot-operations"></a>
#### Operações Pivot Transacionais

Cada uma das operações pivot discutidas acima também tem uma variante `OrFail` (`attachOrFail`, `detachOrFail`, `syncOrFail`, `syncWithoutDetachingOrFail` e `toggleOrFail`) que envolve a operação dentro de uma transação de banco de dados, para que todas as alterações sejam revertidas automaticamente se uma exceção for lançada:

```php
$user->roles()->attachOrFail([1, 2, 3]);

$user->roles()->syncOrFail([1, 2, 3]);
```

<a name="updating-a-record-on-the-intermediate-table"></a>
#### Atualizando um Registro na Tabela Intermediária

Se você precisar atualizar uma linha existente na tabela intermediária do seu relacionamento, pode usar o método `updateExistingPivot`. Esse método aceita a chave estrangeira do registro intermediário e um array de atributos a serem atualizados:

```php
$user = User::find(1);

$user->roles()->updateExistingPivot($roleId, [
    'active' => false,
]);
```

<a name="touching-parent-timestamps"></a>
## Atualizando Timestamps do Model Pai

Quando um model define um relacionamento `belongsTo` ou `belongsToMany` com outro model, como um `Comment` que pertence a um `Post`, às vezes é útil atualizar o timestamp do pai quando o model filho é atualizado.

Por exemplo, quando um model `Comment` é atualizado, você pode querer "tocar" automaticamente o timestamp `updated_at` do `Post` proprietário para que ele seja definido como a data e hora atuais. Para conseguir isso, você pode usar o atributo `Touches` no seu model filho contendo os nomes dos relacionamentos que devem ter seus timestamps `updated_at` atualizados quando o model filho é atualizado:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Touches;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

#[Touches(['post'])]
class Comment extends Model
{
    /**
     * Get the post that the comment belongs to.
     */
    public function post(): BelongsTo
    {
        return $this->belongsTo(Post::class);
    }
}
```

> [!WARNING]
> Os timestamps do model pai só serão atualizados se o model filho for atualizado usando o método `save` do Eloquent.
