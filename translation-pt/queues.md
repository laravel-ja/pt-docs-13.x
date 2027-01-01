# Filas

- [Introdução](#introduction)
    - [Conexões vs. Filas](#connections-vs-queues)
    - [Observações e Pré-requisitos dos Drivers](#driver-prerequisites)
- [Criando Jobs](#creating-jobs)
    - [Gerando Classes de Job](#generating-job-classes)
    - [Estrutura da Classe](#class-structure)
    - [Jobs Únicos](#unique-jobs)
    - [Jobs com Debounce](#debounced-jobs)
    - [Jobs Criptografados](#encrypted-jobs)
- [Middleware de Jobs](#job-middleware)
    - [Limitação de Taxa](#rate-limiting)
    - [Prevenindo Sobreposições de Jobs](#preventing-job-overlaps)
    - [Limitando Exceções](#throttling-exceptions)
    - [Liberando Jobs](#releasing-jobs)
    - [Ignorando Jobs](#skipping-jobs)
- [Despachando Jobs](#dispatching-jobs)
    - [Despacho com Atraso](#delayed-dispatching)
    - [Despacho Síncrono](#synchronous-dispatching)
    - [Despacho em Massa](#bulk-dispatching)
    - [Preparando Jobs Antes do Despacho](#preparing-jobs-before-dispatch)
    - [Jobs e Transações de Banco de Dados](#jobs-and-database-transactions)
    - [Encadeamento de Jobs](#job-chaining)
    - [Personalizando a Fila e a Conexão](#customizing-the-queue-and-connection)
    - [Especificando o Número Máximo de Tentativas / Valores de Timeout do Job](#max-job-attempts-and-timeout)
    - [SQS FIFO e Filas Fair](#sqs-fifo-and-fair-queues)
    - [Failover de Fila](#queue-failover)
    - [Tratamento de Erros](#error-handling)
- [Lotes de Jobs](#job-batching)
    - [Definindo Jobs em Lote](#defining-batchable-jobs)
    - [Despachando Lotes](#dispatching-batches)
    - [Encadeamentos e Lotes](#chains-and-batches)
    - [Adicionando Jobs a Lotes](#adding-jobs-to-batches)
    - [Inspecionando Lotes](#inspecting-batches)
    - [Cancelando Lotes](#cancelling-batches)
    - [Falhas em Lotes](#batch-failures)
    - [Limpando Lotes](#pruning-batches)
    - [Armazenando Lotes no DynamoDB](#storing-batches-in-dynamodb)
- [Enfileirando Closures](#queueing-closures)
- [Executando o Worker de Fila](#running-the-queue-worker)
    - [O Comando `queue:work`](#the-queue-work-command)
    - [Prioridades de Fila](#queue-priorities)
    - [Workers de Fila e Implantação](#queue-workers-and-deployment)
    - [Reagindo a Sinais do Worker](#reacting-to-worker-signals)
    - [Expirações e Timeouts de Jobs](#job-expirations-and-timeouts)
    - [Pausando e Retomando Workers de Fila](#pausing-and-resuming-queue-workers)
- [Configuração do Supervisor](#supervisor-configuration)
- [Tratando Jobs com Falha](#dealing-with-failed-jobs)
    - [Limpeza Após Jobs com Falha](#cleaning-up-after-failed-jobs)
    - [Tentando Novamente Jobs com Falha](#retrying-failed-jobs)
    - [Ignorando Modelos Ausentes](#ignoring-missing-models)
    - [Limpando Jobs com Falha](#pruning-failed-jobs)
    - [Armazenando Jobs com Falha no DynamoDB](#storing-failed-jobs-in-dynamodb)
    - [Desativando o Armazenamento de Jobs com Falha](#disabling-failed-job-storage)
    - [Eventos de Jobs com Falha](#failed-job-events)
- [Limpando Jobs das Filas](#clearing-jobs-from-queues)
- [Monitorando Suas Filas](#monitoring-your-queues)
- [Testes](#testing)
    - [Simulando um Subconjunto de Jobs](#faking-a-subset-of-jobs)
    - [Testando Encadeamentos de Jobs](#testing-job-chains)
    - [Testando Lotes de Jobs](#testing-job-batches)
    - [Testando Interações entre Job e Fila](#testing-job-queue-interactions)
- [Eventos de Job](#job-events)

<a name="introduction"></a>
## Introdução

Ao desenvolver sua aplicação web, você pode ter algumas tarefas, como analisar e armazenar um arquivo CSV enviado, que demoram demais para serem executadas durante uma requisição web típica. Felizmente, o Laravel permite que você crie facilmente jobs enfileirados que podem ser processados em segundo plano. Ao mover tarefas intensivas para uma fila, sua aplicação pode responder a requisições web com extrema rapidez e oferecer uma melhor experiência aos seus clientes.

As filas do Laravel fornecem uma API de enfileiramento unificada em diversos backends de fila diferentes, como [Amazon SQS](https://aws.amazon.com/sqs/), [Redis](https://redis.io) ou até mesmo um banco de dados relacional.

As opções de configuração de fila do Laravel ficam armazenadas no arquivo de configuração `config/queue.php` da sua aplicação. Nesse arquivo, você encontrará configurações de conexão para cada um dos drivers de fila incluídos no framework, incluindo os drivers de banco de dados, [Amazon SQS](https://aws.amazon.com/sqs/), [Redis](https://redis.io) e [Beanstalkd](https://beanstalkd.github.io/), bem como um driver síncrono que executará jobs imediatamente (para uso durante o desenvolvimento ou testes). Também está incluído um driver de fila `null`, que descarta jobs enfileirados.

> [!NOTE]
> O Laravel Horizon é um belo painel e sistema de configuração para suas filas alimentadas pelo Redis. Consulte a [documentação completa do Horizon](/docs/{{version}}/horizon) para obter mais informações.

<a name="connections-vs-queues"></a>
### Conexões vs. Filas

Antes de começar a usar as filas do Laravel, é importante entender a distinção entre "conexões" e "filas". No arquivo de configuração `config/queue.php`, existe um array de configuração `connections`. Essa opção define as conexões com serviços de fila de backend, como Amazon SQS, Beanstalk ou Redis. No entanto, uma determinada conexão de fila pode ter várias "filas", que podem ser entendidas como diferentes pilhas de jobs enfileirados.

Observe que cada exemplo de configuração de conexão no arquivo de configuração `queue` contém um atributo `queue`. Essa é a fila padrão para a qual os jobs serão despachados quando enviados a uma determinada conexão. Em outras palavras, se você despachar um job sem definir explicitamente para qual fila ele deve ser despachado, o job será colocado na fila definida no atributo `queue` da configuração de conexão:

```php
use App\Jobs\ProcessPodcast;

// This job is sent to the default connection's default queue...
ProcessPodcast::dispatch();

// This job is sent to the default connection's "emails" queue...
ProcessPodcast::dispatch()->onQueue('emails');
```

Algumas aplicações podem nunca precisar enviar jobs para várias filas, preferindo ter apenas uma fila simples. No entanto, enviar jobs para várias filas pode ser especialmente útil para aplicações que desejam priorizar ou segmentar como os jobs são processados, já que o worker de fila do Laravel permite especificar quais filas ele deve processar por prioridade. Por exemplo, se você enviar jobs para uma fila `high`, poderá executar um worker que lhes dê maior prioridade de processamento:

```shell
php artisan queue:work --queue=high,default
```

<a name="driver-prerequisites"></a>
### Observações e Pré-requisitos dos Drivers

<a name="database"></a>
#### Banco de Dados

Para usar o driver de fila `database`, você precisará de uma tabela de banco de dados para armazenar os jobs. Normalmente, isso já está incluído na [migração de banco de dados](/docs/{{version}}/migrations) padrão do Laravel, `0001_01_01_000002_create_jobs_table.php`; no entanto, se sua aplicação não contiver essa migração, você pode usar o comando Artisan `make:queue-table` para criá-la:

```shell
php artisan make:queue-table

php artisan migrate
```

<a name="redis"></a>
#### Redis

Para usar o driver de fila `redis`, você deve configurar uma conexão de banco de dados Redis no arquivo de configuração `config/database.php`.

Se várias instâncias da sua aplicação compartilharem um servidor Redis, cada instância deve usar seu próprio [prefixo de chave](/docs/{{version}}/redis#key-prefixes) ou banco de dados Redis. Caso contrário, o worker de fila de uma instância pode processar jobs despachados por outra instância.

> [!WARNING]
> As opções do Redis `serializer` e `compression` não são suportadas pelo driver de fila `redis`.

<a name="redis-cluster"></a>
##### Redis Cluster

Se sua conexão de fila Redis usar um [Redis Cluster](https://redis.io/docs/latest/operate/rs/databases/durability-ha/clustering), os nomes das suas filas devem conter uma [tag de hash de chave](https://redis.io/docs/latest/develop/using-commands/keyspace/#hashtags). Isso é necessário para garantir que todas as chaves do Redis de uma determinada fila sejam colocadas no mesmo slot de hash:

```php
'redis' => [
    'driver' => 'redis',
    'connection' => env('REDIS_QUEUE_CONNECTION', 'default'),
    'queue' => env('REDIS_QUEUE', '{default}'),
    'retry_after' => env('REDIS_QUEUE_RETRY_AFTER', 90),
    'block_for' => null,
    'after_commit' => false,
],
```

<a name="blocking"></a>
##### Bloqueio

Ao usar a fila Redis, você pode usar a opção de configuração `block_for` para especificar por quanto tempo o driver deve aguardar até que um job fique disponível antes de iterar pelo loop do worker e consultar novamente o banco de dados Redis.

Ajustar esse valor de acordo com a carga da sua fila pode ser mais eficiente do que consultar continuamente o banco de dados Redis em busca de novos jobs. Por exemplo, você pode definir o valor como `5` para indicar que o driver deve bloquear por cinco segundos enquanto aguarda um job ficar disponível:

```php
'redis' => [
    'driver' => 'redis',
    'connection' => env('REDIS_QUEUE_CONNECTION', 'default'),
    'queue' => env('REDIS_QUEUE', 'default'),
    'retry_after' => env('REDIS_QUEUE_RETRY_AFTER', 90),
    'block_for' => 5,
    'after_commit' => false,
],
```

> [!WARNING]
> Definir `block_for` como `0` fará com que os workers de fila bloqueiem indefinidamente até que um job fique disponível. Isso também impedirá que sinais como `SIGTERM` sejam tratados até que o próximo job seja processado.

<a name="sqs-overflow-storage"></a>
#### Armazenamento de Overflow do SQS

O Amazon SQS limita o tamanho máximo do payload de uma mensagem enfileirada. Se você precisar despachar jobs com payloads que possam exceder esse limite, poderá configurar o Laravel para armazenar payloads do SQS que excedam esse limite em um store de cache e enviar um ponteiro pelo SQS. Para habilitar esse recurso, adicione um array `overflow` à configuração da sua conexão de fila SQS:

```php
'sqs' => [
    'driver' => 'sqs',
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'prefix' => env('SQS_PREFIX', 'https://sqs.us-east-1.amazonaws.com/your-account-id'),
    'queue' => env('SQS_QUEUE', 'default'),
    'suffix' => env('SQS_SUFFIX'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'after_commit' => false,
    'overflow' => [
        'enabled' => env('SQS_OVERFLOW_ENABLED', false),
        'store' => env('SQS_OVERFLOW_STORE'),
        'always' => false,
        'delete_after_processing' => true,
        'flush_on_clear' => env('SQS_OVERFLOW_FLUSH_ON_CLEAR', false),
    ],
],
```

Quando o armazenamento de overflow está habilitado, o Laravel armazenará payloads de pelo menos 1 MB no store de cache configurado. Se a opção `always` for `true`, todo payload do SQS será armazenado no store de cache, independentemente do tamanho. Como os jobs enfileirados precisarão recuperar seus payloads do store de cache quando forem processados, você deve escolher um store capaz de reter os payloads até que seus workers os processem. Por padrão, os payloads armazenados são excluídos após seus jobs serem processados com sucesso e excluídos do SQS.

Se a opção `flush_on_clear` for `true`, o store de cache de overflow configurado será limpo quando o comando `queue:clear` limpar a fila SQS. Como limpar um store de cache pode remover todos os itens desse store, você deve configurar o armazenamento de overflow do SQS para usar um store de cache dedicado ao habilitar essa opção.

<a name="other-driver-prerequisites"></a>
#### Outros Pré-requisitos de Drivers

As dependências a seguir são necessárias para os drivers de fila listados. Essas dependências podem ser instaladas por meio do gerenciador de pacotes Composer:

<div class="content-list" markdown="1">

- Amazon SQS: `aws/aws-sdk-php ~3.0`
- Beanstalkd: `pda/pheanstalk ^7.0|^8.0`
- Redis: `predis/predis ~3.0` ou a extensão PHP phpredis
- [MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/queues/): `mongodb/laravel-mongodb`

</div>

<a name="creating-jobs"></a>
## Criando Jobs

<a name="generating-job-classes"></a>
### Gerando Classes de Job

Por padrão, todos os jobs enfileiráveis da sua aplicação ficam armazenados no diretório `app/Jobs`. Se o diretório `app/Jobs` não existir, ele será criado quando você executar o comando Artisan `make:job`:

```shell
php artisan make:job ProcessPodcast
```

A classe gerada implementará a interface `Illuminate\Contracts\Queue\ShouldQueue`, indicando ao Laravel que o job deve ser enviado para a fila para ser executado de forma assíncrona.

> [!NOTE]
> Os stubs de job podem ser personalizados usando a [publicação de stubs](/docs/{{version}}/artisan#stub-customization).

<a name="class-structure"></a>
### Estrutura da Classe

As classes de job são muito simples, normalmente contendo apenas um método `handle` invocado quando o job é processado pela fila. Para começar, vamos dar uma olhada em uma classe de job de exemplo. Neste exemplo, vamos supor que gerenciamos um serviço de publicação de podcasts e precisamos processar os arquivos de podcast enviados antes que eles sejam publicados:

```php
<?php

namespace App\Jobs;

use App\Models\Podcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Crie uma nova instância de job
     */
    public function __construct(
        public Podcast $podcast,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(AudioProcessor $processor): void
    {
        // Processe o podcast enviado
    }
}
```

Neste exemplo, observe que pudemos passar um [model Eloquent](/docs/{{version}}/eloquent) diretamente para o construtor do job enfileirado. Por causa da trait `Queueable` usada pelo job, os models Eloquent e seus relacionamentos carregados serão serializados e desserializados de forma transparente durante o processamento do job.

Se seu job enfileirado aceitar um model Eloquent no construtor, apenas o identificador do model será serializado na fila. Quando o job for realmente tratado, o sistema de filas recuperará automaticamente a instância completa do model e seus relacionamentos carregados do banco de dados. Essa abordagem de serialização de models permite enviar payloads de job muito menores ao seu driver de fila.

<a name="handle-method-dependency-injection"></a>
#### Injeção de Dependência no Método `handle`

O método `handle` é invocado quando o job é processado pela fila. Observe que podemos usar type-hint de dependências no método `handle` do job. O [service container](/docs/{{version}}/container) do Laravel injeta automaticamente essas dependências.

Se você quiser ter controle total sobre como o container injeta dependências no método `handle`, pode usar o método `bindMethod` do container. O método `bindMethod` aceita um callback que recebe o job e o container. Dentro do callback, você está livre para invocar o método `handle` como desejar. Normalmente, você deve chamar esse método a partir do método `boot` do seu [service provider](/docs/{{version}}/providers) `App\Providers\AppServiceProvider`:

```php
use App\Jobs\ProcessPodcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Foundation\Application;

$this->app->bindMethod([ProcessPodcast::class, 'handle'], function (ProcessPodcast $job, Application $app) {
    return $job->handle($app->make(AudioProcessor::class));
});
```

> [!WARNING]
> Dados binários, como o conteúdo bruto de uma imagem, devem ser passados pela função `base64_encode` antes de serem passados a um job enfileirado. Caso contrário, o job pode não ser serializado corretamente para JSON ao ser colocado na fila.

<a name="handling-relationships"></a>
#### Relacionamentos Enfileirados

Como todos os relacionamentos carregados de models Eloquent também são serializados quando um job é enfileirado, a string serializada do job pode às vezes ficar bastante grande. Além disso, quando um job é desserializado e os relacionamentos do model são recuperados novamente do banco de dados, eles serão recuperados em sua totalidade. Quaisquer restrições de relacionamento anteriores aplicadas antes que o model fosse serializado durante o processo de enfileiramento do job não serão aplicadas quando o job for desserializado. Portanto, se você quiser trabalhar com um subconjunto de um determinado relacionamento, deve restringir novamente esse relacionamento dentro do seu job enfileirado.

Para evitar que relacionamentos sejam serializados, você pode chamar o método `withoutRelations` no model ao definir um valor de propriedade. Esse método retornará uma instância do model sem seus relacionamentos carregados:

```php
/**
 * Create a new job instance.
 */
public function __construct(
    Podcast $podcast,
) {
    $this->podcast = $podcast->withoutRelations();
}
```

Se você precisar remover apenas relacionamentos específicos mantendo o restante, pode usar o método `withoutRelation`:

```php
$this->podcast = $podcast->withoutRelation('comments');
```

Se você estiver usando a [promoção de propriedades do construtor do PHP](https://www.php.net/manual/en/language.oop5.decon.php#language.oop5.decon.constructor.promotion) e quiser indicar que um model Eloquent não deve ter seus relacionamentos serializados, pode usar o atributo `WithoutRelations`:

```php
use Illuminate\Queue\Attributes\WithoutRelations;

/**
 * Crie uma nova instância de job
 */
public function __construct(
    #[WithoutRelations]
    public Podcast $podcast,
) {}
```

Por conveniência, se você quiser serializar todos os models sem relacionamentos, pode aplicar o atributo `WithoutRelations` a toda a classe em vez de aplicá-lo a cada model:

```php
<?php

namespace App\Jobs;

use App\Models\DistributionPlatform;
use App\Models\Podcast;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\WithoutRelations;

#[WithoutRelations]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Crie uma nova instância de job
     */
    public function __construct(
        public Podcast $podcast,
        public DistributionPlatform $platform,
    ) {}
}
```

Se um job receber uma coleção ou array de models Eloquent em vez de um único model, os models dentro dessa coleção não terão seus relacionamentos restaurados quando o job for desserializado e executado. Isso evita o uso excessivo de recursos em jobs que lidam com um grande número de models.

<a name="unique-jobs"></a>
### Jobs Únicos

> [!WARNING]
> Jobs únicos requerem um driver de cache que suporte [locks](/docs/{{version}}/cache#atomic-locks). Atualmente, os drivers de cache `memcached`, `redis`, `dynamodb`, `database`, `file` e `array` suportam locks atômicos.

> [!WARNING]
> Restrições de jobs únicos não se aplicam a jobs dentro de lotes.

Às vezes, você pode querer garantir que apenas uma instância de um job específico esteja na fila em qualquer momento. Para isso, você pode implementar a interface `ShouldBeUnique` na sua classe de job. Essa interface não exige que você defina nenhum método adicional na sua classe:

```php
<?php

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUnique;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    // ...
}
```

No exemplo acima, o job `UpdateSearchIndex` é único. Portanto, o job não será despachado se outra instância do job já estiver na fila e ainda não tiver concluído o processamento.

Em certos casos, você pode querer definir uma "chave" específica que torna o job único ou pode querer especificar um timeout além do qual o job deixa de ser único. Para isso, você pode usar o atributo `UniqueFor` e definir um método `uniqueId` na sua classe de job:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Queue\Attributes\UniqueFor;

#[UniqueFor(3600)]
class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    /**
     * A instância do produto
     *
     * @var \App\Models\Product
     */
    public $product;

    /**
     * Obtenha o ID exclusivo do job
     */
    public function uniqueId(): string
    {
        return $this->product->id;
    }
}
```
No exemplo acima, o job `UpdateSearchIndex` é único por um ID de produto. Portanto, qualquer novo despacho do job com o mesmo ID de produto será ignorado até que o job existente conclua o processamento. Além disso, se o job existente não for processado dentro de uma hora, o lock único será liberado e outro job com a mesma chave única poderá ser despachado para a fila.

> [!WARNING]
> Se sua aplicação despachar jobs de vários servidores web ou contêineres, você deve garantir que todos os seus servidores estejam se comunicando com o mesmo servidor de cache central para que o Laravel possa determinar com precisão se um job é único.

<a name="keeping-jobs-unique-until-processing-begins"></a>
#### Mantendo Jobs Únicos Até o Processamento Começar

Por padrão, jobs únicos são "desbloqueados" após um job concluir o processamento ou falhar em todas as suas novas tentativas. No entanto, pode haver situações em que você gostaria que seu job fosse desbloqueado imediatamente antes de ser processado. Para isso, seu job deve implementar o contrato `ShouldBeUniqueUntilProcessing` em vez do contrato `ShouldBeUnique`:

```php
<?php

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUniqueUntilProcessing;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUniqueUntilProcessing
{
    // ...
}
```

<a name="unique-job-locks"></a>
#### Locks de Jobs Únicos

Nos bastidores, quando um job `ShouldBeUnique` é despachado, o Laravel tenta adquirir um [lock](/docs/{{version}}/cache#atomic-locks) com a chave `uniqueId`. Se o lock já estiver mantido, o job não será despachado. Esse lock é liberado quando o job conclui o processamento ou falha em todas as suas novas tentativas. Por padrão, o Laravel usará o driver de cache padrão para obter esse lock. No entanto, se você quiser usar outro driver para adquirir o lock, pode definir um método `uniqueVia` que retorna o driver de cache que deve ser usado:

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    // ...

    /**
     * Obtenha o driver de cache para o lock exclusivo do job
     */
    public function uniqueVia(): Repository
    {
        return Cache::driver('redis');
    }
}
```

> [!NOTE]
> Se você precisar apenas limitar o processamento simultâneo de um job, use em vez disso o job middleware [WithoutOverlapping](/docs/{{version}}/queues#preventing-job-overlaps).

<a name="debounced-jobs"></a>
### Jobs com Debounce

Às vezes, você pode querer garantir que, quando o mesmo job é despachado muitas vezes em um curto intervalo, apenas o despacho mais recente seja realmente executado. Para isso, você pode adicionar o atributo `DebounceFor` ao seu job:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\DebounceFor;

#[DebounceFor(30)]
class UpdateSearchIndex implements ShouldQueue
{
    use Queueable;

    /**
     * Crie uma nova instância de job
     */
    public function __construct(public int $productId)
    {
    }

    /**
     * Obtenha o ID de debounce do job
     */
    public function debounceId(): string
    {
        return (string) $this->productId;
    }
}
```

No exemplo acima, despachar repetidamente `UpdateSearchIndex` para o mesmo produto dentro de `30` segundos aplicará debounce ao job, de modo que apenas o despacho mais recente seja executado.

Se você quiser limitar por quanto tempo um job frequentemente redespachado pode ser adiado, pode fornecer o argumento `maxWait` ao atributo `DebounceFor`:

```php
#[DebounceFor(30, maxWait: 120)]
class UpdateSearchIndex implements ShouldQueue
{
    use Queueable;

    // ...
}
```

Você pode personalizar o store de cache usado para o rastreamento de debounce definindo um método `debounceVia` no seu job:

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

public function debounceVia(): Repository
{
    return Cache::driver('redis');
}
```

Se um job com debounce for substituído por um despacho mais recente, o Laravel despachará o evento `Illuminate\Queue\Events\JobDebounced` e removerá o job substituído da fila.

> [!WARNING]
> Jobs com debounce e jobs únicos são mutuamente exclusivos. Um job que usa o atributo `DebounceFor` não deve implementar `ShouldBeUnique`.

> [!WARNING]
> Se sua aplicação despachar jobs com debounce de vários servidores web ou contêineres, você deve garantir que todos os seus servidores estejam se comunicando com o mesmo servidor de cache central.

<a name="encrypted-jobs"></a>
### Jobs Criptografados

O Laravel permite garantir a privacidade e a integridade dos dados de um job por meio da [criptografia](/docs/{{version}}/encryption). Para começar, basta adicionar a interface `ShouldBeEncrypted` à classe do job. Depois que essa interface for adicionada à classe, o Laravel criptografará automaticamente seu job antes de enviá-lo para uma fila:

```php
<?php

use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;

class UpdateSearchIndex implements ShouldQueue, ShouldBeEncrypted
{
    // ...
}
```

<a name="job-middleware"></a>
## Middleware de Jobs

Os job middleware permitem envolver a execução de jobs enfileirados com lógica personalizada, reduzindo o código repetitivo nos próprios jobs. Por exemplo, considere o método `handle` a seguir, que usa os recursos de limitação de taxa do Redis do Laravel para permitir que apenas um job seja processado a cada cinco segundos:

```php
use Illuminate\Support\Facades\Redis;

/**
 * Execute the job.
 */
public function handle(): void
{
    Redis::throttle('key')->block(0)->allow(1)->every(5)->then(function () {
        info('Lock obtained...');

        // Handle job...
    }, function () {
        // Could not obtain lock...

        return $this->release(5);
    });
}
```

Embora esse código seja válido, a implementação do método `handle` fica ruidosa, pois está sobrecarregada com lógica de limitação de taxa do Redis. Além disso, essa lógica de limitação de taxa deve ser duplicada para quaisquer outros jobs que queiramos limitar. Em vez de limitar a taxa no método handle, poderíamos definir um job middleware que trata da limitação de taxa:

```php
<?php

namespace App\Jobs\Middleware;

use Closure;
use Illuminate\Support\Facades\Redis;

class RateLimited
{
    /**
     * Processe o job enfileirado
     *
     * @param  \Closure(object): void  $next
     */
    public function handle(object $job, Closure $next): void
    {
        Redis::throttle('key')
            ->block(0)->allow(1)->every(5)
            ->then(function () use ($job, $next) {
                // Lock obtained...

                $next($job);
            }, function () use ($job) {
                // Could not obtain lock...

                $job->release(5);
            });
    }
}
```

Como você pode ver, assim como os [middlewares de rotas](/docs/{{version}}/middleware), os job middleware recebem o job sendo processado e um callback que deve ser invocado para continuar o processamento do job.

Você pode gerar uma nova classe de job middleware usando o comando Artisan `make:job-middleware`. Depois de criar job middleware, eles podem ser anexados a um job retornando-os do método `middleware` do job. Esse método não existe em jobs gerados pelo comando Artisan `make:job`, então você precisará adicioná-lo manualmente à sua classe de job:

```php
use App\Jobs\Middleware\RateLimited;

/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new RateLimited];
}
```

> [!NOTE]
> Os job middleware também podem ser atribuídos a [listeners de eventos enfileirados](/docs/{{version}}/events#queued-event-listeners), [mailables](/docs/{{version}}/mail#queueing-mail) e [notificações](/docs/{{version}}/notifications#queueing-notifications).

<a name="rate-limiting"></a>
### Limitação de Taxa

Embora tenhamos acabado de demonstrar como escrever seu próprio job middleware de limitação de taxa, o Laravel na verdade inclui um middleware de limitação de taxa que você pode utilizar para limitar jobs. Como os [limitadores de taxa de rotas](/docs/{{version}}/routing#defining-rate-limiters), os limitadores de taxa de jobs são definidos usando o método `for` da facade `RateLimiter`.

Por exemplo, você pode querer permitir que os usuários façam backup de seus dados uma vez por hora, sem impor tal limite aos clientes premium. Para isso, você pode definir um `RateLimiter` no método `boot` do seu `AppServiceProvider`:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    RateLimiter::for('backups', function (object $job) {
        return $job->user->vipCustomer()
            ? Limit::none()
            : Limit::perHour(1)->by($job->user->id);
    });
}
```

No exemplo acima, definimos um limite de taxa por hora; no entanto, você pode facilmente definir um limite de taxa baseado em minutos usando o método `perMinute`. Além disso, você pode passar qualquer valor desejado ao método `by` do limite de taxa; no entanto, esse valor é usado mais frequentemente para segmentar limites de taxa por cliente:

```php
return Limit::perMinute(50)->by($job->user->id);
```

Depois de definir seu limite de taxa, você pode anexar o limitador de taxa ao seu job usando o middleware `Illuminate\Queue\Middleware\RateLimited`. Cada vez que o job exceder o limite de taxa, esse middleware liberará o job de volta para a fila com um atraso apropriado baseado na duração do limite de taxa:

```php
use Illuminate\Queue\Middleware\RateLimited;

/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new RateLimited('backups')];
}
```

Liberar um job com limite de taxa de volta para a fila ainda incrementará o número total de `attempts` do job. Você pode querer ajustar os atributos `Tries` e `MaxExceptions` da sua classe de job de acordo. Ou pode querer usar o [método retryUntil](#time-based-attempts) para definir o tempo até quando o job não deve mais ser tentado.

Usando o método `releaseAfter`, você também pode especificar o número de segundos que devem transcorrer antes que o job liberado seja tentado novamente:

```php
/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new RateLimited('backups'))->releaseAfter(60)];
}
```

Se você não quiser que um job seja tentado novamente quando estiver com limite de taxa, pode usar o método `dontRelease`:

```php
/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new RateLimited('backups'))->dontRelease()];
}
```

<a name="rate-limiting-with-redis"></a>
#### Limitação de Taxa com Redis

Se você estiver usando o Redis, pode usar o middleware `Illuminate\Queue\Middleware\RateLimitedWithRedis`, que é ajustado para o Redis e mais eficiente do que o middleware básico de limitação de taxa:

```php
use Illuminate\Queue\Middleware\RateLimitedWithRedis;

public function middleware(): array
{
    return [new RateLimitedWithRedis('backups')];
}
```

O método `connection` pode ser usado para especificar qual conexão Redis o middleware deve usar:

```php
return [(new RateLimitedWithRedis('backups'))->connection('limiter')];
```

<a name="preventing-job-overlaps"></a>
### Prevenindo Sobreposições de Jobs

O Laravel inclui um middleware `Illuminate\Queue\Middleware\WithoutOverlapping` que permite prevenir sobreposições de jobs com base em uma chave arbitrária. Isso pode ser útil quando um job enfileirado está modificando um recurso que só deve ser modificado por um job por vez.

Por exemplo, imagine que você tem um job enfileirado que atualiza a pontuação de crédito de um usuário e quer prevenir sobreposições de jobs de atualização de pontuação de crédito para o mesmo ID de usuário. Para isso, você pode retornar o middleware `WithoutOverlapping` do método `middleware` do seu job:

```php
use Illuminate\Queue\Middleware\WithoutOverlapping;

/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new WithoutOverlapping($this->user->id)];
}
```

Liberar um job sobreposto de volta para a fila ainda incrementará o número total de tentativas do job. Você pode querer ajustar os atributos `Tries` e `MaxExceptions` da sua classe de job de acordo. Por exemplo, manter `Tries` como 1, como é por padrão, impediria que qualquer job sobreposto fosse tentado novamente posteriormente.

Quaisquer jobs sobrepostos do mesmo tipo serão liberados de volta para a fila. Você também pode especificar o número de segundos que devem transcorrer antes que o job liberado seja tentado novamente:

```php
/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->releaseAfter(60)];
}
```

Se você quiser excluir imediatamente quaisquer jobs sobrepostos para que eles não sejam tentados novamente, pode usar o método `dontRelease`:

```php
/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->dontRelease()];
}
```

O middleware `WithoutOverlapping` funciona com base no recurso de lock atômico do Laravel. Às vezes, seu job pode falhar ou ter timeout inesperadamente de forma que o lock não seja liberado. Portanto, você pode definir explicitamente um tempo de expiração do lock usando o método `expireAfter`. Por exemplo, o exemplo abaixo instruirá o Laravel a liberar o lock `WithoutOverlapping` três minutos após o início do processamento do job:

```php
/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->expireAfter(180)];
}
```

> [!WARNING]
> O middleware `WithoutOverlapping` requer um driver de cache que suporte [locks](/docs/{{version}}/cache#atomic-locks). Atualmente, os drivers de cache `memcached`, `redis`, `dynamodb`, `database`, `file` e `array` suportam locks atômicos.

<a name="sharing-lock-keys"></a>
#### Compartilhando Chaves de Lock entre Classes de Job

Por padrão, o middleware `WithoutOverlapping` impedirá apenas jobs sobrepostos da mesma classe. Portanto, embora duas classes de job diferentes possam usar a mesma chave de lock, elas não serão impedidas de se sobrepor. No entanto, você pode instruir o Laravel a aplicar a chave entre classes de job usando o método `shared`:

```php
use Illuminate\Queue\Middleware\WithoutOverlapping;

class ProviderIsDown
{
    // ...

    public function middleware(): array
    {
        return [
            (new WithoutOverlapping("status:{$this->provider}"))->shared(),
        ];
    }
}

class ProviderIsUp
{
    // ...

    public function middleware(): array
    {
        return [
            (new WithoutOverlapping("status:{$this->provider}"))->shared(),
        ];
    }
}
```

<a name="throttling-exceptions"></a>
### Limitando Exceções

O Laravel inclui um middleware `Illuminate\Queue\Middleware\ThrottlesExceptions` que permite limitar exceções. Depois que o job lança um determinado número de exceções, todas as tentativas subsequentes de executar o job são adiadas até que um intervalo de tempo especificado transcorra. Esse middleware é particularmente útil para jobs que interagem com serviços de terceiros instáveis.

Por exemplo, imagine um job enfileirado que interage com uma API de terceiros que começa a lançar exceções. Para limitar exceções, você pode retornar o middleware `ThrottlesExceptions` do método `middleware` do seu job. Normalmente, esse middleware deve ser combinado com um job que implementa [tentativas baseadas em tempo](#time-based-attempts):

```php
use DateTime;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new ThrottlesExceptions(10, 5 * 60)];
}

/**
 * Determine o momento em que o job deve atingir o timeout
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 30);
}
```

O primeiro argumento do construtor aceito pelo middleware é o número de exceções que o job pode lançar antes de ser limitado, enquanto o segundo argumento do construtor é o número de segundos que devem transcorrer antes que o job seja tentado novamente depois de limitado. No exemplo de código acima, se o job lançar 10 exceções consecutivas, aguardaremos 5 minutos antes de tentar o job novamente, respeitando o limite de tempo de 30 minutos.

Quando um job lança uma exceção, mas o limite de exceções ainda não foi atingido, o job normalmente será tentado novamente imediatamente. No entanto, você pode especificar o número de minutos que esse job deve ser adiado chamando o método `backoff` ao anexar o middleware ao job:

```php
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 5 * 60))->backoff(5)];
}
```

O método `backoff` também aceita uma closure que recebe a exceção lançada, permitindo determinar o atraso dinamicamente:

```php
use App\Exceptions\RateLimitedException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;
use Throwable;

/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 5 * 60))->backoff(
        fn (Throwable $throwable) => $throwable instanceof RateLimitedException
            ? $throwable->retryAfterMinutes()
            : 5
    )];
}
```

Internamente, esse middleware usa o sistema de cache do Laravel para implementar a limitação de taxa, e o nome da classe do job é utilizado como a "chave" do cache. Você pode substituir essa chave chamando o método `by` ao anexar o middleware ao seu job. Isso pode ser útil se você tiver vários jobs interagindo com o mesmo serviço de terceiros e quiser que eles compartilhem um "bucket" comum de limitação, garantindo que respeitem um único limite compartilhado:

```php
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->by('key')];
}
```

Por padrão, esse middleware limitará todas as exceções. Você pode modificar esse comportamento invocando o método `when` ao anexar o middleware ao seu job. A exceção só será limitada se a closure fornecida ao método `when` retornar `true`:

```php
use Illuminate\Http\Client\HttpClientException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->when(
        fn (Throwable $throwable) => $throwable instanceof HttpClientException
    )];
}
```

Diferentemente do método `when`, que libera o job de volta para a fila ou lança uma exceção, o método `deleteWhen` permite excluir o job por completo quando uma determinada exceção ocorre:

```php
use App\Exceptions\CustomerDeletedException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(2, 10 * 60))->deleteWhen(CustomerDeletedException::class)];
}
```

Se você quiser que as exceções limitadas sejam relatadas ao manipulador de exceções da sua aplicação, pode fazê-lo invocando o método `report` ao anexar o middleware ao seu job. Opcionalmente, você pode fornecer uma closure ao método `report` e a exceção só será relatada se a closure fornecida retornar `true`:

```php
use Illuminate\Http\Client\HttpClientException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtenha o middleware pelo qual o job deve passar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->report(
        fn (Throwable $throwable) => $throwable instanceof HttpClientException
    )];
}
```

<a name="throttling-exceptions-with-redis"></a>
#### Limitando Exceções com Redis

Se você estiver usando o Redis, pode usar o middleware `Illuminate\Queue\Middleware\ThrottlesExceptionsWithRedis`, que é ajustado para o Redis e mais eficiente do que o middleware básico de limitação de exceções:

```php
use Illuminate\Queue\Middleware\ThrottlesExceptionsWithRedis;

public function middleware(): array
{
    return [new ThrottlesExceptionsWithRedis(10, 10 * 60)];
}
```

O método `connection` pode ser usado para especificar qual conexão Redis o middleware deve usar:

```php
return [(new ThrottlesExceptionsWithRedis(10, 10 * 60))->connection('limiter')];
```

<a name="releasing-jobs"></a>
### Liberando Jobs

O middleware `Release` permite liberar um job de volta para a fila sem executá-lo. O método `Release::when` liberará o job se a condição dada for avaliada como `true`, enquanto o método `Release::unless` liberará o job se a condição for avaliada como `false`:

```php
use Illuminate\Queue\Middleware\Release;

/**
 * Obtenha o middleware pelo qual o job deve passar
 */
public function middleware(): array
{
    return [
        Release::when($condition, releaseAfter: 60),
    ];
}
```

Liberar um job de volta para a fila ainda incrementará o número total de tentativas do job. Você pode querer ajustar os atributos `Tries` e `MaxExceptions` da sua classe de job de acordo.

Você também pode passar uma `Closure` aos métodos `when` e `unless` para uma avaliação condicional mais complexa:

```php
use Illuminate\Queue\Middleware\Release;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [
        Release::when(function (): bool {
            return ! $this->order->isPaid();
        }, releaseAfter: 60),
    ];
}
```

<a name="skipping-jobs"></a>
### Ignorando Jobs

O middleware `Skip` permite especificar que um job deve ser ignorado / excluído sem precisar modificar a lógica do job. O método `Skip::when` excluirá o job se a condição dada for avaliada como `true`, enquanto o método `Skip::unless` excluirá o job se a condição for avaliada como `false`:

```php
use Illuminate\Queue\Middleware\Skip;

/**
 * Obtenha o middleware pelo qual o job deve passar
 */
public function middleware(): array
{
    return [
        Skip::when($condition),
    ];
}
```

Você também pode passar uma `Closure` aos métodos `when` e `unless` para uma avaliação condicional mais complexa:

```php
use Illuminate\Queue\Middleware\Skip;

/**
 * Obtenha o middleware pelo qual o job deve passar
 */
public function middleware(): array
{
    return [
        Skip::when(function (): bool {
            return $this->shouldSkip();
        }),
    ];
}
```

<a name="dispatching-jobs"></a>
## Despachando Jobs

Depois de escrever sua classe de job, você pode despachá-la usando o método `dispatch` no próprio job. Os argumentos passados ao método `dispatch` serão fornecidos ao construtor do job:

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Armazene um novo podcast
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // ...

        ProcessPodcast::dispatch($podcast);

        return redirect('/podcasts');
    }
}
```

Se você quiser despachar um job condicionalmente, pode usar os métodos `dispatchIf` e `dispatchUnless`:

```php
ProcessPodcast::dispatchIf($accountActive, $podcast);

ProcessPodcast::dispatchUnless($accountSuspended, $podcast);
```

Em novas aplicações Laravel, a conexão `database` é definida como a fila padrão. Você pode especificar uma conexão de fila padrão diferente alterando a variável de ambiente `QUEUE_CONNECTION` no arquivo `.env` da sua aplicação.

<a name="delayed-dispatching"></a>
### Despacho com Atraso

Se você quiser especificar que um job não deve ficar imediatamente disponível para processamento por um worker de fila, pode usar o método `delay` ao despachar o job. Por exemplo, vamos especificar que um job não deve ficar disponível para processamento até 10 minutos após ser despachado:

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Armazene um novo podcast
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // ...

        ProcessPodcast::dispatch($podcast)
            ->delay(now()->plus(minutes: 10));

        return redirect('/podcasts');
    }
}
```

Em alguns casos, jobs podem ter um atraso padrão configurado. Se você precisar ignorar esse atraso e despachar um job para processamento imediato, pode usar o método `withoutDelay`:

```php
ProcessPodcast::dispatch($podcast)->withoutDelay();
```

> [!WARNING]
> O serviço de fila Amazon SQS tem um tempo máximo de atraso de 15 minutos.

<a name="synchronous-dispatching"></a>
### Despacho Síncrono

Se você quiser despachar um job imediatamente (de forma síncrona), pode usar o método `dispatchSync`. Ao usar esse método, o job não será enfileirado e será executado imediatamente dentro do processo atual:

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Armazene um novo podcast
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatchSync($podcast);

        return redirect('/podcasts');
    }
}
```

<a name="deferred-dispatching"></a>
#### Despacho Diferido

Usando o despacho síncrono diferido, você pode despachar um job para ser processado durante o processo atual, mas depois que a resposta HTTP tiver sido enviada ao usuário. Isso permite processar jobs "enfileirados" de forma síncrona sem deixar a experiência do usuário na sua aplicação mais lenta. Para adiar a execução de um job síncrono, despache o job para a conexão `deferred`:

```php
RecordDelivery::dispatch($order)->onConnection('deferred');
```

A conexão `deferred` também serve como a [fila de failover](#queue-failover) padrão.

Da mesma forma, a conexão `background` processa jobs depois que a resposta HTTP foi enviada ao usuário; no entanto, o job é processado em um processo PHP criado separadamente, permitindo que o worker PHP-FPM / da aplicação fique disponível para tratar outra requisição HTTP recebida:

```php
RecordDelivery::dispatch($order)->onConnection('background');
```

<a name="bulk-dispatching"></a>
### Despacho em Massa

Se você precisar despachar muitos jobs independentes de uma só vez e não precisar de rastreamento ou callbacks de [lote](#job-batching), pode usar o método `bulk` da facade `Bus`. O Laravel agrupará os jobs pela conexão de fila configurada e pelo nome da fila e enviará cada grupo para a fila apropriada em massa:

```php
use App\Jobs\ProcessUser;
use Illuminate\Support\Facades\Bus;

Bus::bulk(
    $users->map(fn ($user) => new ProcessUser($user))
);
```

<a name="preparing-jobs-before-dispatch"></a>
### Preparando Jobs Antes do Despacho

Se um job precisar preparar ou inspecionar seu estado antes de ser enviado para a fila, o job pode implementar a interface `Illuminate\Contracts\Queue\PreparesForDispatch`. O Laravel invocará o método `prepareForDispatch` do job antes de despachá-lo. Se esse método retornar `false`, o job não será despachado:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\PreparesForDispatch;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Support\Facades\Cache;

class SyncPodcasts implements PreparesForDispatch, ShouldQueue
{
    use Queueable;

    /**
     * Crie uma nova instância de job
     */
    public function __construct(
        public array $podcastIds,
    ) {}

    /**
     * Prepare o job antes do despacho
     */
    public function prepareForDispatch(): bool
    {
        return collect($this->podcastIds)
            ->reject(fn (int $id) => Cache::has("podcast-syncing:{$id}"))
            ->isNotEmpty();
    }
}
```

<a name="jobs-and-database-transactions"></a>
### Jobs e Transações de Banco de Dados

Embora seja perfeitamente aceitável despachar jobs dentro de transações de banco de dados, você deve tomar cuidado especial para garantir que seu job realmente possa ser executado com sucesso. Ao despachar um job dentro de uma transação, é possível que o job seja processado por um worker antes que a transação principal tenha sido confirmada. Quando isso acontece, quaisquer atualizações feitas em models ou registros de banco de dados durante as transações de banco de dados podem ainda não estar refletidas no banco de dados. Além disso, quaisquer models ou registros de banco de dados criados dentro das transações podem não existir no banco de dados.

Felizmente, o Laravel fornece vários métodos para contornar esse problema. Primeiro, você pode definir a opção de conexão `after_commit` no array de configuração da sua conexão de fila:

```php
'redis' => [
    'driver' => 'redis',
    // ...
    'after_commit' => true,
],
```

Quando a opção `after_commit` for `true`, você pode despachar jobs dentro de transações de banco de dados; no entanto, o Laravel aguardará até que as transações de banco de dados principais abertas tenham sido confirmadas antes de despachar realmente o job. É claro que, se nenhuma transação de banco de dados estiver aberta no momento, o job será despachado imediatamente.

Se uma transação for revertida devido a uma exceção que ocorra durante a transação, os jobs despachados durante essa transação serão descartados.

> [!NOTE]
> Definir a opção de configuração `after_commit` como `true` também fará com que quaisquer listeners de eventos enfileirados, mailables, notificações e eventos de broadcast sejam despachados após todas as transações de banco de dados abertas terem sido confirmadas.

<a name="specifying-commit-dispatch-behavior-inline"></a>
#### Especificando o Comportamento de Despacho após Commit Inline

Se você não definir a opção de configuração de conexão de fila `after_commit` como `true`, ainda pode indicar que um job específico deve ser despachado após todas as transações de banco de dados abertas terem sido confirmadas. Para isso, você pode encadear o método `afterCommit` à sua operação de despacho:

```php
use App\Jobs\ProcessPodcast;

ProcessPodcast::dispatch($podcast)->afterCommit();
```

Da mesma forma, se a opção de configuração `after_commit` estiver definida como `true`, você pode indicar que um job específico deve ser despachado imediatamente, sem esperar que quaisquer transações de banco de dados abertas sejam confirmadas:

```php
ProcessPodcast::dispatch($podcast)->beforeCommit();
```

<a name="job-chaining"></a>
### Encadeamento de Jobs

O encadeamento de jobs permite especificar uma lista de jobs enfileirados que devem ser executados em sequência após o job principal ter sido executado com sucesso. Se um job da sequência falhar, os demais jobs não serão executados. Para executar um encadeamento de jobs enfileirados, você pode usar o método `chain` fornecido pela facade `Bus`. O barramento de comandos do Laravel é um componente de nível mais baixo sobre o qual o despacho de jobs enfileirados é construído:

```php
use App\Jobs\OptimizePodcast;
use App\Jobs\ProcessPodcast;
use App\Jobs\ReleasePodcast;
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->dispatch();
```

Além de encadear instâncias de classes de job, você também pode encadear closures:

```php
Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    function () {
        Podcast::update(/* ... */);
    },
])->dispatch();
```

> [!WARNING]
> Excluir jobs usando o método `$this->delete()` dentro do job não impedirá que jobs encadeados sejam processados. O encadeamento só deixará de ser executado se um job do encadeamento falhar.

<a name="chain-connection-queue"></a>
#### Conexão e Fila do Encadeamento

Se você quiser especificar a conexão e a fila que devem ser usadas para os jobs encadeados, pode usar os métodos `onConnection` e `onQueue`. Esses métodos especificam a conexão de fila e o nome da fila que devem ser usados, a menos que o job enfileirado seja explicitamente atribuído a uma conexão / fila diferente:

```php
Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->onConnection('redis')->onQueue('podcasts')->dispatch();
```

<a name="adding-jobs-to-the-chain"></a>
#### Adicionando Jobs ao Encadeamento

Ocasionalmente, você pode precisar adicionar um job ao início ou ao final de um encadeamento de jobs existente a partir de outro job desse encadeamento. Para isso, você pode usar os métodos `prependToChain` e `appendToChain`:

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    // Adicione ao início da cadeia atual, execute o job imediatamente após o job atual
    $this->prependToChain(new TranscribePodcast);

    // Append to the current chain, run job at end of chain...
    $this->appendToChain(new TranscribePodcast);
}
```

<a name="chain-failures"></a>
#### Falhas no Encadeamento

Ao encadear jobs, você pode usar o método `catch` para especificar uma closure que deve ser invocada se um job do encadeamento falhar. O callback fornecido receberá a instância `Throwable` que causou a falha do job:

```php
use Illuminate\Support\Facades\Bus;
use Throwable;

Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->catch(function (Throwable $e) {
    // Um job dentro da cadeia falhou
})->dispatch();
```

> [!WARNING]
> Como os callbacks de encadeamento são serializados e executados posteriormente pela fila do Laravel, você não deve usar a variável `$this` dentro dos callbacks de encadeamento.

<a name="customizing-the-queue-and-connection"></a>
### Personalizando a Fila e a Conexão

<a name="dispatching-to-a-particular-queue"></a>
#### Despachando para uma Fila Específica

Ao enviar jobs para filas diferentes, você pode "categorizar" seus jobs enfileirados e até priorizar quantos workers atribui a várias filas. Lembre-se de que isso não envia jobs para "conexões" de fila diferentes, como definidas no seu arquivo de configuração de fila, mas apenas para filas específicas dentro de uma única conexão. Para especificar a fila, use o método `onQueue` ao despachar o job:

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Armazene um novo podcast
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatch($podcast)->onQueue('processing');

        return redirect('/podcasts');
    }
}
```

Como alternativa, você pode especificar a fila do job chamando o método `onQueue` dentro do construtor do job:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Crie uma nova instância de job
     */
    public function __construct()
    {
        $this->onQueue('processing');
    }
}
```

<a name="dispatching-to-a-particular-connection"></a>
#### Despachando para uma Conexão Específica

Se sua aplicação interagir com várias conexões de fila, você pode especificar para qual conexão enviar um job usando o método `onConnection`:

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Armazene um novo podcast
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatch($podcast)->onConnection('sqs');

        return redirect('/podcasts');
    }
}
```

Você pode encadear os métodos `onConnection` e `onQueue` para especificar a conexão e a fila de um job:

```php
ProcessPodcast::dispatch($podcast)
    ->onConnection('sqs')
    ->onQueue('processing');
```

Como alternativa, você pode especificar a conexão do job chamando o método `onConnection` dentro do construtor do job:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Crie uma nova instância de job
     */
    public function __construct()
    {
        $this->onConnection('sqs');
    }
}
```

<a name="queue-routing"></a>
#### Roteamento de Filas

Você pode usar o método `route` da facade `Queue` para definir uma conexão e fila padrão para classes de job específicas. Isso é útil quando você quer garantir que determinados jobs sempre usem filas específicas sem precisar especificar a conexão ou a fila no job.

Além de rotear classes de job específicas, você também pode passar uma interface, trait ou classe pai ao método `route`. Ao fazer isso, qualquer job que implemente a interface, use a trait ou estenda a classe pai usará automaticamente a conexão e a fila configuradas.

Normalmente, você deve chamar o método `route` a partir do método `boot` de um service provider:

```php
use App\Concerns\RequiresVideo;
use App\Jobs\ProcessPodcast;
use App\Jobs\ProcessVideo;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Support\Facades\Queue;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Queue::route(ProcessPodcast::class, connection: 'redis', queue: 'podcasts');
    Queue::route(RequiresVideo::class, queue: 'video');
    Queue::route(ShouldBroadcast::class, queue: 'events');
}
```

Quando uma conexão é especificada sem uma fila, o job será enviado para a fila padrão:

```php
Queue::route(ProcessPodcast::class, connection: 'redis');
```

Você também pode rotear várias classes de job de uma só vez passando um array ao método `route`:

```php
Queue::route([
    ProcessPodcast::class => ['redis', 'podcasts'], // Connection and queue
    ProcessVideo::class => 'videos', // Queue only (uses default connection)
]);
```

> [!NOTE]
> O roteamento de filas ainda pode ser sobrescrito pelo job caso a caso.

Você pode usar o método `forward` para encaminhar jobs de uma fila para outra fila e / ou conexão. Isso é útil quando você precisa alterar a infraestrutura da fila sem modificar jobs individuais ou pontos de despacho:

```php
Queue::forward('reports', 'reports.fifo', 'sqs');
Queue::forward('payments', connection: 'sqs');
Queue::forward('updates', 'notifications');
```

Você também pode encaminhar várias filas de uma só vez passando um array:

```php
Queue::forward([
    'reports' => 'reports.fifo',
    'emails' => 'emails.fifo',
], connection: 'sqs');
```

Uma conexão explícita configurada em um job tem precedência sobre uma conexão encaminhada.

<a name="max-job-attempts-and-timeout"></a>
### Especificando o Número Máximo de Tentativas / Valores de Timeout do Job

<a name="max-attempts"></a>
#### Número Máximo de Tentativas

As tentativas de jobs são um conceito central do sistema de filas do Laravel e sustentam muitos recursos avançados. Embora possam parecer confusas no início, é importante entender como elas funcionam antes de modificar a configuração padrão.

Quando um job é despachado, ele é enviado para a fila. Um worker então o pega e tenta executá-lo. Isso é uma tentativa de execução do job.

No entanto, uma tentativa não significa necessariamente que o método `handle` do job tenha sido executado. As tentativas também podem ser "consumidas" de várias maneiras:

<div class="content-list" markdown="1">

- O job encontra uma exceção não tratada durante a execução.
- O job é liberado manualmente de volta para a fila usando `$this->release()`.
- Middleware como `WithoutOverlapping` ou `RateLimited` falha ao adquirir um lock e libera o job.
- O job estoura o timeout.
- O método `handle` do job é executado e conclui sem lançar uma exceção.

</div>

Você provavelmente não quer continuar tentando um job indefinidamente. Portanto, o Laravel fornece várias maneiras de especificar quantas vezes ou por quanto tempo um job pode ser tentado.

> [!NOTE]
> Por padrão, o Laravel tentará um job apenas uma vez. Se seu job usar middleware como `WithoutOverlapping` ou `RateLimited`, ou se você estiver liberando jobs manualmente, provavelmente precisará aumentar o número de tentativas permitidas por meio da opção `tries`.

Uma abordagem para especificar o número máximo de vezes que um job pode ser tentado é por meio da opção `--tries` na linha de comando do Artisan. Isso se aplicará a todos os jobs processados pelo worker, a menos que o job sendo processado especifique o número de vezes que pode ser tentado:

```shell
php artisan queue:work --tries=3
```

Se um job exceder seu número máximo de tentativas, ele será considerado um job "com falha". Para obter mais informações sobre como tratar jobs com falha, consulte a [documentação de jobs com falha](#dealing-with-failed-jobs). Se `--tries=0` for fornecido ao comando `queue:work`, o job será tentado novamente indefinidamente.

Você pode adotar uma abordagem mais granular definindo o número máximo de vezes que um job pode ser tentado na própria classe de job usando o atributo `Tries`. Se o número máximo de tentativas for especificado no job, ele terá precedência sobre o valor `--tries` fornecido na linha de comando:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Tries;

#[Tries(5)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

Se você precisar de controle dinâmico sobre o número máximo de tentativas de um job específico, pode definir um método `tries` no job:

```php
/**
 * Determine number of times the job may be attempted.
 */
public function tries(): int
{
    return 5;
}
```

<a name="time-based-attempts"></a>
#### Tentativas Baseadas em Tempo

Como alternativa a definir quantas vezes um job pode ser tentado antes de falhar, você pode definir um momento a partir do qual o job não deve mais ser tentado. Isso permite tentar um job qualquer número de vezes dentro de um determinado período. Para definir o momento a partir do qual o job não deve mais ser tentado, adicione um método `retryUntil` à sua classe de job. Esse método deve retornar uma instância `DateTime`:

```php
use DateTime;

/**
 * Determine the time at which the job should timeout.
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 10);
}
```

Se `retryUntil` e `tries` estiverem ambos definidos, o Laravel dá precedência ao método `retryUntil`.

Como alternativa, você pode definir uma janela de nova tentativa relativa usando o atributo `RetryFor` na sua classe de job:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\RetryFor;

#[RetryFor(hours: 1)]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;
}
```

O primeiro argumento especifica a duração em segundos, ou você pode passar os argumentos nomeados `minutes` e `hours`:

```php
#[RetryFor(90)]
#[RetryFor(minutes: 10)]
#[RetryFor(hours: 4)]
#[RetryFor(hours: 1, minutes: 30)]
```

Se um método ou propriedade `retryUntil` estiver definido na classe do job, ela terá precedência sobre o atributo `RetryFor`.

> [!NOTE]
> Você também pode definir um atributo `Tries` ou `RetryFor` ou um método `retryUntil` nos seus [listeners de eventos enfileirados](/docs/{{version}}/events#queued-event-listeners) e [notificações enfileiradas](/docs/{{version}}/notifications#queueing-notifications).

<a name="max-exceptions"></a>
#### Número Máximo de Exceções

Às vezes, você pode querer especificar que um job pode ser tentado muitas vezes, mas deve falhar se as novas tentativas forem acionadas por um determinado número de exceções não tratadas (em vez de ser liberado diretamente pelo método `release`). Para isso, você pode usar os atributos `Tries` e `MaxExceptions` na sua classe de job:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Support\Facades\Redis;

#[Tries(25)]
#[MaxExceptions(3)]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Execute o job
     */
    public function handle(): void
    {
        Redis::throttle('key')->allow(10)->every(60)->then(function () {
            // Lock obtido, processe o podcast
        }, function () {
            // Unable to obtain lock...
            return $this->release(10);
        });
    }
}
```

Neste exemplo, o job é liberado por dez segundos se a aplicação não conseguir obter um lock do Redis e continuará sendo tentado novamente até 25 vezes. No entanto, o job falhará se três exceções não tratadas forem lançadas pelo job.

Por padrão, uma tentativa que termina porque o processo do worker travou ou foi encerrado, como quando fica sem memória, não conta para o número máximo de exceções do job. Se você quiser que essas tentativas contem como uma exceção, pode adicionar o atributo `CountCrashesAsExceptions` à sua classe de job:

```php
use Illuminate\Queue\Attributes\CountCrashesAsExceptions;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;

#[Tries(25)]
#[MaxExceptions(3)]
#[CountCrashesAsExceptions]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

Quando esse atributo está presente, o worker armazena um marcador no cache da sua aplicação enquanto o job está sendo processado. Se o marcador ainda existir quando o job for tentado novamente em seguida, a tentativa anterior é contada como uma exceção.

<a name="stopping-retries-by-exception"></a>
#### Parando Novas Tentativas por Exceção

Às vezes, uma exceção indica que um job enfileirado deve falhar imediatamente em vez de ser liberado para outra tentativa. Você pode configurar tipos de exceção que devem parar as novas tentativas de jobs usando o método de exceções `dontRetry` no arquivo `bootstrap/app.php` da sua aplicação:

```php
use App\Exceptions\InvalidPodcastSourceException;
use Illuminate\Foundation\Configuration\Exceptions;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontRetry([
        InvalidPodcastSourceException::class,
    ]);
})
```

Se você precisar de mais controle sobre quando as novas tentativas devem parar, pode fornecer uma closure ao método `dontRetryWhen`. Quando a closure retorna `true`, o job será marcado como tendo falhado e não será tentado novamente:

```php
use App\Exceptions\PodcastProcessingException;
use Illuminate\Foundation\Configuration\Exceptions;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontRetryWhen(function (PodcastProcessingException $e) {
        return $e->reason() === 'Subscription expired';
    });
})
```

<a name="timeout"></a>
#### Timeout

Muitas vezes, você sabe aproximadamente quanto tempo espera que seus jobs enfileirados demorem. Por esse motivo, o Laravel permite especificar um valor de "timeout". Por padrão, o valor de timeout é de 60 segundos. Se um job estiver sendo processado por mais tempo do que o número de segundos especificado pelo valor de timeout, o worker que está processando o job encerrará com um erro. Normalmente, o worker será reiniciado automaticamente por um [gerenciador de processos configurado no seu servidor](#supervisor-configuration).

O número máximo de segundos que os jobs podem ser executados pode ser especificado usando a opção `--timeout` na linha de comando do Artisan:

```shell
php artisan queue:work --timeout=30
```

Se o job exceder seu número máximo de tentativas ao estourar continuamente o timeout, ele será marcado como tendo falhado.

Você também pode definir o número máximo de segundos que um job deve poder ser executado usando o atributo `Timeout` na classe do job. Se o timeout for especificado no job, ele terá precedência sobre qualquer timeout especificado na linha de comando:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Timeout;

#[Timeout(120)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

Às vezes, processos com bloqueio de E/S, como sockets ou conexões HTTP de saída, podem não respeitar o timeout especificado. Portanto, ao usar esses recursos, você deve sempre tentar especificar um timeout usando suas APIs também. Por exemplo, ao usar [Guzzle](https://docs.guzzlephp.org), você deve sempre especificar um valor de timeout de conexão e de requisição.

> [!WARNING]
> A extensão PHP [PCNTL](https://www.php.net/manual/en/book.pcntl.php) deve estar instalada para poder especificar timeouts de job. Além disso, o valor de "timeout" de um job deve ser sempre menor que seu valor de ["retry after"](#job-expiration). Caso contrário, o job pode ser tentado novamente antes de realmente concluir a execução ou estourar o timeout. A opção `--timeout` não tem efeito quando o comando `queue:work` é invocado com a opção `--once`.

<a name="failing-on-timeout"></a>
#### Falhando em Timeout

Se você quiser indicar que um job deve ser marcado como [com falha](#dealing-with-failed-jobs) em caso de timeout, pode usar o atributo `FailOnTimeout` na classe do job:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\FailOnTimeout;

#[FailOnTimeout]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

> [!NOTE]
> Por padrão, quando um job estoura o timeout, ele consome uma tentativa e é liberado de volta para a fila (se novas tentativas forem permitidas). No entanto, se você configurar o job para falhar em caso de timeout, ele não será tentado novamente, independentemente do valor definido para tries.

<a name="sqs-fifo-and-fair-queues"></a>
### SQS FIFO e Filas Fair

O Laravel suporta filas [Amazon SQS FIFO (First-In-First-Out)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html) e [fair](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fair-queues.html). As filas FIFO permitem processar jobs exatamente na ordem em que foram enviados, garantindo processamento exatamente uma vez por meio da deduplicação de mensagens.

As filas FIFO requerem um ID de grupo de mensagens para determinar quais jobs podem ser processados em paralelo. Jobs com o mesmo ID de grupo são processados sequencialmente, enquanto mensagens com IDs de grupo diferentes podem ser processadas simultaneamente.

O Laravel fornece um método fluente `onGroup` para especificar o ID do grupo de mensagens ao despachar jobs:

```php
ProcessOrder::dispatch($order)
    ->onGroup("customer-{$order->customer_id}");
```

Se você despachar um job para uma fila SQS FIFO sem especificar um grupo de mensagens, o Laravel usará o nome da fila como ID do grupo de mensagens.

As filas SQS FIFO suportam deduplicação de mensagens para garantir processamento exatamente uma vez. Implemente um método `deduplicationId` na sua classe de job para fornecer um ID de deduplicação personalizado:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessSubscriptionRenewal implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Obtenha o ID de deduplicação do job
     */
    public function deduplicationId(): string
    {
        return "renewal-{$this->subscription->id}";
    }
}
```

<a name="fair-queues"></a>
#### Filas Fair

Se você estiver usando uma fila padrão do SQS, definir um grupo de mensagens habilita o enfileiramento justo. Em outras palavras, depois que você atribui grupos, o SQS os usará para manter uma entrega equilibrada entre tenants / cargas de trabalho. Nenhuma configuração adicional do Laravel é necessária.

Em vez de chamar `onGroup` no momento do despacho, você também pode definir um método `messageGroup` diretamente no job:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessOrder implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Obtenha o grupo de mensagens do job
     */
    public function messageGroup(): string
    {
        return "customer-{$this->order->customer_id}";
    }
}
```

<a name="fifo-listeners-mail-and-notifications"></a>
#### Listeners, Mail e Notificações FIFO

Ao utilizar filas FIFO, você também precisará definir grupos de mensagens em listeners, mail e notificações. Como alternativa, você pode despachar instâncias enfileiradas desses objetos para uma fila não FIFO.

Para definir o grupo de mensagens de um [listener de evento enfileirado](/docs/{{version}}/events#queued-event-listeners), defina um método `messageGroup` no listener. Você também pode, opcionalmente, definir um método `deduplicator`, que recebe o evento e deve retornar uma closure que gera o ID de deduplicação:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Closure;

class SendShipmentNotification
{
    // ...

    /**
     * Obtenha o grupo de mensagens do job
     */
    public function messageGroup(): string
    {
        return 'shipments';
    }

    /**
     * Obtenha o deduplicador do job
     */
    public function deduplicator(OrderShipped $event): Closure
    {
        return fn () => "shipment-notification-{$event->order->id}";
    }
}
```

Ao enviar uma [mensagem de e-mail](/docs/{{version}}/mail) que ficará enfileirada em uma fila FIFO, você deve invocar o método `onGroup` e, opcionalmente, o método `withDeduplicator` ao enviar a notificação:

```php
use App\Mail\InvoicePaid;
use Illuminate\Support\Facades\Mail;

$invoicePaid = (new InvoicePaid($invoice))
    ->onGroup('invoices')
    ->withDeduplicator(fn () => 'invoices-'.$invoice->id);

Mail::to($request->user())->send($invoicePaid);
```

Ao enviar uma [notificação](/docs/{{version}}/notifications) que ficará enfileirada em uma fila FIFO, você deve invocar o método `onGroup` e, opcionalmente, o método `withDeduplicator` ao enviar a notificação:

```php
use App\Notifications\InvoicePaid;

$invoicePaid = (new InvoicePaid($invoice))
    ->onGroup('invoices')
    ->withDeduplicator(fn () => 'invoices-'.$invoice->id);

$user->notify($invoicePaid);
```

<a name="queue-failover"></a>
### Failover de Fila

O driver de fila `failover` fornece funcionalidade de failover automático ao enviar jobs para a fila. Se a conexão de fila principal da configuração `failover` falhar por qualquer motivo, o Laravel tentará automaticamente enviar o job para a próxima conexão configurada da lista. Isso é particularmente útil para garantir alta disponibilidade em ambientes de produção onde a confiabilidade da fila é crítica.

Para configurar uma conexão de fila de failover, especifique o driver `failover` e forneça um array de nomes de conexão a serem tentados em ordem. Por padrão, o Laravel inclui uma configuração de exemplo de failover no arquivo de configuração `config/queue.php` da sua aplicação:

```php
'failover' => [
    'driver' => 'failover',
    'connections' => [
        'redis',
        'database',
        'sync',
    ],
],
```

Em seguida, defina a conexão de failover como sua conexão de fila padrão no arquivo `.env` da sua aplicação para aproveitar a funcionalidade de failover:

```ini
QUEUE_CONNECTION=failover
```

Em seguida, inicie pelo menos um worker para cada conexão da sua lista de conexões de failover:

```shell
php artisan queue:work redis
php artisan queue:work database
```

> [!NOTE]
> Você não precisa executar um worker para conexões que usam os drivers de fila `sync`, `background` ou `deferred`, pois esses drivers processam jobs dentro do processo PHP atual.

Quando uma operação de conexão de fila falha e o failover é ativado, o Laravel despachará o evento `Illuminate\Queue\Events\QueueFailedOver`, permitindo que você relate ou registre que uma conexão de fila falhou.

> [!NOTE]
> Se você usar o Laravel Horizon, lembre-se de que o Horizon gerencia apenas filas Redis. Se sua lista de failover incluir `database`, você deve executar um processo regular `php artisan queue:work database` ao lado do Horizon.

<a name="error-handling"></a>
### Tratamento de Erros

Se uma exceção for lançada enquanto o job está sendo processado, o job será liberado automaticamente de volta para a fila para poder ser tentado novamente. O job continuará sendo liberado até ter sido tentado o número máximo de vezes permitido pela sua aplicação. O número máximo de tentativas é definido pela opção `--tries` usada no comando Artisan `queue:work`. Como alternativa, o número máximo de tentativas pode ser definido na própria classe do job. Mais informações sobre como executar o worker de fila [podem ser encontradas abaixo](#running-the-queue-worker).

<a name="manually-releasing-a-job"></a>
#### Liberando um Job Manualmente

Às vezes, você pode querer liberar um job manualmente de volta para a fila para que ele possa ser tentado novamente posteriormente. Para isso, você pode chamar o método `release`:

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    $this->release();
}
```

Por padrão, o método `release` liberará o job de volta para a fila para processamento imediato. No entanto, você pode instruir a fila a não disponibilizar o job para processamento até que um determinado número de segundos tenha transcorrido, passando um inteiro ou uma instância de data ao método `release`:

```php
$this->release(10);

$this->release(now()->plus(seconds: 10));
```

Se seu job definir um [backoff](#dealing-with-failed-jobs), você pode usar o método `releaseUsingBackoff` para liberar o job usando o atraso especificado pelo seu backoff para a tentativa atual. Quando o backoff é um array e o job já foi tentado mais vezes do que o array tem valores, o último valor é usado. Se o job não definir um backoff, ele será liberado para processamento imediato:

```php
use Illuminate\Queue\Attributes\Backoff;

#[Backoff([10, 30, 60])]
class CheckPaymentStatus implements ShouldQueue
{
    /**
     * Execute o job
     */
    public function handle(): void
    {
        if ($this->payment->isPending()) {
            $this->releaseUsingBackoff();

            return;
        }

        // ...
    }
}
```

<a name="manually-failing-a-job"></a>
#### Falhando um Job Manualmente

Ocasionalmente, você pode precisar marcar um job como "com falha" manualmente. Para isso, você pode chamar o método `fail`:

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    $this->fail();
}
```

Se você quiser marcar seu job como tendo falhado por causa de uma exceção que capturou, pode passar a exceção ao método `fail`. Ou, por conveniência, você pode passar uma string de mensagem de erro que será convertida em uma exceção para você:

```php
$this->fail($exception);

$this->fail('Something went wrong.');
```

> [!NOTE]
> Para obter mais informações sobre jobs com falha, consulte a [documentação sobre como tratar falhas de jobs](#dealing-with-failed-jobs).

<a name="fail-jobs-on-exceptions"></a>
#### Falhando Jobs em Exceções Específicas

O job middleware `FailOnException` permite interromper novas tentativas quando exceções específicas são lançadas. Isso permite tentar novamente em exceções transitórias, como erros de APIs externas, mas falhar o job permanentemente em exceções persistentes, como quando as permissões de um usuário são revogadas:

```php
<?php

namespace App\Jobs;

use App\Models\User;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\Middleware\FailOnException;
use Illuminate\Support\Facades\Http;

#[Tries(3)]
class SyncChatHistory implements ShouldQueue
{
    use Queueable;

    /**
     * Crie uma nova instância de job
     */
    public function __construct(
        public User $user,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        $this->user->authorize('sync-chat-history');

        $response = Http::throw()->get(
            "https://chat.laravel.test/?user={$this->user->uuid}"
        );

        // ...
    }

    /**
     * Obtenha o middleware pelo qual o job deve passar
     */
    public function middleware(): array
    {
        return [
            new FailOnException([AuthorizationException::class])
        ];
    }
}
```

<a name="job-batching"></a>
## Lotes de Jobs

O recurso de lotes de jobs do Laravel permite executar facilmente um grupo de jobs em paralelo e depois realizar alguma ação quando o lote de jobs conclui a execução.

Antes de começar, você deve criar uma migração de banco de dados para construir uma tabela que conterá metadados sobre seus lotes de jobs, como o percentual de conclusão deles. Essa migração pode ser gerada usando o comando Artisan `make:queue-batches-table`:

```shell
php artisan make:queue-batches-table

php artisan migrate
```

<a name="defining-batchable-jobs"></a>
### Definindo Jobs em Lote

Para definir um job em lote, você deve [criar um job enfileirado](#creating-jobs) normalmente; no entanto, deve adicionar a trait `Illuminate\Bus\Batchable` à classe do job. Essa trait fornece acesso a um método `batch` que pode ser usado para recuperar o lote atual dentro do qual o job está sendo executado:

```php
<?php

namespace App\Jobs;

use Illuminate\Bus\Batchable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ImportCsv implements ShouldQueue
{
    use Batchable, Queueable;

    /**
     * Execute o job
     */
    public function handle(): void
    {
        if ($this->batch()->cancelled()) {
            // Determine if the batch has been cancelled...

            return;
        }

        // Importe uma parte do arquivo CSV
    }
}
```

<a name="dispatching-batches"></a>
### Despachando Lotes

Para despachar um lote de jobs, você deve usar o método `batch` da facade `Bus`. É claro que o lote é principalmente útil quando combinado com callbacks de conclusão. Assim, você pode usar os métodos `then`, `catch` e `finally` para definir callbacks de conclusão para o lote. Cada um desses callbacks receberá uma instância `Illuminate\Bus\Batch` quando for invocado.

Ao executar vários workers de fila, os jobs do lote serão processados em paralelo. Portanto, a ordem em que os jobs concluem pode não ser a mesma ordem em que foram adicionados ao lote. Consulte nossa documentação sobre [encadeamentos de jobs e lotes](#chains-and-batches) para obter informações sobre como executar uma série de jobs em sequência.

Neste exemplo, vamos imaginar que estamos enfileirando um lote de jobs em que cada um processa um determinado número de linhas de um arquivo CSV:

```php
use App\Jobs\ImportCsv;
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;
use Throwable;

$batch = Bus::batch([
    new ImportCsv(1, 100),
    new ImportCsv(101, 200),
    new ImportCsv(201, 300),
    new ImportCsv(301, 400),
    new ImportCsv(401, 500),
])->before(function (Batch $batch) {
    // O lote foi criado, mas nenhum job foi adicionado
})->progress(function (Batch $batch) {
    // Um único job foi concluído com sucesso
})->then(function (Batch $batch) {
    // All jobs completed successfully...
})->catch(function (Batch $batch, Throwable $e) {
    // Batch job failure detected...
})->finally(function (Batch $batch) {
    // O lote terminou a execução
})->dispatch();

return $batch->id;
```

O ID do lote, que pode ser acessado pela propriedade `$batch->id`, pode ser usado para [consultar o barramento de comandos do Laravel](#inspecting-batches) em busca de informações sobre o lote após ele ter sido despachado.

> [!WARNING]
> Como os callbacks de lote são serializados e executados posteriormente pela fila do Laravel, você não deve usar a variável `$this` dentro dos callbacks. Além disso, como jobs em lote são envolvidos em transações de banco de dados, instruções de banco de dados que acionam commits implícitos não devem ser executadas dentro dos jobs.

<a name="naming-batches"></a>
#### Nomeando Lotes

Algumas ferramentas, como [Laravel Horizon](/docs/{{version}}/horizon) e [Laravel Telescope](/docs/{{version}}/telescope), podem fornecer informações de depuração mais amigáveis para lotes se os lotes tiverem nomes. Para atribuir um nome arbitrário a um lote, você pode chamar o método `name` enquanto define o lote:

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // Todos os jobs foram concluídos com sucesso
})->name('Import CSV')->dispatch();
```

<a name="batch-connection-queue"></a>
#### Conexão e Fila do Lote

Se você quiser especificar a conexão e a fila que devem ser usadas para os jobs em lote, pode usar os métodos `onConnection` e `onQueue`. Todos os jobs em lote devem ser executados dentro da mesma conexão e fila:

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // Todos os jobs foram concluídos com sucesso
})->onConnection('redis')->onQueue('imports')->dispatch();
```

<a name="chains-and-batches"></a>
### Encadeamentos e Lotes

Você pode definir um conjunto de [jobs encadeados](#job-chaining) dentro de um lote colocando os jobs encadeados em um array. Por exemplo, podemos executar dois encadeamentos de jobs em paralelo e executar um callback quando ambos os encadeamentos de jobs tiverem terminado o processamento:

```php
use App\Jobs\ReleasePodcast;
use App\Jobs\SendPodcastReleaseNotification;
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;

Bus::batch([
    [
        new ReleasePodcast(1),
        new SendPodcastReleaseNotification(1),
    ],
    [
        new ReleasePodcast(2),
        new SendPodcastReleaseNotification(2),
    ],
])->then(function (Batch $batch) {
    // Todos os jobs foram concluídos com sucesso
})->dispatch();
```

Por outro lado, você pode executar lotes de jobs dentro de um [encadeamento](#job-chaining) definindo lotes dentro do encadeamento. Por exemplo, você poderia primeiro executar um lote de jobs para lançar vários podcasts e depois um lote de jobs para enviar as notificações de lançamento:

```php
use App\Jobs\FlushPodcastCache;
use App\Jobs\ReleasePodcast;
use App\Jobs\SendPodcastReleaseNotification;
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new FlushPodcastCache,
    Bus::batch([
        new ReleasePodcast(1),
        new ReleasePodcast(2),
    ]),
    Bus::batch([
        new SendPodcastReleaseNotification(1),
        new SendPodcastReleaseNotification(2),
    ]),
])->dispatch();
```

<a name="adding-jobs-to-batches"></a>
### Adicionando Jobs a Lotes

Às vezes, pode ser útil adicionar jobs adicionais a um lote a partir de dentro de um job em lote. Esse padrão pode ser útil quando você precisa agrupar milhares de jobs que podem demorar demais para serem despachados durante uma requisição web. Em vez disso, você pode querer despachar um lote inicial de jobs "carregadores" que hidratam o lote com ainda mais jobs:

```php
$batch = Bus::batch([
    new LoadImportBatch,
    new LoadImportBatch,
    new LoadImportBatch,
])->then(function (Batch $batch) {
    // Todos os jobs foram concluídos com sucesso
})->name('Import Contacts')->dispatch();
```

Neste exemplo, usaremos o job `LoadImportBatch` para hidratar o lote com jobs adicionais. Para isso, podemos usar o método `add` na instância do lote acessível pelo método `batch` do job:

```php
use App\Jobs\ImportContacts;
use Illuminate\Support\Collection;

/**
 * Execute the job.
 */
public function handle(): void
{
    if ($this->batch()->cancelled()) {
        return;
    }

    $this->batch()->add(Collection::times(1000, function () {
        return new ImportContacts;
    }));
}
```

> [!WARNING]
> Você só pode adicionar jobs a um lote a partir de dentro de um job que pertença ao mesmo lote.

<a name="inspecting-batches"></a>
### Inspecionando Lotes

A instância `Illuminate\Bus\Batch` fornecida aos callbacks de conclusão do lote tem uma variedade de propriedades e métodos para ajudar você a interagir com um determinado lote de jobs e inspecioná-lo:

```php
// The UUID of the batch...
$batch->id;

// The name of the batch (if applicable)...
$batch->name;

// The number of jobs assigned to the batch...
$batch->totalJobs;

// The number of jobs that have not been processed by the queue...
$batch->pendingJobs;

// The number of jobs that have failed...
$batch->failedJobs;

// The number of jobs that have been processed thus far...
$batch->processedJobs();

// A porcentagem de conclusão do lote (0-100)
$batch->progress();

// Indica se o lote terminou a execução
$batch->finished();

// Cancel the execution of the batch...
$batch->cancel();

// Indicates if the batch has been cancelled...
$batch->cancelled();
```

<a name="returning-batches-from-routes"></a>
#### Retornando Lotes de Rotas

Todas as instâncias `Illuminate\Bus\Batch` são serializáveis para JSON, o que significa que você pode retorná-las diretamente de uma das rotas da sua aplicação para recuperar um payload JSON contendo informações sobre o lote, incluindo seu progresso de conclusão. Isso facilita exibir informações sobre o progresso de conclusão do lote na interface do usuário da sua aplicação.

Para recuperar um lote pelo seu ID, você pode usar o método `findBatch` da facade `Bus`:

```php
use Illuminate\Support\Facades\Bus;
use Illuminate\Support\Facades\Route;

Route::get('/batch/{batchId}', function (string $batchId) {
    return Bus::findBatch($batchId);
});
```

<a name="cancelling-batches"></a>
### Cancelando Lotes

Às vezes, você pode precisar cancelar a execução de um determinado lote. Isso pode ser feito chamando o método `cancel` na instância `Illuminate\Bus\Batch`:

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    if ($this->user->exceedsImportLimit()) {
        $this->batch()->cancel();

        return;
    }

    if ($this->batch()->cancelled()) {
        return;
    }
}
```

Como você pode ter notado nos exemplos anteriores, jobs em lote normalmente devem determinar se seu lote correspondente foi cancelado antes de continuar a execução. No entanto, por conveniência, você pode atribuir o [middleware](#job-middleware) `SkipIfBatchCancelled` ao job. Como seu nome indica, esse middleware instruirá o Laravel a não processar o job se seu lote correspondente tiver sido cancelado:

```php
use Illuminate\Queue\Middleware\SkipIfBatchCancelled;

/**
 * Obtenha o middleware pelo qual o job deve passar
 */
public function middleware(): array
{
    return [new SkipIfBatchCancelled];
}
```

<a name="batch-failures"></a>
### Falhas em Lotes

Quando um job em lote falha, o callback `catch` (se atribuído) será invocado. Esse callback só é invocado para o primeiro job que falha dentro do lote.

<a name="allowing-failures"></a>
#### Permitindo Falhas

Quando um job dentro de um lote falha, o Laravel marcará automaticamente o lote como "cancelado". Se você quiser, pode desativar esse comportamento para que uma falha de job não marque automaticamente o lote como cancelado. Isso pode ser feito chamando o método `allowFailures` ao despachar o lote:

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // Todos os jobs foram concluídos com sucesso
})->allowFailures()->dispatch();
```

Você também pode, opcionalmente, fornecer uma closure ao método `allowFailures`, que será executada em cada falha de job:

```php
$batch = Bus::batch([
    // ...
])->allowFailures(function (Batch $batch, $exception) {
    // Handle individual job failures...
})->dispatch();
```

<a name="retrying-failed-batch-jobs"></a>
#### Tentando Novamente Jobs com Falha em Lote

Por conveniência, o Laravel fornece um comando Artisan `queue:retry-batch` que permite tentar novamente facilmente todos os jobs com falha de um determinado lote. Esse comando aceita o UUID do lote cujos jobs com falha devem ser tentados novamente:

```shell
php artisan queue:retry-batch 32dbc76c-4f82-4749-b610-a639fe0099b5
```

<a name="pruning-batches"></a>
### Limpando Lotes

Sem limpeza, a tabela `job_batches` pode acumular registros muito rapidamente. Para mitigar isso, você deve [agendar](/docs/{{version}}/scheduling) o comando Artisan `queue:prune-batches` para ser executado diariamente:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches')->daily();
```

Por padrão, todos os lotes concluídos com mais de 24 horas serão limpos. Você pode usar a opção `hours` ao chamar o comando para determinar por quanto tempo manter os dados do lote. Por exemplo, o comando a seguir excluirá todos os lotes concluídos há mais de 48 horas:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48')->daily();
```

Às vezes, sua tabela `job_batches` pode acumular registros de lotes que nunca foram concluídos com sucesso, como lotes em que um job falhou e esse job nunca foi tentado novamente com sucesso. Você pode instruir o comando `queue:prune-batches` a limpar esses registros de lotes não concluídos usando a opção `unfinished`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48 --unfinished=72')->daily();
```

Da mesma forma, sua tabela `job_batches` pode acumular registros de lotes para lotes cancelados. Você pode instruir o comando `queue:prune-batches` a limpar esses registros de lotes cancelados usando a opção `cancelled`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48 --cancelled=72')->daily();
```

<a name="storing-batches-in-dynamodb"></a>
### Armazenando Lotes no DynamoDB

O Laravel também fornece suporte para armazenar metadados de lotes em [DynamoDB](https://aws.amazon.com/dynamodb) em vez de em um banco de dados relacional. No entanto, você precisará criar manualmente uma tabela DynamoDB para armazenar todos os registros de lotes.

Normalmente, essa tabela deve ser chamada `job_batches`, mas você deve nomear a tabela com base no valor da configuração `queue.batching.table` dentro do arquivo de configuração `queue` da sua aplicação.

<a name="dynamodb-batch-table-configuration"></a>
#### Configuração da Tabela de Lotes do DynamoDB

A tabela `job_batches` deve ter uma chave de partição primária do tipo string chamada `application` e uma chave de ordenação primária do tipo string chamada `id`. A parte `application` da chave conterá o nome da sua aplicação, conforme definido pelo valor de configuração `name` dentro do arquivo de configuração `app` da sua aplicação. Como o nome da aplicação faz parte da chave da tabela DynamoDB, você pode usar a mesma tabela para armazenar lotes de jobs para várias aplicações Laravel.

Além disso, você pode definir um atributo `ttl` para sua tabela se quiser aproveitar a [limpeza automática de lotes](#pruning-batches-in-dynamodb).

<a name="dynamodb-configuration"></a>
#### Configuração do DynamoDB

Em seguida, instale o AWS SDK para que sua aplicação Laravel possa se comunicar com o Amazon DynamoDB:

```shell
composer require aws/aws-sdk-php
```

Em seguida, defina o valor da opção de configuração `queue.batching.driver` como `dynamodb`. Além disso, você deve definir as opções de configuração `key`, `secret` e `region` dentro do array de configuração `batching`. Essas opções serão usadas para autenticar com a AWS. Ao usar o driver `dynamodb`, a opção de configuração `queue.batching.database` é desnecessária:

```php
'batching' => [
    'driver' => env('QUEUE_BATCHING_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'job_batches',
],
```

<a name="pruning-batches-in-dynamodb"></a>
#### Limpando Lotes no DynamoDB

Ao utilizar [DynamoDB](https://aws.amazon.com/dynamodb) para armazenar informações de lotes de jobs, os comandos típicos de limpeza usados para limpar lotes armazenados em um banco de dados relacional não funcionarão. Em vez disso, você pode utilizar a [funcionalidade TTL nativa do DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) para remover automaticamente registros de lotes antigos.

Se você definiu sua tabela DynamoDB com um atributo `ttl`, pode definir parâmetros de configuração para instruir o Laravel sobre como limpar registros de lotes. O valor de configuração `queue.batching.ttl_attribute` define o nome do atributo que mantém o TTL, enquanto o valor de configuração `queue.batching.ttl` define o número de segundos após os quais um registro de lote pode ser removido da tabela DynamoDB, em relação à última vez em que o registro foi atualizado:

```php
'batching' => [
    'driver' => env('QUEUE_BATCHING_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'job_batches',
    'ttl_attribute' => 'ttl',
    'ttl' => 60 * 60 * 24 * 7, // 7 dias
],
```

<a name="queueing-closures"></a>
## Enfileirando Closures

Em vez de despachar uma classe de job para a fila, você também pode despachar uma closure. Isso é ótimo para tarefas rápidas e simples que precisam ser executadas fora do ciclo de requisição atual. Ao despachar closures para a fila, o conteúdo do código da closure é assinado criptograficamente para que não possa ser modificado em trânsito:

```php
use App\Models\Podcast;

$podcast = Podcast::find(1);

dispatch(function () use ($podcast) {
    $podcast->publish();
});
```

Para atribuir um nome à closure enfileirada que pode ser usado pelos painéis de relatórios da fila, bem como exibido pelo comando `queue:work`, você pode usar o método `name`:

```php
dispatch(function () {
    // ...
})->name('Publish Podcast');
```

Usando o método `catch`, você pode fornecer uma closure que deve ser executada se a closure enfileirada falhar em concluir com sucesso após esgotar todas as [novas tentativas configuradas](#max-job-attempts-and-timeout) da sua fila:

```php
use Throwable;

dispatch(function () use ($podcast) {
    $podcast->publish();
})->catch(function (Throwable $e) {
    // This job has failed...
});
```

> [!WARNING]
> Como os callbacks `catch` são serializados e executados posteriormente pela fila do Laravel, você não deve usar a variável `$this` dentro dos callbacks `catch`.

<a name="running-the-queue-worker"></a>
## Executando o Worker de Fila

<a name="the-queue-work-command"></a>
### O Comando `queue:work`

O Laravel inclui um comando Artisan que iniciará um worker de fila e processará novos jobs à medida que forem enviados para a fila. Você pode executar o worker usando o comando Artisan `queue:work`. Observe que, depois que o comando `queue:work` tiver começado, ele continuará executando até ser interrompido manualmente ou você fechar seu terminal:

```shell
php artisan queue:work
```

> [!NOTE]
> Para manter o processo `queue:work` executando permanentemente em segundo plano, você deve usar um monitor de processos como [Supervisor](#supervisor-configuration) para garantir que o worker de fila não pare de executar.

Você pode incluir a flag `-v` ao invocar o comando `queue:work` se quiser que os IDs dos jobs processados, nomes de conexão e nomes de fila sejam incluídos na saída do comando:

```shell
php artisan queue:work -v
```

Lembre-se de que os workers de fila são processos de longa duração e armazenam o estado da aplicação inicializada na memória. Como resultado, eles não perceberão alterações na sua base de código depois de iniciados. Portanto, durante seu processo de implantação, certifique-se de [reiniciar seus workers de fila](#queue-workers-and-deployment). Além disso, lembre-se de que qualquer estado estático criado ou modificado pela sua aplicação não será reiniciado automaticamente entre jobs.

Como alternativa, você pode executar o comando `queue:listen`. Ao usar o comando `queue:listen`, você não precisa reiniciar manualmente o worker quando quiser recarregar seu código atualizado ou redefinir o estado da aplicação; no entanto, esse comando é significativamente menos eficiente do que o comando `queue:work`:

```shell
php artisan queue:listen
```

<a name="running-multiple-queue-workers"></a>
#### Executando Vários Workers de Fila

Para atribuir vários workers a uma fila e processar jobs simultaneamente, basta iniciar vários processos `queue:work`. Isso pode ser feito localmente por meio de várias abas no seu terminal ou em produção usando as configurações do seu gerenciador de processos. [Ao usar o Supervisor](#supervisor-configuration), você pode usar o valor de configuração `numprocs`.

<a name="specifying-the-connection-queue"></a>
#### Especificando a Conexão e a Fila

Você também pode especificar qual conexão de fila o worker deve utilizar. O nome da conexão passado ao comando `work` deve corresponder a uma das conexões definidas no arquivo de configuração `config/queue.php`:

```shell
php artisan queue:work redis
```

Por padrão, o comando `queue:work` processa apenas jobs para a fila padrão de uma determinada conexão. No entanto, você pode personalizar ainda mais seu worker de fila processando apenas filas específicas para uma determinada conexão. Por exemplo, se todos os seus e-mails forem processados em uma fila `emails` na sua conexão de fila `redis`, você pode emitir o comando a seguir para iniciar um worker que processe apenas essa fila:

```shell
php artisan queue:work redis --queue=emails
```

<a name="processing-a-specified-number-of-jobs"></a>
#### Processando um Número Especificado de Jobs

A opção `--once` pode ser usada para instruir o worker a processar apenas um único job da fila:

```shell
php artisan queue:work --once
```

A opção `--max-jobs` pode ser usada para instruir o worker a processar o número especificado de jobs e depois sair. Essa opção pode ser útil quando combinada com [Supervisor](#supervisor-configuration) para que seus workers sejam reiniciados automaticamente após processarem um determinado número de jobs, liberando qualquer memória que possam ter acumulado:

```shell
php artisan queue:work --max-jobs=1000
```

<a name="processing-all-queued-jobs-then-exiting"></a>
#### Processando Todos os Jobs Enfileirados e Depois Saindo

A opção `--stop-when-empty` pode ser usada para instruir o worker a processar todos os jobs e depois sair de forma ordenada. Essa opção pode ser útil ao processar filas do Laravel dentro de um container Docker, se você quiser encerrar o container depois que a fila estiver vazia:

```shell
php artisan queue:work --stop-when-empty
```

<a name="processing-jobs-for-a-given-number-of-seconds"></a>
#### Processando Jobs por um Determinado Número de Segundos

A opção `--max-time` pode ser usada para instruir o worker a processar jobs pelo número dado de segundos e depois sair. Essa opção pode ser útil quando combinada com [Supervisor](#supervisor-configuration) para que seus workers sejam reiniciados automaticamente após processarem jobs por um determinado tempo, liberando qualquer memória que possam ter acumulado:

```shell
# Process jobs for one hour and then exit...
php artisan queue:work --max-time=3600
```

<a name="worker-sleep-duration"></a>
#### Duração do Sleep do Worker

Quando há jobs disponíveis na fila, o worker continuará processando jobs sem atraso entre eles. No entanto, a opção `sleep` determina por quantos segundos o worker "dormirá" se não houver jobs disponíveis. É claro que, enquanto dorme, o worker não processará nenhum novo job:

```shell
php artisan queue:work --sleep=3
```

<a name="maintenance-mode-queues"></a>
#### Modo de Manutenção e Filas

Enquanto sua aplicação estiver em [modo de manutenção](/docs/{{version}}/configuration#maintenance-mode), nenhum job enfileirado será tratado. Os jobs continuarão a ser tratados normalmente assim que a aplicação sair do modo de manutenção.

Para forçar seus workers de fila a processar jobs mesmo se o modo de manutenção estiver habilitado, você pode usar a opção `--force`:

```shell
php artisan queue:work --force
```

<a name="resource-considerations"></a>
#### Considerações sobre Recursos

A opção `--memory` especifica o limite de memória em megabytes no qual o worker deve sair. Por padrão, esse limite é de 128 megabytes. Você também pode especificar uma porcentagem do `memory_limit` configurado do PHP:

```shell
php artisan queue:work --memory=60%
```

Limites baseados em porcentagem requerem um `memory_limit` do PHP finito. Se o limite de memória do PHP for ilimitado (`-1`), use em vez disso um limite em megabytes. Um monitor de processos como [Supervisor](#supervisor-configuration) pode reiniciar automaticamente o worker depois que ele sair.

Workers de fila daemon não "reiniciam" o framework antes de processar cada job. Portanto, você deve liberar quaisquer recursos pesados após cada job concluir. Por exemplo, se você estiver fazendo [manipulação de imagens](/docs/{{version}}/images) com a [biblioteca GD](https://www.php.net/manual/en/book.image.php), deve liberar a memória com `imagedestroy` quando terminar de processar a imagem.

<a name="queue-priorities"></a>
### Prioridades de Fila

Às vezes, você pode querer priorizar como suas filas são processadas. Por exemplo, no arquivo de configuração `config/queue.php`, você pode definir a `queue` padrão para sua conexão `redis` como `low`. No entanto, ocasionalmente você pode querer enviar um job para uma fila de prioridade `high`, como a seguir:

```php
dispatch((new Job)->onQueue('high'));
```

Para iniciar um worker que verifica se todos os jobs da fila `high` são processados antes de continuar para qualquer job da fila `low`, passe uma lista de nomes de filas delimitada por vírgulas ao comando `work`:

```shell
php artisan queue:work --queue=high,low
```

<a name="queue-workers-and-deployment"></a>
### Workers de Fila e Implantação

Como os workers de fila são processos de longa duração, eles não perceberão alterações no seu código sem serem reiniciados. Portanto, a maneira mais simples de implantar uma aplicação que usa workers de fila é reiniciar os workers durante o processo de implantação. Você pode reiniciar todos os workers de forma transparente emitindo o comando `queue:restart`:

```shell
php artisan queue:restart
```

Este comando instruirá todos os workers de fila a sair de forma ordenada depois de concluírem o processamento do job atual, para que nenhum job existente seja perdido. Como os workers de fila sairão quando o comando `queue:restart` for executado, você deve estar executando um gerenciador de processos como [Supervisor](#supervisor-configuration) para reiniciar automaticamente os workers de fila.

> [!NOTE]
> A fila usa o [cache](/docs/{{version}}/cache) para armazenar sinais de reinício, então você deve verificar se um driver de cache está configurado corretamente para sua aplicação antes de usar esse recurso.

<a name="reacting-to-worker-signals"></a>
### Reagindo a Sinais do Worker

Quando um worker de fila recebe um sinal de término como `SIGQUIT`, `SIGTERM` ou `SIGINT` enquanto processa um job, o worker concluirá seu job atual antes de sair. No entanto, seu job pode precisar reagir ao sinal antes que o processo seja interrompido pelo seu servidor ou orquestrador de contêineres. Por exemplo, um job de importação de longa duração pode precisar parar de puxar novos registros e salvar seu progresso atual.

Para reagir a sinais do worker a partir de um job, implemente a interface `Illuminate\Contracts\Queue\Interruptible` e defina um método `interrupted` no seu job. O número do sinal recebido pelo worker será passado ao método `interrupted`:

```php
<?php

namespace App\Jobs;

use App\Models\Import;
use Illuminate\Contracts\Queue\Interruptible;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ImportProducts implements ShouldQueue, Interruptible
{
    use Queueable;

    protected bool $shouldStop = false;

    /**
     * Crie uma nova instância de job
     */
    public function __construct(
        public Import $import,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        foreach ($this->import->pendingRows() as $row) {
            if ($this->shouldStop) {
                break;
            }

            // Import the product row...
        }

        $this->import->saveProgress();
    }

    /**
     * Manipule um sinal recebido pelo worker da fila
     */
    public function interrupted(int $signal): void
    {
        $this->shouldStop = true;
    }
}
```

O método `interrupted` só é invocado quando o worker recebe um sinal de processo enquanto o job está em execução no momento. Ele não substitui [timeouts](#worker-timeouts) nem o [método `failed`](#cleaning-up-after-failed-jobs) do job.

<a name="job-expirations-and-timeouts"></a>
### Expirações e Timeouts de Jobs

<a name="job-expiration"></a>
#### Expiração de Job

No arquivo de configuração `config/queue.php`, cada conexão de fila define uma opção `retry_after`. Essa opção especifica por quantos segundos a conexão de fila deve aguardar antes de tentar novamente um job que está sendo processado. Por exemplo, se o valor de `retry_after` estiver definido como `90`, o job será liberado de volta para a fila se tiver sido processado por 90 segundos sem ter sido liberado ou excluído. Normalmente, você deve definir o valor de `retry_after` como o número máximo de segundos que seus jobs devem razoavelmente levar para concluir o processamento.

> [!WARNING]
> A única conexão de fila que não contém um valor `retry_after` é o Amazon SQS. O SQS tentará o job novamente com base no [Timeout de Visibilidade Padrão](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html), gerenciado dentro do console da AWS.

<a name="worker-timeouts"></a>
#### Timeouts do Worker

O comando Artisan `queue:work` expõe uma opção `--timeout`. Por padrão, o valor de `--timeout` é de 60 segundos. Se um job estiver sendo processado por mais tempo do que o número de segundos especificado pelo valor de timeout, o worker que está processando o job encerrará com um erro. Normalmente, o worker será reiniciado automaticamente por um [gerenciador de processos configurado no seu servidor](#supervisor-configuration):

```shell
php artisan queue:work --timeout=60
```

A opção de configuração `retry_after` e a opção de CLI `--timeout` são diferentes, mas trabalham juntas para garantir que jobs não se percam e que jobs sejam processados com sucesso apenas uma vez.

> [!WARNING]
> O valor de `--timeout` deve ser sempre pelo menos vários segundos menor do que seu valor de configuração `retry_after`. Isso garantirá que um worker processando um job congelado seja sempre encerrado antes que o job seja tentado novamente. Se sua opção `--timeout` for maior que seu valor de configuração `retry_after`, seus jobs podem ser processados duas vezes.

<a name="pausing-and-resuming-queue-workers"></a>
### Pausando e Retomando Workers de Fila

Às vezes, você pode precisar impedir temporariamente que um worker de fila processe novos jobs sem interromper completamente o worker. Por exemplo, você pode querer pausar o processamento de jobs durante a manutenção do sistema. O Laravel fornece os comandos Artisan `queue:pause` e `queue:continue` para pausar e retomar workers de fila.

Para pausar uma fila específica, forneça o nome da conexão de fila e o nome da fila:

```shell
php artisan queue:pause database:default
```

Neste exemplo, `database` é o nome da conexão de fila e `default` é o nome da fila. Depois que uma fila é pausada, quaisquer workers processando jobs dessa fila continuarão até concluir seu job atual, mas não pegarão nenhum novo job até que a fila seja retomada.

Para pausar o processamento de jobs de todas as filas em todas as conexões, use a opção `--all`:

```shell
php artisan queue:pause --all
```

Para retomar o processamento de jobs em uma fila pausada, use o comando `queue:continue`:

```shell
php artisan queue:continue database:default
```

Para retomar o processamento de jobs de todas as filas em todas as conexões, use a opção `--all` com o comando `queue:resume`:

```shell
php artisan queue:resume --all
```

Depois de retomar uma fila, os workers começarão a processar novos jobs dessa fila imediatamente. Retomar todas as filas não retoma filas que foram pausadas individualmente. Observe que pausar uma fila não interrompe o próprio processo do worker — apenas impede o worker de processar novos jobs da fila especificada.

<a name="worker-restart-and-pause-signals"></a>
#### Sinais de Reinício e Pausa do Worker

Por padrão, os workers de fila consultam o driver de cache em busca de sinais de reinício e pausa em cada iteração de job. Embora essa consulta seja essencial para responder aos comandos `queue:restart` e `queue:pause`, ela introduz uma pequena sobrecarga de desempenho.

Se você precisar otimizar o desempenho e não precisar desses recursos de interrupção, pode desativar essa consulta globalmente chamando o método `withoutInterruptionPolling` na facade `Queue`. Isso normalmente deve ser feito no método `boot` do seu `AppServiceProvider`:

```php
use Illuminate\Support\Facades\Queue;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Queue::withoutInterruptionPolling();
}
```

Como alternativa, você pode desativar a consulta de reinício ou pausa individualmente definindo as propriedades estáticas `$restartable` ou `$pausable` na classe `Illuminate\Queue\Worker`:

```php
use Illuminate\Queue\Worker;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Worker::$restartable = false;
    Worker::$pausable = false;
}
```

> [!WARNING]
> Quando a consulta de interrupção está desativada, os workers não responderão aos comandos `queue:restart` ou `queue:pause` (dependendo de quais recursos estão desativados).

<a name="supervisor-configuration"></a>
## Configuração do Supervisor

Em produção, você precisa de uma maneira de manter seus processos `queue:work` executando. Um processo `queue:work` pode parar de executar por vários motivos, como o estouro do timeout do worker ou a execução do comando `queue:restart`.

Por esse motivo, você precisa configurar um monitor de processos capaz de detectar quando seus processos `queue:work` saem e reiniciá-los automaticamente. Além disso, os monitores de processos permitem especificar quantos processos `queue:work` você quer executar simultaneamente. O Supervisor é um monitor de processos comumente usado em ambientes Linux e discutiremos como configurá-lo na documentação a seguir.

<a name="installing-supervisor"></a>
#### Instalando o Supervisor

O Supervisor é um monitor de processos para o sistema operacional Linux e reiniciará automaticamente seus processos `queue:work` se eles falharem. Para instalar o Supervisor no Ubuntu, você pode usar o seguinte comando:

```shell
sudo apt-get install supervisor
```

> [!NOTE]
> Se configurar e gerenciar o Supervisor por conta própria parecer demais para você, considere usar o [Laravel Cloud](https://cloud.laravel.com), que fornece uma plataforma totalmente gerenciada para executar workers de fila do Laravel.

<a name="configuring-supervisor"></a>
#### Configurando o Supervisor

Os arquivos de configuração do Supervisor ficam tipicamente armazenados no diretório `/etc/supervisor/conf.d`. Dentro desse diretório, você pode criar qualquer número de arquivos de configuração que instruam o supervisor sobre como seus processos devem ser monitorados. Por exemplo, vamos criar um arquivo `laravel-worker.conf` que inicia e monitora processos `queue:work`:

```ini
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /home/forge/app.com/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=forge
numprocs=8
redirect_stderr=true
stdout_logfile=/home/forge/app.com/worker.log
stopwaitsecs=3600
```

Neste exemplo, a diretiva `numprocs` instruirá o Supervisor a executar oito processos `queue:work` e monitorar todos eles, reiniciando-os automaticamente se falharem. Você deve alterar a diretiva `command` da configuração para refletir a conexão de fila e as opções de worker desejadas.

> [!WARNING]
> Você deve garantir que o valor de `stopwaitsecs` seja maior do que o número de segundos consumidos pelo seu job mais demorado. Caso contrário, o Supervisor pode encerrar o job antes que ele termine o processamento.

<a name="starting-supervisor"></a>
#### Iniciando o Supervisor

Depois que o arquivo de configuração tiver sido criado, você pode atualizar a configuração do Supervisor e iniciar os processos usando os seguintes comandos:

```shell
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl start "laravel-worker:*"
```

Para obter mais informações sobre o Supervisor, consulte a [documentação do Supervisor](http://supervisord.org/index.html).

<a name="dealing-with-failed-jobs"></a>
## Tratando Jobs com Falha

Às vezes, seus jobs enfileirados falharão. Não se preocupe, nem tudo sai como planejado! O Laravel inclui uma maneira conveniente de [especificar o número máximo de vezes que um job deve ser tentado](#max-job-attempts-and-timeout). Depois que um job assíncrono tiver excedido esse número de tentativas, ele será inserido na tabela de banco de dados `failed_jobs`. [Jobs despachados sincronicamente](/docs/{{version}}/queues#synchronous-dispatching) que falham não são armazenados nessa tabela e suas exceções são tratadas imediatamente pela aplicação.

Uma migração para criar a tabela `failed_jobs` normalmente já está presente em novas aplicações Laravel. No entanto, se sua aplicação não contiver uma migração para essa tabela, você pode usar o comando `make:queue-failed-table` para criar a migração:

```shell
php artisan make:queue-failed-table

php artisan migrate
```

Ao executar um processo de [worker de fila](#running-the-queue-worker), você pode especificar o número máximo de vezes que um job deve ser tentado usando a opção `--tries` no comando `queue:work`. Se você não especificar um valor para a opção `--tries`, os jobs serão tentados apenas uma vez ou quantas vezes forem especificadas pelo atributo `Tries` da classe do job:

```shell
php artisan queue:work redis --tries=3
```

Usando a opção `--backoff`, você pode especificar por quantos segundos o Laravel deve aguardar antes de tentar novamente um job que encontrou uma exceção. Por padrão, um job é liberado imediatamente de volta para a fila para poder ser tentado novamente:

```shell
php artisan queue:work redis --tries=3 --backoff=3
```

Se você quiser configurar, para cada job, quantos segundos o Laravel deve aguardar antes de tentar novamente um job que encontrou uma exceção, pode usar o atributo `Backoff` na sua classe de job:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Backoff;

#[Backoff(3)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

Se você precisar de uma lógica mais complexa para determinar o tempo de backoff do job, pode definir um método `backoff` na sua classe de job:

```php
/**
 * Calcule o número de segundos de espera antes de tentar novamente o job
 */
public function backoff(): int
{
    return 3;
}
```

Você pode configurar facilmente backoffs "exponenciais" definindo um array de valores de backoff. Neste exemplo, o atraso de nova tentativa será de 1 segundo para a primeira nova tentativa, 5 segundos para a segunda nova tentativa, 10 segundos para a terceira nova tentativa e 10 segundos para cada nova tentativa subsequente, se houver mais tentativas restantes:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Backoff;

#[Backoff([1, 5, 10])]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

> [!NOTE]
> Ao usar o Amazon SQS, o backoff de um job pode ser de até 12 horas.

<a name="cleaning-up-after-failed-jobs"></a>
### Limpeza Após Jobs com Falha

Quando um job específico falha, você pode querer enviar um alerta aos seus usuários ou reverter quaisquer ações parcialmente concluídas pelo job. Para isso, você pode definir um método `failed` na sua classe de job. A instância `Throwable` que causou a falha do job será passada ao método `failed`:

```php
<?php

namespace App\Jobs;

use App\Models\Podcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Throwable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Crie uma nova instância de job
     */
    public function __construct(
        public Podcast $podcast,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(AudioProcessor $processor): void
    {
        // Processe o podcast enviado
    }

    /**
     * Manipule uma falha de job
     */
    public function failed(?Throwable $exception): void
    {
        // Envie notificação ao usuário sobre falha, etc
    }
}
```

> [!WARNING]
> Uma nova instância do job é criada antes de invocar o método `failed`; portanto, quaisquer modificações de propriedades da classe que possam ter ocorrido dentro do método `handle` serão perdidas.

Um job com falha não é necessariamente um job que encontrou uma exceção não tratada. Um job também pode ser considerado como tendo falhado quando esgotou todas as suas tentativas permitidas. Essas tentativas podem ser consumidas de várias maneiras:

<div class="content-list" markdown="1">

- O job estourou o timeout.
- O job encontra uma exceção não tratada durante a execução.
- O job é liberado de volta para a fila, manualmente ou por um middleware.

</div>

Se a tentativa final falhar devido a uma exceção lançada durante a execução do job, essa exceção será passada ao método `failed` do job. No entanto, se o job falhar porque atingiu o número máximo de tentativas permitidas, `$exception` será uma instância de `Illuminate\Queue\MaxAttemptsExceededException`. Da mesma forma, se o job falhar por exceder o timeout configurado, `$exception` será uma instância de `Illuminate\Queue\TimeoutExceededException`.

<a name="retrying-failed-jobs"></a>
### Tentando Novamente Jobs com Falha

Para visualizar todos os jobs com falha inseridos na sua tabela de banco de dados `failed_jobs`, você pode usar o comando Artisan `queue:failed`:

```shell
php artisan queue:failed
```

O comando `queue:failed` listará o ID do job, conexão, fila, hora da falha e outras informações sobre o job. O ID do job pode ser usado para tentar novamente o job com falha. Por exemplo, para tentar novamente um job com falha cujo ID é `ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece`, emita o seguinte comando:

```shell
php artisan queue:retry ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece
```

Se necessário, você pode passar vários IDs ao comando:

```shell
php artisan queue:retry ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece 91401d2c-0784-4f43-824c-34f94a33c24d
```

Você também pode tentar novamente todos os jobs com falha de uma fila específica:

```shell
php artisan queue:retry --queue=name
```

Para tentar novamente todos os seus jobs com falha, execute o comando `queue:retry` e passe `all` como o ID:

```shell
php artisan queue:retry all
```

Se você quiser excluir um job com falha, pode usar o comando `queue:forget`:

```shell
php artisan queue:forget 91401d2c-0784-4f43-824c-34f94a33c24d
```

> [!NOTE]
> Ao usar [Horizon](/docs/{{version}}/horizon), você deve usar o comando `horizon:forget` para excluir um job com falha em vez do comando `queue:forget`.

Para excluir todos os seus jobs com falha da tabela `failed_jobs`, você pode usar o comando `queue:flush`:

```shell
php artisan queue:flush
```

O comando `queue:flush` remove todos os registros de jobs com falha da sua fila, independentemente de há quanto tempo o job falhou. Você pode usar a opção `--hours` para excluir apenas jobs que falharam há pelo menos o número de horas especificado:

```shell
php artisan queue:flush --hours=48
```

<a name="ignoring-missing-models"></a>
### Ignorando Modelos Ausentes

Ao injetar um model Eloquent em um job, o model é serializado automaticamente antes de ser colocado na fila e recuperado novamente do banco de dados quando o job é processado. No entanto, se o model tiver sido excluído enquanto o job aguardava para ser processado por um worker, seu job pode falhar com uma `ModelNotFoundException`.

Por conveniência, você pode optar por excluir automaticamente jobs com models ausentes usando o atributo `DeleteWhenMissingModels` na sua classe de job. Quando esse atributo está presente, o Laravel descartará silenciosamente o job sem lançar uma exceção:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\DeleteWhenMissingModels;

#[DeleteWhenMissingModels]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

<a name="pruning-failed-jobs"></a>
### Limpando Jobs com Falha

Você pode limpar os registros da tabela `failed_jobs` da sua aplicação invocando o comando Artisan `queue:prune-failed`:

```shell
php artisan queue:prune-failed
```

Por padrão, todos os registros de jobs com falha com mais de 24 horas serão limpos. Se você fornecer a opção `--hours` ao comando, apenas os registros de jobs com falha inseridos nas últimas N horas serão mantidos. Por exemplo, o comando a seguir excluirá todos os registros de jobs com falha inseridos há mais de 48 horas:

```shell
php artisan queue:prune-failed --hours=48
```

<a name="storing-failed-jobs-in-dynamodb"></a>
### Armazenando Jobs com Falha no DynamoDB

O Laravel também fornece suporte para armazenar seus registros de jobs com falha em [DynamoDB](https://aws.amazon.com/dynamodb) em vez de em uma tabela de banco de dados relacional. No entanto, você deve criar manualmente uma tabela DynamoDB para armazenar todos os registros de jobs com falha. Normalmente, essa tabela deve ser chamada `failed_jobs`, mas você deve nomear a tabela com base no valor da configuração `queue.failed.table` dentro do arquivo de configuração `queue` da sua aplicação.

A tabela `failed_jobs` deve ter uma chave de partição primária do tipo string chamada `application` e uma chave de ordenação primária do tipo string chamada `uuid`. A parte `application` da chave conterá o nome da sua aplicação, conforme definido pelo valor de configuração `name` dentro do arquivo de configuração `app` da sua aplicação. Como o nome da aplicação faz parte da chave da tabela DynamoDB, você pode usar a mesma tabela para armazenar jobs com falha para várias aplicações Laravel.

Além disso, certifique-se de instalar o AWS SDK para que sua aplicação Laravel possa se comunicar com o Amazon DynamoDB:

```shell
composer require aws/aws-sdk-php
```

Em seguida, defina o valor da opção de configuração `queue.failed.driver` como `dynamodb`. Além disso, você deve definir as opções de configuração `key`, `secret` e `region` dentro do array de configuração de jobs com falha. Essas opções serão usadas para autenticar com a AWS. Ao usar o driver `dynamodb`, a opção de configuração `queue.failed.database` é desnecessária:

```php
'failed' => [
    'driver' => env('QUEUE_FAILED_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'failed_jobs',
],
```

<a name="disabling-failed-job-storage"></a>
### Desativando o Armazenamento de Jobs com Falha

Você pode instruir o Laravel a descartar jobs com falha sem armazená-los definindo o valor da opção de configuração `queue.failed.driver` como `null`. Normalmente, isso pode ser feito por meio da variável de ambiente `QUEUE_FAILED_DRIVER`:

```ini
QUEUE_FAILED_DRIVER=null
```

<a name="failed-job-events"></a>
### Eventos de Jobs com Falha

Se você quiser registrar um listener de evento que será invocado quando um job falhar, pode usar o método `failing` da facade `Queue`. Por exemplo, podemos anexar uma closure a esse evento a partir do método `boot` do `AppServiceProvider` incluído no Laravel:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Queue;
use Illuminate\Support\ServiceProvider;
use Illuminate\Queue\Events\JobFailed;

class AppServiceProvider extends ServiceProvider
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
        Queue::failing(function (JobFailed $event) {
            // $event->connectionName
            // $event->job
            // $event->exception
        });
    }
}
```

<a name="clearing-jobs-from-queues"></a>
## Limpando Jobs das Filas

> [!NOTE]
> Ao usar [Horizon](/docs/{{version}}/horizon), você deve usar o comando `horizon:clear` para limpar jobs da fila em vez do comando `queue:clear`.

Se você quiser excluir todos os jobs da fila padrão da conexão padrão, pode fazê-lo usando o comando Artisan `queue:clear`:

```shell
php artisan queue:clear
```

Você também pode fornecer o argumento `connection` e a opção `queue` para excluir jobs de uma conexão e fila específicas:

```shell
php artisan queue:clear redis --queue=emails
```

> [!WARNING]
> Limpar jobs de filas está disponível apenas para os drivers de fila SQS, Redis e database. Além disso, o processo de exclusão de mensagens do SQS leva até 60 segundos, então jobs enviados para a fila SQS até 60 segundos após você limpar a fila também podem ser excluídos.

<a name="monitoring-your-queues"></a>
## Monitorando Suas Filas

Se sua fila receber um influxo repentino de jobs, ela pode ficar sobrecarregada, levando a um longo tempo de espera para que os jobs concluam. Se você quiser, o Laravel pode alertá-lo quando a contagem de jobs da sua fila exceder um limite especificado.

Para começar, você deve agendar o comando `queue:monitor` para [executar a cada minuto](/docs/{{version}}/scheduling). O comando aceita os nomes das filas que você deseja monitorar, bem como o limite de contagem de jobs desejado:

```shell
php artisan queue:monitor redis:default,redis:deployments --max=100
```

Agendar esse comando sozinho não é suficiente para acionar uma notificação alertando sobre o status de sobrecarga da fila. Quando o comando encontra uma fila cuja contagem de jobs excede seu limite, um evento `Illuminate\Queue\Events\QueueBusy` será despachado. Você pode escutar esse evento dentro do `AppServiceProvider` da sua aplicação para enviar uma notificação a você ou à sua equipe de desenvolvimento:

```php
use App\Notifications\QueueHasLongWaitTime;
use Illuminate\Queue\Events\QueueBusy;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Event::listen(function (QueueBusy $event) {
        Notification::route('mail', 'dev@example.com')
            ->notify(new QueueHasLongWaitTime(
                $event->connectionName,
                $event->queue,
                $event->size
            ));
    });
}
```

<a name="testing"></a>
## Testes

Ao testar código que despacha jobs, você pode querer instruir o Laravel a não executar realmente o próprio job, já que o código do job pode ser testado direta e separadamente do código que o despacha. É claro que, para testar o próprio job, você pode criar uma instância do job e invocar o método `handle` diretamente no seu teste.

Você pode usar o método `fake` da facade `Queue` para impedir que jobs enfileirados sejam realmente enviados para a fila. Depois de chamar o método `fake` da facade `Queue`, você pode então afirmar que a aplicação tentou enviar jobs para a fila:

```php tab=Pest
<?php

use App\Jobs\AnotherJob;
use App\Jobs\ShipOrder;
use Illuminate\Support\Facades\Queue;

test('orders can be shipped', function () {
    Queue::fake();

    // Realize o envio do pedido

    // Afirme que nenhum job foi enfileirado
    Queue::assertNothingPushed();

    // Assert a job was pushed to a given queue...
    Queue::assertPushedOn('queue-name', ShipOrder::class);

    // Assert a job was pushed
    Queue::assertPushed(ShipOrder::class);

    // Assert a job was pushed exactly once...
    Queue::assertPushedOnce(ShipOrder::class);

    // Assert a job was pushed twice...
    Queue::assertPushedTimes(ShipOrder::class, 2);

    // Assert a job was not pushed...
    Queue::assertNotPushed(AnotherJob::class);

    // Assert that a closure was pushed to the queue...
    Queue::assertClosurePushed();

    // Assert that a closure was not pushed...
    Queue::assertClosureNotPushed();

    // Assert the total number of jobs that were pushed...
    Queue::assertCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Jobs\AnotherJob;
use App\Jobs\ShipOrder;
use Illuminate\Support\Facades\Queue;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Queue::fake();

        // Realize o envio do pedido

        // Afirme que nenhum job foi enfileirado
        Queue::assertNothingPushed();

        // Assert a job was pushed to a given queue...
        Queue::assertPushedOn('queue-name', ShipOrder::class);

        // Assert a job was pushed
        Queue::assertPushed(ShipOrder::class);

        // Assert a job was pushed exactly once...
        Queue::assertPushedOnce(ShipOrder::class);

        // Assert a job was pushed twice...
        Queue::assertPushedTimes(ShipOrder::class, 2);

        // Assert a job was not pushed...
        Queue::assertNotPushed(AnotherJob::class);

        // Assert that a closure was pushed to the queue...
        Queue::assertClosurePushed();

        // Assert that a closure was not pushed...
        Queue::assertClosureNotPushed();

        // Assert the total number of jobs that were pushed...
        Queue::assertCount(3);
    }
}
```

Você pode passar uma closure aos métodos `assertPushed`, `assertNotPushed`, `assertClosurePushed` ou `assertClosureNotPushed` para afirmar que um job foi enviado e passa em um determinado "teste de veracidade". Se pelo menos um job enviado passar no teste de veracidade fornecido, a asserção será bem-sucedida:

```php
use Illuminate\Queue\CallQueuedClosure;

Queue::assertPushed(function (ShipOrder $job) use ($order) {
    return $job->order->id === $order->id;
});

Queue::assertClosurePushed(function (CallQueuedClosure $job) {
    return $job->name === 'validate-order';
});
```

Como alternativa, você pode passar um array de valores de propriedades esperados como segundo argumento de `assertPushed` ou `assertNotPushed`, ou como terceiro argumento de `assertPushedOn`:

```php
Queue::assertPushed(ShipOrder::class, ['order' => $order]);

Queue::assertPushedOn('shipping', ShipOrder::class, ['order' => $order]);
```

Todas as propriedades especificadas devem corresponder. Os valores são comparados usando igualdade estrita, enquanto os models Eloquent são comparados usando seu método `is`. Os métodos `assertDispatched`, `assertNotDispatched`, `assertDispatchedSync` e `assertDispatchedAfterResponse` da facade `Bus` também aceitam um array de valores de propriedades esperados como seu segundo argumento.

<a name="faking-a-subset-of-jobs"></a>
### Simulando um Subconjunto de Jobs

Se você precisar apenas simular jobs específicos, permitindo que seus outros jobs sejam executados normalmente, pode passar os nomes das classes dos jobs que devem ser simulados ao método `fake`:

```php tab=Pest
test('orders can be shipped', function () {
    Queue::fake([
        ShipOrder::class,
    ]);

    // Realize o envio do pedido

    // Afirme que um job foi enfileirado duas vezes
    Queue::assertPushedTimes(ShipOrder::class, 2);
});
```

```php tab=PHPUnit
public function test_orders_can_be_shipped(): void
{
    Queue::fake([
        ShipOrder::class,
    ]);

    // Realize o envio do pedido

    // Afirme que um job foi enfileirado duas vezes
    Queue::assertPushedTimes(ShipOrder::class, 2);
}
```

Você pode simular todos os jobs, exceto um conjunto de jobs especificados, usando o método `except`:

```php
Queue::fake()->except([
    ShipOrder::class,
]);
```

<a name="testing-job-chains"></a>
### Testando Encadeamentos de Jobs

Para testar encadeamentos de jobs, você precisará utilizar os recursos de simulação da facade `Bus`. O método `assertChained` da facade `Bus` pode ser usado para afirmar que um [encadeamento de jobs](/docs/{{version}}/queues#job-chaining) foi despachado. O método `assertChained` aceita um array de jobs encadeados como seu primeiro argumento:

```php
use App\Jobs\RecordShipment;
use App\Jobs\ShipOrder;
use App\Jobs\UpdateInventory;
use Illuminate\Support\Facades\Bus;

Bus::fake();

// ...

Bus::assertChained([
    ShipOrder::class,
    RecordShipment::class,
    UpdateInventory::class
]);
```

Como você pode ver no exemplo acima, o array de jobs encadeados pode ser um array de nomes de classes do job. No entanto, você também pode fornecer um array de instâncias reais de job. Ao fazer isso, o Laravel garantirá que as instâncias de job sejam da mesma classe e tenham os mesmos valores de propriedades dos jobs encadeados despachados pela sua aplicação:

```php
Bus::assertChained([
    new ShipOrder,
    new RecordShipment,
    new UpdateInventory,
]);
```

Você pode usar o método `assertDispatchedWithoutChain` para afirmar que um job foi enviado sem um encadeamento de jobs:

```php
Bus::assertDispatchedWithoutChain(ShipOrder::class);
```

<a name="testing-chain-modifications"></a>
#### Testando Modificações no Encadeamento

Se um job encadeado [adiciona jobs ao início ou ao final de um encadeamento existente](#adding-jobs-to-the-chain), você pode usar o método `assertHasChain` do job para afirmar que o job tem o encadeamento esperado de jobs restantes:

```php
$job = new ProcessPodcast;

$job->handle();

$job->assertHasChain([
    new TranscribePodcast,
    new OptimizePodcast,
    new ReleasePodcast,
]);
```

O método `assertDoesntHaveChain` pode ser usado para afirmar que o encadeamento restante do job está vazio:

```php
$job->assertDoesntHaveChain();
```

<a name="testing-chained-batches"></a>
#### Testando Lotes Encadeados

Se seu encadeamento de jobs [contém um lote de jobs](#chains-and-batches), você pode afirmar que o lote encadeado corresponde às suas expectativas inserindo uma definição `Bus::chainedBatch` dentro da sua asserção de encadeamento:

```php
use App\Jobs\ShipOrder;
use App\Jobs\UpdateInventory;
use Illuminate\Bus\PendingBatch;
use Illuminate\Support\Facades\Bus;

Bus::assertChained([
    new ShipOrder,
    Bus::chainedBatch(function (PendingBatch $batch) {
        return $batch->jobs->count() === 3;
    }),
    new UpdateInventory,
]);
```

<a name="testing-job-batches"></a>
### Testando Lotes de Jobs

O método `assertBatched` da facade `Bus` pode ser usado para afirmar que um [lote de jobs](/docs/{{version}}/queues#job-batching) foi despachado. A closure fornecida ao método `assertBatched` recebe uma instância de `Illuminate\Bus\PendingBatch`, que pode ser usada para inspecionar os jobs dentro do lote:

```php
use Illuminate\Bus\PendingBatch;
use Illuminate\Support\Facades\Bus;

Bus::fake();

// ...

Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->name == 'Import CSV' &&
           $batch->jobs->count() === 10;
});
```

O método `hasJobs` pode ser usado no lote pendente para verificar se o lote contém os jobs esperados. O método aceita um array de instâncias de job, nomes de classes ou closures:

```php
Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->hasJobs([
        new ProcessCsvRow(row: 1),
        new ProcessCsvRow(row: 2),
        new ProcessCsvRow(row: 3),
    ]);
});
```

Ao usar closures, a closure receberá a instância do job. O tipo de job esperado será inferido do type-hint da closure:

```php
Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->hasJobs([
        fn (ProcessCsvRow $job) => $job->row === 1,
        fn (ProcessCsvRow $job) => $job->row === 2,
        fn (ProcessCsvRow $job) => $job->row === 3,
    ]);
});
```

Se você só precisar afirmar que um determinado job foi despachado dentro de um lote, você pode usar o método `assertBatchedJob`. Esse método busca entre os jobs de todos os lotes despachados, incluindo jobs dentro de encadeamentos. Assim como o método `assertDispatched`, você pode passar um número inteiro para afirmar que o job foi incluído em lotes um número específico de vezes, um array de valores de propriedades esperados ou uma closure que recebe a instância do job:

```php
Bus::assertBatchedJob(ProcessCsvRow::class, 3);

Bus::assertBatchedJob(ProcessCsvRow::class, ['row' => 1]);

Bus::assertBatchedJob(fn (ProcessCsvRow $job) => $job->row === 2);
```

Você pode usar o método `assertBatchCount` para afirmar que um determinado número de lotes foi despachado:

```php
Bus::assertBatchCount(3);
```

Você pode usar `assertNothingBatched` para afirmar que nenhum lote foi despachado:

```php
Bus::assertNothingBatched();
```

<a name="testing-job-batch-interaction"></a>
#### Testando Interação entre Job e Lote

Além disso, você pode ocasionalmente precisar testar a interação de um job individual com seu lote subjacente. Por exemplo, você pode precisar testar se um job cancelou o processamento adicional do seu lote. Para isso, você precisa atribuir um lote simulado ao job por meio do método `withFakeBatch`. O método `withFakeBatch` retorna uma tupla contendo a instância do job e o lote simulado:

```php
[$job, $batch] = (new ShipOrder)->withFakeBatch();

$job->handle();

$this->assertTrue($batch->cancelled());
$this->assertEmpty($batch->added);
```

<a name="testing-job-queue-interactions"></a>
### Testando Interações entre Job e Fila

Às vezes, você pode precisar testar se um job enfileirado [se libera de volta para a fila](#manually-releasing-a-job). Ou pode precisar testar se o job excluiu a si mesmo. Você pode testar essas interações com a fila instanciando o job e invocando o método `withFakeQueueInteractions`.

Depois que as interações com a fila do job tiverem sido simuladas, você pode invocar o método `handle` no job. Depois de invocar o job, vários métodos de asserção ficam disponíveis para verificar as interações com a fila do job:

```php
use App\Exceptions\CorruptedAudioException;
use App\Jobs\ProcessPodcast;

$job = (new ProcessPodcast)->withFakeQueueInteractions();

$job->handle();

$job->assertReleased(delay: 30);
$job->assertDeleted();
$job->assertNotDeleted();
$job->assertFailed();
$job->assertFailedWith(CorruptedAudioException::class);
$job->assertNotFailed();
```

<a name="job-events"></a>
## Eventos de Job

Usando os métodos `before` e `after` na [facade](/docs/{{version}}/facades) `Queue`, você pode especificar callbacks a serem executados antes ou depois que um job enfileirado seja processado. Esses callbacks são uma ótima oportunidade para gerar logs adicionais ou incrementar estatísticas para um painel. Normalmente, você deve chamar esses métodos a partir do método `boot` de um [service provider](/docs/{{version}}/providers). Por exemplo, podemos usar o `AppServiceProvider` incluído no Laravel:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Queue;
use Illuminate\Support\ServiceProvider;
use Illuminate\Queue\Events\JobProcessed;
use Illuminate\Queue\Events\JobProcessing;

class AppServiceProvider extends ServiceProvider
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
        Queue::before(function (JobProcessing $event) {
            // $event->connectionName
            // $event->job
            // $event->job->payload()
        });

        Queue::after(function (JobProcessed $event) {
            // $event->connectionName
            // $event->job
            // $event->job->payload()
        });
    }
}
```

Usando o método `looping` na [facade](/docs/{{version}}/facades) `Queue`, você pode especificar callbacks que são executados antes que o worker tente buscar um job de uma fila. Por exemplo, você pode registrar uma closure para reverter quaisquer transações que tenham ficado abertas por um job com falha anterior:

```php
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;

Queue::looping(function () {
    while (DB::transactionLevel() > 0) {
        DB::rollBack();
    }
});
```

O Laravel também despacha um evento `Illuminate\Queue\Events\WorkerIdle` quando um worker de fila não consegue recuperar um job da fila:

```php
use Illuminate\Queue\Events\WorkerIdle;
use Illuminate\Support\Facades\Event;

Event::listen(function (WorkerIdle $event) {
    // $event->connectionName
    // $event->queue
    // $event->workerOptions
});
```
