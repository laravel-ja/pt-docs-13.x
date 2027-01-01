# Container de Serviços

- [Introdução](#introduction)
    - [Resolução sem Configuração](#zero-configuration-resolution)
    - [Quando Utilizar o Container](#when-to-use-the-container)
- [Binding](#binding)
    - [Conceitos Básicos de Binding](#binding-basics)
    - [Binding de Interfaces para Implementações](#binding-interfaces-to-implementations)
    - [Binding Contextual](#contextual-binding)
    - [Atributos Contextuais](#contextual-attributes)
    - [Binding de Primitivos](#binding-primitives)
    - [Binding de Variádicos Tipados](#binding-typed-variadics)
    - [Marcação com Tags](#tagging)
    - [Estendendo Bindings](#extending-bindings)
- [Resolução](#resolving)
    - [O Método make](#the-make-method)
    - [Injeção Automática](#automatic-injection)
- [Invocação e Injeção de Métodos](#method-invocation-and-injection)
- [Eventos do Container](#container-events)
    - [Rebinding](#rebinding)
- [PSR-11](#psr-11)

<a name="introduction"></a>
## Introdução

O service container do Laravel é uma ferramenta poderosa para gerenciar dependências de classes e realizar injeção de dependências. Injeção de dependências é uma expressão sofisticada que, essencialmente, significa isto: as dependências de uma classe são "injetadas" na classe por meio do construtor ou, em alguns casos, de métodos "setter".

Vamos ver um exemplo simples:

```php
<?php

namespace App\Http\Controllers;

use App\Services\AppleMusic;
use Illuminate\View\View;

class PodcastController extends Controller
{
    /**
     * Crie uma nova instância de controlador
     */
    public function __construct(
        protected AppleMusic $apple,
    ) {}

    /**
     * Mostre informações sobre o podcast fornecido
     */
    public function show(string $id): View
    {
        return view('podcasts.show', [
            'podcast' => $this->apple->findPodcast($id)
        ]);
    }
}
```

Neste exemplo, o `PodcastController` precisa obter podcasts de uma fonte de dados como o Apple Music. Por isso, vamos **injetar** um serviço capaz de obter podcasts. Como o serviço é injetado, podemos facilmente "mockar", ou criar uma implementação fictícia do serviço `AppleMusic`, ao testar nossa aplicação.

Um entendimento profundo do service container do Laravel é essencial para construir uma aplicação grande e poderosa, bem como para contribuir com o próprio núcleo do Laravel.

<a name="zero-configuration-resolution"></a>
### Resolução sem Configuração

Se uma classe não tiver dependências ou depender apenas de outras classes concretas (não de interfaces), o container não precisa ser instruído sobre como resolver essa classe. Por exemplo, você pode colocar o código a seguir no seu arquivo `routes/web.php`:

```php
<?php

class Service
{
    // ...
}

Route::get('/', function (Service $service) {
    dd($service::class);
});
```

Neste exemplo, acessar a rota `/` da sua aplicação resolverá automaticamente a classe `Service` e a injetará no manipulador da sua rota. Isso muda tudo. Significa que você pode desenvolver sua aplicação e aproveitar a injeção de dependências sem se preocupar com arquivos de configuração inchados.

Felizmente, muitas das classes que você escreverá ao construir uma aplicação Laravel recebem suas dependências automaticamente pelo container, incluindo [controladores](/docs/{{version}}/controllers), [listeners de eventos](/docs/{{version}}/events), [middleware](/docs/{{version}}/middleware) e muito mais. Além disso, você pode declarar dependências com type-hint no método `handle` de [jobs enfileirados](/docs/{{version}}/queues). Depois de experimentar o poder da injeção de dependências automática e sem configuração, parece impossível desenvolver sem ela.

<a name="when-to-use-the-container"></a>
### Quando Utilizar o Container

Graças à resolução sem configuração, você frequentemente declarará dependências com type-hint em rotas, controladores, listeners de eventos e em outros lugares sem nunca interagir manualmente com o container. Por exemplo, você pode declarar o objeto `Illuminate\Http\Request` com type-hint na definição da sua rota para acessar facilmente a requisição atual. Mesmo que nunca precisemos interagir com o container para escrever esse código, ele está gerenciando a injeção dessas dependências nos bastidores:

```php
use Illuminate\Http\Request;

Route::get('/', function (Request $request) {
    // ...
});
```

Em muitos casos, graças à injeção de dependências automática e às [facades](/docs/{{version}}/facades), você pode construir aplicações Laravel sem **nunca** vincular ou resolver manualmente nada a partir do container. **Então, quando você interagiria manualmente com o container?** Vamos examinar duas situações.

Primeiro, se você escrever uma classe que implementa uma interface e quiser declarar essa interface com type-hint em uma rota ou no construtor de uma classe, você deve [informar ao container como resolver essa interface](#binding-interfaces-to-implementations). Segundo, se você estiver [criando um pacote do Laravel](/docs/{{version}}/packages) que pretende compartilhar com outros desenvolvedores Laravel, talvez precise vincular os serviços do seu pacote ao container.

<a name="binding"></a>
## Binding

<a name="binding-basics"></a>
### Conceitos Básicos de Binding

<a name="simple-bindings"></a>
#### Bindings Simples

Quase todos os seus bindings do service container serão registrados dentro de [service providers](/docs/{{version}}/providers), então a maioria destes exemplos demonstrará o uso do container nesse contexto.

Dentro de um service provider, você sempre tem acesso ao container por meio da propriedade `$this->app`. Podemos registrar um binding usando o método `bind`, passando o nome da classe ou interface que desejamos registrar junto com um closure que retorna uma instância da classe:

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

Note que recebemos o próprio container como argumento do resolver. Podemos então usar o container para resolver as subdependências do objeto que estamos construindo.

Como mencionado, você normalmente interagirá com o container dentro de service providers; no entanto, se desejar interagir com o container fora de um service provider, poderá fazê-lo por meio da [facade](/docs/{{version}}/facades) `App`:

```php
use App\Services\Transistor;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\App;

App::bind(Transistor::class, function (Application $app) {
    // ...
});
```

Você pode usar o método `bindIf` para registrar um binding do container apenas se um binding ainda não tiver sido registrado para o tipo informado:

```php
$this->app->bindIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

Por conveniência, você pode omitir o nome da classe ou interface que deseja registrar como argumento separado e, em vez disso, permitir que o Laravel infira o tipo a partir do tipo de retorno do closure fornecido ao método `bind`:

```php
App::bind(function (Application $app): Transistor {
    return new Transistor($app->make(PodcastParser::class));
});
```

> [!NOTE]
> Não há necessidade de vincular classes ao container se elas não dependerem de nenhuma interface. O container não precisa ser instruído sobre como construir esses objetos, pois ele pode resolver esses objetos automaticamente usando reflexão.

<a name="binding-a-singleton"></a>
#### Binding de um Singleton

O método `singleton` vincula uma classe ou interface ao container que deve ser resolvida apenas uma vez. Depois que um binding singleton é resolvido, a mesma instância de objeto será retornada nas chamadas subsequentes ao container:

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->singleton(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

Você pode usar o método `singletonIf` para registrar um binding singleton do container apenas se um binding ainda não tiver sido registrado para o tipo informado:

```php
$this->app->singletonIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

<a name="singleton-attribute"></a>
#### Atributo Singleton

Como alternativa, você pode marcar uma interface ou classe com o atributo `#[Singleton]` para indicar ao container que ela deve ser resolvida uma vez:

```php
<?php

namespace App\Services;

use Illuminate\Container\Attributes\Singleton;

#[Singleton]
class Transistor
{
    // ...
}
```

<a name="binding-scoped"></a>
#### Binding de Singletons com Escopo (Scoped)

O método `scoped` vincula uma classe ou interface ao container que deve ser resolvida apenas uma vez dentro de determinado ciclo de vida de requisição / job do Laravel. Embora esse método seja semelhante ao método `singleton`, as instâncias registradas com o método `scoped` serão descartadas sempre que a aplicação Laravel iniciar um novo "ciclo de vida", como quando um worker do [Laravel Octane](/docs/{{version}}/octane) processa uma nova requisição ou quando um [queue worker](/docs/{{version}}/queues) do Laravel processa um novo job:

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->scoped(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

Você pode usar o método `scopedIf` para registrar um binding com escopo do container apenas se um binding ainda não tiver sido registrado para o tipo informado:

```php
$this->app->scopedIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

<a name="scoped-attribute"></a>
#### Atributo Scoped

Como alternativa, você pode marcar uma interface ou classe com o atributo `#[Scoped]` para indicar ao container que ela deve ser resolvida uma vez dentro de determinado ciclo de vida de requisição / job do Laravel:

```php
<?php

namespace App\Services;

use Illuminate\Container\Attributes\Scoped;

#[Scoped]
class Transistor
{
    // ...
}
```

<a name="binding-instances"></a>
#### Binding de Instâncias

Você também pode vincular uma instância de objeto existente ao container usando o método `instance`. A instância informada sempre será retornada nas chamadas subsequentes ao container:

```php
use App\Services\Transistor;
use App\Services\PodcastParser;

$service = new Transistor(new PodcastParser);

$this->app->instance(Transistor::class, $service);
```

<a name="binding-interfaces-to-implementations"></a>
### Binding de Interfaces para Implementações

Um recurso muito poderoso do service container é sua capacidade de vincular uma interface a uma implementação específica. Por exemplo, vamos supor que tenhamos uma interface `EventPusher` e uma implementação `RedisEventPusher`. Depois de codificar nossa implementação `RedisEventPusher` dessa interface, podemos registrá-la no service container assim:

```php
use App\Contracts\EventPusher;
use App\Services\RedisEventPusher;

$this->app->bind(EventPusher::class, RedisEventPusher::class);
```

Esta instrução informa ao container que ele deve injetar o `RedisEventPusher` quando uma classe precisar de uma implementação de `EventPusher`. Agora podemos declarar a interface `EventPusher` com type-hint no construtor de uma classe resolvida pelo container. Lembre-se: controladores, listeners de eventos, middleware e vários outros tipos de classes nas aplicações Laravel são sempre resolvidos usando o container:

```php
use App\Contracts\EventPusher;

/**
 * Create a new class instance.
 */
public function __construct(
    protected EventPusher $pusher,
) {}
```

<a name="bind-attribute"></a>
#### Atributo Bind

O Laravel também oferece um atributo `Bind` por conveniência adicional. Você pode aplicar esse atributo a qualquer interface para informar ao Laravel qual implementação deve ser injetada automaticamente sempre que essa interface for solicitada. Ao usar o atributo `Bind`, não é necessário nenhum registro adicional de serviços nos service providers da sua aplicação.

Além disso, vários atributos `Bind` podem ser colocados em uma interface para configurar uma implementação diferente que deve ser injetada para um conjunto específico de ambientes:

```php
<?php

namespace App\Contracts;

use App\Services\FakeEventPusher;
use App\Services\RedisEventPusher;
use Illuminate\Container\Attributes\Bind;

#[Bind(RedisEventPusher::class)]
#[Bind(FakeEventPusher::class, environments: ['local', 'testing'])]
interface EventPusher
{
    // ...
}
```

Além disso, os atributos [Singleton](#singleton-attribute) e [Scoped](#scoped-attribute) podem ser aplicados para indicar se os bindings do container devem ser resolvidos uma vez ou uma vez por ciclo de vida de requisição / job:

```php
use App\Services\RedisEventPusher;
use Illuminate\Container\Attributes\Bind;
use Illuminate\Container\Attributes\Singleton;

#[Bind(RedisEventPusher::class)]
#[Singleton]
interface EventPusher
{
    // ...
}
```

Para bindings que dependem de uma condição arbitrária, você pode usar o atributo `BindWhen`. O closure pode receber o container e deve retornar `true` quando o binding deve ser aplicado. Os atributos `Bind` e `BindWhen` são avaliados na ordem em que são declarados:

```php
use App\Services\BetaEventPusher;
use Illuminate\Container\Attributes\BindWhen;
use Laravel\Pennant\Feature;

#[BindWhen(BetaEventPusher::class, static fn () => Feature::active('beta-events'))]
interface EventPusher
{
    // ...
}
```

> [!NOTE]
> O atributo `BindWhen` requer PHP 8.5 ou superior.

<a name="contextual-binding"></a>
### Binding Contextual

Às vezes, você pode ter duas classes que utilizam a mesma interface, mas desejar injetar implementações diferentes em cada classe. Por exemplo, dois controladores podem depender de implementações diferentes do [contrato](/docs/{{version}}/contracts) `Illuminate\Contracts\Filesystem\Filesystem`. O Laravel oferece uma interface simples e fluente para definir esse comportamento:

```php
use App\Http\Controllers\PhotoController;
use App\Http\Controllers\UploadController;
use App\Http\Controllers\VideoController;
use Illuminate\Contracts\Filesystem\Filesystem;
use Illuminate\Support\Facades\Storage;

$this->app->when(PhotoController::class)
    ->needs(Filesystem::class)
    ->give(function () {
        return Storage::disk('local');
    });

$this->app->when([VideoController::class, UploadController::class])
    ->needs(Filesystem::class)
    ->give(function () {
        return Storage::disk('s3');
    });
```

<a name="contextual-attributes"></a>
### Atributos Contextuais

Como o binding contextual é frequentemente usado para injetar implementações de drivers ou valores de configuração, o Laravel oferece diversos atributos de binding contextual que permitem injetar esses tipos de valores sem definir manualmente os bindings contextuais nos seus service providers.

Por exemplo, o atributo `Storage` pode ser usado para injetar um [disco de armazenamento](/docs/{{version}}/filesystem) específico:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Container\Attributes\Storage;
use Illuminate\Contracts\Filesystem\Filesystem;

class PhotoController extends Controller
{
    public function __construct(
        #[Storage('local')] protected Filesystem $filesystem
    ) {
        // ...
    }
}
```

Além do atributo `Storage`, o Laravel oferece os atributos `Auth`, `Cache`, `Config`, `Context`, `DB`, `Give`, `Log`, `RequestAttribute`, `RouteParameter` e [Tag](#tagging):

```php
<?php

namespace App\Http\Controllers;

use App\Contracts\UserRepository;
use App\Models\Organization;
use App\Models\Photo;
use App\Repositories\DatabaseRepository;
use Illuminate\Container\Attributes\Auth;
use Illuminate\Container\Attributes\Cache;
use Illuminate\Container\Attributes\Config;
use Illuminate\Container\Attributes\Context;
use Illuminate\Container\Attributes\DB;
use Illuminate\Container\Attributes\Give;
use Illuminate\Container\Attributes\Log;
use Illuminate\Container\Attributes\RequestAttribute;
use Illuminate\Container\Attributes\RouteParameter;
use Illuminate\Container\Attributes\Tag;
use Illuminate\Contracts\Auth\Guard;
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Database\Connection;
use Psr\Log\LoggerInterface;

class PhotoController extends Controller
{
    public function __construct(
        #[Auth('web')] protected Guard $auth,
        #[Cache('redis')] protected Repository $cache,
        #[Config('app.timezone')] protected string $timezone,
        #[Context('uuid')] protected string $uuid,
        #[Context('ulid', hidden: true)] protected string $ulid,
        #[DB('mysql')] protected Connection $connection,
        #[Give(DatabaseRepository::class)] protected UserRepository $users,
        #[Log('daily')] protected LoggerInterface $log,
        #[RequestAttribute('organization')] protected Organization $organization,
        #[RouteParameter] protected Photo $photo,
        #[Tag('reports')] protected iterable $reports,
    ) {
        // ...
    }
}
```

O atributo `RouteParameter` resolverá o parâmetro de rota correspondente ao nome da variável. Se necessário, você pode especificar o nome do parâmetro de rota explicitamente: `#[RouteParameter('photo')]`.

O atributo `RequestAttribute` resolverá o valor armazenado sob a chave informada no [attribute bag](https://symfony.com/doc/current/components/http_foundation.html#accessing-request-data) da requisição atual: `#[RequestAttribute('organization')]`.

Além disso, o Laravel oferece um atributo `CurrentUser` para injetar o usuário atualmente autenticado em determinada rota ou classe:

```php
use App\Models\User;
use Illuminate\Container\Attributes\CurrentUser;

Route::get('/user', function (#[CurrentUser] User $user) {
    return $user;
})->middleware('auth');
```

<a name="defining-custom-attributes"></a>
#### Definindo Atributos Personalizados

Você pode criar seus próprios atributos contextuais implementando o contrato `Illuminate\Contracts\Container\ContextualAttribute`. O container chamará o método `resolve` do seu atributo, que deve resolver o valor a ser injetado na classe que utiliza o atributo. No exemplo abaixo, vamos reimplementar o atributo `Config` interno do Laravel:

```php
<?php

namespace App\Attributes;

use Attribute;
use Illuminate\Contracts\Container\Container;
use Illuminate\Contracts\Container\ContextualAttribute;
use ReflectionParameter;

#[Attribute(Attribute::TARGET_PARAMETER)]
class Config implements ContextualAttribute
{
    /**
     * Crie uma nova instância de atributo
     */
    public function __construct(public string $key, public mixed $default = null)
    {
    }

    /**
     * Resolva o valor de configuração
     *
     * @param  self  $attribute
     * @param  \Illuminate\Contracts\Container\Container  $container
     * @param  \ReflectionParameter  $parameter
     * @return mixed
     */
    public static function resolve(self $attribute, Container $container, ReflectionParameter $parameter)
    {
        return $container->make('config')->get($attribute->key, $attribute->default);
    }
}
```

<a name="binding-primitives"></a>
### Binding de Primitivos

Às vezes, você pode ter uma classe que recebe algumas classes injetadas, mas também precisa de um valor primitivo injetado, como um inteiro. Você pode usar facilmente o binding contextual para injetar qualquer valor de que sua classe possa precisar:

```php
use App\Http\Controllers\UserController;

$this->app->when(UserController::class)
    ->needs('$variableName')
    ->give($value);
```

Às vezes, uma classe pode depender de um array de instâncias [marcadas com tag](#tagging). Usando o método `giveTagged`, você pode facilmente injetar todos os bindings do container com essa tag:

```php
$this->app->when(ReportAggregator::class)
    ->needs('$reports')
    ->giveTagged('reports');
```

Se você precisar injetar um valor de um dos arquivos de configuração da sua aplicação, pode usar o método `giveConfig`:

```php
$this->app->when(ReportAggregator::class)
    ->needs('$timezone')
    ->giveConfig('app.timezone');
```

<a name="binding-typed-variadics"></a>
### Binding de Variádicos Tipados

Ocasionalmente, você pode ter uma classe que recebe um array de objetos tipados usando um argumento de construtor variádico:

```php
<?php

use App\Models\Filter;
use App\Services\Logger;

class Firewall
{
    /**
     * The filter instances.
     *
     * @var array
     */
    protected $filters;

    /**
     * Crie uma nova instância de classe
     */
    public function __construct(
        protected Logger $logger,
        Filter ...$filters,
    ) {
        $this->filters = $filters;
    }
}
```

Usando o binding contextual, você pode resolver essa dependência fornecendo ao método `give` um closure que retorna um array de instâncias `Filter` resolvidas:

```php
$this->app->when(Firewall::class)
    ->needs(Filter::class)
    ->give(function (Application $app) {
          return [
              $app->make(NullFilter::class),
              $app->make(ProfanityFilter::class),
              $app->make(TooLongFilter::class),
          ];
    });
```

Por conveniência, você também pode simplesmente fornecer um array de nomes de classes a serem resolvidos pelo container sempre que `Firewall` precisar de instâncias de `Filter`:

```php
$this->app->when(Firewall::class)
    ->needs(Filter::class)
    ->give([
        NullFilter::class,
        ProfanityFilter::class,
        TooLongFilter::class,
    ]);
```

<a name="variadic-tag-dependencies"></a>
#### Dependências Variádicas Marcadas com Tag

Às vezes, uma classe pode ter uma dependência variádica declarada com type-hint como determinada classe (`Report ...$reports`). Usando os métodos `needs` e `giveTagged`, você pode facilmente injetar todos os bindings do container com aquela [tag](#tagging) para a dependência informada:

```php
$this->app->when(ReportAggregator::class)
    ->needs(Report::class)
    ->giveTagged('reports');
```

<a name="tagging"></a>
### Marcação com Tags

Ocasionalmente, você pode precisar resolver todos os bindings de uma determinada "categoria". Por exemplo, talvez você esteja construindo um analisador de relatórios que recebe um array de várias implementações da interface `Report`. Depois de registrar as implementações de `Report`, você pode atribuir a elas uma tag usando o método `tag`:

```php
$this->app->bind(CpuReport::class, function () {
    // ...
});

$this->app->bind(MemoryReport::class, function () {
    // ...
});

$this->app->tag([CpuReport::class, MemoryReport::class], 'reports');
```

Depois que os serviços forem marcados, você pode resolvê-los facilmente por meio do método `tagged` do container:

```php
$this->app->bind(ReportAnalyzer::class, function (Application $app) {
    return new ReportAnalyzer($app->tagged('reports'));
});
```

<a name="extending-bindings"></a>
### Estendendo Bindings

O método `extend` permite modificar serviços resolvidos. Por exemplo, quando um serviço é resolvido, você pode executar código adicional para decorar ou configurar o serviço. O método `extend` aceita dois argumentos: a classe do serviço que você está estendendo e um closure que deve retornar o serviço modificado. O closure recebe o serviço sendo resolvido e a instância do container:

```php
$this->app->extend(Service::class, function (Service $service, Application $app) {
    return new DecoratedService($service);
});
```

<a name="resolving"></a>
## Resolução

<a name="the-make-method"></a>
### O Método `make`

Você pode usar o método `make` para resolver uma instância de classe a partir do container. O método `make` aceita o nome da classe ou interface que você deseja resolver:

```php
use App\Services\Transistor;

$transistor = $this->app->make(Transistor::class);
```

Se algumas das dependências da sua classe não puderem ser resolvidas pelo container, você pode injetá-las passando-as como um array associativo para o método `makeWith`. Por exemplo, podemos passar manualmente o argumento de construtor `$id` exigido pelo serviço `Transistor`:

```php
use App\Services\Transistor;

$transistor = $this->app->makeWith(Transistor::class, ['id' => 1]);
```

O método `bound` pode ser usado para determinar se uma classe ou interface foi vinculada explicitamente no container:

```php
if ($this->app->bound(Transistor::class)) {
    // ...
}
```

Se você estiver fora de um service provider em um ponto do seu código que não tenha acesso à variável `$app`, poderá usar a [facade](/docs/{{version}}/facades) `App` ou a [função auxiliar](/docs/{{version}}/helpers#method-app) `app` para resolver uma instância de classe a partir do container:

```php
use App\Services\Transistor;
use Illuminate\Support\Facades\App;

$transistor = App::make(Transistor::class);

$transistor = app(Transistor::class);
```

Se você quiser que a própria instância do container do Laravel seja injetada em uma classe resolvida pelo container, pode declarar a classe `Illuminate\Container\Container` com type-hint no construtor da sua classe:

```php
use Illuminate\Container\Container;

/**
 * Create a new class instance.
 */
public function __construct(
    protected Container $container,
) {}
```

<a name="automatic-injection"></a>
### Injeção Automática

Como alternativa, e o mais importante, você pode declarar a dependência com type-hint no construtor de uma classe resolvida pelo container, incluindo [controladores](/docs/{{version}}/controllers), [listeners de eventos](/docs/{{version}}/events), [middleware](/docs/{{version}}/middleware) e muito mais. Além disso, você pode declarar dependências com type-hint no método `handle` de [jobs enfileirados](/docs/{{version}}/queues). Na prática, é assim que a maioria dos seus objetos deve ser resolvida pelo container.

Por exemplo, você pode declarar um serviço definido pela sua aplicação com type-hint no construtor de um controlador. O serviço será resolvido e injetado automaticamente na classe:

```php
<?php

namespace App\Http\Controllers;

use App\Services\AppleMusic;

class PodcastController extends Controller
{
    /**
     * Crie uma nova instância de controlador
     */
    public function __construct(
        protected AppleMusic $apple,
    ) {}

    /**
     * Mostre informações sobre o podcast fornecido
     */
    public function show(string $id): Podcast
    {
        return $this->apple->findPodcast($id);
    }
}
```

<a name="method-invocation-and-injection"></a>
## Invocação e Injeção de Métodos

Às vezes, você pode querer invocar um método em uma instância de objeto permitindo que o container injete automaticamente as dependências desse método. Por exemplo, dada a classe a seguir:

```php
<?php

namespace App;

use App\Services\AppleMusic;

class PodcastStats
{
    /**
     * Gere um novo relatório de estatísticas do podcast
     */
    public function generate(AppleMusic $apple): array
    {
        return [
            // ...
        ];
    }
}
```

Você pode invocar o método `generate` por meio do container assim:

```php
use App\PodcastStats;
use Illuminate\Support\Facades\App;

$stats = App::call([new PodcastStats, 'generate']);
```

O método `call` aceita qualquer callable do PHP. O método `call` do container pode até ser usado para invocar um closure injetando automaticamente suas dependências:

```php
use App\Services\AppleMusic;
use Illuminate\Support\Facades\App;

$result = App::call(function (AppleMusic $apple) {
    // ...
});
```

<a name="container-events"></a>
## Eventos do Container

O service container despacha um evento cada vez que resolve um objeto. Você pode escutar esse evento usando o método `resolving`:

```php
use App\Services\Transistor;
use Illuminate\Contracts\Foundation\Application;

$this->app->resolving(Transistor::class, function (Transistor $transistor, Application $app) {
    // Called when container resolves objects of type "Transistor"...
});

$this->app->resolving(function (mixed $object, Application $app) {
    // Called when container resolves object of any type...
});
```

Como você pode ver, o objeto sendo resolvido será passado para o callback, permitindo que você defina quaisquer propriedades adicionais no objeto antes de ele ser entregue ao seu consumidor.

<a name="rebinding"></a>
### Rebinding

O método `rebinding` permite escutar quando um serviço é vinculado novamente ao container, ou seja, quando é registrado novamente ou substituído após seu binding inicial. Isso pode ser útil quando você precisa atualizar dependências ou modificar o comportamento cada vez que um binding específico é atualizado:

```php
use App\Contracts\PodcastPublisher;
use App\Services\SpotifyPublisher;
use App\Services\TransistorPublisher;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(PodcastPublisher::class, SpotifyPublisher::class);

$this->app->rebinding(
    PodcastPublisher::class,
    function (Application $app, PodcastPublisher $newInstance) {
        //
    },
);

// New binding will trigger rebinding closure...
$this->app->bind(PodcastPublisher::class, TransistorPublisher::class);
```

<a name="psr-11"></a>
## PSR-11

O service container do Laravel implementa a interface [PSR-11](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-11-container.md). Portanto, você pode declarar a interface de container PSR-11 com type-hint para obter uma instância do container do Laravel:

```php
use App\Services\Transistor;
use Psr\Container\ContainerInterface;

Route::get('/', function (ContainerInterface $container) {
    $service = $container->get(Transistor::class);

    // ...
});
```

Uma exceção é lançada se o identificador informado não puder ser resolvido. A exceção será uma instância de `Psr\Container\NotFoundExceptionInterface` se o identificador nunca tiver sido vinculado. Se o identificador tiver sido vinculado mas não pôde ser resolvido, uma instância de `Psr\Container\ContainerExceptionInterface` será lançada.
