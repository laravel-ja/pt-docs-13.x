# Laravel Pulse

- [Introdução](#introduction)
- [Instalação](#installation)
    - [Configuração](#configuration)
- [Painel de Administração](#dashboard)
    - [Autorização do Painel de Administração](#dashboard-authorization)
    - [Personalização](#dashboard-customization)
    - [Resolução de Usuários](#dashboard-resolving-users)
    - [Cartões](#dashboard-cards)
- [Capturando Entradas](#capturing-entries)
    - [Recorders](#recorders)
    - [Filtragem](#filtering)
- [Desempenho](#performance)
    - [Usando um Banco de Dados Diferente](#using-a-different-database)
    - [Ingestão via Redis](#ingest)
    - [Amostragem](#sampling)
    - [Aparagem](#trimming)
    - [Tratando Exceções do Pulse](#pulse-exceptions)
- [Cartões Personalizados](#custom-cards)
    - [Componentes de Cartões](#custom-card-components)
    - [Estilização](#custom-card-styling)
    - [Captura e Agregação de Dados](#custom-card-data)

<a name="introduction"></a>
## Introdução

O [Laravel Pulse](https://github.com/laravel/pulse) fornece uma visão geral rápida sobre o desempenho e o uso da sua aplicação. Com o Pulse, você pode identificar gargalos, como jobs e endpoints lentos, encontrar seus usuários mais ativos e muito mais.

Para uma depuração detalhada de eventos individuais, consulte o [Laravel Telescope](/docs/{{version}}/telescope).

<a name="installation"></a>
## Instalação

> [!WARNING]
> A implementação de armazenamento first-party do Pulse atualmente requer um banco de dados MySQL, MariaDB ou PostgreSQL. Se você estiver usando um motor de banco de dados diferente, precisará de um banco de dados MySQL, MariaDB ou PostgreSQL separado para os dados do Pulse.

Você pode instalar o Pulse usando o gerenciador de pacotes Composer:

```shell
composer require laravel/pulse
```

Em seguida, você deve publicar os arquivos de configuração e de migração do Pulse usando o comando Artisan `vendor:publish`:

```shell
php artisan vendor:publish --provider="Laravel\Pulse\PulseServiceProvider"
```

Por fim, você deve executar o comando `migrate` para criar as tabelas necessárias para armazenar os dados do Pulse:

```shell
php artisan migrate
```

Depois que as migrações do banco de dados do Pulse forem executadas, você poderá acessar o painel de administração do Pulse pela rota `/pulse`.

> [!NOTE]
> Se você não quiser armazenar os dados do Pulse no banco de dados principal da sua aplicação, poderá [especificar uma conexão de banco de dados dedicada](#using-a-different-database).

<a name="configuration"></a>
### Configuração

Muitas das opções de configuração do Pulse podem ser controladas por meio de variáveis de ambiente. Para ver as opções disponíveis, registrar novos recorders ou configurar opções avançadas, você pode publicar o arquivo de configuração `config/pulse.php`:

```shell
php artisan vendor:publish --tag=pulse-config
```

Se a configuração do seu cache definir um array `serializable_classes`, você precisará adicionar essas classes a esse array para dar suporte aos cartões padrão do Pulse:

```php
'serializable_classes' => [
    // ...
    Carbon\CarbonImmutable::class,
    Illuminate\Support\Collection::class,
    stdClass::class,
],
```

<a name="dashboard"></a>
## Painel de Administração

<a name="dashboard-authorization"></a>
### Autorização do Painel de Administração

O painel de administração do Pulse pode ser acessado pela rota `/pulse`. Por padrão, você só poderá acessar esse painel no ambiente `local`, portanto precisará configurar a autorização para seus ambientes de produção personalizando o gate de autorização `'viewPulse'`. Você pode fazer isso no arquivo `app/Providers/AppServiceProvider.php` da sua aplicação:

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Gate::define('viewPulse', function (User $user) {
        return $user->isAdmin();
    });

    // ...
}
```

<a name="dashboard-customization"></a>
### Personalização

Os cartões e o layout do painel de administração do Pulse podem ser configurados publicando a view do painel. A view do painel será publicada em `resources/views/vendor/pulse/dashboard.blade.php`:

```shell
php artisan vendor:publish --tag=pulse-dashboard
```

O painel de administração é alimentado pelo [Livewire](https://livewire.laravel.com/), e permite personalizar os cartões e o layout sem precisar reconstruir nenhum asset JavaScript.

Neste arquivo, o componente `<x-pulse>` é responsável por renderizar o painel de administração e fornece um layout em grade para os cartões. Se você quiser que o painel de administração ocupe toda a largura da tela, poderá fornecer a prop `full-width` ao componente:

```blade
<x-pulse full-width>
    ...
</x-pulse>
```

Por padrão, o componente `<x-pulse>` criará uma grade de 12 colunas, mas você pode personalizar isso usando a prop `cols`:

```blade
<x-pulse cols="16">
    ...
</x-pulse>
```

Cada cartão aceita props `cols` e `rows` para controlar o espaço e o posicionamento:

```blade
<livewire:pulse.usage cols="4" rows="2" />
```

A maioria dos cartões também aceita uma prop `expand` para mostrar o cartão completo em vez de rolar:

```blade
<livewire:pulse.slow-queries expand />
```

<a name="dashboard-resolving-users"></a>
### Resolução de Usuários

Para cartões que exibem informações sobre seus usuários, como o cartão de Uso da Aplicação, o Pulse registrará apenas o ID do usuário. Ao renderizar o painel de administração, o Pulse resolverá os campos `name` e `email` a partir do seu model `Authenticatable` padrão e exibirá avatares usando o serviço web Gravatar.

Você pode personalizar os campos e o avatar invocando o método `Pulse::user` na classe `App\Providers\AppServiceProvider` da sua aplicação.

O método `user` aceita uma closure que receberá o model `Authenticatable` a ser exibido e deve retornar um array contendo as informações `name`, `extra` e `avatar` do usuário:

```php
use Laravel\Pulse\Facades\Pulse;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Pulse::user(fn ($user) => [
        'name' => $user->name,
        'extra' => $user->email,
        'avatar' => $user->avatar_url,
    ]);

    // ...
}
```

> [!NOTE]
> Você pode personalizar completamente como o usuário autenticado é capturado e recuperado implementando o contrato `Laravel\Pulse\Contracts\ResolvesUsers` e vinculando-o no [service container](/docs/{{version}}/container#binding-a-singleton) do Laravel.

<a name="dashboard-cards"></a>
### Cartões

<a name="servers-card"></a>
#### Servidores

O cartão `<livewire:pulse.servers />` exibe o uso de recursos do sistema de todos os servidores que executam o comando `pulse:check`. Consulte a documentação do [recorder de servidores](#servers-recorder) para obter mais informações sobre o relatório de recursos do sistema.

Se você substituir um servidor na sua infraestrutura, talvez queira deixar de exibir o servidor inativo no painel de administração do Pulse após um determinado período. Você pode fazer isso usando a prop `ignore-after`, que aceita o número de segundos após os quais servidores inativos devem ser removidos do painel de administração do Pulse. Como alternativa, você pode fornecer uma string formatada de tempo relativo, como `1 hour` ou `3 days and 1 hour`:

```blade
<livewire:pulse.servers ignore-after="3 hours" />
```

<a name="application-usage-card"></a>
#### Uso da Aplicação

O cartão `<livewire:pulse.usage />` exibe os 10 usuários principais que fazem requisições à sua aplicação, despacham jobs e têm requisições lentas.

Se você quiser ver todas as métricas de uso na tela ao mesmo tempo, poderá incluir o cartão várias vezes e especificar o atributo `type`:

```blade
<livewire:pulse.usage type="requests" />
<livewire:pulse.usage type="slow_requests" />
<livewire:pulse.usage type="jobs" />
```

Para saber como personalizar como o Pulse recupera e exibe informações do usuário, consulte nossa documentação sobre [resolução de usuários](#dashboard-resolving-users).

> [!NOTE]
> Se sua aplicação receber muitas requisições ou despachar muitos jobs, talvez você queira habilitar a [amostragem](#sampling). Consulte a documentação do [recorder de requisições de usuário](#user-requests-recorder), do [recorder de jobs de usuário](#user-jobs-recorder) e do [recorder de jobs lentos](#slow-jobs-recorder) para obter mais informações.

<a name="exceptions-card"></a>
#### Exceções

O cartão `<livewire:pulse.exceptions />` mostra a frequência e a recência das exceções que ocorrem na sua aplicação. Por padrão, as exceções são agrupadas com base na classe da exceção e no local onde ela ocorreu. Consulte a documentação do [recorder de exceções](#exceptions-recorder) para obter mais informações.

<a name="queues-card"></a>
#### Filas

O cartão `<livewire:pulse.queues />` mostra o throughput das filas da sua aplicação, incluindo o número de jobs enfileirados, em processamento, processados, liberados e com falha. Consulte a documentação do [recorder de filas](#queues-recorder) para obter mais informações.

<a name="slow-requests-card"></a>
#### Requisições Lentas

O cartão `<livewire:pulse.slow-requests />` mostra as requisições recebidas pela sua aplicação que excedem o limiar configurado, que é de 1.000ms por padrão. Consulte a documentação do [recorder de requisições lentas](#slow-requests-recorder) para obter mais informações.

<a name="slow-jobs-card"></a>
#### Jobs Lentos

O cartão `<livewire:pulse.slow-jobs />` mostra os jobs enfileirados na sua aplicação que excedem o limiar configurado, que é de 1,000ms por padrão. Consulte a documentação do [recorder de jobs lentos](#slow-jobs-recorder) para obter mais informações.

<a name="slow-queries-card"></a>
#### Consultas Lentas

O cartão `<livewire:pulse.slow-queries />` mostra as consultas ao banco de dados na sua aplicação que excedem o limiar configurado, que é de 1,000ms por padrão.

Por padrão, as consultas lentas são agrupadas com base na consulta SQL (sem bindings) e no local onde ela ocorreu, mas você pode optar por não capturar o local se quiser agrupar somente pela consulta SQL.

Se você encontrar problemas de desempenho de renderização devido a consultas SQL extremamente grandes receberem destaque de sintaxe, poderá desativar o destaque adicionando a prop `without-highlighting`:

```blade
<livewire:pulse.slow-queries without-highlighting />
```

Consulte a documentação do [recorder de consultas lentas](#slow-queries-recorder) para obter mais informações.

<a name="slow-outgoing-requests-card"></a>
#### Requisições de Saída Lentas

O cartão `<livewire:pulse.slow-outgoing-requests />` mostra as requisições de saída feitas usando o [cliente HTTP](/docs/{{version}}/http-client) do Laravel que excedem o limiar configurado, que é de 1,000ms por padrão.

Por padrão, as entradas serão agrupadas pela URL completa. No entanto, você pode querer normalizar ou agrupar requisições de saída semelhantes usando expressões regulares. Consulte a documentação do [recorder de requisições de saída lentas](#slow-outgoing-requests-recorder) para obter mais informações.

<a name="cache-card"></a>
#### Cache

O cartão `<livewire:pulse.cache />` mostra as estatísticas de acertos e falhas de cache da sua aplicação, tanto globalmente quanto para chaves individuais.

Por padrão, as entradas serão agrupadas por chave. No entanto, você pode querer normalizar ou agrupar chaves semelhantes usando expressões regulares. Consulte a documentação do [recorder de interações com o cache](#cache-interactions-recorder) para obter mais informações.

<a name="capturing-entries"></a>
## Capturando Entradas

A maioria dos recorders do Pulse capturará entradas automaticamente com base nos eventos do framework despachados pelo Laravel. No entanto, o [recorder de servidores](#servers-recorder) e alguns cartões de terceiros precisam fazer polling de informações regularmente. Para usar esses cartões, você deve executar o daemon `pulse:check` em todos os servidores individuais da sua aplicação:

```shell
php artisan pulse:check
```

> [!NOTE]
> Para manter o processo `pulse:check` em execução permanentemente em segundo plano, você deve usar um monitor de processos como o Supervisor para garantir que o comando não pare de ser executado.

Como o comando `pulse:check` é um processo de longa duração, ele não verá alterações no seu código sem ser reiniciado. Você deve reiniciar o comando de forma ordenada chamando o comando `pulse:restart` durante o processo de implantação da sua aplicação:

```shell
php artisan pulse:restart
```

> [!NOTE]
> O Pulse usa o [cache](/docs/{{version}}/cache) para armazenar sinais de reinicialização, portanto você deve verificar se um driver de cache está configurado corretamente para sua aplicação antes de usar esse recurso.

<a name="recorders"></a>
### Recorders

Os recorders são responsáveis por capturar entradas da sua aplicação para serem registradas no banco de dados do Pulse. Os recorders são registrados e configurados na seção `recorders` do [arquivo de configuração do Pulse](#configuration).

<a name="cache-interactions-recorder"></a>
#### Interações com o Cache

O recorder `CacheInteractions` captura informações sobre acertos e falhas do [cache](/docs/{{version}}/cache) que ocorrem na sua aplicação para exibição no cartão [Cache](#cache-card).

Opcionalmente, você pode ajustar a [taxa de amostragem](#sampling) e os padrões de chaves ignoradas.

Você também pode configurar o agrupamento de chaves para que chaves semelhantes sejam agrupadas como uma única entrada. Por exemplo, você pode querer remover IDs exclusivos de chaves que armazenam em cache o mesmo tipo de informação. Os grupos são configurados usando uma expressão regular para "localizar e substituir" partes da chave. Um exemplo está incluído no arquivo de configuração:

```php
Recorders\CacheInteractions::class => [
    // ...
    'groups' => [
        // '/:\d+/' => ':*',
    ],
],
```

O primeiro padrão correspondente será usado. Se nenhum padrão corresponder, a chave será capturada como está.

<a name="exceptions-recorder"></a>
#### Exceções

O recorder `Exceptions` captura informações sobre exceções relatáveis que ocorrem na sua aplicação para exibição no cartão [Exceções](#exceptions-card).

Opcionalmente, você pode ajustar a [taxa de amostragem](#sampling) e os padrões de exceções ignoradas. Você também pode configurar se deseja capturar o local de onde a exceção se originou. O local capturado será exibido no painel de administração do Pulse, o que pode ajudar a rastrear a origem da exceção; no entanto, se a mesma exceção ocorrer em vários locais, ela aparecerá várias vezes para cada local exclusivo.

<a name="queues-recorder"></a>
#### Filas

O recorder `Queues` captura informações sobre as filas da sua aplicação para exibição no cartão [Filas](#queues-card).

Opcionalmente, você pode ajustar a [taxa de amostragem](#sampling) e os padrões de jobs ignorados.

<a name="slow-jobs-recorder"></a>
#### Jobs Lentos

O recorder `SlowJobs` captura informações sobre jobs lentos que ocorrem na sua aplicação para exibição no cartão [Jobs Lentos](#slow-jobs-recorder).

Opcionalmente, você pode ajustar o limiar de jobs lentos, a [taxa de amostragem](#sampling) e os padrões de jobs ignorados.

Você pode ter alguns jobs que espera que levem mais tempo do que outros. Nesses casos, você pode configurar limiares por job:

```php
Recorders\SlowJobs::class => [
    // ...
    'threshold' => [
        '#^App\\Jobs\\GenerateYearlyReports$#' => 5000,
        'default' => env('PULSE_SLOW_JOBS_THRESHOLD', 1000),
    ],
],
```

Se nenhum padrão de expressão regular corresponder ao nome da classe do job, o valor `'default'` será usado.

<a name="slow-outgoing-requests-recorder"></a>
#### Requisições de Saída Lentas

O recorder `SlowOutgoingRequests` captura informações sobre requisições HTTP de saída feitas usando o [cliente HTTP](/docs/{{version}}/http-client) do Laravel que excedem o limiar configurado para exibição no cartão [Requisições de Saída Lentas](#slow-outgoing-requests-card).

Opcionalmente, você pode ajustar o limiar de requisições de saída lentas, a [taxa de amostragem](#sampling) e os padrões de URL ignorados.

Você pode ter algumas requisições de saída que espera que levem mais tempo do que outras. Nesses casos, você pode configurar limiares por requisição:

```php
Recorders\SlowOutgoingRequests::class => [
    // ...
    'threshold' => [
        '#backup.zip$#' => 5000,
        'default' => env('PULSE_SLOW_OUTGOING_REQUESTS_THRESHOLD', 1000),
    ],
],
```

Se nenhum padrão de expressão regular corresponder à URL da requisição, o valor `'default'` será usado.

Você também pode configurar o agrupamento de URL para que URLs semelhantes sejam agrupadas como uma única entrada. Por exemplo, você pode querer remover IDs exclusivos dos caminhos de URL ou agrupar apenas por domínio. Os grupos são configurados usando uma expressão regular para "localizar e substituir" partes da URL. Alguns exemplos estão incluídos no arquivo de configuração:

```php
Recorders\SlowOutgoingRequests::class => [
    // ...
    'groups' => [
        // '#^https://api\.github\.com/repos/.*$#' => 'api.github.com/repos/*',
        // '#^https?://([^/]*).*$#' => '\1',
        // '#/\d+#' => '/*',
    ],
],
```

O primeiro padrão correspondente será usado. Se nenhum padrão corresponder, a URL será capturada como está.

<a name="slow-queries-recorder"></a>
#### Consultas Lentas

O recorder `SlowQueries` captura todas as consultas ao banco de dados na sua aplicação que excedem o limiar configurado para exibição no cartão [Consultas Lentas](#slow-queries-card).

Opcionalmente, você pode ajustar o limiar de consultas lentas, a [taxa de amostragem](#sampling) e os padrões de consultas ignorados. Você também pode configurar se deseja capturar o local da consulta. O local capturado será exibido no painel de administração do Pulse, o que pode ajudar a rastrear a origem da consulta; no entanto, se a mesma consulta for feita em vários locais, ela aparecerá várias vezes para cada local exclusivo.

Você pode ter algumas consultas que espera que levem mais tempo do que outras. Nesses casos, você pode configurar limiares por consulta:

```php
Recorders\SlowQueries::class => [
    // ...
    'threshold' => [
        '#^insert into `yearly_reports`#' => 5000,
        'default' => env('PULSE_SLOW_QUERIES_THRESHOLD', 1000),
    ],
],
```

Se nenhum padrão de expressão regular corresponder ao SQL da consulta, o valor `'default'` será usado.

<a name="slow-requests-recorder"></a>
#### Requisições Lentas

O recorder `Requests` captura informações sobre requisições feitas à sua aplicação para exibição nos cartões [Requisições Lentas](#slow-requests-card) e [Uso da Aplicação](#application-usage-card).

Opcionalmente, você pode ajustar o limiar de rotas lentas, a [taxa de amostragem](#sampling) e os caminhos ignorados.

Você pode ter algumas requisições que espera que levem mais tempo do que outras. Nesses casos, você pode configurar limiares por requisição:

```php
Recorders\SlowRequests::class => [
    // ...
    'threshold' => [
        '#^/admin/#' => 5000,
        'default' => env('PULSE_SLOW_REQUESTS_THRESHOLD', 1000),
    ],
],
```

Se nenhum padrão de expressão regular corresponder à URL da requisição, o valor `'default'` será usado.

<a name="servers-recorder"></a>
#### Servidores

O recorder `Servers` captura o uso de CPU, memória e armazenamento dos servidores que sustentam sua aplicação para exibição no cartão [Servidores](#servers-card). Esse recorder requer que o [comando pulse:check](#capturing-entries) esteja em execução em cada um dos servidores que você deseja monitorar.

Cada servidor que relata dados deve ter um nome exclusivo. Por padrão, o Pulse usará o valor retornado pela função `gethostname` do PHP. Se você quiser personalizar isso, poderá definir a variável de ambiente `PULSE_SERVER_NAME`:

```env
PULSE_SERVER_NAME=load-balancer
```

O arquivo de configuração do Pulse também permite personalizar os diretórios monitorados.

<a name="user-jobs-recorder"></a>
#### Jobs de Usuário

O recorder `UserJobs` captura informações sobre os usuários que despacham jobs na sua aplicação para exibição no cartão [Uso da Aplicação](#application-usage-card).

Opcionalmente, você pode ajustar a [taxa de amostragem](#sampling) e os padrões de jobs ignorados.

<a name="user-requests-recorder"></a>
#### Requisições de Usuário

O recorder `UserRequests` captura informações sobre os usuários que fazem requisições à sua aplicação para exibição no cartão [Uso da Aplicação](#application-usage-card).

Opcionalmente, você pode ajustar a [taxa de amostragem](#sampling) e os padrões de URL ignorados.

<a name="filtering"></a>
### Filtragem

Como vimos, muitos [recorders](#recorders) oferecem a capacidade de, por meio da configuração, "ignorar" entradas recebidas com base no seu valor, como a URL de uma requisição. No entanto, às vezes pode ser útil filtrar registros com base em outros fatores, como o usuário atualmente autenticado. Para filtrar esses registros, você pode passar uma closure para o método `filter` do Pulse. Normalmente, o método `filter` deve ser invocado dentro do método `boot` do `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Pulse\Entry;
use Laravel\Pulse\Facades\Pulse;
use Laravel\Pulse\Value;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Pulse::filter(function (Entry|Value $entry) {
        return Auth::user()->isNotAdmin();
    });

    // ...
}
```

<a name="performance"></a>
## Desempenho

O Pulse foi projetado para ser incorporado a uma aplicação existente sem exigir nenhuma infraestrutura adicional. No entanto, para aplicações com alto tráfego, há várias maneiras de remover qualquer impacto que o Pulse possa ter sobre o desempenho da sua aplicação.

<a name="using-a-different-database"></a>
### Usando um Banco de Dados Diferente

Para aplicações com alto tráfego, você pode preferir usar uma conexão de banco de dados dedicada para o Pulse, a fim de evitar impactar o banco de dados da sua aplicação.

Você pode personalizar a [conexão de banco de dados](/docs/{{version}}/database#configuration) usada pelo Pulse definindo a variável de ambiente `PULSE_DB_CONNECTION`:

```env
PULSE_DB_CONNECTION=pulse
```

<a name="ingest"></a>
### Ingestão via Redis

> [!WARNING]
> A ingestão via Redis requer Redis 6.2 ou superior e `phpredis` ou `predis` como o driver de cliente Redis configurado na aplicação.

Por padrão, o Pulse armazenará entradas diretamente na [conexão de banco de dados configurada](#using-a-different-database) depois que a resposta HTTP tiver sido enviada ao cliente ou um job tiver sido processado; no entanto, você pode usar o driver de ingestão via Redis do Pulse para enviar entradas a um stream do Redis. Isso pode ser habilitado configurando a variável de ambiente `PULSE_INGEST_DRIVER`:

```ini
PULSE_INGEST_DRIVER=redis
```

O Pulse usará sua [conexão Redis](/docs/{{version}}/redis#configuration) padrão por padrão, mas você pode personalizar isso por meio da variável de ambiente `PULSE_REDIS_CONNECTION`:

```ini
PULSE_REDIS_CONNECTION=pulse
```

> [!WARNING]
> Ao usar o driver de ingestão via Redis, sua instalação do Pulse deve sempre usar uma conexão Redis diferente da fila alimentada pelo Redis, se aplicável.

Ao usar a ingestão via Redis, você precisará executar o comando `pulse:work` para monitorar o stream e mover as entradas do Redis para as tabelas do banco de dados do Pulse.

```shell
php artisan pulse:work
```

> [!NOTE]
> Para manter o processo `pulse:work` em execução permanentemente em segundo plano, você deve usar um monitor de processos como o Supervisor para garantir que o worker do Pulse não pare de ser executado.

Como o comando `pulse:work` é um processo de longa duração, ele não verá alterações no seu código sem ser reiniciado. Você deve reiniciar o comando de forma ordenada chamando o comando `pulse:restart` durante o processo de implantação da sua aplicação:

```shell
php artisan pulse:restart
```

> [!NOTE]
> O Pulse usa o [cache](/docs/{{version}}/cache) para armazenar sinais de reinicialização, portanto você deve verificar se um driver de cache está configurado corretamente para sua aplicação antes de usar esse recurso.

<a name="sampling"></a>
### Amostragem

Por padrão, o Pulse capturará todos os eventos relevantes que ocorrem na sua aplicação. Para aplicações com alto tráfego, isso pode resultar na necessidade de agregar milhões de linhas do banco de dados no painel de administração, especialmente para períodos mais longos.

Em vez disso, você pode optar por habilitar a "amostragem" em determinados recorders de dados do Pulse. Por exemplo, definir a taxa de amostragem como `0.1` no recorder [Requisições de Usuário](#user-requests-recorder) fará com que você registre apenas aproximadamente 10% das requisições da sua aplicação. No painel de administração, os valores serão ampliados e prefixados com um `~` para indicar que são uma aproximação.

Em geral, quanto mais entradas você tiver para uma métrica específica, menor poderá definir a taxa de amostragem com segurança sem sacrificar muita precisão.

<a name="trimming"></a>
### Aparagem

O Pulse aparará automaticamente suas entradas armazenadas assim que elas estiverem fora da janela do painel de administração. A aparagem ocorre durante a ingestão de dados usando um sistema de loteria que pode ser personalizado no [arquivo de configuração](#configuration) do Pulse.

<a name="pulse-exceptions"></a>
### Tratando Exceções do Pulse

Se ocorrer uma exceção durante a captura de dados do Pulse, como a impossibilidade de conectar ao banco de dados de armazenamento, o Pulse falhará silenciosamente para evitar impactar sua aplicação.

Se você quiser personalizar como essas exceções são tratadas, poderá fornecer uma closure ao método `handleExceptionsUsing`:

```php
use Laravel\Pulse\Facades\Pulse;
use Illuminate\Support\Facades\Log;

Pulse::handleExceptionsUsing(function ($e) {
    Log::debug('An exception happened in Pulse', [
        'message' => $e->getMessage(),
        'stack' => $e->getTraceAsString(),
    ]);
});
```

<a name="custom-cards"></a>
## Cartões Personalizados

O Pulse permite criar cartões personalizados para exibir dados relevantes para as necessidades específicas da sua aplicação. O Pulse usa o [Livewire](https://livewire.laravel.com), portanto você pode querer [consultar sua documentação](https://livewire.laravel.com/docs) antes de criar seu primeiro cartão personalizado.

<a name="custom-card-components"></a>
### Componentes de Cartões

Criar um cartão personalizado no Laravel Pulse começa estendendo o componente Livewire base `Card` e definindo uma view correspondente:

```php
namespace App\Livewire\Pulse;

use Laravel\Pulse\Livewire\Card;
use Livewire\Attributes\Lazy;

#[Lazy]
class TopSellers extends Card
{
    public function render()
    {
        return view('livewire.pulse.top-sellers');
    }
}
```

Ao usar o recurso de [carregamento preguiçoso](https://livewire.laravel.com/docs/lazy) do Livewire, o componente `Card` fornecerá automaticamente um marcador de posição que respeita os atributos `cols` e `rows` passados para seu componente.

Ao escrever a view correspondente do seu cartão do Pulse, você pode aproveitar os componentes Blade do Pulse para uma aparência consistente:

```blade
<x-pulse::card :cols="$cols" :rows="$rows" :class="$class" wire:poll.5s="">
    <x-pulse::card-header name="Top Sellers">
        <x-slot:icon>
            ...
        </x-slot:icon>
    </x-pulse::card-header>

    <x-pulse::scroll :expand="$expand">
        ...
    </x-pulse::scroll>
</x-pulse::card>
```

As variáveis `$cols`, `$rows`, `$class` e `$expand` devem ser passadas aos seus respectivos componentes Blade para que o layout do cartão possa ser personalizado a partir da view do painel de administração. Você também pode querer incluir o atributo `wire:poll.5s=""` na sua view para que o cartão seja atualizado automaticamente.

Depois de definir seu componente Livewire e template, o cartão pode ser incluído na sua [view do painel de administração](#dashboard-customization):

```blade
<x-pulse>
    ...

    <livewire:pulse.top-sellers cols="4" />
</x-pulse>
```

> [!NOTE]
> Se seu cartão estiver incluído em um pacote, você precisará registrar o componente no Livewire usando o método `Livewire::component`.

<a name="custom-card-styling"></a>
### Estilização

Se seu cartão requerer estilização adicional além das classes e componentes incluídos com o Pulse, existem algumas opções para incluir CSS personalizado para seus cartões.

<a name="custom-card-styling-vite"></a>
#### Integração com o Laravel Vite

Se seu cartão personalizado estiver dentro da base de código da sua aplicação e você estiver usando a [integração com o Vite](/docs/{{version}}/vite) do Laravel, você pode atualizar seu arquivo `vite.config.js` para incluir um ponto de entrada CSS dedicado para seu cartão:

```js
laravel({
    input: [
        'resources/css/pulse/top-sellers.css',
        // ...
    ],
}),
```

Em seguida, você pode usar a diretiva Blade `@vite` na sua [view do painel de administração](#dashboard-customization), especificando o ponto de entrada CSS do seu cartão:

```blade
<x-pulse>
    @vite('resources/css/pulse/top-sellers.css')

    ...
</x-pulse>
```

<a name="custom-card-styling-css"></a>
#### Arquivos CSS

Para outros casos de uso, incluindo cartões do Pulse contidos em um pacote, você pode instruir o Pulse a carregar folhas de estilo adicionais definindo um método `css` no seu componente Livewire que retorna o caminho do seu arquivo CSS:

```php
class TopSellers extends Card
{
    // ...

    protected function css()
    {
        return __DIR__.'/../../dist/top-sellers.css';
    }
}
```

Quando esse cartão é incluído no painel de administração, o Pulse incluirá automaticamente o conteúdo desse arquivo dentro de uma tag `<style>` para que ele não precise ser publicado no diretório `public`.

<a name="custom-card-styling-tailwind"></a>
#### Tailwind CSS

Ao usar o Tailwind CSS, você deve criar um ponto de entrada CSS dedicado. O exemplo a seguir exclui os estilos base do [Preflight](https://tailwindcss.com/docs/preflight) do Tailwind, que já são incluídos pelo Pulse, e aplica escopo ao Tailwind usando um seletor CSS para evitar conflitos com as classes Tailwind do Pulse:

```css
@import "tailwindcss/theme.css";

@custom-variant dark (&:where(.dark, .dark *));
@source "./../../views/livewire/pulse/top-sellers.blade.php";

@theme {
  /* ... */
}

#top-sellers {
  @import "tailwindcss/utilities.css" source(none);
}
```

Você também precisará incluir um atributo `id` ou `class` na view do seu cartão que corresponda ao seletor CSS no seu ponto de entrada:

```blade
<x-pulse::card id="top-sellers" :cols="$cols" :rows="$rows" class="$class">
    ...
</x-pulse::card>
```

<a name="custom-card-data"></a>
### Captura e Agregação de Dados

Cartões personalizados podem buscar e exibir dados de qualquer lugar; no entanto, você pode querer aproveitar o sistema poderoso e eficiente de registro e agregação de dados do Pulse.

<a name="custom-card-data-capture"></a>
#### Capturando Entradas

O Pulse permite registrar "entradas" usando o método `Pulse::record`:

```php
use Laravel\Pulse\Facades\Pulse;

Pulse::record('user_sale', $user->id, $sale->amount)
    ->sum()
    ->count();
```

O primeiro argumento fornecido ao método `record` é o `type` da entrada que você está registrando, enquanto o segundo argumento é a `key` que determina como os dados agregados devem ser agrupados. Para a maioria dos métodos de agregação, você também precisará especificar um `value` a ser agregado. No exemplo acima, o valor que está sendo agregado é `$sale->amount`. Em seguida, você pode invocar um ou mais métodos de agregação (como `sum`) para que o Pulse possa capturar valores pré-agregados em "buckets" para recuperação eficiente posteriormente.

Os métodos de agregação disponíveis são:

* `avg`
* `count`
* `max`
* `min`
* `sum`

> [!NOTE]
> Ao criar um pacote de cartão que captura o ID do usuário atualmente autenticado, você deve usar o método `Pulse::resolveAuthenticatedUserId()`, que respeita quaisquer [personalizações do resolvedor de usuários](#dashboard-resolving-users) feitas na aplicação.

<a name="custom-card-data-retrieval"></a>
#### Recuperando Dados Agregados

Ao estender o componente Livewire `Card` do Pulse, você pode usar o método `aggregate` para recuperar dados agregados do período exibido no painel de administração:

```php
class TopSellers extends Card
{
    public function render()
    {
        return view('livewire.pulse.top-sellers', [
            'topSellers' => $this->aggregate('user_sale', ['sum', 'count'])
        ]);
    }
}
```

O método `aggregate` retorna uma coleção de objetos PHP `stdClass`. Cada objeto conterá a propriedade `key` capturada anteriormente, juntamente com chaves para cada um dos agregados solicitados:

```blade
@foreach ($topSellers as $seller)
    {{ $seller->key }}
    {{ $seller->sum }}
    {{ $seller->count }}
@endforeach
```

O Pulse recuperará principalmente dados dos buckets pré-agregados; portanto, os agregados especificados devem ter sido capturados previamente usando o método `Pulse::record`. O bucket mais antigo normalmente ficará parcialmente fora do período, então o Pulse agregará as entradas mais antigas para preencher a lacuna e fornecer um valor preciso para todo o período, sem precisar agregar todo o período em cada requisição de polling.

Você também pode recuperar um valor total para um determinado tipo usando o método `aggregateTotal`. Por exemplo, o método a seguir recuperaria o total de todas as vendas de usuários em vez de agrupá-las por usuário.

```php
$total = $this->aggregateTotal('user_sale', 'sum');
```

<a name="custom-card-displaying-users"></a>
#### Exibindo Usuários

Ao trabalhar com agregados que registram um ID de usuário como a chave, você pode resolver as chaves para registros de usuários usando o método `Pulse::resolveUsers`:

```php
$aggregates = $this->aggregate('user_sale', ['sum', 'count']);

$users = Pulse::resolveUsers($aggregates->pluck('key'));

return view('livewire.pulse.top-sellers', [
    'sellers' => $aggregates->map(fn ($aggregate) => (object) [
        'user' => $users->find($aggregate->key),
        'sum' => $aggregate->sum,
        'count' => $aggregate->count,
    ])
]);
```

O método `find` retorna um objeto contendo as chaves `name`, `extra` e `avatar`, que você pode opcionalmente passar diretamente para o componente Blade `<x-pulse::user-card>`:

```blade
<x-pulse::user-card :user="{{ $seller->user }}" :stats="{{ $seller->sum }}" />
```

<a name="custom-recorders"></a>
#### Recorders Personalizados

Autores de pacotes podem querer fornecer classes de recorder para permitir que os usuários configurem a captura de dados.

Os recorders são registrados na seção `recorders` do arquivo de configuração `config/pulse.php` da aplicação:

```php
[
    // ...
    'recorders' => [
        Acme\Recorders\Deployments::class => [
            // ...
        ],

        // ...
    ],
]
```

Os recorders podem escutar eventos especificando uma propriedade `$listen`. O Pulse registrará automaticamente os listeners e chamará o método `record` do recorder:

```php
<?php

namespace Acme\Recorders;

use Acme\Events\Deployment;
use Illuminate\Support\Facades\Config;
use Laravel\Pulse\Facades\Pulse;

class Deployments
{
    /**
     * The events to listen for.
     *
     * @var array<int, class-string>
     */
    public array $listen = [
        Deployment::class,
    ];

    /**
     * Record the deployment.
     */
    public function record(Deployment $event): void
    {
        $config = Config::get('pulse.recorders.'.static::class);

        Pulse::record(
            // ...
        );
    }
}
```
