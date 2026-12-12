# Cache

- [Introdução](#introduction)
- [Configuração](#configuration)
    - [Pré-requisitos do Driver](#driver-prerequisites)
- [Uso do Cache](#cache-usage)
    - [Obtendo uma Instância de Cache](#obtaining-a-cache-instance)
    - [Recuperando Itens do Cache](#retrieving-items-from-the-cache)
    - [Armazenando Itens no Cache](#storing-items-in-the-cache)
    - [Estendendo o Tempo de Vida do Item](#extending-item-lifetime)
    - [Removendo Itens do Cache](#removing-items-from-the-cache)
    - [Memoização do Cache](#cache-memoization)
    - [O Helper de Cache](#the-cache-helper)
- [Tags de Cache](#cache-tags)
    - [Armazenando Itens de Cache com Tags](#storing-tagged-cache-items)
    - [Acessando Itens de Cache com Tags](#accessing-tagged-cache-items)
    - [Removendo Itens de Cache com Tags](#removing-tagged-cache-items)
- [Locks Atômicos](#atomic-locks)
    - [Gerenciando Locks](#managing-locks)
    - [Gerenciando Locks entre Processos](#managing-locks-across-processes)
    - [Atualizando Locks](#refreshing-locks)
    - [Limitação de Concorrência](#concurrency-limiting)
- [Failover de Cache](#cache-failover)
- [Adicionando Drivers de Cache Personalizados](#adding-custom-cache-drivers)
    - [Escrevendo o Driver](#writing-the-driver)
    - [Registrando o Driver](#registering-the-driver)
- [Eventos](#events)

<a name="introduction"></a>
## Introdução

Algumas das tarefas de recuperação ou processamento de dados executadas pela sua aplicação podem exigir muito da CPU ou levar vários segundos para serem concluídas. Nesse caso, é comum armazenar em cache os dados recuperados por um tempo para que possam ser obtidos rapidamente em requisições subsequentes aos mesmos dados. Os dados em cache geralmente são armazenados em um repositório de dados muito rápido, como [Memcached](https://memcached.org) ou [Redis](https://redis.io).

Felizmente, o Laravel fornece uma API expressiva e unificada para vários backends de cache, permitindo que você aproveite a recuperação de dados extremamente rápida deles e acelere sua aplicação web.

<a name="configuration"></a>
## Configuração

O arquivo de configuração de cache da sua aplicação está localizado em `config/cache.php`. Nesse arquivo, você pode especificar qual store de cache você gostaria que fosse usado por padrão em toda a sua aplicação. O Laravel suporta backends de cache populares como [Memcached](https://memcached.org), [Redis](https://redis.io), [DynamoDB](https://aws.amazon.com/dynamodb), bancos de dados relacionais e discos de filesystem prontos para uso. Além disso, um driver de cache baseado em arquivo está disponível, enquanto os drivers de cache `array` e `null` fornecem backends de cache convenientes para seus testes automatizados.

O arquivo de configuração de cache também contém uma variedade de outras opções que você pode revisar. Por padrão, o Laravel está configurado para usar o driver de cache `database`, que armazena os objetos serializados em cache no banco de dados da sua aplicação.

<a name="driver-prerequisites"></a>
### Pré-requisitos do Driver

<a name="prerequisites-database"></a>
#### Banco de Dados

Ao usar o driver de cache `database`, você precisará de uma tabela de banco de dados para conter os dados do cache. Normalmente, isso já está incluído na [migração de banco de dados](/docs/{{version}}/migrations) padrão `0001_01_01_000001_create_cache_table.php` do Laravel; no entanto, se a sua aplicação não contiver essa migração, você pode usar o comando Artisan `make:cache-table` para criá-la:

```shell
php artisan make:cache-table

php artisan migrate
```

<a name="memcached"></a>
#### Memcached

Usar o driver Memcached requer que o [pacote PECL do Memcached](https://pecl.php.net/package/memcached) esteja instalado. Você pode listar todos os seus servidores Memcached no arquivo de configuração `config/cache.php`. Esse arquivo já contém uma entrada `memcached.servers` para você começar:

```php
'memcached' => [
    // ...

    'servers' => [
        [
            'host' => env('MEMCACHED_HOST', '127.0.0.1'),
            'port' => env('MEMCACHED_PORT', 11211),
            'weight' => 100,
        ],
    ],
],
```

Se necessário, você pode definir a opção `host` como um caminho de socket UNIX. Se fizer isso, a opção `port` deve ser definida como `0`:

```php
'memcached' => [
    // ...

    'servers' => [
        [
            'host' => '/var/run/memcached/memcached.sock',
            'port' => 0,
            'weight' => 100
        ],
    ],
],
```

<a name="redis"></a>
#### Redis

Antes de usar um cache Redis com o Laravel, você precisará instalar a extensão PHP PhpRedis via PECL ou instalar o pacote `predis/predis` via Composer. O [Laravel Sail](/docs/{{version}}/sail) já inclui essa extensão. Além disso, plataformas oficiais de aplicações Laravel, como [Laravel Cloud](https://cloud.laravel.com) e [Laravel Forge](https://forge.laravel.com), têm a extensão PhpRedis instalada por padrão.

Para obter mais informações sobre como configurar o Redis, consulte a sua [página de documentação do Laravel](/docs/{{version}}/redis#configuration).

<a name="storage"></a>
#### Storage

O driver de cache `storage` permite armazenar valores em cache em qualquer um dos [discos de filesystem](/docs/{{version}}/filesystem) configurados da sua aplicação. Isso pode ser útil quando você quer usar um disco existente, como um disco S3, como um store de cache chave / valor:

```php
'storage' => [
    'driver' => 'storage',
    'disk' => env('CACHE_STORAGE_DISK'),
    'path' => env('CACHE_STORAGE_PATH', 'framework/cache/data'),
],
```

<a name="dynamodb"></a>
#### DynamoDB

Antes de usar o driver de cache [DynamoDB](https://aws.amazon.com/dynamodb), você deve criar uma tabela DynamoDB para armazenar todos os dados em cache. Normalmente, essa tabela deve ser chamada `cache`. No entanto, você deve nomear a tabela com base no valor da opção de configuração `stores.dynamodb.table` dentro do arquivo de configuração `cache`. O nome da tabela também pode ser definido por meio da variável de ambiente `DYNAMODB_CACHE_TABLE`.

Essa tabela também deve ter uma chave de partição do tipo string com um nome que corresponda ao valor do item de configuração `stores.dynamodb.attributes.key` dentro do arquivo de configuração `cache` da sua aplicação. Por padrão, a chave de partição deve ser chamada `key`.

Normalmente, o DynamoDB não remove itens expirados de uma tabela de forma proativa. Portanto, você deve [habilitar o Time to Live (TTL)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) na tabela. Ao configurar as configurações de TTL da tabela, você deve definir o nome do atributo TTL como `expires_at`.

Em seguida, instale o AWS SDK para que sua aplicação Laravel possa se comunicar com o DynamoDB:

```shell
composer require aws/aws-sdk-php
```

Além disso, você deve garantir que valores sejam fornecidos para as opções de configuração do store de cache DynamoDB. Normalmente, essas opções, como `AWS_ACCESS_KEY_ID` e `AWS_SECRET_ACCESS_KEY`, devem ser definidas no arquivo de configuração `.env` da sua aplicação:

```php
'dynamodb' => [
    'driver' => 'dynamodb',
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => env('DYNAMODB_CACHE_TABLE', 'cache'),
    'endpoint' => env('DYNAMODB_ENDPOINT'),
],
```

<a name="mongodb"></a>
#### MongoDB

Se você estiver usando o MongoDB, um driver de cache `mongodb` é fornecido pelo pacote oficial `mongodb/laravel-mongodb` e pode ser configurado usando uma conexão de banco de dados `mongodb`. O MongoDB suporta índices TTL, que podem ser usados para limpar automaticamente itens de cache expirados.

Para obter mais informações sobre como configurar o MongoDB, consulte a [documentação de Cache e Locks](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/cache/) do MongoDB.

<a name="cache-usage"></a>
## Uso do Cache

<a name="obtaining-a-cache-instance"></a>
### Obtendo uma Instância de Cache

Para obter uma instância de um store de cache, você pode usar a facade `Cache`, que é a que usaremos em toda esta documentação. A facade `Cache` fornece acesso conveniente e conciso às implementações subjacentes dos contratos de cache do Laravel:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Cache;

class UserController extends Controller
{
    /**
     * Show a list of all users of the application.
     */
    public function index(): array
    {
        $value = Cache::get('key');

        return [
            // ...
        ];
    }
}
```

<a name="accessing-multiple-cache-stores"></a>
#### Acessando Múltiplos Stores de Cache

Usando a facade `Cache`, você pode acessar vários stores de cache por meio do método `store`. A chave passada para o método `store` deve corresponder a um dos stores listados no array de configuração `stores` no seu arquivo de configuração `cache`:

```php
$value = Cache::store('file')->get('foo');

Cache::store('redis')->put('bar', 'baz', 600); // 10 Minutes
```

<a name="retrieving-items-from-the-cache"></a>
### Recuperando Itens do Cache

O método `get` da facade `Cache` é usado para recuperar itens do cache. Se o item não existir no cache, `null` será retornado. Se desejar, você pode passar um segundo argumento para o método `get` especificando o valor padrão que você deseja que seja retornado caso o item não exista:

```php
$value = Cache::get('key');

$value = Cache::get('key', 'default');
```

Você pode até passar um closure como valor padrão. O resultado do closure será retornado se o item especificado não existir no cache. Passar um closure permite adiar a recuperação de valores padrão de um banco de dados ou de outro serviço externo:

```php
$value = Cache::get('key', function () {
    return DB::table(/* ... */)->get();
});
```

<a name="determining-item-existence"></a>
#### Determinando a Existência do Item

O método `has` pode ser usado para determinar se um item existe no cache. Esse método também retornará `false` se o item existir, mas seu valor for `null`:

```php
if (Cache::has('key')) {
    // ...
}
```

<a name="incrementing-decrementing-values"></a>
#### Incrementando / Decrementando Valores

Os métodos `increment` e `decrement` podem ser usados para ajustar o valor de itens inteiros no cache. Ambos os métodos aceitam um segundo argumento opcional indicando a quantidade pela qual o valor do item deve ser incrementado ou decrementado:

```php
// Initialize the value if it does not exist...
Cache::add('key', 0, now()->plus(hours: 4));

// Increment or decrement the value...
Cache::increment('key');
Cache::increment('key', $amount);
Cache::decrement('key');
Cache::decrement('key', $amount);
```

<a name="retrieve-store"></a>
#### Recuperar e Armazenar

Às vezes, você pode querer recuperar um item do cache, mas também armazenar um valor padrão se o item solicitado não existir. Por exemplo, você pode querer recuperar todos os usuários do cache ou, se eles não existirem, recuperá-los do banco de dados e adicioná-los ao cache. Você pode fazer isso usando o método `Cache::remember`:

```php
$value = Cache::remember('users', $seconds, function () {
    return DB::table('users')->get();
});
```

Se o item não existir no cache, o closure passado para o método `remember` será executado e seu resultado será colocado no cache.

Se você precisar saber se o item foi recuperado do cache em vez de ser obtido pela execução do closure fornecido, poderá usar o método `rememberWithWarmth`. Esse método retorna um array contendo o valor em cache e um booleano indicando se o item estava "warm", ou seja, se foi recuperado do cache e não resolvido a partir do closure:

```php
[$value, $warm] = Cache::rememberWithWarmth('users', $seconds, function () {
    return DB::table('users')->get();
});
```

Você pode usar o método `rememberForever` para recuperar um item do cache ou armazená-lo para sempre se ele não existir:

```php
$value = Cache::rememberForever('users', function () {
    return DB::table('users')->get();
});
```

<a name="swr"></a>
#### Stale While Revalidate

Ao usar o método `Cache::remember`, alguns usuários podem experimentar tempos de resposta lentos se o valor em cache tiver expirado. Para certos tipos de dados, pode ser útil permitir que dados parcialmente desatualizados sejam servidos enquanto o valor em cache é recalculado em segundo plano, evitando que alguns usuários experimentem tempos de resposta lentos enquanto os valores em cache são calculados. Isso é frequentemente chamado de padrão "stale-while-revalidate", e o método `Cache::flexible` fornece uma implementação desse padrão.

O método flexible aceita um array que especifica por quanto tempo o valor em cache é considerado "fresh" e quando ele se torna "stale". O primeiro valor no array representa o número de segundos durante os quais o cache é considerado fresh, enquanto o segundo valor define por quanto tempo ele pode ser servido como dados desatualizados antes que o recálculo seja necessário.

Se uma requisição for feita dentro do período fresh (antes do primeiro valor), o cache é retornado imediatamente sem recálculo. Se uma requisição for feita durante o período stale (entre os dois valores), o valor desatualizado é servido ao usuário, e uma [função diferida](/docs/{{version}}/helpers#deferred-functions) é registrada para atualizar o valor em cache após o envio da resposta ao usuário. Se uma requisição for feita após o segundo valor, o cache é considerado expirado, e o valor é recalculado imediatamente, o que pode resultar em uma resposta mais lenta para o usuário:

```php
$value = Cache::flexible('users', [5, 10], function () {
    return DB::table('users')->get();
});
```

<a name="retrieve-delete"></a>
#### Recuperar e Excluir

Se você precisar recuperar um item do cache e depois excluir o item, poderá usar o método `pull`. Como o método `get`, `null` será retornado se o item não existir no cache:

```php
$value = Cache::pull('key');

$value = Cache::pull('key', 'default');
```

<a name="storing-items-in-the-cache"></a>
### Armazenando Itens no Cache

Você pode usar o método `put` na facade `Cache` para armazenar itens no cache:

```php
Cache::put('key', 'value', $seconds = 10);
```

Se o tempo de armazenamento não for passado para o método `put`, o item será armazenado indefinidamente:

```php
Cache::put('key', 'value');
```

Em vez de passar o número de segundos como um inteiro, você também pode passar uma instância de `DateTime` representando o tempo de expiração desejado do item em cache:

```php
Cache::put('key', 'value', now()->plus(minutes: 10));
```

<a name="store-if-not-present"></a>
#### Armazenar se Não Estiver Presente

O método `add` só adicionará o item ao cache se ele ainda não existir no store de cache. O método retornará `true` se o item for realmente adicionado ao cache. Caso contrário, o método retornará `false`. O método `add` é uma operação atômica:

```php
Cache::add('key', 'value', $seconds);
```

<a name="extending-item-lifetime"></a>
### Estendendo o Tempo de Vida do Item

O método `touch` permite estender o tempo de vida (TTL) de um item de cache existente. O método `touch` retornará `true` se o item de cache existir e seu tempo de expiração tiver sido estendido com êxito. Se o item não existir no cache, o método retornará `false`:

```php
Cache::touch('key', 3600);
```

Você pode fornecer uma instância de `DateTimeInterface`, `DateInterval` ou `Carbon` para especificar um tempo de expiração exato:

```php
Cache::touch('key', now()->addHours(2));
```

<a name="storing-items-forever"></a>
#### Armazenando Itens para Sempre

O método `forever` pode ser usado para armazenar um item no cache permanentemente. Como esses itens não expirarão, eles devem ser removidos manualmente do cache usando o método `forget`:

```php
Cache::forever('key', 'value');
```

> [!NOTE]
> Se você estiver usando o driver Memcached, itens armazenados "forever" podem ser removidos quando o cache atingir seu limite de tamanho.

<a name="removing-items-from-the-cache"></a>
### Removendo Itens do Cache

Você pode remover itens do cache usando o método `forget`:

```php
Cache::forget('key');
```

Você também pode remover itens fornecendo um número zero ou negativo de segundos de expiração:

```php
Cache::put('key', 'value', 0);

Cache::put('key', 'value', -5);
```

Você pode limpar todo o cache usando o método `flush`:

```php
Cache::flush();
```

Você pode limpar todos os locks atômicos no cache usando o método `flushLocks`:

```php
Cache::flushLocks();
```

> [!WARNING]
> Limpar o cache não respeita o "prefix" de cache configurado e removerá todas as entradas do cache. Considere isso cuidadosamente ao limpar um cache que é compartilhado por outras aplicações.

<a name="cache-memoization"></a>
### Memoização do Cache

O driver de cache `memo` do Laravel permite armazenar temporariamente valores de cache resolvidos em memória durante uma única requisição ou execução de job. Isso evita acertos repetidos no cache dentro da mesma execução, melhorando significativamente o desempenho.

Para usar o cache memoizado, invoque o método `memo`:

```php
use Illuminate\Support\Facades\Cache;

$value = Cache::memo()->get('key');
```

O método `memo` aceita opcionalmente o nome de um store de cache, que especifica o store de cache subjacente que o driver memoizado irá decorar:

```php
// Using the default cache store...
$value = Cache::memo()->get('key');

// Using the Redis cache store...
$value = Cache::memo('redis')->get('key');
```

A primeira chamada `get` para uma determinada chave recupera o valor do seu store de cache, mas chamadas subsequentes dentro da mesma requisição ou job recuperarão o valor da memória:

```php
// Hits the cache...
$value = Cache::memo()->get('key');

// Does not hit the cache, returns memoized value...
$value = Cache::memo()->get('key');
```

Ao chamar métodos que modificam valores de cache (como `put`, `increment`, `remember`, etc.), o cache memoizado esquece automaticamente o valor memoizado e delega a chamada do método de alteração ao store de cache subjacente:

```php
Cache::memo()->put('name', 'Taylor'); // Writes to underlying cache...
Cache::memo()->get('name');           // Hits underlying cache...
Cache::memo()->get('name');           // Memoized, does not hit cache...

Cache::memo()->put('name', 'Tim');    // Forgets memoized value, writes new value...
Cache::memo()->get('name');           // Hits underlying cache again...
```

<a name="the-cache-helper"></a>
### O Helper de Cache

Além de usar a facade `Cache`, você também pode usar a função global `cache` para recuperar e armazenar dados por meio do cache. Quando a função `cache` é chamada com um único argumento do tipo string, ela retornará o valor da chave fornecida:

```php
$value = cache('key');
```

Se você fornecer um array de pares chave / valor e um tempo de expiração para a função, ela armazenará valores no cache pelo período especificado:

```php
cache(['key' => 'value'], $seconds);

cache(['key' => 'value'], now()->plus(minutes: 10));
```

Quando a função `cache` é chamada sem nenhum argumento, ela retorna uma instância da implementação de `Illuminate\Contracts\Cache\Factory`, permitindo que você chame outros métodos de cache:

```php
cache()->remember('users', $seconds, function () {
    return DB::table('users')->get();
});
```

> [!NOTE]
> Ao testar chamadas para a função global `cache`, você pode usar o método `Cache::shouldReceive` exatamente como se estivesse [testando a facade](/docs/{{version}}/mocking#mocking-facades).

<a name="cache-tags"></a>
## Tags de Cache

> [!WARNING]
> Tags de cache não são suportadas ao usar os drivers de cache `file`, `dynamodb`, `database` ou `storage`.

<a name="storing-tagged-cache-items"></a>
### Armazenando Itens de Cache com Tags

Tags de cache permitem marcar itens relacionados no cache e depois limpar todos os valores em cache que receberam uma determinada tag. Você pode acessar um cache com tags passando um array ordenado de nomes de tags. Por exemplo, vamos acessar um cache com tags e usar `put` para colocar um valor no cache:

```php
use Illuminate\Support\Facades\Cache;

Cache::tags(['people', 'artists'])->put('John', $john, $seconds);
Cache::tags(['people', 'authors'])->put('Anne', $anne, $seconds);
```

<a name="accessing-tagged-cache-items"></a>
### Acessando Itens de Cache com Tags

Itens armazenados por meio de tags não podem ser acessados sem também fornecer as tags que foram usadas para armazenar o valor. Para recuperar um item de cache com tags, passe a mesma lista ordenada de tags para o método `tags` e depois chame o método `get` com a chave que você deseja recuperar:

```php
$john = Cache::tags(['people', 'artists'])->get('John');

$anne = Cache::tags(['people', 'authors'])->get('Anne');
```

<a name="removing-tagged-cache-items"></a>
### Removendo Itens de Cache com Tags

Você pode limpar todos os itens que receberam uma tag ou uma lista de tags. Por exemplo, o código a seguir removeria todos os caches marcados com `people`, `authors`, ou ambos. Assim, tanto `Anne` quanto `John` seriam removidos do cache:

```php
Cache::tags(['people', 'authors'])->flush();
```

Em contraste, o código abaixo removeria apenas valores em cache marcados com `authors`, então `Anne` seria removida, mas não `John`:

```php
Cache::tags('authors')->flush();
```

<a name="atomic-locks"></a>
## Locks Atômicos

> [!WARNING]
> Para utilizar esse recurso, sua aplicação deve estar usando o driver de cache `memcached`, `redis`, `dynamodb`, `database`, `file` ou `array` como driver de cache padrão da sua aplicação. Além disso, todos os servidores devem estar se comunicando com o mesmo servidor central de cache.

<a name="managing-locks"></a>
### Gerenciando Locks

Locks atômicos permitem a manipulação de locks distribuídos sem se preocupar com condições de corrida. Por exemplo, o [Laravel Cloud](https://cloud.laravel.com) usa locks atômicos para garantir que apenas uma tarefa remota esteja sendo executada em um servidor por vez. Você pode criar e gerenciar locks usando o método `Cache::lock`:

```php
use Illuminate\Support\Facades\Cache;

$lock = Cache::lock('foo', 10);

if ($lock->get()) {
    // Lock acquired for 10 seconds...

    $lock->release();
}
```

O método `get` também aceita um closure. Após a execução do closure, o Laravel liberará automaticamente o lock:

```php
Cache::lock('foo', 10)->get(function () {
    // Lock acquired for 10 seconds and automatically released...
});
```

Se o lock não estiver disponível no momento em que você o solicitar, você pode instruir o Laravel a aguardar um número especificado de segundos. Se o lock não puder ser adquirido dentro do limite de tempo especificado, uma `Illuminate\Contracts\Cache\LockTimeoutException` será lançada:

```php
use Illuminate\Contracts\Cache\LockTimeoutException;

$lock = Cache::lock('foo', 10);

try {
    $lock->block(5);

    // Lock acquired after waiting a maximum of 5 seconds...
} catch (LockTimeoutException $e) {
    // Unable to acquire lock...
} finally {
    $lock->release();
}
```

O exemplo acima pode ser simplificado passando um closure para o método `block`. Quando um closure é passado para esse método, o Laravel tentará adquirir o lock pelo número especificado de segundos e liberará automaticamente o lock assim que o closure for executado:

```php
Cache::lock('foo', 10)->block(5, function () {
    // Lock acquired for 10 seconds after waiting a maximum of 5 seconds...
});
```

<a name="managing-locks-across-processes"></a>
### Gerenciando Locks entre Processos

Às vezes, você pode querer adquirir um lock em um processo e liberá-lo em outro processo. Por exemplo, você pode adquirir um lock durante uma requisição web e querer liberar o lock no final de um job enfileirado que é acionado por essa requisição. Nesse cenário, você deve passar o "owner token" do lock para o job enfileirado, para que o job possa reinstanciar o lock usando o token fornecido.

No exemplo abaixo, despacharemos um job enfileirado se um lock for adquirido com êxito. Além disso, passaremos o owner token do lock para o job enfileirado por meio do método `owner` do lock:

```php
$podcast = Podcast::find($id);

$lock = Cache::lock('processing', 120);

if ($lock->get()) {
    ProcessPodcast::dispatch($podcast, $lock->owner());
}
```

Dentro do job `ProcessPodcast` da nossa aplicação, podemos restaurar e liberar o lock usando o owner token:

```php
Cache::restoreLock('processing', $this->owner)->release();
```

Se você quiser liberar um lock sem respeitar seu proprietário atual, poderá usar o método `forceRelease`:

```php
Cache::lock('processing')->forceRelease();
```

<a name="refreshing-locks"></a>
### Atualizando Locks

Se você precisar estender a expiração de um lock que você possui atualmente, poderá usar o método `refresh`. Se nenhum número de segundos for fornecido, a duração original do lock será usada. Isso é útil para operações de longa duração em que você prefere adquirir um lock curto e estendê-lo periodicamente, em vez de adquirir um lock com um tempo de expiração muito longo:

```php
$lock = Cache::lock('generate-reports', 60);

if ($lock->get()) {
    foreach ($reports as $report) {
        $report->generate();

        // Extend the lock for another 60 seconds...
        $lock->refresh();
    }

    $lock->release();
}
```

<a name="concurrency-limiting"></a>
### Limitação de Concorrência

A funcionalidade de lock atômico do Laravel também fornece algumas maneiras de limitar a execução concorrente de closures. Use `withoutOverlapping` quando quiser permitir apenas uma instância em execução em toda a sua infraestrutura:

```php
Cache::withoutOverlapping('foo', function () {
    // Lock acquired after waiting a maximum of 10 seconds...
});
```

Por padrão, o lock é mantido até que o closure termine de executar, e o método aguarda até 10 segundos para adquirir o lock. Você pode personalizar esses valores usando argumentos adicionais:

```php
Cache::withoutOverlapping('foo', function () {
    // Lock acquired for 120 seconds after waiting a maximum of 5 seconds...
}, lockFor: 120, waitFor: 5);
```

Se o lock não puder ser adquirido dentro do tempo de espera especificado, uma `Illuminate\Contracts\Cache\LockTimeoutException` será lançada.

Se você quiser paralelismo controlado, use o método `funnel` para definir um número máximo de execuções concorrentes. O método `funnel` funciona com qualquer driver de cache que suporte locks:

```php
Cache::funnel('foo')
    ->limit(3)
    ->releaseAfter(60)
    ->block(10)
    ->then(function () {
        // Concurrency lock acquired...
    }, function () {
        // Could not acquire concurrency lock...
    });
```

A chave `funnel` identifica o recurso que está sendo limitado. O método `limit` define o número máximo de execuções concorrentes. O método `releaseAfter` define um timeout de segurança em segundos antes que um slot adquirido seja liberado automaticamente. O método `block` define quantos segundos aguardar por um slot disponível.

Se você preferir tratar o timeout por meio de exceções em vez de fornecer um closure de falha, poderá omitir o segundo closure. Uma `Illuminate\Cache\Limiters\LimiterTimeoutException` será lançada se o lock não puder ser adquirido dentro do tempo de espera especificado:

```php
use Illuminate\Cache\Limiters\LimiterTimeoutException;

try {
    Cache::funnel('foo')
        ->limit(3)
        ->releaseAfter(60)
        ->block(10)
        ->then(function () {
            // Concurrency lock acquired...
        });
} catch (LimiterTimeoutException $e) {
    // Unable to acquire concurrency lock...
}
```

Se você quiser usar um store de cache específico para o limitador de concorrência, poderá invocar o método `funnel` no store desejado:

```php
Cache::store('redis')->funnel('foo')
    ->limit(3)
    ->block(10)
    ->then(function () {
        // Concurrency lock acquired using the "redis" store...
    });
```

> [!NOTE]
> O método `funnel` requer que o store de cache implemente a interface `Illuminate\Contracts\Cache\LockProvider`. Se você tentar usar `funnel` com um store de cache que não suporte locks, uma `BadMethodCallException` será lançada.

<a name="cache-failover"></a>
## Failover de Cache

O driver de cache `failover` fornece funcionalidade de failover automático ao interagir com o cache. Se o store de cache primário do store `failover` falhar por qualquer motivo, o Laravel tentará automaticamente usar o próximo store configurado na lista. Isso é particularmente útil para garantir alta disponibilidade em ambientes de produção onde a confiabilidade do cache é crítica.

Para configurar um store de cache de failover, especifique o driver `failover` e forneça um array de nomes de stores a serem tentados em ordem. Por padrão, o Laravel inclui uma configuração de exemplo de failover no arquivo de configuração `config/cache.php` da sua aplicação:

```php
'failover' => [
    'driver' => 'failover',
    'stores' => [
        'database',
        'array',
    ],
],
```

Depois de configurar um store que usa o driver `failover`, você precisará definir o store de failover como seu store de cache padrão no arquivo `.env` da sua aplicação para usar a funcionalidade de failover:

```ini
CACHE_STORE=failover
```

Quando uma operação de store de cache falha e o failover é ativado, o Laravel despachará o evento `Illuminate\Cache\Events\CacheFailedOver`, permitindo que você relate ou registre em log que um store de cache falhou.

<a name="adding-custom-cache-drivers"></a>
## Adicionando Drivers de Cache Personalizados

<a name="writing-the-driver"></a>
### Escrevendo o Driver

Para criar nosso driver de cache personalizado, primeiro precisamos implementar o [contrato](/docs/{{version}}/contracts) `Illuminate\Contracts\Cache\Store`. Portanto, uma implementação de cache MongoDB pode ser algo assim:

```php
<?php

namespace App\Extensions;

use Illuminate\Contracts\Cache\Store;

class MongoStore implements Store
{
    public function get($key) {}
    public function many(array $keys) {}
    public function put($key, $value, $seconds) {}
    public function putMany(array $values, $seconds) {}
    public function increment($key, $value = 1) {}
    public function decrement($key, $value = 1) {}
    public function forever($key, $value) {}
    public function touch($key, $seconds) {}
    public function forget($key) {}
    public function flush() {}
    public function getPrefix() {}
}
```

Só precisamos implementar cada um desses métodos usando uma conexão MongoDB. Para um exemplo de como implementar cada um desses métodos, dê uma olhada em `Illuminate\Cache\MemcachedStore` no [código-fonte do framework Laravel](https://github.com/laravel/framework). Depois que nossa implementação estiver completa, podemos concluir o registro do nosso driver personalizado chamando o método `extend` da facade `Cache`:

```php
Cache::extend('mongo', function (Application $app) {
    return Cache::repository(new MongoStore);
});
```

> [!NOTE]
> Se você está se perguntando onde colocar o código do seu driver de cache personalizado, você pode criar um namespace `Extensions` dentro do diretório `app` da sua aplicação. No entanto, tenha em mente que o Laravel não tem uma estrutura de aplicação rígida e você é livre para organizar sua aplicação de acordo com suas preferências.

<a name="registering-the-driver"></a>
### Registrando o Driver

Para registrar o driver de cache personalizado no Laravel, usaremos o método `extend` na facade `Cache`. Como outros service providers podem tentar ler valores em cache dentro do seu método `boot`, registraremos nosso driver personalizado dentro de um callback `booting`. Ao usar o callback `booting`, podemos garantir que o driver personalizado seja registrado logo antes da chamada ao método `boot` nos service providers da sua aplicação, mas depois da chamada ao método `register` em todos os service providers. Registraremos nosso callback `booting` dentro do método `register` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
<?php

namespace App\Providers;

use App\Extensions\MongoStore;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        $this->app->booting(function () {
             Cache::extend('mongo', function (Application $app) {
                 return Cache::repository(new MongoStore);
             });
         });
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        // ...
    }
}
```

O primeiro argumento passado para o método `extend` é o nome do driver. Isso corresponderá à sua opção `driver` no arquivo de configuração `config/cache.php`. O segundo argumento é um closure que deve retornar uma instância de `Illuminate\Cache\Repository`. O closure receberá uma instância de `$app`, que é uma instância do [service container](/docs/{{version}}/container).

Depois que sua extensão for registrada, atualize a variável de ambiente `CACHE_STORE` ou a opção `default` dentro do arquivo de configuração `config/cache.php` da sua aplicação para o nome da sua extensão.

<a name="events"></a>
## Eventos

Para executar código em cada operação de cache, você pode escutar vários [eventos](/docs/{{version}}/events) despachados pelo cache:

<div class="overflow-auto">

| Nome do Evento                                      |
|-------------------------------------------------|
| `Illuminate\Cache\Events\CacheFlushed`          |
| `Illuminate\Cache\Events\CacheFlushing`         |
| `Illuminate\Cache\Events\CacheFlushFailed`      |
| `Illuminate\Cache\Events\CacheLocksFlushed`     |
| `Illuminate\Cache\Events\CacheLocksFlushing`    |
| `Illuminate\Cache\Events\CacheLocksFlushFailed` |
| `Illuminate\Cache\Events\CacheHit`              |
| `Illuminate\Cache\Events\CacheMissed`           |
| `Illuminate\Cache\Events\ForgettingKey`         |
| `Illuminate\Cache\Events\KeyForgetFailed`       |
| `Illuminate\Cache\Events\KeyForgotten`          |
| `Illuminate\Cache\Events\KeyWriteFailed`        |
| `Illuminate\Cache\Events\KeyWritten`            |
| `Illuminate\Cache\Events\RetrievingKey`         |
| `Illuminate\Cache\Events\RetrievingManyKeys`    |
| `Illuminate\Cache\Events\WritingKey`            |
| `Illuminate\Cache\Events\WritingManyKeys`       |

</div>

Para aumentar o desempenho, você pode desabilitar eventos de cache definindo a opção de configuração `events` como `false` para um determinado store de cache no arquivo de configuração `config/cache.php` da sua aplicação:

```php
'database' => [
    'driver' => 'database',
    // ...
    'events' => false,
],
```
