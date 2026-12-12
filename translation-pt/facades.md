# Facades

- [Introdução](#introduction)
- [Quando Utilizar Facades](#when-to-use-facades)
    - [Facades vs. Injeção de Dependências](#facades-vs-dependency-injection)
    - [Facades vs. Funções Auxiliares](#facades-vs-helper-functions)
- [Como as Facades Funcionam](#how-facades-work)
- [Facades em Tempo Real](#real-time-facades)
- [Referência de Classes de Facades](#facade-class-reference)

<a name="introduction"></a>
## Introdução

Em toda a documentação do Laravel, você verá exemplos de código que interagem com os recursos do Laravel por meio de "facades". As facades fornecem uma interface "estática" para classes disponíveis no [service container](/docs/{{version}}/container) da aplicação. O Laravel inclui muitas facades que fornecem acesso a quase todos os recursos do Laravel.

As facades do Laravel servem como "proxies estáticos" para classes subjacentes no service container, oferecendo o benefício de uma sintaxe concisa e expressiva, mantendo uma testabilidade e flexibilidade maiores do que os métodos estáticos tradicionais. Não há problema se você não entender totalmente como as facades funcionam — apenas siga o fluxo e continue aprendendo sobre o Laravel.

Todas as facades do Laravel são definidas no namespace `Illuminate\Support\Facades`. Portanto, podemos acessar facilmente uma facade assim:

```php
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Route;

Route::get('/cache', function () {
    return Cache::get('key');
});
```

Em toda a documentação do Laravel, muitos dos exemplos usarão facades para demonstrar vários recursos do framework.

<a name="helper-functions"></a>
#### Funções Auxiliares

Complementando as facades, o Laravel oferece uma variedade de "funções auxiliares" globais que facilitam ainda mais a interação com recursos comuns do Laravel. Algumas das funções auxiliares comuns com as quais você pode interagir são `view`, `response`, `url`, `config` e outras. Cada função auxiliar oferecida pelo Laravel é documentada junto ao recurso correspondente; no entanto, uma lista completa está disponível na [documentação dedicada de funções auxiliares](/docs/{{version}}/helpers).

Por exemplo, em vez de usar a facade `Illuminate\Support\Facades\Response` para gerar uma resposta JSON, podemos simplesmente usar a função `response`. Como as funções auxiliares estão disponíveis globalmente, você não precisa importar nenhuma classe para usá-las:

```php
use Illuminate\Support\Facades\Response;

Route::get('/users', function () {
    return Response::json([
        // ...
    ]);
});

Route::get('/users', function () {
    return response()->json([
        // ...
    ]);
});
```

<a name="when-to-use-facades"></a>
## Quando Utilizar Facades

As facades têm muitos benefícios. Elas oferecem uma sintaxe concisa e memorável que permite usar os recursos do Laravel sem precisar memorizar nomes longos de classes que precisam ser injetadas ou configuradas manualmente. Além disso, devido ao seu uso peculiar de métodos dinâmicos do PHP, são fáceis de testar.

Entretanto, é preciso ter algum cuidado ao usar facades. O principal perigo das facades é o "scope creep" das classes. Como as facades são tão fáceis de usar e não exigem injeção, pode ser fácil deixar suas classes crescerem continuamente e usarem muitas facades em uma única classe. Com a injeção de dependências, esse potencial é mitigado pelo feedback visual que um construtor grande oferece, indicando que sua classe está ficando grande demais. Portanto, ao usar facades, preste atenção especial ao tamanho da sua classe para que seu escopo de responsabilidade permaneça restrito. Se sua classe ficar grande demais, considere dividi-la em várias classes menores.

<a name="facades-vs-dependency-injection"></a>
### Facades vs. Injeção de Dependências

Um dos principais benefícios da injeção de dependências é a capacidade de trocar implementações da classe injetada. Isso é útil durante os testes, pois você pode injetar um mock ou stub e afirmar que vários métodos foram chamados no stub.

Normalmente, não seria possível criar mock ou stub de um método verdadeiramente estático de uma classe. Entretanto, como as facades usam métodos dinâmicos para delegar chamadas de métodos a objetos resolvidos do service container, na verdade podemos testar facades assim como testaríamos uma instância de classe injetada. Por exemplo, dada a seguinte rota:

```php
use Illuminate\Support\Facades\Cache;

Route::get('/cache', function () {
    return Cache::get('key');
});
```

Usando os métodos de teste de facades do Laravel, podemos escrever o seguinte teste para verificar que o método `Cache::get` foi chamado com o argumento que esperávamos:

```php tab=Pest
use Illuminate\Support\Facades\Cache;

test('basic example', function () {
    Cache::shouldReceive('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/cache');

    $response->assertSee('value');
});
```

```php tab=PHPUnit
use Illuminate\Support\Facades\Cache;

/**
 * A basic functional test example.
 */
public function test_basic_example(): void
{
    Cache::shouldReceive('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/cache');

    $response->assertSee('value');
}
```

<a name="facades-vs-helper-functions"></a>
### Facades vs. Funções Auxiliares

Além das facades, o Laravel inclui uma variedade de funções "auxiliares" que podem executar tarefas comuns, como gerar views, disparar eventos, despachar jobs ou enviar respostas HTTP. Muitas dessas funções auxiliares executam a mesma função da facade correspondente. Por exemplo, esta chamada de facade e esta chamada de helper são equivalentes:

```php
return Illuminate\Support\Facades\View::make('profile');

return view('profile');
```

Não existe diferença prática alguma entre facades e funções auxiliares. Ao usar funções auxiliares, você ainda pode testá-las exatamente como testaria a facade correspondente. Por exemplo, dada a seguinte rota:

```php
Route::get('/cache', function () {
    return cache('key');
});
```

A função auxiliar `cache` chamará o método `get` na classe subjacente à facade `Cache`. Portanto, mesmo usando a função auxiliar, podemos escrever o seguinte teste para verificar que o método foi chamado com o argumento que esperávamos:

```php
use Illuminate\Support\Facades\Cache;

/**
 * A basic functional test example.
 */
public function test_basic_example(): void
{
    Cache::shouldReceive('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/cache');

    $response->assertSee('value');
}
```

<a name="how-facades-work"></a>
## Como as Facades Funcionam

Em uma aplicação Laravel, uma facade é uma classe que fornece acesso a um objeto do container. O mecanismo que faz isso funcionar está na classe `Facade`. As facades do Laravel, e qualquer facade personalizada que você criar, estenderão a classe base `Illuminate\Support\Facades\Facade`.

A classe base `Facade` usa o método mágico `__callStatic()` para delegar chamadas da sua facade a um objeto resolvido do container. No exemplo abaixo, uma chamada é feita ao sistema de cache do Laravel. Ao observar esse código, pode-se supor que o método estático `get` está sendo chamado na classe `Cache`:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Cache;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     */
    public function showProfile(string $id): View
    {
        $user = Cache::get('user:'.$id);

        return view('profile', ['user' => $user]);
    }
}
```

Observe que, perto do topo do arquivo, estamos "importando" a facade `Cache`. Essa facade serve como um proxy para acessar a implementação subjacente da interface `Illuminate\Contracts\Cache\Factory`. Quaisquer chamadas que fizermos usando a facade serão passadas à instância subjacente do serviço de cache do Laravel.

Se olharmos para a classe `Illuminate\Support\Facades\Cache`, você verá que não existe um método estático `get`:

```php
class Cache extends Facade
{
    /**
     * Get the registered name of the component.
     */
    protected static function getFacadeAccessor(): string
    {
        return 'cache';
    }
}
```

Em vez disso, a facade `Cache` estende a classe base `Facade` e define o método `getFacadeAccessor()`. A função desse método é retornar o nome de um binding do service container. Quando um usuário referencia qualquer método estático na facade `Cache`, o Laravel resolve o binding `cache` do [service container](/docs/{{version}}/container) e executa o método solicitado (neste caso, `get`) nesse objeto.

<a name="real-time-facades"></a>
## Facades em Tempo Real

Usando facades em tempo real, você pode tratar qualquer classe da sua aplicação como se fosse uma facade. Para ilustrar como isso pode ser usado, vamos primeiro examinar algum código que não usa facades em tempo real. Por exemplo, suponha que nosso modelo `Podcast` tenha um método `publish`. Entretanto, para publicar o podcast, precisamos injetar uma instância de `Publisher`:

```php
<?php

namespace App\Models;

use App\Contracts\Publisher;
use Illuminate\Database\Eloquent\Model;

class Podcast extends Model
{
    /**
     * Publish the podcast.
     */
    public function publish(Publisher $publisher): void
    {
        $this->update(['publishing' => now()]);

        $publisher->publish($this);
    }
}
```

Injetar uma implementação do publisher no método nos permite testar facilmente o método isoladamente, pois podemos criar um mock do publisher injetado. Entretanto, isso exige que sempre passemos uma instância do publisher cada vez que chamamos o método `publish`. Usando facades em tempo real, podemos manter a mesma testabilidade sem precisar passar explicitamente uma instância de `Publisher`. Para gerar uma facade em tempo real, prefixe o namespace da classe importada com `Facades`:

```php
<?php

namespace App\Models;

use App\Contracts\Publisher; // [tl! remove]
use Facades\App\Contracts\Publisher; // [tl! add]
use Illuminate\Database\Eloquent\Model;

class Podcast extends Model
{
    /**
     * Publish the podcast.
     */
    public function publish(Publisher $publisher): void // [tl! remove]
    public function publish(): void // [tl! add]
    {
        $this->update(['publishing' => now()]);

        $publisher->publish($this); // [tl! remove]
        Publisher::publish($this); // [tl! add]
    }
}
```

Quando a facade em tempo real é usada, a implementação do publisher será resolvida a partir do service container usando a parte do nome da interface ou da classe que aparece após o prefixo `Facades`. Ao testar, podemos usar os helpers de teste de facades integrados do Laravel para criar um mock dessa chamada de método:

```php tab=Pest
<?php

use App\Models\Podcast;
use Facades\App\Contracts\Publisher;
use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('podcast can be published', function () {
    $podcast = Podcast::factory()->create();

    Publisher::shouldReceive('publish')->once()->with($podcast);

    $podcast->publish();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Models\Podcast;
use Facades\App\Contracts\Publisher;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PodcastTest extends TestCase
{
    use RefreshDatabase;

    /**
     * A test example.
     */
    public function test_podcast_can_be_published(): void
    {
        $podcast = Podcast::factory()->create();

        Publisher::shouldReceive('publish')->once()->with($podcast);

        $podcast->publish();
    }
}
```

<a name="facade-class-reference"></a>
## Referência de Classes de Facades

Abaixo você encontrará cada facade e sua classe subjacente. Este é um recurso útil para investigar rapidamente a documentação da API de qualquer raiz de facade. A chave do [binding do service container](/docs/{{version}}/container) também é incluída quando aplicável.

<div class="overflow-auto">

| Facade | Classe | Binding do Service Container |
| --- | --- | --- |
| App | [Illuminate\Foundation\Application](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Application.html) | `app` |
| Artisan | [Illuminate\Contracts\Console\Kernel](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Console/Kernel.html) | &nbsp; |
| Auth (Instância) | [Illuminate\Contracts\Auth\Guard](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Auth/Guard.html) | `auth.driver` |
| Auth | [Illuminate\Auth\AuthManager](https://api.laravel.com/docs/{{version}}/Illuminate/Auth/AuthManager.html) | `auth` |
| Blade | [Illuminate\View\Compilers\BladeCompiler](https://api.laravel.com/docs/{{version}}/Illuminate/View/Compilers/BladeCompiler.html) | `blade.compiler` |
| Broadcast (Instância) | [Illuminate\Contracts\Broadcasting\Broadcaster](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Broadcasting/Broadcaster.html) | &nbsp; |
| Broadcast | [Illuminate\Contracts\Broadcasting\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Broadcasting/Factory.html) | &nbsp; |
| Bus | [Illuminate\Contracts\Bus\Dispatcher](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Bus/Dispatcher.html) | &nbsp; |
| Cache (Instância) | [Illuminate\Cache\Repository](https://api.laravel.com/docs/{{version}}/Illuminate/Cache/Repository.html) | `cache.store` |
| Cache | [Illuminate\Cache\CacheManager](https://api.laravel.com/docs/{{version}}/Illuminate/Cache/CacheManager.html) | `cache` |
| Cloud | [Illuminate\Foundation\Cloud\CloudManager](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Cloud/CloudManager.html) | &nbsp; |
| Config | [Illuminate\Config\Repository](https://api.laravel.com/docs/{{version}}/Illuminate/Config/Repository.html) | `config` |
| Context | [Illuminate\Log\Context\Repository](https://api.laravel.com/docs/{{version}}/Illuminate/Log/Context/Repository.html) | &nbsp; |
| Cookie | [Illuminate\Cookie\CookieJar](https://api.laravel.com/docs/{{version}}/Illuminate/Cookie/CookieJar.html) | `cookie` |
| Crypt | [Illuminate\Encryption\Encrypter](https://api.laravel.com/docs/{{version}}/Illuminate/Encryption/Encrypter.html) | `encrypter` |
| Date | [Illuminate\Support\DateFactory](https://api.laravel.com/docs/{{version}}/Illuminate/Support/DateFactory.html) | `date` |
| DB (Instância) | [Illuminate\Database\Connection](https://api.laravel.com/docs/{{version}}/Illuminate/Database/Connection.html) | `db.connection` |
| DB | [Illuminate\Database\DatabaseManager](https://api.laravel.com/docs/{{version}}/Illuminate/Database/DatabaseManager.html) | `db` |
| Event | [Illuminate\Events\Dispatcher](https://api.laravel.com/docs/{{version}}/Illuminate/Events/Dispatcher.html) | `events` |
| Exceptions (Instância) | [Illuminate\Contracts\Debug\ExceptionHandler](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Debug/ExceptionHandler.html) | &nbsp; |
| Exceptions | [Illuminate\Foundation\Exceptions\Handler](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Exceptions/Handler.html) | &nbsp; |
| File | [Illuminate\Filesystem\Filesystem](https://api.laravel.com/docs/{{version}}/Illuminate/Filesystem/Filesystem.html) | `files` |
| Gate | [Illuminate\Contracts\Auth\Access\Gate](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Auth/Access/Gate.html) | &nbsp; |
| Hash | [Illuminate\Contracts\Hashing\Hasher](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Hashing/Hasher.html) | `hash` |
| Http | [Illuminate\Http\Client\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Http/Client/Factory.html) | &nbsp; |
| Lang | [Illuminate\Translation\Translator](https://api.laravel.com/docs/{{version}}/Illuminate/Translation/Translator.html) | `translator` |
| Log | [Illuminate\Log\LogManager](https://api.laravel.com/docs/{{version}}/Illuminate/Log/LogManager.html) | `log` |
| Mail (Instância) | [Illuminate\Mail\Mailer](https://api.laravel.com/docs/{{version}}/Illuminate/Mail/Mailer.html) | `mailer` |
| Mail | [Illuminate\Mail\MailManager](https://api.laravel.com/docs/{{version}}/Illuminate/Mail/MailManager.html) | `mail.manager` |
| Notification | [Illuminate\Notifications\ChannelManager](https://api.laravel.com/docs/{{version}}/Illuminate/Notifications/ChannelManager.html) | &nbsp; |
| Password (Instância) | [Illuminate\Auth\Passwords\PasswordBroker](https://api.laravel.com/docs/{{version}}/Illuminate/Auth/Passwords/PasswordBroker.html) | `auth.password.broker` |
| Password | [Illuminate\Auth\Passwords\PasswordBrokerManager](https://api.laravel.com/docs/{{version}}/Illuminate/Auth/Passwords/PasswordBrokerManager.html) | `auth.password` |
| Pipeline (Instância) | [Illuminate\Pipeline\Pipeline](https://api.laravel.com/docs/{{version}}/Illuminate/Pipeline/Pipeline.html) | &nbsp; |
| Process | [Illuminate\Process\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Process/Factory.html) | &nbsp; |
| Queue (Classe Base) | [Illuminate\Queue\Queue](https://api.laravel.com/docs/{{version}}/Illuminate/Queue/Queue.html) | &nbsp; |
| Queue (Instância) | [Illuminate\Contracts\Queue\Queue](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Queue/Queue.html) | `queue.connection` |
| Queue | [Illuminate\Queue\QueueManager](https://api.laravel.com/docs/{{version}}/Illuminate/Queue/QueueManager.html) | `queue` |
| RateLimiter | [Illuminate\Cache\RateLimiter](https://api.laravel.com/docs/{{version}}/Illuminate/Cache/RateLimiter.html) | &nbsp; |
| Redirect | [Illuminate\Routing\Redirector](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Redirector.html) | `redirect` |
| Redis (Instância) | [Illuminate\Redis\Connections\Connection](https://api.laravel.com/docs/{{version}}/Illuminate/Redis/Connections/Connection.html) | `redis.connection` |
| Redis | [Illuminate\Redis\RedisManager](https://api.laravel.com/docs/{{version}}/Illuminate/Redis/RedisManager.html) | `redis` |
| Request | [Illuminate\Http\Request](https://api.laravel.com/docs/{{version}}/Illuminate/Http/Request.html) | `request` |
| Response (Instância) | [Illuminate\Http\Response](https://api.laravel.com/docs/{{version}}/Illuminate/Http/Response.html) | &nbsp; |
| Response | [Illuminate\Contracts\Routing\ResponseFactory](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Routing/ResponseFactory.html) | &nbsp; |
| Route | [Illuminate\Routing\Router](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Router.html) | `router` |
| Schedule | [Illuminate\Console\Scheduling\Schedule](https://api.laravel.com/docs/{{version}}/Illuminate/Console/Scheduling/Schedule.html) | &nbsp; |
| Schema | [Illuminate\Database\Schema\Builder](https://api.laravel.com/docs/{{version}}/Illuminate/Database/Schema/Builder.html) | &nbsp; |
| Session (Instância) | [Illuminate\Session\Store](https://api.laravel.com/docs/{{version}}/Illuminate/Session/Store.html) | `session.store` |
| Session | [Illuminate\Session\SessionManager](https://api.laravel.com/docs/{{version}}/Illuminate/Session/SessionManager.html) | `session` |
| Storage (Instância) | [Illuminate\Contracts\Filesystem\Filesystem](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Filesystem/Filesystem.html) | `filesystem.disk` |
| Storage | [Illuminate\Filesystem\FilesystemManager](https://api.laravel.com/docs/{{version}}/Illuminate/Filesystem/FilesystemManager.html) | `filesystem` |
| URL | [Illuminate\Routing\UrlGenerator](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/UrlGenerator.html) | `url` |
| Validator (Instância) | [Illuminate\Validation\Validator](https://api.laravel.com/docs/{{version}}/Illuminate/Validation/Validator.html) | &nbsp; |
| Validator | [Illuminate\Validation\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Validation/Factory.html) | `validator` |
| View (Instância) | [Illuminate\View\View](https://api.laravel.com/docs/{{version}}/Illuminate/View/View.html) | &nbsp; |
| View | [Illuminate\View\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/View/Factory.html) | `view` |
| Vite | [Illuminate\Foundation\Vite](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Vite.html) | &nbsp; |

</div>
