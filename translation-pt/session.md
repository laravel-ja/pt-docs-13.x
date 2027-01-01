# Sessão HTTP

- [Introdução](#introduction)
    - [Configuração](#configuration)
    - [Pré-requisitos do Driver](#driver-prerequisites)
- [Interagindo com a Sessão](#interacting-with-the-session)
    - [Recuperando Dados](#retrieving-data)
    - [Armazenando Dados](#storing-data)
    - [Dados Flash](#flash-data)
    - [Excluindo Dados](#deleting-data)
    - [Regenerando o ID da Sessão](#regenerating-the-session-id)
- [Cache da Sessão](#session-cache)
- [Bloqueio de Sessão](#session-blocking)
- [Adicionando Drivers de Sessão Personalizados](#adding-custom-session-drivers)
    - [Implementando o Driver](#implementing-the-driver)
    - [Registrando o Driver](#registering-the-driver)

<a name="introduction"></a>
## Introdução

Como as aplicações orientadas por HTTP não têm estado (stateless), as sessões oferecem uma maneira de armazenar informações sobre o usuário em várias requisições. Essas informações do usuário normalmente são colocadas em um armazenamento persistente / backend acessível a partir de requisições subsequentes.

O Laravel inclui uma variedade de backends de sessão acessados por meio de uma API expressiva e unificada. Há suporte para backends populares como [Memcached](https://memcached.org), [Redis](https://redis.io) e bancos de dados.

<a name="configuration"></a>
### Configuração

O arquivo de configuração de sessão da sua aplicação fica em `config/session.php`. Certifique-se de revisar as opções disponíveis nesse arquivo. Por padrão, o Laravel está configurado para usar o driver de sessão `database`.

A opção de configuração `driver` da sessão define onde os dados da sessão serão armazenados para cada requisição. O Laravel inclui uma variedade de drivers:

<div class="content-list" markdown="1">

- `file` - as sessões são armazenadas em `storage/framework/sessions`.
- `cookie` - as sessões são armazenadas em cookies seguros e criptografados.
- `database` - as sessões são armazenadas em um banco de dados relacional.
- `memcached` / `redis` - as sessões são armazenadas em um desses armazenamentos rápidos baseados em cache.
- `dynamodb` - as sessões são armazenadas no AWS DynamoDB.
- `array` - as sessões são armazenadas em um array PHP e não serão persistidas.

</div>

> [!NOTE]
> O driver array é usado principalmente durante os [testes](/docs/{{version}}/testing) e impede que os dados armazenados na sessão sejam persistidos.

<a name="driver-prerequisites"></a>
### Pré-requisitos do Driver

<a name="database"></a>
#### Banco de Dados

Ao usar o driver de sessão `database`, você precisará garantir que tenha uma tabela de banco de dados para conter os dados da sessão. Normalmente, isso já vem incluído na [migração de banco de dados](/docs/{{version}}/migrations) padrão `0001_01_01_000000_create_users_table.php` do Laravel; no entanto, se por algum motivo você não tiver uma tabela `sessions`, poderá usar o comando Artisan `make:session-table` para gerar essa migração:

```shell
php artisan make:session-table

php artisan migrate
```

<a name="redis"></a>
#### Redis

Antes de usar sessões Redis com o Laravel, você precisará instalar a extensão PHP PhpRedis via PECL ou instalar o pacote `predis/predis` via Composer. Para obter mais informações sobre como configurar o Redis, consulte a [documentação do Redis](/docs/{{version}}/redis#configuration) do Laravel.

> [!NOTE]
> A variável de ambiente `SESSION_CONNECTION`, ou a opção `connection` no arquivo de configuração `session.php`, pode ser usada para especificar qual conexão Redis é usada para o armazenamento da sessão.

<a name="interacting-with-the-session"></a>
## Interagindo com a Sessão

<a name="retrieving-data"></a>
### Recuperando Dados

Há duas maneiras principais de trabalhar com dados da sessão no Laravel: o helper global `session` e por meio de uma instância de `Request`. Primeiro, vamos ver como acessar a sessão por meio de uma instância de `Request`, que pode receber type-hint em um closure de rota ou em um método de controlador. Lembre-se: as dependências de métodos de controlador são injetadas automaticamente pelo [service container](/docs/{{version}}/container) do Laravel:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Exiba o perfil do usuário fornecido
     */
    public function show(Request $request, string $id): View
    {
        $value = $request->session()->get('key');

        // ...

        $user = $this->users->find($id);

        return view('user.profile', ['user' => $user]);
    }
}
```

Ao recuperar um item da sessão, você também pode passar um valor padrão como segundo argumento para o método `get`. Esse valor padrão será retornado se a chave especificada não existir na sessão. Se você passar um closure como valor padrão para o método `get` e a chave solicitada não existir, o closure será executado e seu resultado retornado:

```php
$value = $request->session()->get('key', 'default');

$value = $request->session()->get('key', function () {
    return 'default';
});
```

<a name="the-global-session-helper"></a>
#### O Helper Global de Sessão

Você também pode usar a função auxiliar global `session` do PHP para recuperar e armazenar dados na sessão. Quando a função auxiliar `session` é chamada com um único argumento de string, ela retornará o valor daquela chave de sessão. Quando a função auxiliar é chamada com um array de pares chave / valor, esses valores serão armazenados na sessão:

```php
Route::get('/home', function () {
    // Retrieve a piece of data from the session...
    $value = session('key');

    // Especificando um valor padrão
    $value = session('key', 'default');

    // Store a piece of data in the session...
    session(['key' => 'value']);
});
```

> [!NOTE]
> Há pouquíssima diferença prática entre usar a sessão por meio de uma instância de requisição HTTP e usar a função auxiliar global `session`. Ambos os métodos são [testáveis](/docs/{{version}}/testing) por meio do método `assertSessionHas`, disponível em todos os seus casos de teste.

<a name="retrieving-all-session-data"></a>
#### Recuperando Todos os Dados da Sessão

Se você quiser recuperar todos os dados da sessão, poderá usar o método `all`:

```php
$data = $request->session()->all();
```

<a name="retrieving-a-portion-of-the-session-data"></a>
#### Recuperando uma Parte dos Dados da Sessão

Os métodos `only` e `except` podem ser usados para recuperar um subconjunto dos dados da sessão:

```php
$data = $request->session()->only(['username', 'email']);

$data = $request->session()->except(['username', 'email']);
```

<a name="determining-if-an-item-exists-in-the-session"></a>
#### Determinando se um Item Existe na Sessão

Para determinar se um item está presente na sessão, você pode usar o método `has`. O método `has` retorna `true` se o item estiver presente e não for `null`:

```php
if ($request->session()->has('users')) {
    // ...
}
```

Para determinar se um item está presente na sessão, mesmo que seu valor seja `null`, você pode usar o método `exists`:

```php
if ($request->session()->exists('users')) {
    // ...
}
```

Para determinar se um item não está presente na sessão, você pode usar o método `missing`. O método `missing` retorna `true` se o item não estiver presente:

```php
if ($request->session()->missing('users')) {
    // ...
}
```

<a name="storing-data"></a>
### Armazenando Dados

Para armazenar dados na sessão, você normalmente usará o método `put` da instância de requisição ou a função auxiliar global `session`:

```php
// Via a request instance...
$request->session()->put('key', 'value');

// Via the global "session" helper...
session(['key' => 'value']);
```

<a name="pushing-to-array-session-values"></a>
#### Adicionando Valores a Arrays da Sessão

O método `push` pode ser usado para inserir um novo valor em um valor de sessão que seja um array. Por exemplo, se a chave `user.teams` contiver um array de nomes de equipes, você poderá inserir um novo valor no array assim:

```php
$request->session()->push('user.teams', 'developers');
```

<a name="retrieving-deleting-an-item"></a>
#### Recuperando e Excluindo um Item

O método `pull` recuperará e excluirá um item da sessão em uma única instrução:

```php
$value = $request->session()->pull('key', 'default');
```

<a name="incrementing-and-decrementing-session-values"></a>
#### Incrementando e Decrementando Valores da Sessão

Se os dados da sua sessão contiverem um número inteiro que você queira incrementar ou decrementar, poderá usar os métodos `increment` e `decrement`:

```php
$request->session()->increment('count');

$request->session()->increment('count', $incrementBy = 2);

$request->session()->decrement('count');

$request->session()->decrement('count', $decrementBy = 2);
```

<a name="flash-data"></a>
### Dados Flash

Às vezes, você pode querer armazenar itens na sessão para a próxima requisição. Para isso, você pode usar o método `flash`. Os dados armazenados na sessão usando esse método ficarão disponíveis imediatamente e durante a requisição HTTP subsequente. Após a requisição HTTP subsequente, os dados flash serão excluídos. Os dados flash são usados principalmente para mensagens de status de curta duração:

```php
$request->session()->flash('status', 'Task was successful!');
```

Se você precisar manter seus dados flash por várias requisições, poderá usar o método `reflash`, que manterá todos os dados flash por uma requisição adicional. Se você precisar manter apenas dados flash específicos, poderá usar o método `keep`:

```php
$request->session()->reflash();

$request->session()->keep(['username', 'email']);
```

Para manter seus dados flash apenas na requisição atual, você pode usar o método `now`:

```php
$request->session()->now('status', 'Task was successful!');
```

<a name="deleting-data"></a>
### Excluindo Dados

O método `forget` removerá um dado da sessão. Se você quiser remover todos os dados da sessão, poderá usar o método `flush`:

```php
// Esquecer uma única chave
$request->session()->forget('name');

// Forget multiple keys...
$request->session()->forget(['name', 'status']);

$request->session()->flush();
```

<a name="regenerating-the-session-id"></a>
### Regenerando o ID da Sessão

Regenerar o ID da sessão costuma ser feito para impedir que usuários mal-intencionados explorem um ataque de [fixação de sessão](https://owasp.org/www-community/attacks/Session_fixation) contra a sua aplicação.

O Laravel regenera automaticamente o ID da sessão durante a autenticação se você estiver usando um dos [kits iniciais de aplicação](/docs/{{version}}/starter-kits) do Laravel ou o [Laravel Fortify](/docs/{{version}}/fortify); no entanto, se precisar regenerar manualmente o ID da sessão, poderá usar o método `regenerate`:

```php
$request->session()->regenerate();
```

Se você precisar regenerar o ID da sessão e remover todos os dados da sessão em uma única instrução, poderá usar o método `invalidate`:

```php
$request->session()->invalidate();
```

<a name="session-cache"></a>
## Cache da Sessão

O cache de sessão do Laravel oferece uma maneira conveniente de armazenar em cache dados vinculados a uma sessão de usuário individual. Diferentemente do cache global da aplicação, os dados do cache de sessão são isolados automaticamente por sessão e são limpos quando a sessão expira ou é destruída. O cache de sessão suporta todos os [métodos de cache do Laravel](/docs/{{version}}/cache) familiares, como `get`, `put`, `remember`, `forget` e mais, mas limitados à sessão atual.

O cache de sessão é perfeito para armazenar dados temporários e específicos do usuário que você quer manter em várias requisições dentro da mesma sessão, mas que não precisa armazenar permanentemente. Isso inclui coisas como dados de formulário, cálculos temporários, respostas de API ou qualquer outro dado efêmero que deva estar vinculado à sessão de um usuário específico.

Você pode acessar o cache de sessão por meio do método `cache` da sessão:

```php
$discount = $request->session()->cache()->get('discount');

$request->session()->cache()->put(
    'discount', 10, now()->plus(minutes: 5)
);
```

Para obter mais informações sobre os métodos de cache do Laravel, consulte a [documentação de cache](/docs/{{version}}/cache).

<a name="session-blocking"></a>
## Bloqueio de Sessão

> [!WARNING]
> Para utilizar o bloqueio de sessão, sua aplicação precisa usar um driver de cache que suporte [locks atômicos](/docs/{{version}}/cache#atomic-locks). Atualmente, esses drivers de cache incluem os drivers `memcached`, `dynamodb`, `redis`, `mongodb` (incluído no pacote oficial `mongodb/laravel-mongodb`), `database`, `file` e `array`. Além disso, você não pode usar o driver de sessão `cookie`.

Por padrão, o Laravel permite que requisições que usam a mesma sessão sejam executadas simultaneamente. Assim, por exemplo, se você usar uma biblioteca HTTP em JavaScript para fazer duas requisições HTTP à sua aplicação, ambas serão executadas ao mesmo tempo. Para muitas aplicações, isso não é um problema; no entanto, pode ocorrer perda de dados da sessão em um pequeno subconjunto de aplicações que fazem requisições simultâneas a dois endpoints diferentes da aplicação, ambos gravando dados na sessão.

Para mitigar isso, o Laravel oferece uma funcionalidade que permite limitar requisições simultâneas para uma determinada sessão. Para começar, você pode simplesmente encadear o método `block` na definição da sua rota. Neste exemplo, uma requisição de entrada para o endpoint `/profile` adquiriria um lock de sessão. Enquanto esse lock estiver sendo mantido, qualquer requisição de entrada para os endpoints `/profile` ou `/order` que compartilhem o mesmo ID de sessão aguardará que a primeira requisição termine de executar antes de continuar sua execução:

```php
Route::post('/profile', function () {
    // ...
})->block($lockSeconds = 10, $waitSeconds = 10);

Route::post('/order', function () {
    // ...
})->block($lockSeconds = 10, $waitSeconds = 10);
```

O método `block` aceita dois argumentos opcionais. O primeiro argumento aceito pelo método `block` é o número máximo de segundos durante os quais o lock da sessão deve ser mantido antes de ser liberado. Obviamente, se a requisição terminar de executar antes desse tempo, o lock será liberado mais cedo.

O segundo argumento aceito pelo método `block` é o número de segundos que uma requisição deve aguardar ao tentar obter um lock de sessão. Uma `Illuminate\Contracts\Cache\LockTimeoutException` será lançada se a requisição não conseguir obter um lock de sessão dentro do número de segundos fornecido.

Se nenhum desses argumentos for passado, o lock será obtido por um máximo de 10 segundos e as requisições aguardarão no máximo 10 segundos ao tentar obter um lock:

```php
Route::post('/profile', function () {
    // ...
})->block();
```

<a name="adding-custom-session-drivers"></a>
## Adicionando Drivers de Sessão Personalizados

<a name="implementing-the-driver"></a>
### Implementando o Driver

Se nenhum dos drivers de sessão existentes atender às necessidades da sua aplicação, o Laravel permite que você escreva seu próprio manipulador de sessão. Seu driver de sessão personalizado deve implementar a `SessionHandlerInterface` integrada do PHP. Essa interface contém apenas alguns métodos simples. Uma implementação MongoDB de exemplo (stub) fica assim:

```php
<?php

namespace App\Extensions;

class MongoSessionHandler implements \SessionHandlerInterface
{
    public function open($savePath, $sessionName) {}
    public function close() {}
    public function read($sessionId) {}
    public function write($sessionId, $data) {}
    public function destroy($sessionId) {}
    public function gc($lifetime) {}
}
```

O Laravel não inclui um diretório padrão para abrigar suas extensões. Você pode colocá-las onde quiser. Neste exemplo, criamos um diretório `Extensions` para abrigar o `MongoSessionHandler`.

Como o propósito desses métodos não é facilmente compreensível, aqui está uma visão geral do propósito de cada método:

<div class="content-list" markdown="1">

- O método `open` normalmente seria usado em sistemas de armazenamento de sessão baseados em arquivo. Como o Laravel inclui um driver de sessão `file`, você raramente precisará colocar qualquer coisa nesse método. Você pode simplesmente deixar esse método vazio.
- O método `close`, assim como o método `open`, geralmente também pode ser ignorado. Para a maioria dos drivers, ele não é necessário.
- O método `read` deve retornar a versão em string dos dados da sessão associados ao `$sessionId` fornecido. Não há necessidade de fazer qualquer serialização ou outra codificação ao recuperar ou armazenar dados da sessão no seu driver, pois o Laravel fará a serialização para você.
- O método `write` deve gravar a string `$data` fornecida, associada ao `$sessionId`, em algum sistema de armazenamento persistente, como o MongoDB ou outro sistema de armazenamento de sua escolha. Novamente, você não deve fazer nenhuma serialização - o Laravel já terá tratado isso para você.
- O método `destroy` deve remover os dados associados ao `$sessionId` do armazenamento persistente.
- O método `gc` deve destruir todos os dados da sessão mais antigos que o `$lifetime` fornecido, que é um número de segundos. Para sistemas com expiração automática como Memcached e Redis, esse método pode ser deixado vazio.

</div>

<a name="registering-the-driver"></a>
### Registrando o Driver

Depois que seu driver tiver sido implementado, você estará pronto para registrá-lo no Laravel. Para adicionar drivers adicionais ao backend de sessão do Laravel, você pode usar o método `extend` fornecido pela [facade](/docs/{{version}}/facades) `Session`. Você deve chamar o método `extend` dentro do método `boot` de um [service provider](/docs/{{version}}/providers). Você pode fazer isso a partir do `App\Providers\AppServiceProvider` existente ou criar um provider completamente novo:

```php
<?php

namespace App\Providers;

use App\Extensions\MongoSessionHandler;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Session;
use Illuminate\Support\ServiceProvider;

class SessionServiceProvider extends ServiceProvider
{
    /**
     * Registrar quaisquer serviços da aplicação
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        Session::extend('mongo', function (Application $app) {
            // Retornar uma implementação de SessionHandlerInterface
            return new MongoSessionHandler;
        });
    }
}
```

Depois que o driver de sessão tiver sido registrado, você poderá especificar o driver `mongo` como driver de sessão da sua aplicação usando a variável de ambiente `SESSION_DRIVER` ou dentro do arquivo de configuração `config/session.php` da aplicação.
