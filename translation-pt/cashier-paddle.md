# Laravel Cashier (Paddle)

- [Introdução](#introduction)
- [Atualizando o Cashier](#upgrading-cashier)
- [Instalação](#installation)
    - [Sandbox do Paddle](#paddle-sandbox)
- [Configuração](#configuration)
    - [Modelo Billable](#billable-model)
    - [Chaves de API](#api-keys)
    - [Paddle JS](#paddle-js)
    - [Configuração de Moeda](#currency-configuration)
    - [Substituindo os Modelos Padrão](#overriding-default-models)
- [Início Rápido](#quickstart)
    - [Vendendo Produtos](#quickstart-selling-products)
    - [Vendendo Assinaturas](#quickstart-selling-subscriptions)
- [Sessões de Checkout](#checkout-sessions)
    - [Checkout em Overlay](#overlay-checkout)
    - [Checkout Inline](#inline-checkout)
    - [Checkouts de Convidado](#guest-checkouts)
- [Prévias de Preços](#price-previews)
    - [Prévias de Preços do Cliente](#customer-price-previews)
    - [Descontos](#price-discounts)
- [Clientes](#customers)
    - [Padrões do Cliente](#customer-defaults)
    - [Recuperando Clientes](#retrieving-customers)
    - [Criando Clientes](#creating-customers)
- [Assinaturas](#subscriptions)
    - [Criando Assinaturas](#creating-subscriptions)
    - [Verificando o Status da Assinatura](#checking-subscription-status)
    - [Cobranças Únicas de Assinatura](#subscription-single-charges)
    - [Atualizando as Informações de Pagamento](#updating-payment-information)
    - [Alterando Planos](#changing-plans)
    - [Quantidade da Assinatura](#subscription-quantity)
    - [Assinaturas com Vários Produtos](#subscriptions-with-multiple-products)
    - [Várias Assinaturas](#multiple-subscriptions)
    - [Pausando Assinaturas](#pausing-subscriptions)
    - [Cancelando Assinaturas](#canceling-subscriptions)
- [Períodos de Teste de Assinatura](#subscription-trials)
    - [Com Método de Pagamento Informado Antecipadamente](#with-payment-method-up-front)
    - [Sem Método de Pagamento Informado Antecipadamente](#without-payment-method-up-front)
    - [Estendendo ou Ativando um Período de Teste](#extend-or-activate-a-trial)
- [Lidando com Webhooks do Paddle](#handling-paddle-webhooks)
    - [Definindo Manipuladores de Eventos de Webhook](#defining-webhook-event-handlers)
    - [Verificando Assinaturas de Webhook](#verifying-webhook-signatures)
- [Cobranças Únicas](#single-charges)
    - [Cobrando Produtos](#charging-for-products)
    - [Reembolsando Transações](#refunding-transactions)
    - [Creditando Transações](#crediting-transactions)
- [Transações](#transactions)
    - [Pagamentos Passados e Futuros](#past-and-upcoming-payments)
- [Testes](#testing)

<a name="introduction"></a>
## Introdução

> [!WARNING]
> Esta documentação é para a integração do Cashier Paddle 2.x com o Paddle Billing. Se você ainda estiver usando o Paddle Classic, deve usar o [Cashier Paddle 1.x](https://github.com/laravel/cashier-paddle/tree/1.x).

[Laravel Cashier Paddle](https://github.com/laravel/cashier-paddle) fornece uma interface expressiva e fluente para os serviços de cobrança de assinaturas do [Paddle](https://paddle.com). Ele cuida de quase todo o código boilerplate de cobrança de assinaturas que você está temendo. Além do gerenciamento básico de assinaturas, o Cashier pode lidar com: troca de assinaturas, "quantidades" de assinatura, pausa de assinaturas, períodos de cortesia para cancelamento e muito mais.

Antes de mergulhar no Cashier Paddle, recomendamos revisar também os [guias de conceitos](https://developer.paddle.com/concepts/overview) e a [documentação da API](https://developer.paddle.com/api-reference/overview) do Paddle.

<a name="upgrading-cashier"></a>
## Atualizando o Cashier

Ao atualizar para uma nova versão do Cashier, é importante revisar cuidadosamente [o guia de atualização](https://github.com/laravel/cashier-paddle/blob/master/UPGRADE.md).

<a name="installation"></a>
## Instalação

Primeiro, instale o pacote Cashier para Paddle usando o gerenciador de pacotes Composer:

```shell
composer require laravel/cashier-paddle
```

Em seguida, você deve publicar os arquivos de migração do Cashier usando o comando Artisan `vendor:publish`:

```shell
php artisan vendor:publish --tag="cashier-migrations"
```

Em seguida, você deve executar as migrações do banco de dados da sua aplicação. As migrações do Cashier criarão uma nova tabela `customers`. Além disso, novas tabelas `subscriptions` e `subscription_items` serão criadas para armazenar todas as assinaturas do seu cliente. Por fim, uma nova tabela `transactions` será criada para armazenar todas as transações do Paddle associadas aos seus clientes:

```shell
php artisan migrate
```

> [!WARNING]
> Para garantir que o Cashier trate corretamente todos os eventos do Paddle, lembre-se de [configurar o tratamento de webhooks do Cashier](#handling-paddle-webhooks).

<a name="paddle-sandbox"></a>
### Sandbox do Paddle

Durante o desenvolvimento local e em staging, você deve [registrar uma conta no Paddle Sandbox](https://sandbox-login.paddle.com/signup). Esta conta fornecerá um ambiente isolado (sandbox) para testar e desenvolver suas aplicações sem fazer pagamentos reais. Você pode usar os [números de cartão de teste](https://developer.paddle.com/concepts/payment-methods/credit-debit-card#test-payment-method) do Paddle para simular vários cenários de pagamento.

Ao usar o ambiente Paddle Sandbox, você deve definir a variável de ambiente `PADDLE_SANDBOX` como `true` no arquivo `.env` da sua aplicação:

```ini
PADDLE_SANDBOX=true
```

Depois de terminar de desenvolver sua aplicação, você pode [solicitar uma conta de vendedor no Paddle](https://paddle.com). Antes que sua aplicação entre em produção, o Paddle precisará aprovar o domínio da sua aplicação.

<a name="configuration"></a>
## Configuração

<a name="billable-model"></a>
### Modelo Billable

Antes de usar o Cashier, você deve adicionar a trait `Billable` à definição do modelo de usuário. Esta trait fornece vários métodos para permitir que você execute tarefas comuns de faturamento, como criar assinaturas e atualizar as informações do método de pagamento:

```php
use Laravel\Paddle\Billable;

class User extends Authenticatable
{
    use Billable;
}
```

Se você tiver entidades faturáveis que não sejam usuários, também pode adicionar a trait a essas classes:

```php
use Illuminate\Database\Eloquent\Model;
use Laravel\Paddle\Billable;

class Team extends Model
{
    use Billable;
}
```

<a name="api-keys"></a>
### Chaves de API

Em seguida, você deve configurar suas chaves do Paddle no arquivo `.env` da sua aplicação. Você pode recuperar suas chaves de API do Paddle no painel de controle do Paddle:

```ini
PADDLE_CLIENT_SIDE_TOKEN=your-paddle-client-side-token
PADDLE_API_KEY=your-paddle-api-key
PADDLE_RETAIN_KEY=your-paddle-retain-key
PADDLE_WEBHOOK_SECRET="your-paddle-webhook-secret"
PADDLE_SANDBOX=true
```

A variável de ambiente `PADDLE_SANDBOX` deve ser definida como `true` quando você estiver usando [o ambiente Sandbox do Paddle](#paddle-sandbox). A variável `PADDLE_SANDBOX` deve ser definida como `false` se você estiver implantando sua aplicação em produção e usando o ambiente de vendedor ativo do Paddle.

A `PADDLE_RETAIN_KEY` é opcional e só deve ser definida se você estiver usando o Paddle com [Retain](https://developer.paddle.com/concepts/retain/overview).

<a name="paddle-js"></a>
### Paddle JS

O Paddle depende de sua própria biblioteca JavaScript para iniciar o widget de checkout do Paddle. Você pode carregar a biblioteca JavaScript colocando a diretiva Blade `@paddleJS` logo antes da tag de fechamento `</head>` do layout da sua aplicação:

```blade
<head>
    ...

    @paddleJS
</head>
```

<a name="currency-configuration"></a>
### Configuração de Moeda

Você pode especificar um locale a ser usado ao formatar valores monetários para exibição em faturas. Internamente, o Cashier utiliza [a classe `NumberFormatter` do PHP](https://www.php.net/manual/en/class.numberformatter.php) para definir o locale da moeda:

```ini
CASHIER_CURRENCY_LOCALE=nl_BE
```

> [!WARNING]
> Para usar locales diferentes de `en`, certifique-se de que a extensão PHP `ext-intl` esteja instalada e configurada no seu servidor.

<a name="overriding-default-models"></a>
### Substituindo os Modelos Padrão

Você é livre para estender os modelos usados internamente pelo Cashier definindo seu próprio modelo e estendendo o modelo correspondente do Cashier:

```php
use Laravel\Paddle\Subscription as CashierSubscription;

class Subscription extends CashierSubscription
{
    // ...
}
```

Depois de definir seu modelo, você pode instruir o Cashier a usar seu modelo personalizado por meio da classe `Laravel\Paddle\Cashier`. Normalmente, você deve informar ao Cashier sobre seus modelos personalizados no método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
use App\Models\Cashier\Subscription;
use App\Models\Cashier\Transaction;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Cashier::useSubscriptionModel(Subscription::class);
    Cashier::useTransactionModel(Transaction::class);
}
```

<a name="quickstart"></a>
## Início Rápido

<a name="quickstart-selling-products"></a>
### Vendendo Produtos

> [!NOTE]
> Antes de utilizar o Checkout do Paddle, você deve definir Produtos com preços fixos no seu painel do Paddle. Além disso, você deve [configurar o tratamento de webhooks do Paddle](#handling-paddle-webhooks).

Oferecer cobrança de produtos e assinaturas por meio da sua aplicação pode parecer intimidador. No entanto, graças ao Cashier e ao [Checkout Overlay do Paddle](https://developer.paddle.com/concepts/sell/overlay-checkout), você pode criar facilmente integrações de pagamento modernas e robustas.

Para cobrar clientes por produtos de cobrança única e não recorrente, utilizaremos o Cashier para cobrá-los com o Checkout Overlay do Paddle, no qual eles fornecerão seus dados de pagamento e confirmarão a compra. Depois que o pagamento for feito por meio do Checkout Overlay, o cliente será redirecionado para uma URL de sucesso de sua escolha dentro da sua aplicação:

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $request->user()->checkout('pri_deluxe_album')
        ->returnTo(route('dashboard'));

    return view('buy', ['checkout' => $checkout]);
})->name('checkout');
```

Como você pode ver no exemplo acima, utilizaremos o método `checkout` fornecido pelo Cashier para criar um objeto de checkout para apresentar ao cliente o Checkout Overlay do Paddle para um determinado "identificador de preço". Ao usar o Paddle, "preços" referem-se aos [preços definidos para produtos específicos](https://developer.paddle.com/build/products/create-products-prices).

Se necessário, o método `checkout` criará automaticamente um cliente no Paddle e conectará esse registro de cliente do Paddle ao usuário correspondente no banco de dados da sua aplicação. Após concluir a sessão de checkout, o cliente será redirecionado para uma página de sucesso dedicada, onde você pode exibir uma mensagem informativa ao cliente.

Na view `buy`, incluiremos um botão para exibir o Checkout Overlay. O componente Blade `paddle-button` faz parte do Cashier Paddle; no entanto, você também pode [renderizar manualmente um checkout em overlay](#manually-rendering-an-overlay-checkout):

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Buy Product
</x-paddle-button>
```

<a name="providing-meta-data-to-paddle-checkout"></a>
#### Fornecendo Metadados ao Checkout do Paddle

Ao vender produtos, é comum acompanhar pedidos concluídos e produtos adquiridos por meio dos modelos `Cart` e `Order` definidos pela sua própria aplicação. Ao redirecionar clientes para o Checkout Overlay do Paddle para concluir uma compra, pode ser necessário fornecer um identificador de pedido existente para que você possa associar a compra concluída ao pedido correspondente quando o cliente for redirecionado de volta para sua aplicação.

Para isso, você pode fornecer um array de dados personalizados ao método `checkout`. Imagine que um `Order` pendente é criado dentro da nossa aplicação quando um usuário inicia o processo de checkout. Lembre-se: os modelos `Cart` e `Order` neste exemplo são ilustrativos e não são fornecidos pelo Cashier. Você é livre para implementar esses conceitos com base nas necessidades da sua própria aplicação:

```php
use App\Models\Cart;
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/cart/{cart}/checkout', function (Request $request, Cart $cart) {
    $order = Order::create([
        'cart_id' => $cart->id,
        'price_ids' => $cart->price_ids,
        'status' => 'incomplete',
    ]);

    $checkout = $request->user()->checkout($order->price_ids)
        ->customData(['order_id' => $order->id]);

    return view('billing', ['checkout' => $checkout]);
})->name('checkout');
```

Como você pode ver no exemplo acima, quando um usuário inicia o processo de checkout, forneceremos todos os identificadores de preços do Paddle associados ao carrinho / pedido ao método `checkout`. É claro que sua aplicação é responsável por associar esses itens ao "carrinho de compras" ou ao pedido conforme um cliente os adiciona. Também fornecemos o ID do pedido ao Checkout Overlay do Paddle por meio do método `customData`.

É claro que você provavelmente vai querer marcar o pedido como "concluído" depois que o cliente tiver terminado o processo de checkout. Para isso, você pode ouvir os webhooks despachados pelo Paddle e gerados por meio de eventos do Cashier para armazenar as informações do pedido no seu banco de dados.

Para começar, ouça o evento `TransactionCompleted` despachado pelo Cashier. Normalmente, você deve registrar o listener do evento no método `boot` do `AppServiceProvider` da sua aplicação:

```php
use App\Listeners\CompleteOrder;
use Illuminate\Support\Facades\Event;
use Laravel\Paddle\Events\TransactionCompleted;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Event::listen(TransactionCompleted::class, CompleteOrder::class);
}
```

Neste exemplo, o listener `CompleteOrder` pode ser parecido com o seguinte:

```php
namespace App\Listeners;

use App\Models\Order;
use Laravel\Paddle\Cashier;
use Laravel\Paddle\Events\TransactionCompleted;

class CompleteOrder
{
    /**
     * Manipule o evento de webhook do Cashier recebido
     */
    public function handle(TransactionCompleted $event): void
    {
        $orderId = $event->payload['data']['custom_data']['order_id'] ?? null;

        $order = Order::findOrFail($orderId);

        $order->update(['status' => 'completed']);
    }
}
```

Consulte a documentação do Paddle para obter mais informações sobre os [dados contidos no evento `transaction.completed`](https://developer.paddle.com/webhooks/transactions/transaction-completed).

<a name="quickstart-selling-subscriptions"></a>
### Vendendo Assinaturas

> [!NOTE]
> Antes de utilizar o Checkout do Paddle, você deve definir Produtos com preços fixos no seu painel do Paddle. Além disso, você deve [configurar o tratamento de webhooks do Paddle](#handling-paddle-webhooks).

Oferecer cobrança de produtos e assinaturas por meio da sua aplicação pode ser intimidante. No entanto, graças ao Cashier e ao [Checkout Overlay do Paddle](https://developer.paddle.com/concepts/sell/overlay-checkout), você pode criar facilmente integrações de pagamento modernas e robustas.

Para aprender como vender assinaturas usando o Cashier e o Checkout Overlay do Paddle, considere o cenário simples de um serviço de assinatura com um plano básico mensal (`price_basic_monthly`) e anual (`price_basic_yearly`). Esses dois preços poderiam ser agrupados em um produto "Basic" (`pro_basic`) no nosso painel do Paddle. Além disso, nosso serviço de assinatura pode oferecer um plano "Expert" como `pro_expert`.

Primeiro, vamos descobrir como um cliente pode assinar nossos serviços. É claro que você pode imaginar o cliente clicando em um botão "subscribe" para o plano Basic na página de preços da nossa aplicação. Esse botão invocará um Checkout Overlay do Paddle para o plano escolhido pelo cliente. Para começar, vamos iniciar uma sessão de checkout por meio do método `checkout`:

```php
use Illuminate\Http\Request;

Route::get('/subscribe', function (Request $request) {
    $checkout = $request->user()->checkout('price_basic_monthly')
        ->returnTo(route('dashboard'));

    return view('subscribe', ['checkout' => $checkout]);
})->name('subscribe');
```

Na view `subscribe`, incluiremos um botão para exibir o Checkout Overlay. O componente Blade `paddle-button` é incluído com o Cashier Paddle; no entanto, você também pode [renderizar manualmente um checkout em overlay](#manually-rendering-an-overlay-checkout):

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Subscribe
</x-paddle-button>
```

Agora, quando o botão Subscribe for clicado, o cliente poderá inserir seus dados de pagamento e iniciar sua assinatura. Para saber quando a assinatura realmente começou (já que alguns métodos de pagamento levam alguns segundos para processar), você também deve [configurar o tratamento de webhooks do Cashier](#handling-paddle-webhooks).

Agora que os clientes podem iniciar assinaturas, precisamos restringir certas partes da nossa aplicação para que apenas usuários assinantes possam acessá-las. É claro que sempre podemos determinar o status atual da assinatura de um usuário por meio do método `subscribed` fornecido pela trait `Billable` do Cashier:

```blade
@if ($user->subscribed())
    <p>You are subscribed.</p>
@endif
```

Podemos até determinar facilmente se um usuário é assinante de um produto ou preço específico:

```blade
@if ($user->subscribedToProduct('pro_basic'))
    <p>You are subscribed to our Basic product.</p>
@endif

@if ($user->subscribedToPrice('price_basic_monthly'))
    <p>You are subscribed to our monthly Basic plan.</p>
@endif
```

<a name="quickstart-building-a-subscribed-middleware"></a>
#### Criando um Middleware de Assinante

Para maior conveniência, você pode querer criar um [middleware](/docs/{{version}}/middleware) que determina se a requisição recebida é de um usuário assinante. Depois que esse middleware for definido, você poderá atribuí-lo facilmente a uma rota para impedir que usuários não assinantes acessem a rota:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class Subscribed
{
    /**
     * Manipular uma requisição recebida
     */
    public function handle(Request $request, Closure $next): Response
    {
        if (! $request->user()?->subscribed()) {
            // Redirecionar o usuário para a página de faturamento e solicitar que ele assine
            return redirect('/subscribe');
        }

        return $next($request);
    }
}
```

Depois que o middleware estiver definido, você pode atribuí-lo a uma rota:

```php
use App\Http\Middleware\Subscribed;

Route::get('/dashboard', function () {
    // ...
})->middleware([Subscribed::class]);
```

<a name="quickstart-allowing-customers-to-manage-their-billing-plan"></a>
#### Permitindo que Clientes Gerenciem seu Plano de Faturamento

É claro que os clientes podem querer alterar seu plano de assinatura para outro produto ou "nível". No nosso exemplo acima, gostaríamos de permitir que o cliente altere seu plano de uma assinatura mensal para uma assinatura anual. Para isso, você precisará implementar algo como um botão que leve à rota abaixo:

```php
use Illuminate\Http\Request;

Route::put('/subscription/{price}/swap', function (Request $request, $price) {
    $user->subscription()->swap($price); // With "$price" being "price_basic_yearly" for this example.

    return redirect()->route('dashboard');
})->name('subscription.swap');
```

Além de trocar de planos, você também precisará permitir que seus clientes cancelem a assinatura. Assim como na troca de planos, forneça um botão que leve à rota a seguir:

```php
use Illuminate\Http\Request;

Route::put('/subscription/cancel', function (Request $request, $price) {
    $user->subscription()->cancel();

    return redirect()->route('dashboard');
})->name('subscription.cancel');
```

E agora sua assinatura será cancelada ao final do seu período de cobrança.

> [!NOTE]
> Desde que você tenha configurado o tratamento de webhooks do Cashier, o Cashier manterá automaticamente as tabelas do banco de dados relacionadas ao Cashier da sua aplicação sincronizadas inspecionando os webhooks recebidos do Paddle. Assim, por exemplo, quando você cancela a assinatura de um cliente pelo painel do Paddle, o Cashier receberá o webhook correspondente e marcará a assinatura como "cancelada" no banco de dados da sua aplicação.

<a name="checkout-sessions"></a>
## Sessões de Checkout

A maioria das operações para cobrar clientes é realizada usando "checkouts" por meio do [widget Checkout Overlay](https://developer.paddle.com/build/checkout/build-overlay-checkout) do Paddle ou utilizando o [checkout inline](https://developer.paddle.com/build/checkout/build-branded-inline-checkout).

Antes de processar pagamentos de checkout usando o Paddle, você deve definir o [link de pagamento padrão](https://developer.paddle.com/build/transactions/default-payment-link#set-default-link) da sua aplicação no painel de configurações de checkout do Paddle.

<a name="overlay-checkout"></a>
### Checkout em Overlay

Antes de exibir o widget Checkout Overlay, você deve gerar uma sessão de checkout usando o Cashier. Uma sessão de checkout informará ao widget de checkout a operação de cobrança que deve ser realizada:

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

O Cashier inclui um [componente Blade](/docs/{{version}}/blade#components) `paddle-button`. Você pode passar a sessão de checkout para esse componente como uma "prop". Então, quando esse botão for clicado, o widget de checkout do Paddle será exibido:

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Subscribe
</x-paddle-button>
```

Por padrão, isso exibirá o widget usando o estilo padrão do Paddle. Você pode personalizar o widget adicionando [atributos suportados pelo Paddle](https://developer.paddle.com/paddlejs/html-data-attributes) como o atributo `data-theme='light'` ao componente:

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4" data-theme="light">
    Subscribe
</x-paddle-button>
```

O widget de checkout do Paddle é assíncrono. Depois que o usuário cria uma assinatura dentro do widget, o Paddle enviará um webhook para sua aplicação para que você possa atualizar corretamente o estado da assinatura no banco de dados da sua aplicação. Portanto, é importante que você [configure os webhooks corretamente](#handling-paddle-webhooks) para lidar com mudanças de estado vindas do Paddle.

> [!WARNING]
> Após uma mudança no estado da assinatura, o atraso para receber o webhook correspondente geralmente é mínimo, mas você deve considerar isso na sua aplicação, levando em conta que a assinatura do seu usuário pode não estar imediatamente disponível após a conclusão do checkout.

<a name="manually-rendering-an-overlay-checkout"></a>
#### Renderizando Manualmente um Checkout em Overlay

Você também pode renderizar manualmente um checkout em overlay sem usar os componentes Blade integrados do Laravel. Para começar, gere a sessão de checkout [como demonstrado nos exemplos anteriores](#overlay-checkout):

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

Em seguida, você pode usar o Paddle.js para inicializar o checkout. Neste exemplo, criaremos um link ao qual é atribuída a classe `paddle_button`. O Paddle.js detectará essa classe e exibirá o checkout em overlay quando o link for clicado:

```blade
<?php
$items = $checkout->getItems();
$customer = $checkout->getCustomer();
$custom = $checkout->getCustomData();
?>

<a
    href='#!'
    class='paddle_button'
    data-items='{!! json_encode($items) !!}'
    @if ($customer) data-customer-id='{{ $customer->paddle_id }}' @endif
    @if ($custom) data-custom-data='{{ json_encode($custom) }}' @endif
    @if ($returnUrl = $checkout->getReturnUrl()) data-success-url='{{ $returnUrl }}' @endif
>
    Buy Product
</a>
```

<a name="inline-checkout"></a>
### Checkout Inline

Se você não quiser usar o widget de checkout do estilo "overlay", o Paddle também fornece a opção de exibir o widget inline. Embora essa abordagem não permita ajustar nenhum dos campos HTML do checkout, ela permite incorporar o widget dentro da sua aplicação.

Para facilitar o início com o checkout inline, o Cashier inclui um componente Blade `paddle-checkout`. Para começar, você deve [gerar uma sessão de checkout](#overlay-checkout):

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

Então, você pode passar a sessão de checkout para o atributo `checkout` do componente:

```blade
<x-paddle-checkout :checkout="$checkout" class="w-full" />
```

Para ajustar a altura do componente de checkout inline, você pode passar o atributo `height` ao componente Blade:

```blade
<x-paddle-checkout :checkout="$checkout" class="w-full" height="500" />
```

Consulte o [guia sobre Checkout Inline](https://developer.paddle.com/build/checkout/build-branded-inline-checkout) e as [configurações de checkout disponíveis](https://developer.paddle.com/build/checkout/set-up-checkout-default-settings) do Paddle para mais detalhes sobre as opções de personalização do checkout inline.

<a name="manually-rendering-an-inline-checkout"></a>
#### Renderizando Manualmente um Checkout Inline

Você também pode renderizar manualmente um checkout inline sem usar os componentes Blade integrados do Laravel. Para começar, gere a sessão de checkout [como demonstrado nos exemplos anteriores](#inline-checkout):

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

Em seguida, você pode usar o Paddle.js para inicializar o checkout. Neste exemplo, demonstraremos isso usando [Alpine.js](https://github.com/alpinejs/alpine); no entanto, você é livre para modificar este exemplo para sua própria stack de frontend:

```blade
<?php
$options = $checkout->options();

$options['settings']['frameTarget'] = 'paddle-checkout';
$options['settings']['frameInitialHeight'] = 366;
?>

<div class="paddle-checkout" x-data="{}" x-init="
    Paddle.Checkout.open(@json($options));
">
</div>
```

<a name="guest-checkouts"></a>
### Checkouts de Convidado

Às vezes, você pode precisar criar uma sessão de checkout para usuários que não precisam de uma conta na sua aplicação. Para isso, você pode usar o método `guest`:

```php
use Illuminate\Http\Request;
use Laravel\Paddle\Checkout;

Route::get('/buy', function (Request $request) {
    $checkout = Checkout::guest(['pri_34567'])
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

Então, você pode fornecer a sessão de checkout aos componentes Blade [botão do Paddle](#overlay-checkout) ou [checkout inline](#inline-checkout).

<a name="price-previews"></a>
## Prévias de Preços

O Paddle permite personalizar preços por moeda, permitindo essencialmente que você configure preços diferentes para países diferentes. O Cashier Paddle permite recuperar todos esses preços usando o método `previewPrices`. Esse método aceita os IDs de preços cujos preços você deseja recuperar:

```php
use Laravel\Paddle\Cashier;

$prices = Cashier::previewPrices(['pri_123', 'pri_456']);
```

A moeda será determinada com base no endereço IP da requisição; no entanto, você também pode fornecer opcionalmente um país específico para recuperar os preços:

```php
use Laravel\Paddle\Cashier;

$prices = Cashier::previewPrices(['pri_123', 'pri_456'], ['address' => [
    'country_code' => 'BE',
    'postal_code' => '1234',
]]);
```

Depois de recuperar os preços, você pode exibi-los como desejar:

```blade
<ul>
    @foreach ($prices as $price)
        <li>{{ $price->product['name'] }} - {{ $price->total() }}</li>
    @endforeach
</ul>
```

Você também pode exibir o preço do subtotal e o valor do imposto separadamente:

```blade
<ul>
    @foreach ($prices as $price)
        <li>{{ $price->product['name'] }} - {{ $price->subtotal() }} (+ {{ $price->tax() }} tax)</li>
    @endforeach
</ul>
```

Para mais informações, [consulte a documentação da API do Paddle sobre prévias de preços](https://developer.paddle.com/api-reference/pricing-preview/preview-prices).

<a name="customer-price-previews"></a>
### Prévias de Preços do Cliente

Se um usuário já for um cliente e você quiser exibir os preços que se aplicam a esse cliente, poderá fazê-lo recuperando os preços diretamente da instância do cliente:

```php
use App\Models\User;

$prices = User::find(1)->previewPrices(['pri_123', 'pri_456']);
```

Internamente, o Cashier usará o ID de cliente do usuário para recuperar os preços na moeda dele. Assim, por exemplo, um usuário que mora nos Estados Unidos verá preços em dólares americanos, enquanto um usuário na Bélgica verá preços em euros. Se nenhuma moeda correspondente for encontrada, a moeda padrão do produto será usada. Você pode personalizar todos os preços de um produto ou plano de assinatura no painel de controle do Paddle.

<a name="price-discounts"></a>
### Descontos

Você também pode optar por exibir preços após um desconto. Ao chamar o método `previewPrices`, você fornece o ID do desconto por meio da opção `discount_id`:

```php
use Laravel\Paddle\Cashier;

$prices = Cashier::previewPrices(['pri_123', 'pri_456'], [
    'discount_id' => 'dsc_123'
]);
```

Então, exiba os preços calculados:

```blade
<ul>
    @foreach ($prices as $price)
        <li>{{ $price->product['name'] }} - {{ $price->total() }}</li>
    @endforeach
</ul>
```

<a name="customers"></a>
## Clientes

<a name="customer-defaults"></a>
### Padrões do Cliente

O Cashier permite definir alguns padrões úteis para seus clientes ao criar sessões de checkout. Definir esses padrões permite pré-preencher o endereço de e-mail e o nome de um cliente para que ele possa passar imediatamente para a parte de pagamento do widget de checkout. Você pode definir esses padrões substituindo os seguintes métodos no seu modelo billable:

```php
/**
 * Get the customer's name to associate with Paddle.
 */
public function paddleName(): string|null
{
    return $this->name;
}

/**
 * Obtenha o endereço de e-mail do cliente para associar ao Paddle
 */
public function paddleEmail(): string|null
{
    return $this->email;
}
```

Esses padrões serão usados para cada ação no Cashier que gera uma [sessão de checkout](#checkout-sessions).

<a name="retrieving-customers"></a>
### Recuperando Clientes

Você pode recuperar um cliente pelo seu ID de Cliente do Paddle usando o método `Cashier::findBillable`. Esse método retornará uma instância do modelo billable:

```php
use Laravel\Paddle\Cashier;

$user = Cashier::findBillable($customerId);
```

<a name="creating-customers"></a>
### Criando Clientes

Ocasionalmente, você pode querer criar um cliente do Paddle sem iniciar uma assinatura. Você pode fazer isso usando o método `createAsCustomer`:

```php
$customer = $user->createAsCustomer();
```

Uma instância de `Laravel\Paddle\Customer` é retornada. Depois que o cliente for criado no Paddle, você poderá iniciar uma assinatura em uma data posterior. Você pode fornecer um array opcional `$options` para passar quaisquer [parâmetros adicionais de criação de cliente suportados pela API do Paddle](https://developer.paddle.com/api-reference/customers/create-customer):

```php
$customer = $user->createAsCustomer($options);
```

<a name="subscriptions"></a>
## Assinaturas

<a name="creating-subscriptions"></a>
### Criando Assinaturas

Para criar uma assinatura, primeiro recupere uma instância do seu modelo billable do seu banco de dados, que normalmente será uma instância de `App\Models\User`. Depois de recuperar a instância do modelo, você pode usar o método `subscribe` para criar a sessão de checkout do modelo:

```php
use Illuminate\Http\Request;

Route::get('/user/subscribe', function (Request $request) {
    $checkout = $request->user()->subscribe($premium = 'pri_123', 'default')
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

O primeiro argumento fornecido ao método `subscribe` é o preço específico que o usuário está assinando. Esse valor deve corresponder ao identificador do preço no Paddle. O método `returnTo` aceita uma URL para onde seu usuário será redirecionado depois que concluir o checkout com sucesso. O segundo argumento passado ao método `subscribe` deve ser o "tipo" interno da assinatura. Se sua aplicação oferecer apenas uma única assinatura, você pode chamá-la de `default` ou `primary`. Esse tipo de assinatura é apenas para uso interno da aplicação e não deve ser exibido aos usuários. Além disso, ele não deve conter espaços e nunca deve ser alterado depois que a assinatura for criada.

Você também pode fornecer um array de metadados personalizados sobre a assinatura usando o método `customData`:

```php
$checkout = $request->user()->subscribe($premium = 'pri_123', 'default')
    ->customData(['key' => 'value'])
    ->returnTo(route('home'));
```

Depois que uma sessão de checkout de assinatura for criada, a sessão de checkout pode ser fornecida ao [componente Blade](#overlay-checkout) `paddle-button` incluído no Cashier Paddle:

```blade
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Subscribe
</x-paddle-button>
```

Depois que o usuário terminar o checkout, um webhook `subscription_created` será despachado pelo Paddle. O Cashier receberá esse webhook e configurará a assinatura para seu cliente. Para garantir que todos os webhooks sejam recebidos e tratados corretamente pela sua aplicação, certifique-se de ter [configurado corretamente o tratamento de webhooks](#handling-paddle-webhooks).

<a name="checking-subscription-status"></a>
### Verificando o Status da Assinatura

Depois que um usuário assinar sua aplicação, você pode verificar o status da assinatura dele usando uma variedade de métodos convenientes. Primeiro, o método `subscribed` retorna `true` se o usuário tiver uma assinatura válida, mesmo se a assinatura estiver atualmente dentro do seu período de teste:

```php
if ($user->subscribed()) {
    // ...
}
```

Se sua aplicação oferecer várias assinaturas, poderá especificar a assinatura ao invocar o método `subscribed`:

```php
if ($user->subscribed('default')) {
    // ...
}
```

O método `subscribed` também é um ótimo candidato para um [middleware de rota](/docs/{{version}}/middleware), permitindo filtrar o acesso a rotas e controladores com base no status da assinatura do usuário:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserIsSubscribed
{
    /**
     * Manipular uma requisição recebida
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->user() && ! $request->user()->subscribed()) {
            // Este usuário não é um cliente pagante
            return redirect('/billing');
        }

        return $next($request);
    }
}
```

Se você quiser determinar se um usuário ainda está dentro do seu período de teste, pode usar o método `onTrial`. Esse método pode ser útil para determinar se você deve exibir um aviso ao usuário de que ele ainda está no período de teste:

```php
if ($user->subscription()->onTrial()) {
    // ...
}
```

O método `subscribedToPrice` pode ser usado para determinar se o usuário é assinante de um plano com base em um determinado ID de preço do Paddle. Neste exemplo, determinaremos se a assinatura `default` do usuário inclui o preço mensal:

```php
if ($user->subscribedToPrice($monthly = 'pri_123', 'default')) {
    // ...
}
```

O método `recurring` pode ser usado para determinar se o usuário tem uma assinatura ativa e não está mais no período de teste nem em um período de cortesia:

```php
if ($user->subscription()->recurring()) {
    // ...
}
```

<a name="canceled-subscription-status"></a>
#### Status de Assinatura Cancelada

Para determinar se o usuário já foi um assinante ativo, mas cancelou a assinatura, você pode usar o método `canceled`:

```php
if ($user->subscription()->canceled()) {
    // ...
}
```

Você também pode determinar se um usuário cancelou a assinatura, mas ainda está em seu "período de cortesia" até a assinatura expirar completamente. Por exemplo, se um usuário cancelar uma assinatura em 5 de março que estava originalmente agendada para expirar em 10 de março, o usuário estará em seu "período de cortesia" até 10 de março. Além disso, o método `subscribed` continuará retornando `true` durante esse período:

```php
if ($user->subscription()->onGracePeriod()) {
    // ...
}
```

<a name="past-due-status"></a>
#### Status de Atraso no Pagamento

Se um pagamento de uma assinatura falhar, ela será marcada como `past_due`. Quando sua assinatura estiver nesse estado, ela não estará ativa até que o cliente atualize suas informações de pagamento. Você pode determinar se uma assinatura está com pagamento atrasado usando o método `pastDue` na instância da assinatura:

```php
if ($user->subscription()->pastDue()) {
    // ...
}
```

Quando uma assinatura estiver com pagamento atrasado, você deve instruir o usuário a [atualizar suas informações de pagamento](#updating-payment-information).

Se você quiser que as assinaturas ainda sejam consideradas válidas quando estiverem `past_due`, poderá usar o método `keepPastDueSubscriptionsActive` fornecido pelo Cashier. Normalmente, esse método deve ser chamado no método `register` do seu `AppServiceProvider`:

```php
use Laravel\Paddle\Cashier;

/**
 * Registrar quaisquer serviços da aplicação
 */
public function register(): void
{
    Cashier::keepPastDueSubscriptionsActive();
}
```

> [!WARNING]
> Quando uma assinatura está em estado `past_due`, ela não pode ser alterada até que as informações de pagamento sejam atualizadas. Portanto, os métodos `swap` e `updateQuantity` lançarão uma exceção quando a assinatura estiver em estado `past_due`.

<a name="subscription-scopes"></a>
#### Escopos de Assinatura

A maioria dos estados de assinatura também está disponível como escopos de consulta (query scopes) para que você possa consultar facilmente seu banco de dados por assinaturas que estejam em um determinado estado:

```php
// Obtenha todas as assinaturas válidas
$subscriptions = Subscription::query()->valid()->get();

// Get all of the canceled subscriptions for a user...
$subscriptions = $user->subscriptions()->canceled()->get();
```

Uma lista completa dos escopos disponíveis está abaixo:

```php
Subscription::query()->valid();
Subscription::query()->onTrial();
Subscription::query()->expiredTrial();
Subscription::query()->notOnTrial();
Subscription::query()->active();
Subscription::query()->recurring();
Subscription::query()->pastDue();
Subscription::query()->paused();
Subscription::query()->notPaused();
Subscription::query()->onPausedGracePeriod();
Subscription::query()->notOnPausedGracePeriod();
Subscription::query()->canceled();
Subscription::query()->notCanceled();
Subscription::query()->onGracePeriod();
Subscription::query()->notOnGracePeriod();
```

<a name="subscription-single-charges"></a>
### Cobranças Únicas de Assinatura

As cobranças únicas de assinatura permitem cobrar assinantes com uma cobrança única além de suas assinaturas. Você deve fornecer um ou vários IDs de preço ao invocar o método `charge`:

```php
// Charge a single price...
$response = $user->subscription()->charge('pri_123');

// Charge multiple prices at once...
$response = $user->subscription()->charge(['pri_123', 'pri_456']);
```

O método `charge` não cobrará o cliente de fato até o próximo intervalo de cobrança da assinatura dele. Se você quiser cobrar o cliente imediatamente, poderá usar o método `chargeAndInvoice` em seu lugar:

```php
$response = $user->subscription()->chargeAndInvoice('pri_123');
```

<a name="updating-payment-information"></a>
### Atualizando as Informações de Pagamento

O Paddle sempre salva um método de pagamento por assinatura. Se quiser atualizar o método de pagamento padrão de uma assinatura, você deve redirecionar seu cliente para a página hospedada de atualização do método de pagamento do Paddle usando o método `redirectToUpdatePaymentMethod` no modelo de assinatura:

```php
use Illuminate\Http\Request;

Route::get('/update-payment-method', function (Request $request) {
    $user = $request->user();

    return $user->subscription()->redirectToUpdatePaymentMethod();
});
```

Quando um usuário tiver terminado de atualizar suas informações, um webhook `subscription_updated` será despachado pelo Paddle e os detalhes da assinatura serão atualizados no banco de dados da sua aplicação.

<a name="changing-plans"></a>
### Alterando Planos

Depois que um usuário assinar sua aplicação, ele pode ocasionalmente querer mudar para um novo plano de assinatura. Para atualizar o plano de assinatura de um usuário, você deve passar o identificador do preço do Paddle ao método `swap` da assinatura:

```php
use App\Models\User;

$user = User::find(1);

$user->subscription()->swap($premium = 'pri_456');
```

Se quiser trocar de planos e faturar o usuário imediatamente em vez de esperar pelo próximo ciclo de cobrança, poderá usar o método `swapAndInvoice`:

```php
$user = User::find(1);

$user->subscription()->swapAndInvoice($premium = 'pri_456');
```

<a name="prorations"></a>
#### Rateios Proporcionais

Por padrão, o Paddle aplica rateio proporcional às cobranças ao trocar entre planos. O método `noProrate` pode ser usado para atualizar as assinaturas sem aplicar rateio proporcional às cobranças:

```php
$user->subscription('default')->noProrate()->swap($premium = 'pri_456');
```

Se quiser desativar o rateio proporcional e faturar os clientes imediatamente, poderá usar o método `swapAndInvoice` em combinação com `noProrate`:

```php
$user->subscription('default')->noProrate()->swapAndInvoice($premium = 'pri_456');
```

Ou, para não cobrar seu cliente por uma mudança de assinatura, você pode utilizar o método `doNotBill`:

```php
$user->subscription('default')->doNotBill()->swap($premium = 'pri_456');
```

Para mais informações sobre as políticas de rateio proporcional do Paddle, consulte a [documentação de rateio proporcional](https://developer.paddle.com/concepts/subscriptions/proration) do Paddle.

<a name="subscription-quantity"></a>
### Quantidade da Assinatura

Às vezes, as assinaturas são afetadas pela "quantidade". Por exemplo, uma aplicação de gerenciamento de projetos pode cobrar US$ 10 por mês por projeto. Para incrementar ou decrementar facilmente a quantidade da sua assinatura, use os métodos `incrementQuantity` e `decrementQuantity`:

```php
$user = User::find(1);

$user->subscription()->incrementQuantity();

// Adicionar cinco à quantidade atual da assinatura
$user->subscription()->incrementQuantity(5);

$user->subscription()->decrementQuantity();

// Subtract five from the subscription's current quantity...
$user->subscription()->decrementQuantity(5);
```

Alternativamente, você pode definir uma quantidade específica usando o método `updateQuantity`:

```php
$user->subscription()->updateQuantity(10);
```

O método `noProrate` pode ser usado para atualizar a quantidade da assinatura sem aplicar rateio proporcional às cobranças:

```php
$user->subscription()->noProrate()->updateQuantity(10);
```

<a name="quantities-for-subscription-with-multiple-products"></a>
#### Quantidades para Assinaturas com Vários Produtos

Se sua assinatura for uma [assinatura com vários produtos](#subscriptions-with-multiple-products), você deve passar o ID do preço cuja quantidade deseja incrementar ou decrementar como segundo argumento aos métodos de incremento / decremento:

```php
$user->subscription()->incrementQuantity(1, 'price_chat');
```

<a name="subscriptions-with-multiple-products"></a>
### Assinaturas com Vários Produtos

[Assinaturas com vários produtos](https://developer.paddle.com/build/subscriptions/add-remove-products-prices-addons) permitem atribuir vários produtos de cobrança a uma única assinatura. Por exemplo, imagine que você está construindo uma aplicação de "helpdesk" de atendimento ao cliente que tem um preço base de assinatura de US$ 10 por mês, mas oferece um produto adicional de chat ao vivo por mais US$ 15 por mês.

Ao criar sessões de checkout de assinatura, você pode especificar vários produtos para uma determinada assinatura passando um array de preços como primeiro argumento ao método `subscribe`:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $checkout = $request->user()->subscribe([
        'price_monthly',
        'price_chat',
    ]);

    return view('billing', ['checkout' => $checkout]);
});
```

No exemplo acima, o cliente terá dois preços anexados à sua assinatura `default`. Ambos os preços serão cobrados em seus respectivos intervalos de cobrança. Se necessário, você pode passar um array associativo de pares de chave / valor para indicar uma quantidade específica para cada preço:

```php
$user = User::find(1);

$checkout = $user->subscribe(['price_monthly', 'price_chat' => 5]);
```

Se quiser adicionar outro preço a uma assinatura existente, você deve usar o método `swap` da assinatura. Ao invocar o método `swap`, você também deve incluir os preços e quantidades atuais da assinatura:

```php
$user = User::find(1);

$user->subscription()->swap(['price_chat', 'price_original' => 2]);
```

O exemplo acima adicionará o novo preço, mas o cliente não será cobrado por ele até o próximo ciclo de cobrança. Se quiser cobrar o cliente imediatamente, poderá usar o método `swapAndInvoice`:

```php
$user->subscription()->swapAndInvoice(['price_chat', 'price_original' => 2]);
```

Você pode remover preços de assinaturas usando o método `swap` e omitindo o preço que deseja remover:

```php
$user->subscription()->swap(['price_original' => 2]);
```

> [!WARNING]
> Você não pode remover o último preço de uma assinatura. Em vez disso, você deve simplesmente cancelar a assinatura.

<a name="multiple-subscriptions"></a>
### Várias Assinaturas

O Paddle permite que seus clientes tenham várias assinaturas simultaneamente. Por exemplo, você pode administrar uma academia que oferece uma assinatura de natação e uma assinatura de musculação, e cada assinatura pode ter preços diferentes. É claro que os clientes devem poder assinar qualquer um dos planos ou ambos.

Quando sua aplicação cria assinaturas, você pode fornecer o tipo da assinatura ao método `subscribe` como segundo argumento. O tipo pode ser qualquer string que represente o tipo de assinatura que o usuário está iniciando:

```php
use Illuminate\Http\Request;

Route::post('/swimming/subscribe', function (Request $request) {
    $checkout = $request->user()->subscribe($swimmingMonthly = 'pri_123', 'swimming');

    return view('billing', ['checkout' => $checkout]);
});
```

Neste exemplo, iniciamos uma assinatura mensal de natação para o cliente. No entanto, ele pode querer trocar para uma assinatura anual em um momento posterior. Ao ajustar a assinatura do cliente, podemos simplesmente trocar o preço na assinatura `swimming`:

```php
$user->subscription('swimming')->swap($swimmingYearly = 'pri_456');
```

É claro que você também pode cancelar a assinatura completamente:

```php
$user->subscription('swimming')->cancel();
```

<a name="pausing-subscriptions"></a>
### Pausando Assinaturas

Para pausar uma assinatura, chame o método `pause` na assinatura do usuário:

```php
$user->subscription()->pause();
```

Quando uma assinatura é pausada, o Cashier definirá automaticamente a coluna `paused_at` no seu banco de dados. Essa coluna é usada para determinar quando o método `paused` deve começar a retornar `true`. Por exemplo, se um cliente pausar uma assinatura em 1º de março, mas a assinatura não estivesse agendada para renovar até 5 de março, o método `paused` continuará retornando `false` até 5 de março. Isso ocorre porque geralmente um usuário pode continuar usando uma aplicação até o final do seu ciclo de cobrança.

Por padrão, a pausa acontece no próximo intervalo de cobrança para que o cliente possa usar o restante do período que pagou. Se quiser pausar uma assinatura imediatamente, poderá usar o método `pauseNow`:

```php
$user->subscription()->pauseNow();
```

Usando o método `pauseUntil`, você pode pausar a assinatura até um momento específico no tempo:

```php
$user->subscription()->pauseUntil(now()->plus(months: 1));
```

Ou você pode usar o método `pauseNowUntil` para pausar imediatamente a assinatura até um determinado momento no tempo:

```php
$user->subscription()->pauseNowUntil(now()->plus(months: 1));
```

Você pode determinar se um usuário pausou a assinatura, mas ainda está em seu "período de cortesia", usando o método `onPausedGracePeriod`:

```php
if ($user->subscription()->onPausedGracePeriod()) {
    // ...
}
```

Para retomar uma assinatura pausada, você pode invocar o método `resume` na assinatura:

```php
$user->subscription()->resume();
```

> [!WARNING]
> Uma assinatura não pode ser modificada enquanto estiver pausada. Se quiser trocar para um plano diferente ou atualizar quantidades, deve retomar a assinatura primeiro.

<a name="canceling-subscriptions"></a>
### Cancelando Assinaturas

Para cancelar uma assinatura, chame o método `cancel` na assinatura do usuário:

```php
$user->subscription()->cancel();
```

Quando uma assinatura é cancelada, o Cashier definirá automaticamente a coluna `ends_at` no seu banco de dados. Essa coluna é usada para determinar quando o método `subscribed` deve começar a retornar `false`. Por exemplo, se um cliente cancelar uma assinatura em 1º de março, mas a assinatura não estivesse agendada para terminar até 5 de março, o método `subscribed` continuará retornando `true` até 5 de março. Isso ocorre porque geralmente um usuário pode continuar usando uma aplicação até o final do seu ciclo de cobrança.

Você pode determinar se um usuário cancelou a assinatura, mas ainda está em seu "período de cortesia", usando o método `onGracePeriod`:

```php
if ($user->subscription()->onGracePeriod()) {
    // ...
}
```

Se quiser cancelar uma assinatura imediatamente, poderá chamar o método `cancelNow` na assinatura:

```php
$user->subscription()->cancelNow();
```

Para impedir que uma assinatura em seu período de cortesia seja cancelada, você pode invocar o método `stopCancelation`:

```php
$user->subscription()->stopCancelation();
```

> [!WARNING]
> As assinaturas do Paddle não podem ser retomadas após o cancelamento. Se seu cliente quiser retomar a assinatura dele, ele terá que criar uma nova assinatura.

<a name="subscription-trials"></a>
## Períodos de Teste de Assinatura

<a name="with-payment-method-up-front"></a>
### Com Método de Pagamento Informado Antecipadamente

Se quiser oferecer períodos de teste aos seus clientes e ainda coletar as informações do método de pagamento antecipadamente, você deve definir um período de teste no painel do Paddle para o preço que seu cliente está assinando. Então, inicie a sessão de checkout como de costume:

```php
use Illuminate\Http\Request;

Route::get('/user/subscribe', function (Request $request) {
    $checkout = $request->user()
        ->subscribe('pri_monthly')
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

Quando sua aplicação receber o evento `subscription_created`, o Cashier definirá a data de término do período de teste no registro da assinatura dentro do banco de dados da sua aplicação e instruirá o Paddle a não começar a cobrar o cliente até depois dessa data.

> [!WARNING]
> Se a assinatura do cliente não for cancelada antes da data de término do período de teste, ele será cobrado assim que o período de teste expirar; portanto, você deve notificar seus usuários sobre a data de término do período de teste deles.

Você pode determinar se o usuário está dentro do seu período de teste usando o método `onTrial` da instância do usuário:

```php
if ($user->onTrial()) {
    // ...
}
```

Para determinar se um período de teste existente expirou, você pode usar os métodos `hasExpiredTrial`:

```php
if ($user->hasExpiredTrial()) {
    // ...
}
```

Para determinar se um usuário está em período de teste para um tipo específico de assinatura, você pode fornecer o tipo aos métodos `onTrial` ou `hasExpiredTrial`:

```php
if ($user->onTrial('default')) {
    // ...
}

if ($user->hasExpiredTrial('default')) {
    // ...
}
```

<a name="without-payment-method-up-front"></a>
### Sem Método de Pagamento Informado Antecipadamente

Se quiser oferecer períodos de teste sem coletar as informações do método de pagamento do usuário antecipadamente, poderá definir a coluna `trial_ends_at` no registro de cliente anexado ao seu usuário para a data de término do teste desejada. Isso normalmente é feito durante o registro do usuário:

```php
use App\Models\User;

$user = User::create([
    // ...
]);

$user->createAsCustomer([
    'trial_ends_at' => now()->plus(days: 10)
]);
```

O Cashier refere-se a esse tipo de período de teste como um "período de teste genérico" (generic trial), já que ele não está anexado a nenhuma assinatura existente. O método `onTrial` na instância do `User` retornará `true` se a data atual não tiver passado do valor de `trial_ends_at`:

```php
if ($user->onTrial()) {
    // User is within their trial period...
}
```

Quando estiver pronto para criar uma assinatura real para o usuário, você pode usar o método `subscribe` como de costume:

```php
use Illuminate\Http\Request;

Route::get('/user/subscribe', function (Request $request) {
    $checkout = $request->user()
        ->subscribe('pri_monthly')
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

Para recuperar a data de término do período de teste do usuário, você pode usar o método `trialEndsAt`. Esse método retornará uma instância de data do Carbon se um usuário estiver em período de teste ou `null` se não estiver. Você também pode passar um parâmetro opcional de tipo de assinatura se quiser obter a data de término do período de teste para uma assinatura específica diferente da padrão:

```php
if ($user->onTrial('default')) {
    $trialEndsAt = $user->trialEndsAt();
}
```

Você pode usar o método `onGenericTrial` se quiser saber especificamente que o usuário está dentro do seu período de teste "genérico" e ainda não criou uma assinatura real:

```php
if ($user->onGenericTrial()) {
    // User is within their "generic" trial period...
}
```

<a name="extend-or-activate-a-trial"></a>
### Estendendo ou Ativando um Período de Teste

Você pode estender um período de teste existente em uma assinatura invocando o método `extendTrial` e especificando o momento em que o teste deve terminar:

```php
$user->subscription()->extendTrial(now()->plus(days: 5));
```

Ou você pode ativar imediatamente uma assinatura encerrando seu período de teste chamando o método `activate` na assinatura:

```php
$user->subscription()->activate();
```

<a name="handling-paddle-webhooks"></a>
## Lidando com Webhooks do Paddle

O Paddle pode notificar sua aplicação sobre uma variedade de eventos por meio de webhooks. Por padrão, uma rota que aponta para o controlador de webhook do Cashier é registrada pelo service provider do Cashier. Esse controlador tratará todas as requisições de webhook recebidas.

Por padrão, esse controlador tratará automaticamente do cancelamento de assinaturas que tiverem muitas cobranças falhas, de atualizações de assinatura e de alterações no método de pagamento; no entanto, como descobriremos em breve, você pode estender esse controlador para tratar qualquer evento de webhook do Paddle que desejar.

Para garantir que sua aplicação possa tratar webhooks do Paddle, certifique-se de [configurar a URL do webhook no painel de controle do Paddle](https://vendors.paddle.com/notifications-v2). Por padrão, o controlador de webhook do Cashier responde ao caminho de URL `/paddle/webhook`. A lista completa de todos os webhooks que você deve habilitar no painel de controle do Paddle é:

- Cliente Atualizado
- Transação Concluída
- Transação Atualizada
- Assinatura Criada
- Assinatura Atualizada
- Assinatura Pausada
- Assinatura Cancelada

> [!WARNING]
> Certifique-se de proteger as requisições recebidas com o middleware de [verificação de assinatura de webhook](/docs/{{version}}/cashier-paddle#verifying-webhook-signatures) incluído no Cashier.

<a name="webhooks-csrf-protection"></a>
#### Webhooks e Proteção CSRF

Como os webhooks do Paddle precisam contornar a [proteção CSRF](/docs/{{version}}/csrf) do Laravel, você deve garantir que o Laravel não tente verificar o token CSRF para webhooks recebidos do Paddle. Para isso, exclua `paddle/*` da proteção CSRF no arquivo `bootstrap/app.php` da sua aplicação:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'paddle/*',
    ]);
})
```

<a name="webhooks-local-development"></a>
#### Webhooks e Desenvolvimento Local

Para que o Paddle possa enviar webhooks para sua aplicação durante o desenvolvimento local, você precisará expor sua aplicação por meio de um serviço de compartilhamento de site como [Ngrok](https://ngrok.com/) ou [Expose](https://expose.dev/docs/introduction). Se você estiver desenvolvendo sua aplicação localmente usando o [Laravel Sail](/docs/{{version}}/sail), poderá usar o [comando de compartilhamento de site](/docs/{{version}}/sail#sharing-your-site) do Sail.

<a name="defining-webhook-event-handlers"></a>
### Definindo Manipuladores de Eventos de Webhook

O Cashier trata automaticamente o cancelamento de assinaturas em cobranças falhas e outros webhooks comuns do Paddle. No entanto, se você tiver eventos de webhook adicionais que gostaria de tratar, poderá fazê-lo ouvindo os seguintes eventos despachados pelo Cashier:

- `Laravel\Paddle\Events\WebhookReceived`
- `Laravel\Paddle\Events\WebhookHandled`

Ambos os eventos contêm o payload completo do webhook do Paddle. Por exemplo, se quiser tratar o webhook `transaction.billed`, você pode registrar um [listener](/docs/{{version}}/events#defining-listeners) que tratará o evento:

```php
<?php

namespace App\Listeners;

use Laravel\Paddle\Events\WebhookReceived;

class PaddleEventListener
{
    /**
     * Handle received Paddle webhooks.
     */
    public function handle(WebhookReceived $event): void
    {
        if ($event->payload['event_type'] === 'transaction.billed') {
            // Handle the incoming event...
        }
    }
}
```

O Cashier também emite eventos dedicados ao tipo do webhook recebido. Além do payload completo do Paddle, eles também contêm os modelos relevantes usados para processar o webhook, como o modelo billable, a assinatura ou o recibo:

<div class="content-list" markdown="1">

- `Laravel\Paddle\Events\CustomerUpdated`
- `Laravel\Paddle\Events\TransactionCompleted`
- `Laravel\Paddle\Events\TransactionUpdated`
- `Laravel\Paddle\Events\SubscriptionCreated`
- `Laravel\Paddle\Events\SubscriptionUpdated`
- `Laravel\Paddle\Events\SubscriptionPaused`
- `Laravel\Paddle\Events\SubscriptionCanceled`

</div>

Você também pode substituir a rota de webhook padrão e integrada definindo a variável de ambiente `CASHIER_WEBHOOK` no arquivo `.env` da sua aplicação. Esse valor deve ser a URL completa para sua rota de webhook e precisa corresponder à URL definida no seu painel de controle do Paddle:

```ini
CASHIER_WEBHOOK=https://example.com/my-paddle-webhook-url
```

<a name="verifying-webhook-signatures"></a>
### Verificando Assinaturas de Webhook

Para proteger seus webhooks, você pode usar [as assinaturas de webhook do Paddle](https://developer.paddle.com/webhooks/signature-verification). Para maior conveniência, o Cashier inclui automaticamente um middleware que valida se a requisição de webhook recebida do Paddle é válida.

Para habilitar a verificação de webhook, certifique-se de que a variável de ambiente `PADDLE_WEBHOOK_SECRET` esteja definida no arquivo `.env` da sua aplicação. O segredo do webhook pode ser recuperado no painel da sua conta do Paddle.

<a name="single-charges"></a>
## Cobranças Únicas

<a name="charging-for-products"></a>
### Cobrando Produtos

Se quiser iniciar a compra de um produto para um cliente, você pode usar o método `checkout` em uma instância de modelo billable para gerar uma sessão de checkout para a compra. O método `checkout` aceita um ou vários IDs de preço. Se necessário, um array associativo pode ser usado para fornecer a quantidade do produto que está sendo adquirido:

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $request->user()->checkout(['pri_tshirt', 'pri_socks' => 5]);

    return view('buy', ['checkout' => $checkout]);
});
```

Depois de gerar a sessão de checkout, você pode usar o [componente Blade](#overlay-checkout) `paddle-button` fornecido pelo Cashier para permitir que o usuário veja o widget de checkout do Paddle e conclua a compra:

```blade
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Buy
</x-paddle-button>
```

Uma sessão de checkout tem um método `customData`, permitindo passar quaisquer dados personalizados que você desejar para a criação da transação subjacente. Consulte [a documentação do Paddle](https://developer.paddle.com/build/transactions/custom-data) para saber mais sobre as opções disponíveis ao passar dados personalizados:

```php
$checkout = $user->checkout('pri_tshirt')
    ->customData([
        'custom_option' => $value,
    ]);
```

<a name="refunding-transactions"></a>
### Reembolsando Transações

Reembolsar transações devolverá o valor reembolsado ao método de pagamento do seu cliente usado no momento da compra. Se você precisar reembolsar uma compra do Paddle, poderá usar o método `refund` em um modelo `Cashier\Paddle\Transaction`. Esse método aceita um motivo como primeiro argumento e um ou vários IDs de preço para reembolsar, com valores opcionais como um array associativo. Você pode recuperar as transações de um determinado modelo billable usando o método `transactions`.

Por exemplo, imagine que queremos reembolsar uma transação específica para os preços `pri_123` e `pri_456`. Queremos reembolsar totalmente `pri_123`, mas reembolsar apenas dois dólares de `pri_456`:

```php
use App\Models\User;

$user = User::find(1);

$transaction = $user->transactions()->first();

$response = $transaction->refund('Accidental charge', [
    'pri_123', // Fully refund this price...
    'pri_456' => 200, // Only partially refund this price...
]);
```

O exemplo acima reembolsa itens de linha específicos em uma transação. Se você quiser reembolsar a transação inteira, basta fornecer um motivo:

```php
$response = $transaction->refund('Accidental charge');
```

Para mais informações sobre reembolsos, consulte [a documentação de reembolso do Paddle](https://developer.paddle.com/build/transactions/create-transaction-adjustments).

> [!WARNING]
> Os reembolsos devem sempre ser aprovados pelo Paddle antes do processamento completo.

<a name="crediting-transactions"></a>
### Creditando Transações

Assim como o reembolso, você também pode creditar transações. Creditar transações adicionará os fundos ao saldo do cliente para que possam ser usados em compras futuras. Creditar transações só pode ser feito para transações cobradas manualmente e não para transações cobradas automaticamente (como assinaturas), já que o Paddle trata os créditos de assinatura automaticamente:

```php
$transaction = $user->transactions()->first();

// Credit a specific line item fully...
$response = $transaction->credit('Compensation', 'pri_123');
```

Para mais informações, [consulte a documentação do Paddle sobre crédito](https://developer.paddle.com/build/transactions/create-transaction-adjustments).

> [!WARNING]
> Créditos só podem ser aplicados a transações cobradas manualmente. Transações cobradas automaticamente são creditadas pelo próprio Paddle.

<a name="transactions"></a>
## Transações

Você pode recuperar facilmente um array das transações de um modelo billable por meio da propriedade `transactions`:

```php
use App\Models\User;

$user = User::find(1);

$transactions = $user->transactions;
```

Transações representam pagamentos pelos seus produtos e compras e vêm acompanhadas de faturas. Apenas transações concluídas são armazenadas no banco de dados da sua aplicação.

Ao listar as transações de um cliente, você pode usar os métodos da instância da transação para exibir as informações de pagamento relevantes. Por exemplo, você pode querer listar cada transação em uma tabela, permitindo que o usuário baixe facilmente qualquer uma das faturas:

```html
<table>
    @foreach ($transactions as $transaction)
        <tr>
            <td>{{ $transaction->billed_at->toFormattedDateString() }}</td>
            <td>{{ $transaction->total() }}</td>
            <td>{{ $transaction->tax() }}</td>
            <td><a href="{{ route('download-invoice', $transaction->id) }}" target="_blank">Download</a></td>
        </tr>
    @endforeach
</table>
```

A rota `download-invoice` pode ser parecida com a seguinte:

```php
use Illuminate\Http\Request;
use Laravel\Paddle\Transaction;

Route::get('/download-invoice/{transaction}', function (Request $request, Transaction $transaction) {
    return $transaction->redirectToInvoicePdf();
})->name('download-invoice');
```

<a name="past-and-upcoming-payments"></a>
### Pagamentos Passados e Futuros

Você pode usar os métodos `lastPayment` e `nextPayment` para recuperar e exibir os pagamentos passados ou futuros de um cliente em assinaturas recorrentes:

```php
use App\Models\User;

$user = User::find(1);

$subscription = $user->subscription();

$lastPayment = $subscription->lastPayment();
$nextPayment = $subscription->nextPayment();
```

Ambos esses métodos retornarão uma instância de `Laravel\Paddle\Payment`; no entanto, `lastPayment` retornará `null` quando as transações ainda não tiverem sido sincronizadas por webhooks, enquanto `nextPayment` retornará `null` quando o ciclo de cobrança tiver terminado (como quando uma assinatura foi cancelada):

```blade
Next payment: {{ $nextPayment->amount() }} due on {{ $nextPayment->date()->format('d/m/Y') }}
```

<a name="testing"></a>
## Testes

Ao testar, você deve testar manualmente seu fluxo de cobrança para garantir que sua integração funcione como esperado.

Para testes automatizados, incluindo aqueles executados em um ambiente de CI, você pode usar [o Cliente HTTP do Laravel](/docs/{{version}}/http-client#testing) para simular chamadas HTTP feitas ao Paddle. Embora isso não teste as respostas reais do Paddle, fornece uma maneira de testar sua aplicação sem chamar realmente a API do Paddle.
