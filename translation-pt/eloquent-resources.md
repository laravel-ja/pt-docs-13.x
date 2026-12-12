# Eloquent: Recursos de API

- [Introdução](#introduction)
- [Gerando Recursos](#generating-resources)
- [Visão Geral do Conceito](#concept-overview)
    - [Coleções de Recursos](#resource-collections)
- [Escrevendo Recursos](#writing-resources)
    - [Encapsulamento de Dados](#data-wrapping)
    - [Paginação](#pagination)
    - [Atributos Condicionais](#conditional-attributes)
    - [Relacionamentos Condicionais](#conditional-relationships)
    - [Adicionando Metadados](#adding-meta-data)
- [Recursos JSON:API](#jsonapi-resources)
    - [Gerando Recursos JSON:API](#generating-jsonapi-resources)
    - [Definindo Atributos](#defining-jsonapi-attributes)
    - [Definindo Relacionamentos](#defining-jsonapi-relationships)
    - [Tipo e ID do Recurso](#jsonapi-resource-type-and-id)
    - [Fieldsets Esparsos e Includes](#jsonapi-sparse-fieldsets-and-includes)
    - [Links e Metadados](#jsonapi-links-and-meta)
- [Respostas de Recursos](#resource-responses)

<a name="introduction"></a>
## Introdução

Ao construir uma API, você pode precisar de uma camada de transformação que fique entre seus models do Eloquent e as respostas JSON que são realmente retornadas aos usuários da sua aplicação. Por exemplo, você pode querer exibir determinados atributos para um subconjunto de usuários e não para outros, ou pode querer sempre incluir determinados relacionamentos na representação JSON dos seus models. As classes de recurso do Eloquent permitem transformar seus models e coleções de models em JSON de forma expressiva e fácil.

Claro, você sempre pode converter models ou coleções do Eloquent para JSON usando os métodos `toJson` deles; no entanto, os recursos do Eloquent oferecem um controle mais granular e robusto sobre a serialização JSON dos seus models e seus relacionamentos.

<a name="generating-resources"></a>
## Gerando Recursos

Para gerar uma classe de recurso, você pode usar o comando Artisan `make:resource`. Por padrão, os recursos serão colocados no diretório `app/Http/Resources` da sua aplicação. Os recursos estendem a classe `Illuminate\Http\Resources\Json\JsonResource`:

```shell
php artisan make:resource UserResource
```

<a name="generating-resource-collections"></a>
#### Coleções de Recursos

Além de gerar recursos que transformam models individuais, você também pode gerar recursos responsáveis por transformar coleções de models. Isso permite que suas respostas JSON incluam links e outras informações de metadados relevantes para toda a coleção de um determinado recurso.

Para criar uma coleção de recursos, você deve usar a flag `--collection` ao criar o recurso. Ou, incluir a palavra `Collection` no nome do recurso indicará ao Laravel que ele deve criar um recurso de coleção. Os recursos de coleção estendem a classe `Illuminate\Http\Resources\Json\ResourceCollection`:

```shell
php artisan make:resource User --collection

php artisan make:resource UserCollection
```

<a name="concept-overview"></a>
## Visão Geral do Conceito

> [!NOTE]
> Esta é uma visão geral de alto nível dos recursos e das coleções de recursos. Recomendamos fortemente que você leia as outras seções desta documentação para obter uma compreensão mais profunda da personalização e do poder oferecidos pelos recursos.

Antes de mergulhar em todas as opções disponíveis ao escrever recursos, vamos primeiro dar uma olhada geral em como os recursos são usados no Laravel. Uma classe de recurso representa um único model que precisa ser transformado em uma estrutura JSON. Por exemplo, aqui está uma classe de recurso `UserResource` simples:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class UserResource extends JsonResource
{
    /**
     * Transform the resource into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'created_at' => $this->created_at,
            'updated_at' => $this->updated_at,
        ];
    }
}
```

Toda classe de recurso define um método `toArray` que retorna o array de atributos que deve ser convertido para JSON quando o recurso é retornado como uma resposta a partir de uma rota ou método do controlador.

Observe que podemos acessar as propriedades do model diretamente a partir da variável `$this`. Isso acontece porque uma classe de recurso irá automaticamente delegar o acesso a propriedades e métodos ao model subjacente para facilitar o acesso. Depois que o recurso é definido, ele pode ser retornado a partir de uma rota ou controlador. O recurso aceita a instância do model subjacente por meio do seu construtor:

```php
use App\Http\Resources\UserResource;
use App\Models\User;

Route::get('/user/{id}', function (string $id) {
    return new UserResource(User::findOrFail($id));
});
```

Por conveniência, você pode usar o método `toResource` do model, que usará as convenções do framework para descobrir automaticamente o recurso subjacente do model:

```php
return User::findOrFail($id)->toResource();
```

Ao invocar o método `toResource`, o Laravel tentará localizar um recurso que corresponda ao nome do model e seja opcionalmente sufixado com `Resource` dentro do namespace `Http\Resources` mais próximo do namespace do model.

Se a sua classe de recurso não seguir essa convenção de nomenclatura ou estiver localizada em um namespace diferente, você pode especificar o recurso padrão para o model usando o atributo `UseResource`:

```php
<?php

namespace App\Models;

use App\Http\Resources\CustomUserResource;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Attributes\UseResource;

#[UseResource(CustomUserResource::class)]
class User extends Model
{
    // ...
}
```

Alternativamente, você pode especificar a classe do recurso passando-a para o método `toResource`:

```php
return User::findOrFail($id)->toResource(CustomUserResource::class);
```

<a name="resource-collections"></a>
### Coleções de Recursos

Se você estiver retornando uma coleção de recursos ou uma resposta paginada, você deve usar o método `collection` fornecido pela sua classe de recurso ao criar a instância do recurso na sua rota ou controlador:

```php
use App\Http\Resources\UserResource;
use App\Models\User;

Route::get('/users', function () {
    return UserResource::collection(User::all());
});
```

Ou, por conveniência, você pode usar o método `toResourceCollection` da coleção do Eloquent, que usará as convenções do framework para descobrir automaticamente a coleção de recursos subjacente do model:

```php
return User::all()->toResourceCollection();
```

Ao invocar o método `toResourceCollection`, o Laravel tentará localizar uma coleção de recursos que corresponda ao nome do model e seja sufixada com `Collection` dentro do namespace `Http\Resources` mais próximo do namespace do model.

Se a sua classe de coleção de recursos não seguir essa convenção de nomenclatura ou estiver localizada em um namespace diferente, você pode especificar a coleção de recursos padrão para o model usando o atributo `UseResourceCollection`:

```php
<?php

namespace App\Models;

use App\Http\Resources\CustomUserCollection;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Attributes\UseResourceCollection;

#[UseResourceCollection(CustomUserCollection::class)]
class User extends Model
{
    // ...
}
```

Alternativamente, você pode especificar a classe da coleção de recursos passando-a para o método `toResourceCollection`:

```php
return User::all()->toResourceCollection(CustomUserCollection::class);
```

<a name="custom-resource-collections"></a>
#### Coleções de Recursos Personalizadas

Por padrão, as coleções de recursos não permitem a adição de metadados personalizados que possam precisar ser retornados junto com a sua coleção. Se você quiser personalizar a resposta da coleção de recursos, você pode criar um recurso dedicado para representar a coleção:

```shell
php artisan make:resource UserCollection
```

Depois que a classe da coleção de recursos é gerada, você pode facilmente definir quaisquer metadados que devem ser incluídos na resposta:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\ResourceCollection;

class UserCollection extends ResourceCollection
{
    /**
     * Transform the resource collection into an array.
     *
     * @return array<int|string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'data' => $this->collection,
            'links' => [
                'self' => 'link-value',
            ],
        ];
    }
}
```

Depois de definir sua coleção de recursos, ela pode ser retornada a partir de uma rota ou controlador:

```php
use App\Http\Resources\UserCollection;
use App\Models\User;

Route::get('/users', function () {
    return new UserCollection(User::all());
});
```

Ou, por conveniência, você pode usar o método `toResourceCollection` da coleção do Eloquent, que usará as convenções do framework para descobrir automaticamente a coleção de recursos subjacente do model:

```php
return User::all()->toResourceCollection();
```

Ao invocar o método `toResourceCollection`, o Laravel tentará localizar uma coleção de recursos que corresponda ao nome do model e seja sufixada com `Collection` dentro do namespace `Http\Resources` mais próximo do namespace do model.

<a name="preserving-collection-keys"></a>
#### Preservando as Chaves da Coleção

Ao retornar uma coleção de recursos a partir de uma rota, o Laravel redefine as chaves da coleção para que elas estejam em ordem numérica. No entanto, você pode usar o atributo `PreserveKeys` na sua classe de recurso indicando se as chaves originais de uma coleção devem ser preservadas:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Resources\Attributes\PreserveKeys;
use Illuminate\Http\Resources\Json\JsonResource;

#[PreserveKeys]
class UserResource extends JsonResource
{
    // ...
}
```

Quando a propriedade `preserveKeys` é definida como `true`, as chaves da coleção serão preservadas quando a coleção for retornada a partir de uma rota ou controlador:

```php
use App\Http\Resources\UserResource;
use App\Models\User;

Route::get('/users', function () {
    return UserResource::collection(User::all()->keyBy->id);
});
```

<a name="customizing-the-underlying-resource-class"></a>
#### Personalizando a Classe de Recurso Subjacente

Normalmente, a propriedade `$this->collection` de uma coleção de recursos é automaticamente preenchida com o resultado do mapeamento de cada item da coleção para a sua classe de recurso singular. Assume-se que a classe de recurso singular é o nome da classe da coleção sem a parte final `Collection` do nome da classe. Além disso, dependendo da sua preferência pessoal, a classe de recurso singular pode ou não ser sufixada com `Resource`.

Por exemplo, `UserCollection` tentará mapear as instâncias de usuário fornecidas para o recurso `UserResource`. Para personalizar esse comportamento, você pode usar o atributo `Collects` na sua coleção de recursos:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Resources\Attributes\Collects;
use Illuminate\Http\Resources\Json\ResourceCollection;

#[Collects(Member::class)]
class UserCollection extends ResourceCollection
{
    // ...
}
```

<a name="writing-resources"></a>
## Escrevendo Recursos

> [!NOTE]
> Se você não leu a [visão geral do conceito](#concept-overview), recomendamos fortemente que o faça antes de prosseguir com esta documentação.

Os recursos só precisam transformar um determinado model em um array. Portanto, cada recurso contém um método `toArray` que traduz os atributos do seu model em um array amigável para a API que pode ser retornado a partir das rotas ou controladores da sua aplicação:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class UserResource extends JsonResource
{
    /**
     * Transform the resource into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'created_at' => $this->created_at,
            'updated_at' => $this->updated_at,
        ];
    }
}
```

Depois que um recurso é definido, ele pode ser retornado diretamente a partir de uma rota ou controlador:

```php
use App\Models\User;

Route::get('/user/{id}', function (string $id) {
    return User::findOrFail($id)->toResource();
});
```

<a name="relationships"></a>
#### Relacionamentos

Se você quiser incluir recursos relacionados na sua resposta, você pode adicioná-los ao array retornado pelo método `toArray` do seu recurso. Neste exemplo, usaremos o método `collection` do recurso `PostResource` para adicionar os posts do blog do usuário à resposta do recurso:

```php
use App\Http\Resources\PostResource;
use Illuminate\Http\Request;

/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'posts' => PostResource::collection($this->posts),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

> [!NOTE]
> Se você quiser incluir relacionamentos apenas quando eles já tiverem sido carregados, consulte a documentação sobre [relacionamentos condicionais](#conditional-relationships).

<a name="writing-resource-collections"></a>
#### Coleções de Recursos

Enquanto os recursos transformam um único model em um array, as coleções de recursos transformam uma coleção de models em um array. No entanto, não é absolutamente necessário definir uma classe de coleção de recursos para cada um dos seus models, já que todas as coleções de models do Eloquent fornecem um método `toResourceCollection` para gerar uma coleção de recursos "ad-hoc" rapidamente:

```php
use App\Models\User;

Route::get('/users', function () {
    return User::all()->toResourceCollection();
});
```

No entanto, se você precisar personalizar os metadados retornados com a coleção, é necessário definir sua própria coleção de recursos:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\ResourceCollection;

class UserCollection extends ResourceCollection
{
    /**
     * Transform the resource collection into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'data' => $this->collection,
            'links' => [
                'self' => 'link-value',
            ],
        ];
    }
}
```

Como os recursos singulares, as coleções de recursos podem ser retornadas diretamente a partir de rotas ou controladores:

```php
use App\Http\Resources\UserCollection;
use App\Models\User;

Route::get('/users', function () {
    return new UserCollection(User::all());
});
```

Ou, por conveniência, você pode usar o método `toResourceCollection` da coleção do Eloquent, que usará as convenções do framework para descobrir automaticamente a coleção de recursos subjacente do model:

```php
return User::all()->toResourceCollection();
```

Ao invocar o método `toResourceCollection`, o Laravel tentará localizar uma coleção de recursos que corresponda ao nome do model e seja sufixada com `Collection` dentro do namespace `Http\Resources` mais próximo do namespace do model.

<a name="data-wrapping"></a>
### Encapsulamento de Dados

Por padrão, o seu recurso mais externo é encapsulado em uma chave `data` quando a resposta do recurso é convertida para JSON. Portanto, por exemplo, uma resposta típica de coleção de recursos se parece com o seguinte:

```json
{
    "data": [
        {
            "id": 1,
            "name": "Eladio Schroeder Sr.",
            "email": "therese28@example.com"
        },
        {
            "id": 2,
            "name": "Liliana Mayert",
            "email": "evandervort@example.com"
        }
    ]
}
```

Se você quiser desabilitar o encapsulamento do recurso mais externo, você deve invocar o método `withoutWrapping` na classe base `Illuminate\Http\Resources\Json\JsonResource`. Normalmente, você deve chamar esse método a partir do seu `AppServiceProvider` ou de outro [service provider](/docs/{{version}}/providers) que seja carregado em cada requisição da sua aplicação:

```php
<?php

namespace App\Providers;

use Illuminate\Http\Resources\Json\JsonResource;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        JsonResource::withoutWrapping();
    }
}
```

> [!WARNING]
> O método `withoutWrapping` afeta apenas a resposta mais externa e não removerá as chaves `data` que você adicionar manualmente às suas próprias coleções de recursos.

<a name="wrapping-nested-resources"></a>
#### Encapsulando Recursos Aninhados

Você tem total liberdade para determinar como os relacionamentos do seu recurso são encapsulados. Se você quiser que todas as coleções de recursos sejam encapsuladas em uma chave `data`, independentemente do seu aninhamento, você deve definir uma classe de coleção de recursos para cada recurso e retornar a coleção dentro de uma chave `data`.

Você pode estar se perguntando se isso fará com que o seu recurso mais externo seja encapsulado em duas chaves `data`. Não se preocupe, o Laravel nunca permitirá que os seus recursos sejam encapsulados duas vezes acidentalmente, então você não precisa se preocupar com o nível de aninhamento da coleção de recursos que está transformando:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\ResourceCollection;

class CommentsCollection extends ResourceCollection
{
    /**
     * Transform the resource collection into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return ['data' => $this->collection];
    }
}
```

<a name="data-wrapping-and-pagination"></a>
#### Encapsulamento de Dados e Paginação

Ao retornar coleções paginadas por meio de uma resposta de recurso, o Laravel irá encapsular os dados do seu recurso em uma chave `data` mesmo se o método `withoutWrapping` tiver sido chamado. Isso acontece porque as respostas paginadas sempre contêm as chaves `meta` e `links` com informações sobre o estado do paginador:

```json
{
    "data": [
        {
            "id": 1,
            "name": "Eladio Schroeder Sr.",
            "email": "therese28@example.com"
        },
        {
            "id": 2,
            "name": "Liliana Mayert",
            "email": "evandervort@example.com"
        }
    ],
    "links":{
        "first": "http://example.com/users?page=1",
        "last": "http://example.com/users?page=1",
        "prev": null,
        "next": null
    },
    "meta":{
        "current_page": 1,
        "from": 1,
        "last_page": 1,
        "path": "http://example.com/users",
        "per_page": 15,
        "to": 10,
        "total": 10
    }
}
```

<a name="pagination"></a>
### Paginação

Você pode passar uma instância do paginador do Laravel para o método `collection` de um recurso ou para uma coleção de recursos personalizada:

```php
use App\Http\Resources\UserCollection;
use App\Models\User;

Route::get('/users', function () {
    return new UserCollection(User::paginate());
});
```

Ou, por conveniência, você pode usar o método `toResourceCollection` do paginador, que usará as convenções do framework para descobrir automaticamente a coleção de recursos subjacente do model paginado:

```php
return User::paginate()->toResourceCollection();
```

As respostas paginadas sempre contêm as chaves `meta` e `links` com informações sobre o estado do paginador:

```json
{
    "data": [
        {
            "id": 1,
            "name": "Eladio Schroeder Sr.",
            "email": "therese28@example.com"
        },
        {
            "id": 2,
            "name": "Liliana Mayert",
            "email": "evandervort@example.com"
        }
    ],
    "links":{
        "first": "http://example.com/users?page=1",
        "last": "http://example.com/users?page=1",
        "prev": null,
        "next": null
    },
    "meta":{
        "current_page": 1,
        "from": 1,
        "last_page": 1,
        "path": "http://example.com/users",
        "per_page": 15,
        "to": 10,
        "total": 10
    }
}
```

<a name="customizing-the-pagination-information"></a>
#### Personalizando as Informações de Paginação

Se você quiser personalizar as informações incluídas nas chaves `links` ou `meta` da resposta de paginação, você pode definir um método `paginationInformation` no recurso. Esse método receberá os dados `$paginated` e o array de informações `$default`, que é um array contendo as chaves `links` e `meta`:

```php
/**
 * Customize the pagination information for the resource.
 *
 * @param  \Illuminate\Http\Request  $request
 * @param  array  $paginated
 * @param  array  $default
 * @return array
 */
public function paginationInformation($request, $paginated, $default)
{
    $default['links']['custom'] = 'https://example.com';

    return $default;
}
```

<a name="conditional-attributes"></a>
### Atributos Condicionais

Às vezes, você pode querer incluir um atributo em uma resposta de recurso apenas se uma determinada condição for atendida. Por exemplo, você pode querer incluir um valor apenas se o usuário atual for um "administrador". O Laravel fornece uma variedade de métodos auxiliares para ajudá-lo nessa situação. O método `when` pode ser usado para adicionar condicionalmente um atributo a uma resposta de recurso:

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'secret' => $this->when($request->user()->isAdmin(), 'secret-value'),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

Neste exemplo, a chave `secret` só será retornada na resposta final do recurso se o método `isAdmin` do usuário autenticado retornar `true`. Se o método retornar `false`, a chave `secret` será removida da resposta do recurso antes de ser enviada ao cliente. O método `when` permite definir seus recursos de forma expressiva sem recorrer a instruções condicionais ao construir o array.

O método `when` também aceita uma closure como seu segundo argumento, permitindo calcular o valor resultante apenas se a condição fornecida for `true`:

```php
'secret' => $this->when($request->user()->isAdmin(), function () {
    return 'secret-value';
}),
```

O método `whenHas` pode ser usado para incluir um atributo se ele estiver realmente presente no model subjacente:

```php
'name' => $this->whenHas('name'),
```

Além disso, o método `whenNotNull` pode ser usado para incluir um atributo na resposta do recurso se o atributo não for null:

```php
'name' => $this->whenNotNull($this->name),
```

<a name="merging-conditional-attributes"></a>
#### Mesclando Atributos Condicionais

Às vezes, você pode ter vários atributos que só devem ser incluídos na resposta do recurso com base na mesma condição. Nesse caso, você pode usar o método `mergeWhen` para incluir os atributos na resposta apenas quando a condição fornecida for `true`:

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        $this->mergeWhen($request->user()->isAdmin(), [
            'first-secret' => 'value',
            'second-secret' => 'value',
        ]),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

Novamente, se a condição fornecida for `false`, esses atributos serão removidos da resposta do recurso antes de ser enviada ao cliente.

> [!WARNING]
> O método `mergeWhen` não deve ser usado dentro de arrays que misturam chaves de string e numéricas. Além disso, ele não deve ser usado dentro de arrays com chaves numéricas que não estejam ordenadas sequencialmente.

<a name="conditional-relationships"></a>
### Relacionamentos Condicionais

Além de carregar atributos condicionalmente, você pode incluir relacionamentos condicionalmente nas suas respostas de recursos com base em se o relacionamento já foi carregado no model. Isso permite que o seu controlador decida quais relacionamentos devem ser carregados no model e o seu recurso pode facilmente incluí-los apenas quando eles tiverem realmente sido carregados. Em última análise, isso facilita evitar problemas de consulta "N+1" dentro dos seus recursos.

O método `whenLoaded` pode ser usado para carregar um relacionamento condicionalmente. Para evitar carregar relacionamentos desnecessariamente, esse método aceita o nome do relacionamento em vez do próprio relacionamento:

```php
use App\Http\Resources\PostResource;

/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'posts' => PostResource::collection($this->whenLoaded('posts')),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

Neste exemplo, se o relacionamento não tiver sido carregado, a chave `posts` será removida da resposta do recurso antes de ser enviada ao cliente.

<a name="conditional-relationship-counts"></a>
#### Contagens de Relacionamentos Condicionais

Além de incluir relacionamentos condicionalmente, você pode incluir condicionalmente "contagens" de relacionamentos nas suas respostas de recursos com base em se a contagem do relacionamento foi carregada no model:

```php
new UserResource($user->loadCount('posts'));
```

O método `whenCounted` pode ser usado para incluir condicionalmente a contagem de um relacionamento na sua resposta de recurso. Esse método evita incluir o atributo desnecessariamente se a contagem do relacionamento não estiver presente:

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'posts_count' => $this->whenCounted('posts'),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

Neste exemplo, se a contagem do relacionamento `posts` não tiver sido carregada, a chave `posts_count` será removida da resposta do recurso antes de ser enviada ao cliente.

Outros tipos de agregados, como `avg`, `sum`, `min` e `max` também podem ser carregados condicionalmente usando o método `whenAggregated`:

```php
'words_avg' => $this->whenAggregated('posts', 'words', 'avg'),
'words_sum' => $this->whenAggregated('posts', 'words', 'sum'),
'words_min' => $this->whenAggregated('posts', 'words', 'min'),
'words_max' => $this->whenAggregated('posts', 'words', 'max'),
```

<a name="conditional-pivot-information"></a>
#### Informações de Pivot Condicionais

Além de incluir informações de relacionamento condicionalmente nas suas respostas de recursos, você pode incluir condicionalmente dados das tabelas intermediárias de relacionamentos muitos para muitos usando o método `whenPivotLoaded`. O método `whenPivotLoaded` aceita o nome da tabela pivot como seu primeiro argumento. O segundo argumento deve ser uma closure que retorna o valor a ser retornado se as informações de pivot estiverem disponíveis no model:

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'expires_at' => $this->whenPivotLoaded('role_user', function () {
            return $this->pivot->expires_at;
        }),
    ];
}
```

Se o seu relacionamento estiver usando um [model de tabela intermediária personalizado](/docs/{{version}}/eloquent-relationships#defining-custom-intermediate-table-models), você pode passar uma instância do model da tabela intermediária como o primeiro argumento para o método `whenPivotLoaded`:

```php
'expires_at' => $this->whenPivotLoaded(new Membership, function () {
    return $this->pivot->expires_at;
}),
```

Se a sua tabela intermediária estiver usando um acessor diferente de `pivot`, você pode usar o método `whenPivotLoadedAs`:

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'expires_at' => $this->whenPivotLoadedAs('subscription', 'role_user', function () {
            return $this->subscription->expires_at;
        }),
    ];
}
```

<a name="adding-meta-data"></a>
### Adicionando Metadados

Alguns padrões de JSON API exigem a adição de metadados às respostas do seu recurso e das suas coleções de recursos. Isso frequentemente inclui itens como `links` para o recurso ou recursos relacionados, ou metadados sobre o próprio recurso. Se você precisar retornar metadados adicionais sobre um recurso, inclua-os no seu método `toArray`. Por exemplo, você pode incluir informações de `links` ao transformar uma coleção de recursos:

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'data' => $this->collection,
        'links' => [
            'self' => 'link-value',
        ],
    ];
}
```

Ao retornar metadados adicionais dos seus recursos, você nunca precisa se preocupar em sobrescrever acidentalmente as chaves `links` ou `meta` que são adicionadas automaticamente pelo Laravel ao retornar respostas paginadas. Quaisquer `links` adicionais que você definir serão mesclados com os links fornecidos pelo paginador.

<a name="top-level-meta-data"></a>
#### Metadados de Nível Superior

Às vezes, você pode querer incluir determinados metadados em uma resposta de recurso apenas se o recurso for o recurso mais externo sendo retornado. Normalmente, isso inclui informações de metadados sobre a resposta como um todo. Para definir esses metadados, adicione um método `with` à sua classe de recurso. Esse método deve retornar um array de metadados a serem incluídos na resposta do recurso apenas quando o recurso for o recurso mais externo sendo transformado:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\ResourceCollection;

class UserCollection extends ResourceCollection
{
    /**
     * Transform the resource collection into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return parent::toArray($request);
    }

    /**
     * Get additional data that should be returned with the resource array.
     *
     * @return array<string, mixed>
     */
    public function with(Request $request): array
    {
        return [
            'meta' => [
                'key' => 'value',
            ],
        ];
    }
}
```

<a name="adding-meta-data-when-constructing-resources"></a>
#### Adicionando Metadados ao Construir Recursos

Você também pode adicionar dados de nível superior ao construir instâncias de recursos na sua rota ou controlador. O método `additional`, disponível em todos os recursos, aceita um array de dados que deve ser adicionado à resposta do recurso:

```php
return User::all()
    ->load('roles')
    ->toResourceCollection()
    ->additional(['meta' => [
        'key' => 'value',
    ]]);
```

<a name="jsonapi-resources"></a>
## Recursos JSON:API

O Laravel inclui `JsonApiResource`, uma classe de recurso que produz respostas em conformidade com a [especificação JSON:API](https://jsonapi.org/). Ela estende a classe padrão `JsonResource` e lida automaticamente com a estrutura do objeto de recurso, relacionamentos, fieldsets esparsos, includes, avaliação preguiçosa de atributos e define o cabeçalho `Content-Type` como `application/vnd.api+json`.

> [!NOTE]
> Os recursos JSON:API do Laravel cuidam da serialização das suas respostas. Se você também precisar analisar parâmetros de consulta JSON:API recebidos, como filtros e ordenações, o [Laravel Query Builder da Spatie](https://spatie.be/docs/laravel-query-builder) é um ótimo pacote complementar.

<a name="generating-jsonapi-resources"></a>
### Gerando Recursos JSON:API

Para gerar um recurso JSON:API, use o comando Artisan `make:resource` com a flag `--json-api`:

```shell
php artisan make:resource PostResource --json-api
```

A classe gerada estenderá `Illuminate\Http\Resources\JsonApi\JsonApiResource` e incluirá as propriedades `$attributes` e `$relationships` para você definir:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\JsonApi\JsonApiResource;

class PostResource extends JsonApiResource
{
    /**
     * The resource's attributes.
     */
    public $attributes = [
        // ...
    ];

    /**
     * The resource's relationships.
     */
    public $relationships = [
        // ...
    ];
}
```

Os recursos JSON:API podem ser retornados a partir de rotas e controladores assim como os recursos padrão:

```php
use App\Http\Resources\PostResource;
use App\Models\Post;

Route::get('/api/posts/{post}', function (Post $post) {
    return new PostResource($post);
});
```

Ou, por conveniência, você pode usar o método `toResource` do model:

```php
Route::get('/api/posts/{post}', function (Post $post) {
    return $post->toResource();
});
```

Isso produzirá uma resposta em conformidade com o JSON:API:

```json
{
    "data": {
        "id": "1",
        "type": "posts",
        "attributes": {
            "title": "Hello World",
            "body": "This is my first post."
        }
    }
}
```

Para retornar uma coleção de recursos JSON:API, use o método `collection` ou o método de conveniência `toResourceCollection`:

```php
return PostResource::collection(Post::all());

return Post::all()->toResourceCollection();
```

<a name="defining-jsonapi-attributes"></a>
### Definindo Atributos

Há duas maneiras de definir quais atributos são incluídos no seu recurso JSON:API.

A abordagem mais simples é definir uma propriedade `$attributes` no seu recurso. Você pode listar nomes de atributos como valores, que serão lidos diretamente do model subjacente:

```php
public $attributes = [
    'title',
    'body',
    'created_at',
];
```

Se um atributo for caro de calcular, você pode retorná-lo de `toAttributes` como uma closure para que ele seja avaliado apenas quando o atributo for realmente necessário na resposta.

Ou, para controle total sobre os atributos do recurso, você pode sobrescrever o método `toAttributes` no recurso:

```php
/**
 * Get the resource's attributes.
 *
 * @return array<string, mixed>
 */
public function toAttributes(Request $request): array
{
    return [
        'title' => $this->title,
        'body' => $this->body,
        'is_published' => fn () => $this->published_at !== null,
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

<a name="defining-jsonapi-relationships"></a>
### Definindo Relacionamentos

Os recursos JSON:API suportam a definição de relacionamentos que seguem a especificação JSON:API. Os relacionamentos só são serializados quando solicitados pelo cliente por meio do parâmetro de consulta `include`.

#### A Propriedade `$relationships`

Você pode definir os relacionamentos incluíveis do seu recurso por meio da propriedade `$relationships` no seu recurso:

```php
public $relationships = [
    'author',
    'comments',
];
```

Ao listar um nome de relacionamento como valor, o Laravel resolverá o relacionamento correspondente do Eloquent e descobrirá automaticamente a classe de recurso apropriada. Se você precisar especificar a classe de recurso explicitamente, você pode definir o relacionamento como um par chave / classe:

```php
use App\Http\Resources\UserResource;

public $relationships = [
    'author' => UserResource::class,
    'comments',
];
```

Alternativamente, você pode sobrescrever o método `toRelationships` no recurso:

```php
/**
 * Get the resource's relationships.
 */
public function toRelationships(Request $request): array
{
    return [
        'author' => UserResource::class,
        'comments' => fn () => CommentResource::collection(
            $request->user()->is($this->resource)
                ? $this->comments
                : $this->comments->where('is_public', true),
        ),
    ];
}
```

Usar closures oferece mais controle sobre o payload do relacionamento, resolvendo o relacionamento apenas quando o cliente o solicitar.

#### Incluindo Relacionamentos

Os clientes podem solicitar recursos relacionados usando o parâmetro de consulta `include`:

```
GET /api/posts/1?include=author,comments
```

Isso produz uma resposta com objetos identificadores de recurso na chave `relationships` e objetos de recurso completos no array `included` de nível superior:

```json
{
    "data": {
        "id": "1",
        "type": "posts",
        "attributes": {
            "title": "Hello World"
        },
        "relationships": {
            "author": {
                "data": {
                    "id": "1",
                    "type": "users"
                }
            },
            "comments": {
                "data": [
                    {
                        "id": "1",
                        "type": "comments"
                    }
                ]
            }
        }
    },
    "included": [
        {
            "id": "1",
            "type": "users",
            "attributes": {
                "name": "Taylor Otwell"
            }
        },
        {
            "id": "1",
            "type": "comments",
            "attributes": {
                "body": "Great post!"
            }
        }
    ]
}
```

Relacionamentos aninhados podem ser incluídos usando a notação de ponto:

```
GET /api/posts/1?include=comments.author
```

<a name="jsonapi-relationship-depth"></a>
#### Profundidade de Relacionamentos

Por padrão, os includes de relacionamentos aninhados são limitados a uma profundidade máxima. Você pode personalizar esse limite usando o método `maxRelationshipDepth`, normalmente em um dos service providers da sua aplicação:

```php
use Illuminate\Http\Resources\JsonApi\JsonApiResource;

JsonApiResource::maxRelationshipDepth(3);
```

<a name="jsonapi-resource-type-and-id"></a>
### Tipo e ID do Recurso

Por padrão, o `type` do recurso é derivado do nome da classe do recurso. Por exemplo, `PostResource` produz o tipo `posts` e `BlogPostResource` produz `blog_posts`. O `id` do recurso é resolvido a partir da chave primária do model.

Se você precisar personalizar esses valores, você pode sobrescrever os métodos `toType` e `toId` no seu recurso:

```php
/**
 * Get the resource's type.
 */
public function toType(Request $request): string
{
    return 'articles';
}

/**
 * Get the resource's ID.
 */
public function toId(Request $request): string
{
    return (string) $this->uuid;
}
```

Isso é particularmente útil quando o tipo de um recurso deve ser diferente do nome da sua classe, como quando um `AuthorResource` encapsula um model `User` e deve gerar o tipo `authors`.

<a name="jsonapi-sparse-fieldsets-and-includes"></a>
### Fieldsets Esparsos e Includes

Os recursos JSON:API suportam [fieldsets esparsos](https://jsonapi.org/format/#fetching-sparse-fieldsets), permitindo que os clientes solicitem apenas atributos específicos para cada tipo de recurso usando o parâmetro de consulta `fields`:

```
GET /api/posts?fields[posts]=title,created_at&fields[users]=name
```

Isso incluirá apenas os atributos `title` e `created_at` para recursos `posts`, e o atributo `name` para recursos `users`.

<a name="jsonapi-ignoring-query-string"></a>
#### Ignorando a Query String

Se você quiser desabilitar a filtragem de fieldsets esparsos para uma determinada resposta de recurso, você pode chamar o método `ignoreFieldsAndIncludesInQueryString`:

```php
return $post->toResource()
    ->ignoreFieldsAndIncludesInQueryString();
```

<a name="jsonapi-including-previously-loaded-relationships"></a>
#### Incluindo Relacionamentos Carregados Anteriormente

Por padrão, os relacionamentos só são incluídos na resposta quando solicitados por meio do parâmetro de consulta `include`. Se você quiser incluir todos os relacionamentos previamente carregados com carregamento antecipado, independentemente da query string, você pode chamar o método `includePreviouslyLoadedRelationships`:

```php
return $post->load('author', 'comments')
    ->toResource()
    ->includePreviouslyLoadedRelationships();
```

<a name="jsonapi-links-and-meta"></a>
### Links e Metadados

Você pode adicionar links e informações de metadados aos seus objetos de recurso JSON:API sobrescrevendo os métodos `toLinks` e `toMeta` no recurso:

```php
/**
 * Get the resource's links.
 */
public function toLinks(Request $request): array
{
    return [
        'self' => route('api.posts.show', $this->resource),
    ];
}

/**
 * Get the resource's meta information.
 */
public function toMeta(Request $request): array
{
    return [
        'readable_created_at' => $this->created_at->diffForHumans(),
    ];
}
```

Isso adicionará as chaves `links` e `meta` ao objeto de recurso na resposta:

```json
{
    "data": {
        "id": "1",
        "type": "posts",
        "attributes": {
            "title": "Hello World"
        },
        "links": {
            "self": "https://example.com/api/posts/1"
        },
        "meta": {
            "readable_created_at": "2 hours ago"
        }
    }
}
```

<a name="resource-responses"></a>
## Respostas de Recursos

Como você já leu, os recursos podem ser retornados diretamente a partir de rotas e controladores:

```php
use App\Models\User;

Route::get('/user/{id}', function (string $id) {
    return User::findOrFail($id)->toResource();
});
```

No entanto, às vezes você pode precisar personalizar a resposta HTTP de saída antes que ela seja enviada ao cliente. Há duas maneiras de fazer isso. Primeiro, você pode encadear o método `response` ao recurso. Esse método retornará uma instância de `Illuminate\Http\JsonResponse`, oferecendo controle total sobre os cabeçalhos da resposta:

```php
use App\Http\Resources\UserResource;
use App\Models\User;

Route::get('/user', function () {
    return User::find(1)
        ->toResource()
        ->response()
        ->header('X-Value', 'True');
});
```

Alternativamente, você pode definir um método `withResponse` dentro do próprio recurso. Esse método será chamado quando o recurso for retornado como o recurso mais externo em uma resposta:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class UserResource extends JsonResource
{
    /**
     * Transform the resource into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
        ];
    }

    /**
     * Customize the outgoing response for the resource.
     */
    public function withResponse(Request $request, JsonResponse $response): void
    {
        $response->header('X-Value', 'True');
    }
}
```
