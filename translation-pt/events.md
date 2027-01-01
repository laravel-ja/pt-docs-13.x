# Eventos

- [Introdução](#introduction)
- [Gerando Eventos e Listeners](#generating-events-and-listeners)
- [Registrando Eventos e Listeners](#registering-events-and-listeners)
    - [Descoberta de Eventos](#event-discovery)
    - [Registrando Eventos Manualmente](#manually-registering-events)
    - [Listeners Baseados em Closure](#closure-listeners)
- [Definindo Eventos](#defining-events)
- [Definindo Listeners](#defining-listeners)
- [Listeners de Eventos Enfileirados](#queued-event-listeners)
    - [Interagindo Manualmente com a Fila](#manually-interacting-with-the-queue)
    - [Listeners de Eventos Enfileirados e Transações de Banco de Dados](#queued-event-listeners-and-database-transactions)
    - [Middleware de Listeners Enfileirados](#queued-listener-middleware)
    - [Listeners Enfileirados Criptografados](#encrypted-queued-listeners)
    - [Listeners de Eventos Únicos](#unique-event-listeners)
        - [Mantendo Listeners Únicos Até o Processamento Começar](#keeping-listeners-unique-until-processing-begins)
        - [Locks de Listeners Únicos](#unique-listener-locks)
    - [Listeners de Eventos com Debounce](#debounced-event-listeners)
    - [Tratando Jobs com Falha](#handling-failed-jobs)
- [Despachando Eventos](#dispatching-events)
    - [Despachando Eventos Após Transações de Banco de Dados](#dispatching-events-after-database-transactions)
    - [Adiando Eventos](#deferring-events)
- [Assinantes de Eventos](#event-subscribers)
    - [Escrevendo Assinantes de Eventos](#writing-event-subscribers)
    - [Registrando Assinantes de Eventos](#registering-event-subscribers)
- [Testes](#testing)
    - [Simulando um Subconjunto de Eventos](#faking-a-subset-of-events)
    - [Fakes de Eventos com Escopo](#scoped-event-fakes)

<a name="introduction"></a>
## Introdução

Os eventos do Laravel fornecem uma implementação simples do padrão observer, permitindo que você assine e escute vários eventos que ocorrem na sua aplicação. As classes de evento são normalmente armazenadas no diretório `app/Events`, enquanto seus listeners são armazenados em `app/Listeners`. Não se preocupe se você não vir esses diretórios na sua aplicação, pois eles serão criados para você quando você gerar eventos e listeners usando os comandos de console do Artisan.

Os eventos servem como uma ótima maneira de desacoplar vários aspectos da sua aplicação, já que um único evento pode ter vários listeners que não dependem uns dos outros. Por exemplo, você pode querer enviar uma notificação do Slack ao seu usuário toda vez que um pedido for enviado. Em vez de acoplar seu código de processamento de pedidos ao seu código de notificação do Slack, você pode emitir um evento `App\Events\OrderShipped` que um listener pode receber e usar para despachar uma notificação do Slack.

<a name="generating-events-and-listeners"></a>
## Gerando Eventos e Listeners

Para gerar eventos e listeners rapidamente, você pode usar os comandos Artisan `make:event` e `make:listener`:

```shell
php artisan make:event PodcastProcessed

php artisan make:listener SendPodcastNotification --event=PodcastProcessed
```

Por conveniência, você também pode invocar os comandos Artisan `make:event` e `make:listener` sem argumentos adicionais. Quando você faz isso, o Laravel solicitará automaticamente o nome da classe e, ao criar um listener, o evento que ele deve escutar:

```shell
php artisan make:event

php artisan make:listener
```

<a name="registering-events-and-listeners"></a>
## Registrando Eventos e Listeners

<a name="event-discovery"></a>
### Descoberta de Eventos

Por padrão, o Laravel encontrará e registrará automaticamente seus event listeners examinando o diretório `Listeners` da sua aplicação. Quando o Laravel encontrar qualquer método da classe de listener que comece com `handle` ou `__invoke`, ele registrará esses métodos como event listeners do evento indicado pelo type-hint na assinatura do método:

```php
use App\Events\PodcastProcessed;

class SendPodcastNotification
{
    /**
     * Handle the event.
     */
    public function handle(PodcastProcessed $event): void
    {
        // ...
    }
}
```

Você pode escutar vários eventos usando os tipos union do PHP:

```php
/**
 * Handle the event.
 */
public function handle(PodcastProcessed|PodcastPublished $event): void
{
    // ...
}
```

Se você planeja armazenar seus listeners em um diretório diferente ou em vários diretórios, você pode instruir o Laravel a examinar esses diretórios usando o método `withEvents` no arquivo `bootstrap/app.php` da sua aplicação:

```php
->withEvents(discover: [
    __DIR__.'/../app/Domain/Orders/Listeners',
])
```

Você pode procurar listeners em vários diretórios semelhantes usando o caractere `*` como curinga:

```php
->withEvents(discover: [
    __DIR__.'/../app/Domain/*/Listeners',
])
```

O comando `event:list` pode ser usado para listar todos os listeners registrados na sua aplicação:

```shell
php artisan event:list
```

<a name="event-discovery-in-production"></a>
#### Descoberta de Eventos em Produção

Para dar à sua aplicação um impulso de velocidade, você deve armazenar em cache um manifesto de todos os listeners da sua aplicação usando os comandos Artisan `optimize` ou `event:cache`. Normalmente, esse comando deve ser executado como parte do seu [processo de implantação](/docs/{{version}}/deployment#optimization). Esse manifesto será usado pelo framework para acelerar o processo de registro de eventos. O comando `event:clear` pode ser usado para destruir o cache de eventos.

<a name="dynamic-event-discovery"></a>
#### Descoberta Dinâmica de Eventos

Para controlar dinamicamente se um determinado listener é descoberto, você pode implementar a interface `ShouldBeDiscovered` na classe do listener e definir um método `shouldBeDiscovered` que retorna um valor booleano. Se o método retornar `false`, o listener não será registrado durante a descoberta de eventos:

```php
use Illuminate\Contracts\Events\ShouldBeDiscovered;

class SendPodcastNotification implements ShouldBeDiscovered
{
    /**
     * Handle the event.
     */
    public function handle(PodcastProcessed $event): void
    {
        // ...
    }

    /**
     * Determine se o listener deve ser descoberto
     */
    public static function shouldBeDiscovered(): bool
    {
        return app()->environment('production');
    }
}
```

<a name="manually-registering-events"></a>
### Registrando Eventos Manualmente

Usando a facade `Event`, você pode registrar manualmente eventos e seus listeners correspondentes dentro do método `boot` do `AppServiceProvider` da sua aplicação:

```php
use App\Domain\Orders\Events\PodcastProcessed;
use App\Domain\Orders\Listeners\SendPodcastNotification;
use Illuminate\Support\Facades\Event;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Event::listen(
        PodcastProcessed::class,
        SendPodcastNotification::class,
    );
}
```

O comando `event:list` pode ser usado para listar todos os listeners registrados na sua aplicação:

```shell
php artisan event:list
```

<a name="closure-listeners"></a>
### Listeners Baseados em Closure

Normalmente, os listeners são definidos como classes; no entanto, você também pode registrar manualmente event listeners baseados em closure no método `boot` do `AppServiceProvider` da sua aplicação:

```php
use App\Events\PodcastProcessed;
use Illuminate\Support\Facades\Event;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Event::listen(function (PodcastProcessed $event) {
        // ...
    });
}
```

<a name="queueable-anonymous-event-listeners"></a>
#### Listeners Anônimos Baseados em Closure que Podem Ser Enfileirados

Ao registrar event listeners baseados em closure, você pode envolver a closure do listener dentro da função `Illuminate\Events\queueable` para instruir o Laravel a executar o listener usando a [fila](/docs/{{version}}/queues):

```php
use App\Events\PodcastProcessed;
use function Illuminate\Events\queueable;
use Illuminate\Support\Facades\Event;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Event::listen(queueable(function (PodcastProcessed $event) {
        // ...
    }));
}
```

Assim como os jobs enfileirados, você pode usar os métodos `onConnection`, `onQueue` e `delay` para personalizar a execução do listener enfileirado:

```php
Event::listen(queueable(function (PodcastProcessed $event) {
    // ...
})->onConnection('redis')->onQueue('podcasts')->delay(now()->plus(seconds: 10)));
```

Se você quiser tratar falhas de listeners anônimos enfileirados, você pode fornecer uma closure ao método `catch` ao definir o listener `queueable`. Essa closure receberá a instância do evento e a instância `Throwable` que causou a falha do listener:

```php
use App\Events\PodcastProcessed;
use function Illuminate\Events\queueable;
use Illuminate\Support\Facades\Event;
use Throwable;

Event::listen(queueable(function (PodcastProcessed $event) {
    // ...
})->catch(function (PodcastProcessed $event, Throwable $e) {
    // O listener enfileirado falhou
}));
```

<a name="wildcard-event-listeners"></a>
#### Listeners com Caractere Curinga

Você também pode registrar listeners usando o caractere `*` como parâmetro curinga, permitindo capturar vários eventos no mesmo listener. Os listeners curinga recebem o nome do evento como primeiro argumento e todo o array de dados do evento como segundo argumento:

```php
Event::listen('event.*', function (string $eventName, array $data) {
    // ...
});
```

<a name="defining-events"></a>
## Definindo Eventos

Uma classe de evento é essencialmente um contêiner de dados que guarda as informações relacionadas ao evento. Por exemplo, vamos supor que um evento `App\Events\OrderShipped` receba um objeto [Eloquent ORM](/docs/{{version}}/eloquent):

```php
<?php

namespace App\Events;

use App\Models\Order;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class OrderShipped
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    /**
     * Crie uma nova instância de evento
     */
    public function __construct(
        public Order $order,
    ) {}
}
```

Como você pode ver, essa classe de evento não contém nenhuma lógica. Ela é um contêiner para a instância de `App\Models\Order` que foi comprada. A trait `SerializesModels` usada pelo evento serializará de forma transparente qualquer model Eloquent se o objeto do evento for serializado usando a função `serialize` do PHP, como ao utilizar [listeners enfileirados](#queued-event-listeners).

<a name="defining-listeners"></a>
## Definindo Listeners

Em seguida, vamos dar uma olhada no listener do nosso evento de exemplo. Os event listeners recebem instâncias do evento em seu método `handle`. O comando Artisan `make:listener`, quando invocado com a opção `--event`, importará automaticamente a classe de evento adequada e aplicará o type-hint do evento no método `handle`. Dentro do método `handle`, você pode executar todas as ações necessárias para responder ao evento:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;

class SendShipmentNotification
{
    /**
     * Create the event listener.
     */
    public function __construct() {}

    /**
     * Handle the event.
     */
    public function handle(OrderShipped $event): void
    {
        // Access the order using $event->order...
    }
}
```

> [!NOTE]
> Seus event listeners também podem receber, por type-hint em seus construtores, quaisquer dependências de que precisem. Todos os event listeners são resolvidos por meio do [service container](/docs/{{version}}/container) do Laravel, então as dependências serão injetadas automaticamente.

<a name="stopping-the-propagation-of-an-event"></a>
#### Interrompendo a Propagação de um Evento

Às vezes, você pode querer interromper a propagação de um evento para outros listeners. Você pode fazer isso retornando `false` do método `handle` do seu listener.

<a name="queued-event-listeners"></a>
## Listeners de Eventos Enfileirados

Enfileirar listeners pode ser benéfico se o seu listener for executar uma tarefa lenta, como enviar um e-mail ou fazer uma requisição HTTP. Antes de usar listeners enfileirados, certifique-se de [configurar sua fila](/docs/{{version}}/queues) e iniciar um worker de fila no seu servidor ou no seu ambiente de desenvolvimento local.

Para especificar que um listener deve ser enfileirado, adicione a interface `ShouldQueue` à classe do listener. Os listeners gerados pelos comandos Artisan `make:listener` já têm essa interface importada no namespace atual, então você pode usá-la imediatamente:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;

class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

É isso! Agora, quando um evento tratado por esse listener for despachado, o listener será automaticamente enfileirado pelo despachante de eventos usando o [sistema de filas](/docs/{{version}}/queues) do Laravel. Se nenhuma exceção for lançada quando o listener for executado pela fila, o job enfileirado será automaticamente excluído após concluir o processamento.

<a name="customizing-the-queue-connection-queue-name"></a>
#### Personalizando a Conexão da Fila, o Nome e o Delay

Se você quiser personalizar a conexão da fila, o nome da fila ou o tempo de delay da fila de um event listener, você pode usar os atributos `Connection`, `Queue` e `Delay` na classe do seu listener:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Delay;
use Illuminate\Queue\Attributes\Queue;

#[Connection('sqs')]
#[Queue('listeners')]
#[Delay(60)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```
Se você quiser definir a conexão da fila, o nome da fila ou o delay do listener em tempo de execução, você pode definir métodos `viaConnection`, `viaQueue` ou `withDelay` no listener:

```php
/**
 * Get the name of the listener's queue connection.
 */
public function viaConnection(): string
{
    return 'sqs';
}

/**
 * Obtenha o nome da fila do listener
 */
public function viaQueue(): string
{
    return 'listeners';
}

/**
 * Obtenha o número de segundos antes de o job ser processado
 */
public function withDelay(OrderShipped $event): int
{
    return $event->highPriority ? 0 : 60;
}
```

Se você quiser que todos os seus listeners enfileirados usem a mesma fila sem personalizar cada classe de listener, você pode [rotear o contrato `ShouldQueue` para uma fila](/docs/{{version}}/queues#queue-routing).

<a name="conditionally-queueing-listeners"></a>
#### Enfileirando Listeners Condicionalmente

Às vezes, você pode precisar determinar se um listener deve ser enfileirado com base em alguns dados que só estão disponíveis em tempo de execução. Para isso, um método `shouldQueue` pode ser adicionado a um listener para determinar se o listener deve ser enfileirado. Se o método `shouldQueue` retornar `false`, o listener não será enfileirado:

```php
<?php

namespace App\Listeners;

use App\Events\OrderCreated;
use Illuminate\Contracts\Queue\ShouldQueue;

class RewardGiftCard implements ShouldQueue
{
    /**
     * Reward a gift card to the customer.
     */
    public function handle(OrderCreated $event): void
    {
        // ...
    }

    /**
     * Determine se o listener deve ser enfileirado
     */
    public function shouldQueue(OrderCreated $event): bool
    {
        return $event->order->subtotal >= 5000;
    }
}
```

<a name="manually-interacting-with-the-queue"></a>
### Interagindo Manualmente com a Fila

Se você precisar acessar manualmente os métodos `delete` e `release` do job de fila subjacente do listener, você pode fazer isso usando a trait `Illuminate\Queue\InteractsWithQueue`. Essa trait é importada por padrão nos listeners gerados e fornece acesso a esses métodos:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    /**
     * Manipule o evento
     */
    public function handle(OrderShipped $event): void
    {
        if ($condition) {
            $this->release(30);
        }
    }
}
```

<a name="queued-event-listeners-and-database-transactions"></a>
### Listeners de Eventos Enfileirados e Transações de Banco de Dados

Quando listeners enfileirados são despachados dentro de transações de banco de dados, eles podem ser processados pela fila antes que a transação de banco de dados tenha sido confirmada. Quando isso acontece, quaisquer atualizações feitas por você em models ou registros de banco de dados durante a transação de banco de dados podem ainda não estar refletidas no banco de dados. Além disso, quaisquer models ou registros de banco de dados criados dentro da transação podem não existir no banco de dados. Se o seu listener depende desses models, erros inesperados podem ocorrer quando o job que despacha o listener enfileirado for processado.

Se a opção de configuração `after_commit` da conexão da sua fila estiver definida como `false`, você ainda pode indicar que um determinado listener enfileirado deve ser despachado somente após todas as transações de banco de dados abertas terem sido confirmadas, implementando a interface `ShouldQueueAfterCommit` na classe do listener:

```php
<?php

namespace App\Listeners;

use Illuminate\Contracts\Queue\ShouldQueueAfterCommit;
use Illuminate\Queue\InteractsWithQueue;

class SendShipmentNotification implements ShouldQueueAfterCommit
{
    use InteractsWithQueue;
}
```

> [!NOTE]
> Para saber mais sobre como contornar esses problemas, consulte a documentação sobre [jobs enfileirados e transações de banco de dados](/docs/{{version}}/queues#jobs-and-database-transactions).

<a name="queued-listener-middleware"></a>
### Middleware de Listeners Enfileirados

Os listeners enfileirados também podem utilizar [middleware de job](/docs/{{version}}/queues#job-middleware). Os middlewares de job permitem que você envolva a execução de listeners enfileirados com lógica personalizada, reduzindo o código repetitivo (boilerplate) nos próprios listeners. Depois de criar os middlewares de job, eles podem ser anexados a um listener retornando-os do método `middleware` do listener:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use App\Jobs\Middleware\RateLimited;
use Illuminate\Contracts\Queue\ShouldQueue;

class SendShipmentNotification implements ShouldQueue
{
    /**
     * Handle the event.
     */
    public function handle(OrderShipped $event): void
    {
        // Process the event...
    }

    /**
     * Obtenha o middleware pelo qual o listener deve passar
     *
     * @return array<int, object>
     */
    public function middleware(OrderShipped $event): array
    {
        return [new RateLimited];
    }
}
```

<a name="encrypted-queued-listeners"></a>
#### Listeners Enfileirados Criptografados

O Laravel permite que você garanta a privacidade e a integridade dos dados de um listener enfileirado por meio da [criptografia](/docs/{{version}}/encryption). Para começar, basta adicionar a interface `ShouldBeEncrypted` à classe do listener. Depois que essa interface for adicionada à classe, o Laravel criptografará automaticamente seu listener antes de colocá-lo em uma fila:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;

class SendShipmentNotification implements ShouldQueue, ShouldBeEncrypted
{
    // ...
}
```

<a name="unique-event-listeners"></a>
### Listeners de Eventos Únicos

> [!WARNING]
> Os listeners únicos requerem um driver de cache que suporte [locks](/docs/{{version}}/cache#atomic-locks). Atualmente, os drivers de cache `memcached`, `redis`, `dynamodb`, `database`, `file` e `array` suportam locks atômicos.

Às vezes, você pode querer garantir que apenas uma instância de um listener específico esteja na fila a qualquer momento. Você pode fazer isso implementando a interface `ShouldBeUnique` na classe do seu listener:

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Contracts\Queue\ShouldQueue;

class AcquireProductKey implements ShouldQueue, ShouldBeUnique
{
    public function __invoke(LicenseSaved $event): void
    {
        // ...
    }
}
```

No exemplo acima, o listener `AcquireProductKey` é único. Portanto, o listener não será enfileirado se outra instância do listener já estiver na fila e ainda não tiver concluído o processamento. Isso garante que apenas uma chave de produto seja adquirida para cada licença, mesmo se a licença for salva várias vezes em rápida sucessão.

Em certos casos, você pode querer definir uma "chave" específica que torna o listener único ou especificar um timeout além do qual o listener deixa de ser único. Para isso, você pode definir propriedades ou métodos `uniqueId` e `uniqueFor` na classe do seu listener. Os métodos recebem a instância do evento, permitindo que você use os dados do evento para construir o valor de retorno:

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Contracts\Queue\ShouldQueue;

class AcquireProductKey implements ShouldQueue, ShouldBeUnique
{
    /**
     * O número de segundos após o qual o lock exclusivo do listener será liberado
     *
     * @var int
     */
    public $uniqueFor = 3600;

    public function __invoke(LicenseSaved $event): void
    {
        // ...
    }

    /**
     * Obtenha o ID exclusivo do listener
     */
    public function uniqueId(LicenseSaved $event): string
    {
        return 'listener:'.$event->license->id;
    }
}
```

No exemplo acima, o listener `AcquireProductKey` é único por ID de licença. Portanto, quaisquer novos despachos do listener para a mesma licença serão ignorados até que o listener existente conclua o processamento. Isso impede que chaves de produto duplicadas sejam adquiridas para a mesma licença. Além disso, se o listener existente não for processado dentro de uma hora, o lock único será liberado e outro listener com a mesma chave única poderá ser enfileirado.

> [!WARNING]
> Se a sua aplicação despacha eventos de vários servidores web ou contêineres, você deve garantir que todos os seus servidores estejam se comunicando com o mesmo servidor de cache central para que o Laravel possa determinar com precisão se um listener é único.

<a name="keeping-listeners-unique-until-processing-begins"></a>
#### Mantendo Listeners Únicos Até o Processamento Começar

Por padrão, os listeners únicos são "desbloqueados" após um listener concluir o processamento ou falhar em todas as suas tentativas de nova tentativa. No entanto, pode haver situações em que você gostaria que seu listener fosse desbloqueado imediatamente antes de ser processado. Para isso, seu listener deve implementar o contrato `ShouldBeUniqueUntilProcessing` em vez do contrato `ShouldBeUnique`:

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Queue\ShouldBeUniqueUntilProcessing;
use Illuminate\Contracts\Queue\ShouldQueue;

class AcquireProductKey implements ShouldQueue, ShouldBeUniqueUntilProcessing
{
    // ...
}
```

<a name="unique-listener-locks"></a>
#### Locks de Listeners Únicos

Nos bastidores, quando um listener `ShouldBeUnique` é despachado, o Laravel tenta adquirir um [lock](/docs/{{version}}/cache#atomic-locks) com a chave `uniqueId`. Se o lock já estiver mantido, o listener não será despachado. Esse lock é liberado quando o listener conclui o processamento ou falha em todas as suas tentativas de nova tentativa. Por padrão, o Laravel usará o driver de cache padrão para obter esse lock. No entanto, se você quiser usar outro driver para adquirir o lock, você pode definir um método `uniqueVia` que retorna o driver de cache que deve ser usado:

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

class AcquireProductKey implements ShouldQueue, ShouldBeUnique
{
    // ...

    /**
     * Obtenha o driver de cache para o lock exclusivo do listener
     */
    public function uniqueVia(LicenseSaved $event): Repository
    {
        return Cache::driver('redis');
    }
}
```

> [!NOTE]
> Se você só precisar limitar o processamento simultâneo de um listener, use em vez disso o middleware de job [WithoutOverlapping](/docs/{{version}}/queues#preventing-job-overlaps).

<a name="debounced-event-listeners"></a>
### Listeners de Eventos com Debounce

Às vezes, você pode querer tratar apenas a instância mais recente de um evento despachado repetidamente dentro de um curto período. Você pode fazer isso adicionando o atributo `DebounceFor` a um listener enfileirado:

```php
<?php

namespace App\Listeners;

use App\Events\ProductUpdated;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\DebounceFor;

#[DebounceFor(30)]
class UpdateProductSearchIndex implements ShouldQueue
{
    /**
     * Manipule o evento
     */
    public function handle(ProductUpdated $event): void
    {
        // Atualize o índice de busca do produto
    }

    /**
     * Obtenha o ID de debounce do listener
     */
    public function debounceId(ProductUpdated $event): string
    {
        return (string) $event->product->getKey();
    }
}
```

No exemplo acima, despachar repetidamente eventos `ProductUpdated` para o mesmo produto dentro de `30` segundos aplicará debounce ao listener, de modo que apenas o evento mais recente seja tratado. IDs de debounce diferentes são tratados independentemente.

Se você quiser limitar por quanto tempo um evento despachado com frequência pode adiar um listener, você pode fornecer o argumento `maxWait` ao atributo `DebounceFor`:

```php
#[DebounceFor(30, maxWait: 120)]
class UpdateProductSearchIndex implements ShouldQueue
{
    // ...
}
```

Você pode personalizar o store de cache usado para o rastreamento de debounce definindo um método `debounceVia` no seu listener. O método recebe a instância do evento e deve retornar um repositório de cache:

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

public function debounceVia(ProductUpdated $event): Repository
{
    return Cache::driver('redis');
}
```

Listeners com debounce e listeners únicos são mutuamente exclusivos. Um listener que usa o atributo `DebounceFor` não deve implementar `ShouldBeUnique`.

> [!WARNING]
> Se a sua aplicação despacha eventos de vários servidores web ou contêineres, você deve garantir que todos os seus servidores estejam se comunicando com o mesmo servidor de cache central.

<a name="handling-failed-jobs"></a>
### Tratando Jobs com Falha

Às vezes, seus event listeners enfileirados podem falhar. Se o listener enfileirado exceder o número máximo de tentativas definido pelo seu worker de fila, o método `failed` será chamado no seu listener. O método `failed` recebe a instância do evento e o `Throwable` que causou a falha:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;
use Throwable;

class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    /**
     * Manipule o evento
     */
    public function handle(OrderShipped $event): void
    {
        // ...
    }

    /**
     * Manipule uma falha de job
     */
    public function failed(OrderShipped $event, Throwable $exception): void
    {
        // ...
    }
}
```

<a name="specifying-queued-listener-maximum-attempts"></a>
#### Especificando o Número Máximo de Tentativas de um Listener Enfileirado

Se um dos seus listeners enfileirados estiver encontrando um erro, você provavelmente não quer que ele continue tentando indefinidamente. Portanto, o Laravel fornece várias maneiras de especificar quantas vezes ou por quanto tempo a execução de um listener pode ser tentada.

Você pode usar o atributo `Tries` na classe do seu listener para especificar quantas vezes o listener pode ser tentado antes de ser considerado como tendo falhado:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\InteractsWithQueue;

#[Tries(5)]
class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    // ...
}
```

Como alternativa a definir quantas vezes um listener pode ser tentado antes de falhar, você pode definir um momento a partir do qual o listener não deve mais ser tentado. Isso permite que um listener seja tentado qualquer número de vezes dentro de um determinado período. Para definir o momento a partir do qual o listener não deve mais ser tentado, adicione um método `retryUntil` à classe do seu listener. Esse método deve retornar uma instância de `DateTimeInterface`:

```php
use DateTimeInterface;

/**
 * Determine the time at which the listener should timeout.
 */
public function retryUntil(): DateTimeInterface
{
    return now()->plus(minutes: 5);
}
```

Se `retryUntil` e `tries` estiverem definidos, o Laravel dá precedência ao método `retryUntil`.

Como alternativa, você pode definir uma janela de nova tentativa relativa usando o atributo `RetryFor` na classe do seu listener:

```php
use Illuminate\Queue\Attributes\RetryFor;

#[RetryFor(minutes: 5)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

<a name="specifying-queued-listener-backoff"></a>
#### Especificando o Backoff para Listeners Enfileirados

Se você quiser configurar quantos segundos o Laravel deve aguardar antes de tentar novamente um listener que encontrou uma exceção, você pode usar o atributo `Backoff` na classe do seu listener:

```php
<?php

namespace App\Listeners;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Backoff;

#[Backoff(3)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

Se você precisar de uma lógica mais complexa para determinar o tempo de backoff do listener, você pode definir um método `backoff` no seu listener:

```php
/**
 * Calcule o número de segundos a aguardar antes de tentar novamente o listener enfileirado
 */
public function backoff(OrderShipped $event): int
{
    return 3;
}
```

Você pode configurar facilmente backoffs "exponenciais" retornando um array de valores de backoff do método `backoff`. Neste exemplo, o delay de nova tentativa será de 1 segundo para a primeira nova tentativa, 5 segundos para a segunda nova tentativa, 10 segundos para a terceira nova tentativa e 10 segundos para cada nova tentativa subsequente, se houver mais tentativas restantes:

```php
/**
 * Calcule o número de segundos a aguardar antes de tentar novamente o listener enfileirado
 *
 * @return list<int>
 */
public function backoff(OrderShipped $event): array
{
    return [1, 5, 10];
}
```

<a name="specifying-queued-listener-max-exceptions"></a>
#### Especificando o Número Máximo de Exceções para Listeners Enfileirados

Às vezes, você pode querer especificar que um listener enfileirado pode ser tentado muitas vezes, mas deve falhar se as novas tentativas forem acionadas por um determinado número de exceções não tratadas (em vez de ser liberado diretamente pelo método `release`). Para isso, você pode usar os atributos `Tries` e `MaxExceptions` na classe do seu listener:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\InteractsWithQueue;

#[Tries(25)]
#[MaxExceptions(3)]
class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    /**
     * Manipule o evento
     */
    public function handle(OrderShipped $event): void
    {
        // Process the event...
    }
}
```

Neste exemplo, o listener será tentado novamente até 25 vezes. No entanto, o listener falhará se três exceções não tratadas forem lançadas pelo listener.

<a name="specifying-queued-listener-timeout"></a>
#### Especificando o Timeout para Listeners Enfileirados

Muitas vezes, você sabe aproximadamente quanto tempo espera que seus listeners enfileirados demorem. Por esse motivo, o Laravel permite especificar um valor de "timeout". Se um listener estiver em processamento por mais tempo do que o número de segundos especificado pelo valor de timeout, o worker que está processando o listener encerrará com um erro. Você pode definir o número máximo de segundos que um listener pode executar usando o atributo `Timeout` na classe do seu listener:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Timeout;

#[Timeout(120)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

Se você quiser indicar que um listener deve ser marcado como tendo falhado em caso de timeout, você pode usar o atributo `FailOnTimeout` na classe do listener:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\FailOnTimeout;

#[FailOnTimeout]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

<a name="dispatching-events"></a>
## Despachando Eventos

Para despachar um evento, você pode chamar o método estático `dispatch` no evento. Esse método é disponibilizado no evento pela trait `Illuminate\Foundation\Events\Dispatchable`. Quaisquer argumentos passados ao método `dispatch` serão passados ao construtor do evento:

```php
<?php

namespace App\Http\Controllers;

use App\Events\OrderShipped;
use App\Models\Order;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class OrderShipmentController extends Controller
{
    /**
     * Ship the given order.
     */
    public function store(Request $request): RedirectResponse
    {
        $order = Order::findOrFail($request->order_id);

        // Lógica de envio do pedido

        OrderShipped::dispatch($order);

        return redirect('/orders');
    }
}
```

Se você quiser despachar um evento condicionalmente, você pode usar os métodos `dispatchIf` e `dispatchUnless`:

```php
OrderShipped::dispatchIf($condition, $order);

OrderShipped::dispatchUnless($condition, $order);
```

> [!NOTE]
> Ao testar, pode ser útil afirmar que certos eventos foram despachados sem realmente acionar seus listeners. As [funções auxiliares de teste embutidas](#testing) do Laravel tornam isso muito fácil.

<a name="dispatching-events-after-database-transactions"></a>
### Despachando Eventos Após Transações de Banco de Dados

Às vezes, você pode querer instruir o Laravel a despachar um evento somente após a transação de banco de dados ativa ter sido confirmada. Para isso, você pode implementar a interface `ShouldDispatchAfterCommit` na classe do evento.

Essa interface instrui o Laravel a não despachar o evento até que a transação de banco de dados atual seja confirmada. Se a transação falhar, o evento será descartado. Se nenhuma transação de banco de dados estiver em andamento quando o evento for despachado, o evento será despachado imediatamente:

```php
<?php

namespace App\Events;

use App\Models\Order;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class OrderShipped implements ShouldDispatchAfterCommit
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    /**
     * Crie uma nova instância de evento
     */
    public function __construct(
        public Order $order,
    ) {}
}
```

<a name="deferring-events"></a>
### Adiando Eventos

Eventos adiados permitem atrasar o despacho de eventos de model e a execução de event listeners até que um bloco específico de código tenha sido concluído. Isso é particularmente útil quando você precisa garantir que todos os registros relacionados sejam criados antes que os event listeners sejam acionados.

Para adiar eventos, forneça uma closure ao método `Event::defer()`:

```php
use App\Models\User;
use Illuminate\Support\Facades\Event;

Event::defer(function () {
    $user = User::create(['name' => 'Victoria Otwell']);

    $user->posts()->create(['title' => 'My first post!']);
});
```

Todos os eventos acionados dentro da closure serão despachados após a execução da closure. Isso garante que os event listeners tenham acesso a todos os registros relacionados que foram criados durante a execução adiada. Se uma exceção ocorrer dentro da closure, os eventos adiados não serão despachados.

Para adiar apenas eventos específicos, passe um array de eventos como segundo argumento ao método `defer`:

```php
use App\Models\User;
use Illuminate\Support\Facades\Event;

Event::defer(function () {
    $user = User::create(['name' => 'Victoria Otwell']);

    $user->posts()->create(['title' => 'My first post!']);
}, ['eloquent.created: '.User::class]);
```

<a name="event-subscribers"></a>
## Assinantes de Eventos

<a name="writing-event-subscribers"></a>
### Escrevendo Assinantes de Eventos

Os assinantes de eventos são classes que podem assinar vários eventos a partir da própria classe assinante, permitindo definir vários manipuladores de eventos dentro de uma única classe. Os assinantes devem definir um método `subscribe`, que recebe uma instância de despachante de eventos. Você pode chamar o método `listen` no despachante fornecido para registrar event listeners:

```php
<?php

namespace App\Listeners;

use Illuminate\Auth\Events\Login;
use Illuminate\Auth\Events\Logout;
use Illuminate\Events\Dispatcher;

class UserEventSubscriber
{
    /**
     * Handle user login events.
     */
    public function handleUserLogin(Login $event): void {}

    /**
     * Handle user logout events.
     */
    public function handleUserLogout(Logout $event): void {}

    /**
     * Registre os listeners para o assinante
     */
    public function subscribe(Dispatcher $events): void
    {
        $events->listen(
            Login::class,
            [UserEventSubscriber::class, 'handleUserLogin']
        );

        $events->listen(
            Logout::class,
            [UserEventSubscriber::class, 'handleUserLogout']
        );
    }
}
```

Se seus métodos de event listener estiverem definidos dentro do próprio assinante, você pode achar mais conveniente retornar um array de eventos e nomes de métodos do método `subscribe` do assinante. O Laravel determinará automaticamente o nome da classe do assinante ao registrar os event listeners:

```php
<?php

namespace App\Listeners;

use Illuminate\Auth\Events\Login;
use Illuminate\Auth\Events\Logout;
use Illuminate\Events\Dispatcher;

class UserEventSubscriber
{
    /**
     * Handle user login events.
     */
    public function handleUserLogin(Login $event): void {}

    /**
     * Handle user logout events.
     */
    public function handleUserLogout(Logout $event): void {}

    /**
     * Registre os listeners para o assinante
     *
     * @return array<string, string>
     */
    public function subscribe(Dispatcher $events): array
    {
        return [
            Login::class => 'handleUserLogin',
            Logout::class => 'handleUserLogout',
        ];
    }
}
```

<a name="registering-event-subscribers"></a>
### Registrando Assinantes de Eventos

Depois de escrever o assinante, o Laravel registrará automaticamente os métodos manipuladores dentro do assinante se eles seguirem as [convenções de descoberta de eventos](#event-discovery) do Laravel. Caso contrário, você pode registrar seu assinante manualmente usando o método `subscribe` da facade `Event`. Normalmente, isso deve ser feito dentro do método `boot` do `AppServiceProvider` da sua aplicação:

```php
<?php

namespace App\Providers;

use App\Listeners\UserEventSubscriber;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        Event::subscribe(UserEventSubscriber::class);
    }
}
```

<a name="testing"></a>
## Testes

Ao testar código que despacha eventos, você pode querer instruir o Laravel a não executar realmente os listeners do evento, já que o código do listener pode ser testado direta e separadamente do código que despacha o evento correspondente. É claro que, para testar o próprio listener, você pode criar uma instância de listener e invocar o método `handle` diretamente no seu teste.

Usando o método `fake` da facade `Event`, você pode impedir que os listeners sejam executados, executar o código em teste e, em seguida, afirmar quais eventos foram despachados pela sua aplicação usando os métodos `assertDispatched`, `assertNotDispatched` e `assertNothingDispatched`:

```php tab=Pest
<?php

use App\Events\OrderFailedToShip;
use App\Events\OrderShipped;
use Illuminate\Support\Facades\Event;

test('orders can be shipped', function () {
    Event::fake();

    // Realize o envio do pedido

    // Afirme que um evento foi despachado
    Event::assertDispatched(OrderShipped::class);

    // Assert an event was dispatched twice...
    Event::assertDispatched(OrderShipped::class, 2);

    // Assert an event was dispatched once...
    Event::assertDispatchedOnce(OrderShipped::class);

    // Assert an event was not dispatched...
    Event::assertNotDispatched(OrderFailedToShip::class);

    // Assert that no events were dispatched...
    Event::assertNothingDispatched();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Events\OrderFailedToShip;
use App\Events\OrderShipped;
use Illuminate\Support\Facades\Event;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * Test order shipping.
     */
    public function test_orders_can_be_shipped(): void
    {
        Event::fake();

        // Perform order shipping...

        // Afirme que um evento foi despachado
        Event::assertDispatched(OrderShipped::class);

        // Assert an event was dispatched twice...
        Event::assertDispatched(OrderShipped::class, 2);

        // Assert an event was dispatched once...
        Event::assertDispatchedOnce(OrderShipped::class);

        // Assert an event was not dispatched...
        Event::assertNotDispatched(OrderFailedToShip::class);

        // Assert that no events were dispatched...
        Event::assertNothingDispatched();
    }
}
```

Você pode passar uma closure aos métodos `assertDispatched` ou `assertNotDispatched` para afirmar que um evento foi despachado e passa em um determinado "teste de veracidade". Se pelo menos um evento despachado passar no teste de veracidade fornecido, a afirmação será bem-sucedida:

```php
Event::assertDispatched(function (OrderShipped $event) use ($order) {
    return $event->order->id === $order->id;
});
```

Como alternativa, você pode passar um array de valores de propriedade esperados como segundo argumento para `assertDispatched` ou `assertNotDispatched`:

```php
Event::assertDispatched(OrderShipped::class, ['order' => $order]);
```

Todas as propriedades especificadas devem corresponder. Os valores são comparados usando igualdade estrita, enquanto os models Eloquent são comparados usando seu método `is`.

Se você simplesmente quiser afirmar que um event listener está escutando um determinado evento, você pode usar o método `assertListening`:

```php
Event::assertListening(
    OrderShipped::class,
    SendShipmentNotification::class
);
```

> [!WARNING]
> Depois de chamar `Event::fake()`, nenhum event listener será executado. Portanto, se seus testes usarem model factories que dependem de eventos, como criar um UUID durante o evento `creating` de um model, você deve chamar `Event::fake()` **depois** de usar suas factories.

<a name="faking-a-subset-of-events"></a>
### Simulando um Subconjunto de Eventos

Se você quiser simular event listeners apenas para um conjunto específico de eventos, você pode passá-los ao método `fake` ou `fakeFor`:

```php tab=Pest
test('orders can be processed', function () {
    Event::fake([
        OrderCreated::class,
    ]);

    $order = Order::factory()->create();

    Event::assertDispatched(OrderCreated::class);

    // Other events are dispatched as normal...
    $order->update([
        // ...
    ]);
});
```

```php tab=PHPUnit
/**
 * Teste o processo do pedido
 */
public function test_orders_can_be_processed(): void
{
    Event::fake([
        OrderCreated::class,
    ]);

    $order = Order::factory()->create();

    Event::assertDispatched(OrderCreated::class);

    // Other events are dispatched as normal...
    $order->update([
        // ...
    ]);
}
```

Você pode simular todos os eventos, exceto um conjunto de eventos especificados, usando o método `except`:

```php
Event::fake()->except([
    OrderCreated::class,
]);
```

<a name="scoped-event-fakes"></a>
### Fakes de Eventos com Escopo

Se você quiser simular event listeners apenas para uma parte do seu teste, você pode usar o método `fakeFor`:

```php tab=Pest
<?php

use App\Events\OrderCreated;
use App\Models\Order;
use Illuminate\Support\Facades\Event;

test('orders can be processed', function () {
    $order = Event::fakeFor(function () {
        $order = Order::factory()->create();

        Event::assertDispatched(OrderCreated::class);

        return $order;
    });

    // Os eventos são despachados normalmente e os observadores serão executados
    $order->update([
        // ...
    ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Events\OrderCreated;
use App\Models\Order;
use Illuminate\Support\Facades\Event;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * Test order process.
     */
    public function test_orders_can_be_processed(): void
    {
        $order = Event::fakeFor(function () {
            $order = Order::factory()->create();

            Event::assertDispatched(OrderCreated::class);

            return $order;
        });

        // Os eventos são despachados normalmente e os observadores serão executados
        $order->update([
            // ...
        ]);
    }
}
```
