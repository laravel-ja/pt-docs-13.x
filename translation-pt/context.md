# Contexto

- [Introdução](#introduction)
    - [Como Funciona](#how-it-works)
- [Capturando o Contexto](#capturing-context)
    - [Pilhas](#stacks)
- [Recuperando o Contexto](#retrieving-context)
    - [Determinando a Existência do Item](#determining-item-existence)
- [Removendo o Contexto](#removing-context)
- [Contexto Oculto](#hidden-context)
- [Eventos](#events)
    - [Desidratando](#dehydrating)
    - [Hidratado](#hydrated)

<a name="introduction"></a>
## Introdução

Os recursos de "contexto" do Laravel permitem que você capture, recupere e compartilhe informações ao longo de requisições, jobs e comandos executados dentro da sua aplicação. Essas informações capturadas também são incluídas nos logs escritos pela sua aplicação, proporcionando uma visão mais profunda do histórico de execução do código circundante que ocorreu antes da gravação de uma entrada de log e permitindo que você rastreie fluxos de execução em todo um sistema distribuído.

<a name="how-it-works"></a>
### Como Funciona

A melhor forma de entender os recursos de contexto do Laravel é vê-los em ação usando os recursos de logging integrados. Para começar, você pode [adicionar informações ao contexto](#capturing-context) usando a facade `Context`. Neste exemplo, usaremos um [middleware](/docs/{{version}}/middleware) para adicionar a URL da requisição e um ID de rastreamento único ao contexto em cada requisição recebida:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AddContext
{
    /**
     * Manipular uma requisição recebida
     */
    public function handle(Request $request, Closure $next): Response
    {
        Context::add('url', $request->url());
        Context::add('trace_id', Str::uuid()->toString());

        return $next($request);
    }
}
```

As informações adicionadas ao contexto são anexadas automaticamente como metadados a quaisquer [entradas de log](/docs/{{version}}/logging) que sejam escritas ao longo da requisição. Anexar o contexto como metadados permite diferenciar as informações passadas para entradas de log individuais das informações compartilhadas via `Context`. Por exemplo, imagine que escrevemos a seguinte entrada de log:

```php
Log::info('User authenticated.', ['auth_id' => Auth::id()]);
```

O log escrito conterá o `auth_id` passado para a entrada de log, mas também conterá o `url` e o `trace_id` do contexto como metadados:

```text
User authenticated. {"auth_id":27} {"url":"https://example.com/login","trace_id":"e04e1a11-e75c-4db3-b5b5-cfef4ef56697"}
```

As informações adicionadas ao contexto também são disponibilizadas para jobs despachados para a fila. Por exemplo, imagine que despachamos um job `ProcessPodcast` para a fila depois de adicionar algumas informações ao contexto:

```php
// Em nosso middleware
Context::add('url', $request->url());
Context::add('trace_id', Str::uuid()->toString());

// Em nosso controlador
ProcessPodcast::dispatch($podcast);
```

Quando o job é despachado, quaisquer informações atualmente armazenadas no contexto são capturadas e compartilhadas com o job. As informações capturadas são então hidratadas de volta ao contexto atual enquanto o job é executado. Portanto, se o método `handle` do nosso job escrevesse no log:

```php
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Execute o job
     */
    public function handle(): void
    {
        Log::info('Processing podcast.', [
            'podcast_id' => $this->podcast->id,
        ]);

        // ...
    }
}
```

A entrada de log resultante conteria as informações que foram adicionadas ao contexto durante a requisição que despachou originalmente o job:

```text
Processing podcast. {"podcast_id":95} {"url":"https://example.com/login","trace_id":"e04e1a11-e75c-4db3-b5b5-cfef4ef56697"}
```

Embora tenhamos nos concentrado nos recursos relacionados ao logging integrado do contexto do Laravel, a documentação a seguir ilustrará como o contexto permite compartilhar informações atravessando o limite entre a requisição HTTP e o job enfileirado e até mesmo como adicionar [dados de contexto ocultos](#hidden-context) que não são escritos com as entradas de log.

<a name="capturing-context"></a>
## Capturando o Contexto

Você pode armazenar informações no contexto atual usando o método `add` da facade `Context`:

```php
use Illuminate\Support\Facades\Context;

Context::add('key', 'value');
```

Para adicionar vários itens de uma só vez, você pode passar um array associativo para o método `add`:

```php
Context::add([
    'first_key' => 'value',
    'second_key' => 'value',
]);
```

O método `add` substituirá qualquer valor existente que compartilhe a mesma chave. Se você quiser adicionar informações ao contexto apenas se a chave ainda não existir, pode usar o método `addIf`:

```php
Context::add('key', 'first');

Context::get('key');
// "first"

Context::addIf('key', 'second');

Context::get('key');
// "first"
```

Contexto também fornece métodos convenientes para incrementar ou decrementar uma determinada chave. Ambos os métodos aceitam pelo menos um argumento: a chave a ser rastreada. Um segundo argumento pode ser fornecido para especificar a quantidade pela qual a chave deve ser incrementada ou decrementada:

```php
Context::increment('records_added');
Context::increment('records_added', 5);

Context::decrement('records_added');
Context::decrement('records_added', 5);
```

<a name="conditional-context"></a>
#### Contexto Condicional

O método `when` pode ser usado para adicionar dados ao contexto com base em uma determinada condição. O primeiro closure fornecido ao método `when` será invocado se a condição avaliada for `true`, enquanto o segundo closure será invocado se a condição avaliada for `false`:

```php
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Context;

Context::when(
    Auth::user()->isAdmin(),
    fn ($context) => $context->add('permissions', Auth::user()->permissions),
    fn ($context) => $context->add('permissions', []),
);
```

<a name="scoped-context"></a>
#### Contexto com Escopo

O método `scope` fornece uma maneira de modificar temporariamente o contexto durante a execução de um determinado callback e restaurar o contexto ao seu estado original quando o callback terminar de ser executado. Além disso, você pode passar dados extras que devem ser mesclados ao contexto (como segundo e terceiro argumentos) enquanto o closure é executado.

```php
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Facades\Log;

Context::add('trace_id', 'abc-999');
Context::addHidden('user_id', 123);

Context::scope(
    function () {
        Context::add('action', 'adding_friend');

        $userId = Context::getHidden('user_id');

        Log::debug("Adding user [{$userId}] to friends list.");
        // Adding user [987] to friends list.  {"trace_id":"abc-999","user_name":"taylor_otwell","action":"adding_friend"}
    },
    data: ['user_name' => 'taylor_otwell'],
    hidden: ['user_id' => 987],
);

Context::all();
// [
//     'trace_id' => 'abc-999',
// ]

Context::allHidden();
// [
//     'user_id' => 123,
// ]
```

> [!WARNING]
> Se um objeto dentro do contexto for modificado dentro do closure com escopo, essa mutação será refletida fora do escopo.

<a name="stacks"></a>
### Pilhas

O contexto oferece a capacidade de criar "pilhas", que são listas de dados armazenadas na ordem em que foram adicionadas. Você pode adicionar informações a uma pilha invocando o método `push`:

```php
use Illuminate\Support\Facades\Context;

Context::push('breadcrumbs', 'first_value');

Context::push('breadcrumbs', 'second_value', 'third_value');

Context::get('breadcrumbs');
// [
//     'first_value',
//     'second_value',
//     'third_value',
// ]
```

Pilhas podem ser úteis para capturar informações históricas sobre uma requisição, como eventos que estão acontecendo em toda a sua aplicação. Por exemplo, você pode criar um listener de evento para enviar dados para uma pilha toda vez que uma consulta for executada, capturando o SQL da consulta e a duração como uma tupla:

```php
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Facades\DB;

// In AppServiceProvider.php...
DB::listen(function ($event) {
    Context::push('queries', [$event->time, $event->sql]);
});
```

Você pode determinar se um valor está em uma pilha usando os métodos `stackContains` e `hiddenStackContains`:

```php
if (Context::stackContains('breadcrumbs', 'first_value')) {
    //
}

if (Context::hiddenStackContains('secrets', 'first_value')) {
    //
}
```

Os métodos `stackContains` e `hiddenStackContains` também aceitam um closure como segundo argumento, permitindo um controle maior sobre a operação de comparação de valores:

```php
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Str;

return Context::stackContains('breadcrumbs', function ($value) {
    return Str::startsWith($value, 'query_');
});
```

<a name="retrieving-context"></a>
## Recuperando o Contexto

Você pode recuperar informações do contexto usando o método `get` da facade `Context`:

```php
use Illuminate\Support\Facades\Context;

$value = Context::get('key');
```

Os métodos `only` e `except` podem ser usados para recuperar um subconjunto das informações no contexto:

```php
$data = Context::only(['first_key', 'second_key']);

$data = Context::except(['first_key']);
```

O método `pull` pode ser usado para recuperar informações do contexto e removê-las imediatamente do contexto:

```php
$value = Context::pull('key');
```

Se os dados do contexto estiverem armazenados em uma [pilha](#stacks), você pode remover itens da pilha usando o método `pop`:

```php
Context::push('breadcrumbs', 'first_value', 'second_value');

Context::pop('breadcrumbs');
// second_value

Context::get('breadcrumbs');
// ['first_value']
```

Os métodos `remember` e `rememberHidden` podem ser usados para recuperar informações do contexto, definindo o valor do contexto como o valor retornado pelo closure fornecido se as informações solicitadas não existirem:

```php
$permissions = Context::remember(
    'user-permissions',
    fn () => $user->permissions,
);
```

Se você quiser recuperar todas as informações armazenadas no contexto, pode invocar o método `all`:

```php
$data = Context::all();
```

<a name="determining-item-existence"></a>
### Determinando a Existência do Item

Você pode usar os métodos `has` e `missing` para determinar se o contexto tem algum valor armazenado para a chave fornecida:

```php
use Illuminate\Support\Facades\Context;

if (Context::has('key')) {
    // ...
}

if (Context::missing('key')) {
    // ...
}
```

O método `has` retornará `true` independentemente do valor armazenado. Portanto, por exemplo, uma chave com valor `null` será considerada presente:

```php
Context::add('key', null);

Context::has('key');
// true
```

<a name="removing-context"></a>
## Removendo o Contexto

O método `forget` pode ser usado para remover uma chave e seu valor do contexto atual:

```php
use Illuminate\Support\Facades\Context;

Context::add(['first_key' => 1, 'second_key' => 2]);

Context::forget('first_key');

Context::all();

// ['second_key' => 2]
```

Você pode esquecer várias chaves de uma só vez fornecendo um array ao método `forget`:

```php
Context::forget(['first_key', 'second_key']);
```

<a name="hidden-context"></a>
## Contexto Oculto

O contexto oferece a capacidade de armazenar dados "ocultos". Essas informações ocultas não são anexadas aos logs e não são acessíveis pelos métodos de recuperação de dados documentados acima. O contexto fornece um conjunto diferente de métodos para interagir com informações de contexto ocultas:

```php
use Illuminate\Support\Facades\Context;

Context::addHidden('key', 'value');

Context::getHidden('key');
// 'value'

Context::get('key');
// null
```

Os métodos "ocultos" espelham a funcionalidade dos métodos não ocultos documentados acima:

```php
Context::addHidden(/* ... */);
Context::addHiddenIf(/* ... */);
Context::pushHidden(/* ... */);
Context::getHidden(/* ... */);
Context::pullHidden(/* ... */);
Context::popHidden(/* ... */);
Context::onlyHidden(/* ... */);
Context::exceptHidden(/* ... */);
Context::allHidden(/* ... */);
Context::hasHidden(/* ... */);
Context::missingHidden(/* ... */);
Context::forgetHidden(/* ... */);
```

<a name="events"></a>
## Eventos

O contexto despacha dois eventos que permitem que você se conecte ao processo de hidratação e desidratação do contexto.

Para ilustrar como esses eventos podem ser usados, imagine que, em um middleware da sua aplicação, você define o valor de configuração `app.locale` com base no cabeçalho `Accept-Language` da requisição HTTP recebida. Os eventos do contexto permitem capturar esse valor durante a requisição e restaurá-lo na fila, garantindo que as notificações enviadas na fila tenham o valor `app.locale` correto. Podemos usar os eventos do contexto e dados [ocultos](#hidden-context) para conseguir isso, o que a documentação a seguir ilustrará.

<a name="dehydrating"></a>
### Desidratando

Sempre que um job é despachado para a fila, os dados no contexto são "desidratados" e capturados junto com o payload do job. O método `Context::dehydrating` permite registrar um closure que será invocado durante o processo de desidratação. Dentro desse closure, você pode fazer alterações nos dados que serão compartilhados com o job enfileirado.

Normalmente, você deve registrar callbacks `dehydrating` dentro do método `boot` da classe `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Log\Context\Repository;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Context;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Context::dehydrating(function (Repository $context) {
        $context->addHidden('locale', Config::get('app.locale'));
    });
}
```

> [!NOTE]
> Você não deve usar a facade `Context` dentro do callback `dehydrating`, pois isso alterará o contexto do processo atual. Certifique-se de fazer alterações apenas no repositório passado para o callback.

<a name="hydrated"></a>
### Hidratado

Sempre que um job enfileirado começa a ser executado na fila, qualquer contexto que foi compartilhado com o job será "hidratado" de volta ao contexto atual. O método `Context::hydrated` permite registrar um closure que será invocado durante o processo de hidratação.

Normalmente, você deve registrar callbacks `hydrated` dentro do método `boot` da classe `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Log\Context\Repository;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Context;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Context::hydrated(function (Repository $context) {
        if ($context->hasHidden('locale')) {
            Config::set('app.locale', $context->getHidden('locale'));
        }
    });
}
```

> [!NOTE]
> Você não deve usar a facade `Context` dentro do callback `hydrated` e, em vez disso, deve garantir que você faça alterações apenas no repositório passado para o callback.
