# Laravel Cashier (Stripe)

- [Introdução](#introduction)
- [Atualizando o Cashier](#upgrading-cashier)
- [Instalação](#installation)
- [Configuração](#configuration)
    - [Modelo Faturável](#billable-model)
    - [Chaves de API](#api-keys)
    - [Configuração de Moeda](#currency-configuration)
    - [Configuração de Impostos](#tax-configuration)
    - [Logging](#logging)
    - [Uso de Models Personalizados](#using-custom-models)
- [Primeiros Passos](#quickstart)
    - [Vendendo Produtos](#quickstart-selling-products)
    - [Vendendo Assinaturas](#quickstart-selling-subscriptions)
- [Clientes](#customers)
    - [Obtendo Clientes](#retrieving-customers)
    - [Criando Clientes](#creating-customers)
    - [Atualizando Clientes](#updating-customers)
    - [Saldos](#balances)
    - [IDs Fiscais](#tax-ids)
    - [Sincronizando Dados do Cliente com o Stripe](#syncing-customer-data-with-stripe)
    - [Portal de Faturamento](#billing-portal)
- [Métodos de Pagamento](#payment-methods)
    - [Armazenando Métodos de Pagamento](#storing-payment-methods)
    - [Obtendo Métodos de Pagamento](#retrieving-payment-methods)
    - [Presença de Método de Pagamento](#payment-method-presence)
    - [Atualizando o Método de Pagamento Padrão](#updating-the-default-payment-method)
    - [Adicionando Métodos de Pagamento](#adding-payment-methods)
    - [Excluindo Métodos de Pagamento](#deleting-payment-methods)
- [Assinaturas](#subscriptions)
    - [Criando Assinaturas](#creating-subscriptions)
    - [Verificando o Status da Assinatura](#checking-subscription-status)
    - [Alterando Preços](#changing-prices)
    - [Quantidade da Assinatura](#subscription-quantity)
    - [Assinaturas com Vários Produtos](#subscriptions-with-multiple-products)
    - [Várias Assinaturas](#multiple-subscriptions)
    - [Faturamento Baseado no Uso](#usage-based-billing)
    - [Impostos da Assinatura](#subscription-taxes)
    - [Data de Referência da Assinatura](#subscription-anchor-date)
    - [Cancelando Assinaturas](#cancelling-subscriptions)
    - [Retomando Assinaturas](#resuming-subscriptions)
- [Períodos de Teste da Assinatura](#subscription-trials)
    - [Com Método de Pagamento desde o Início](#with-payment-method-up-front)
    - [Sem Método de Pagamento desde o Início](#without-payment-method-up-front)
    - [Estendendo Períodos de Teste](#extending-trials)
- [Lidando com Webhooks do Stripe](#handling-stripe-webhooks)
    - [Definindo Manipuladores de Eventos de Webhook](#defining-webhook-event-handlers)
    - [Verificando Assinaturas de Webhook](#verifying-webhook-signatures)
- [Cobranças Únicas](#single-charges)
    - [Cobrança Simples](#simple-charge)
    - [Cobrança com Fatura](#charge-with-invoice)
    - [Criando Payment Intents](#creating-payment-intents)
    - [Reembolsando Cobranças](#refunding-charges)
- [Faturas](#invoices)
    - [Obtendo Faturas](#retrieving-invoices)
    - [Faturas Futuras](#upcoming-invoices)
    - [Visualizando Faturas da Assinatura](#previewing-subscription-invoices)
    - [Gerando PDFs de Faturas](#generating-invoice-pdfs)
- [Checkout](#checkout)
    - [Checkouts de Produtos](#product-checkouts)
    - [Checkouts de Cobrança Única](#single-charge-checkouts)
    - [Checkouts de Assinatura](#subscription-checkouts)
    - [Coletando IDs Fiscais](#collecting-tax-ids)
    - [Checkouts como Convidado](#guest-checkouts)
- [Lidando com Pagamentos com Falha](#handling-failed-payments)
    - [Confirmando Pagamentos](#confirming-payments)
- [Autenticação Forte do Cliente (SCA)](#strong-customer-authentication)
    - [Pagamentos que Exigem Confirmação Adicional](#payments-requiring-additional-confirmation)
    - [Notificações de Pagamento Fora da Sessão](#off-session-payment-notifications)
- [Stripe SDK](#stripe-sdk)
- [Testes](#testing)

<a name="introduction"></a>
## Introdução

[Laravel Cashier Stripe](https://github.com/laravel/cashier-stripe) oferece uma interface expressiva e fluente para os serviços de assinatura e faturamento do [Stripe](https://stripe.com). Ele cuida de quase todo o código repetitivo de cobrança por assinatura que você gostaria de evitar escrever. Além do gerenciamento básico de assinaturas, o Cashier também lida com cupons, troca de assinatura, "quantidades" da assinatura, períodos de cortesia para cancelamento e até pode gerar PDFs de faturas.

<a name="upgrading-cashier"></a>
## Atualizando o Cashier

Ao atualizar para uma nova versão do Cashier, é importante revisar cuidadosamente [o guia de atualização](https://github.com/laravel/cashier-stripe/blob/16.x/UPGRADE.md).

> [!WARNING]
> O Cashier usa a versão da API do Stripe fixada pela versão instalada do SDK `stripe/stripe-php`. Por exemplo, o `stripe/stripe-php` 21.x usa a versão `2026-08-26.dahlia` da API do Stripe. Como uma nova versão principal do SDK do Stripe costuma ter como alvo uma nova versão da API do Stripe, recomendamos revisar [o changelog da API do Stripe](https://docs.stripe.com/changelog) antes de atualizar o `stripe/stripe-php` para uma nova versão principal.

<a name="installation"></a>
## Instalação

Primeiro, instale o pacote Cashier para Stripe usando o gerenciador de pacotes Composer:

```shell
composer require laravel/cashier
```

Após instalar o pacote, publique as migrações do Cashier usando o comando Artisan `vendor:publish`:

```shell
php artisan vendor:publish --tag="cashier-migrations"
```

Em seguida, execute as migrations do seu banco de dados:

```shell
php artisan migrate
```

As migrations do Cashier adicionarão várias colunas à sua tabela `users`. Elas também criarão uma nova tabela `subscriptions` para armazenar todas as assinaturas do seu cliente e uma tabela `subscription_items` para assinaturas com vários preços.

Se desejar, você também pode publicar o arquivo de configuração do Cashier usando o comando Artisan `vendor:publish`:

```shell
php artisan vendor:publish --tag="cashier-config"
```

Por fim, para garantir que o Cashier trate corretamente todos os eventos do Stripe, lembre-se de [configurar o tratamento de webhooks do Cashier](#handling-stripe-webhooks).

> [!WARNING]
> O Stripe recomenda que qualquer coluna usada para armazenar identificadores do Stripe seja sensível a maiúsculas e minúsculas. Portanto, garanta que a collation da coluna `stripe_id` esteja definida como `utf8_bin` ao usar o MySQL. Mais informações sobre isso podem ser encontradas na [documentação do Stripe](https://stripe.com/docs/upgrades#what-changes-does-stripe-consider-to-be-backwards-compatible).

<a name="configuration"></a>
## Configuração

<a name="billable-model"></a>
### Modelo Faturável

Antes de usar o Cashier, adicione a trait `Billable` à definição do seu modelo faturável. Normalmente, esse será o model `App\Models\User`. Essa trait fornece vários métodos para você realizar tarefas comuns de faturamento, como criar assinaturas, aplicar cupons e atualizar as informações do método de pagamento:

```php
use Laravel\Cashier\Billable;

class User extends Authenticatable
{
    use Billable;
}
```

O Cashier parte do princípio de que seu modelo faturável será a classe `App\Models\User` que acompanha o Laravel. Se desejar alterar isso, você pode especificar um model diferente por meio do método `useCustomerModel`. Esse método normalmente deve ser chamado no método `boot` da sua classe `AppServiceProvider`:

```php
use App\Models\Cashier\User;
use Laravel\Cashier\Cashier;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Cashier::useCustomerModel(User::class);
}
```

> [!WARNING]
> Se você estiver usando um model diferente do model `App\Models\User` fornecido pelo Laravel, será necessário publicar e alterar as [migrations do Cashier](#installation) fornecidas para corresponder ao nome da tabela do seu model alternativo.

<a name="api-keys"></a>
### Chaves de API

Em seguida, configure suas chaves de API do Stripe no arquivo `.env` da sua aplicação. Você pode obter suas chaves de API do Stripe no painel de controle do Stripe:

```ini
STRIPE_KEY=your-stripe-key
STRIPE_SECRET=your-stripe-secret
STRIPE_WEBHOOK_SECRET=your-stripe-webhook-secret
```

> [!WARNING]
> Garanta que a variável de ambiente `STRIPE_WEBHOOK_SECRET` esteja definida no arquivo `.env` da sua aplicação, pois essa variável é usada para assegurar que os webhooks recebidos sejam realmente do Stripe.

<a name="currency-configuration"></a>
### Configuração de Moeda

A moeda padrão do Cashier é o Dólar dos Estados Unidos (USD). Você pode alterar a moeda padrão definindo a variável de ambiente `CASHIER_CURRENCY` dentro do arquivo `.env` da sua aplicação:

```ini
CASHIER_CURRENCY=eur
```

Além de configurar a moeda do Cashier, você também pode especificar um locale a ser usado ao formatar valores monetários para exibição em faturas. Internamente, o Cashier utiliza a [classe `NumberFormatter` do PHP](https://www.php.net/manual/en/class.numberformatter.php) para definir o locale da moeda:

```ini
CASHIER_CURRENCY_LOCALE=nl_BE
```

> [!WARNING]
> Para usar locales diferentes de `en`, garanta que a extensão PHP `ext-intl` esteja instalada e configurada no seu servidor.

<a name="tax-configuration"></a>
### Configuração de Impostos

Graças ao [Stripe Tax](https://stripe.com/tax), é possível calcular impostos automaticamente para todas as faturas geradas pelo Stripe. Você pode ativar o cálculo automático de impostos invocando o método `calculateTaxes` no método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
use Laravel\Cashier\Cashier;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Cashier::calculateTaxes();
}
```

Depois de ativar o cálculo de impostos, qualquer nova assinatura e qualquer fatura avulsa gerada receberão o cálculo automático de impostos.

Para esse recurso funcionar corretamente, os dados de faturamento do seu cliente, como nome, endereço e ID fiscal, precisam estar sincronizados com o Stripe. Você pode usar os métodos de [sincronização de dados do cliente](#syncing-customer-data-with-stripe) e de [ID fiscal](#tax-ids) oferecidos pelo Cashier para isso.

<a name="logging"></a>
### Logging

O Cashier permite especificar o canal de log a ser usado ao registrar erros fatais do Stripe. Você pode especificar o canal de log definindo a variável de ambiente `CASHIER_LOGGER` dentro do arquivo `.env` da sua aplicação:

```ini
CASHIER_LOGGER=stack
```

As exceções geradas por chamadas de API ao Stripe serão registradas por meio do canal de log padrão da sua aplicação.

<a name="using-custom-models"></a>
### Uso de Models Personalizados

Você é livre para estender os models usados internamente pelo Cashier, definindo seu próprio model e estendendo o model correspondente do Cashier:

```php
use Laravel\Cashier\Subscription as CashierSubscription;

class Subscription extends CashierSubscription
{
    // ...
}
```

Depois de definir seu model, você pode instruir o Cashier a usar seu model personalizado por meio da classe `Laravel\Cashier\Cashier`. Normalmente, você deve informar o Cashier sobre seus models personalizados no método `boot` da classe `App\Providers\AppServiceProvider` da sua aplicação:

```php
use App\Models\Cashier\Subscription;
use App\Models\Cashier\SubscriptionItem;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Cashier::useSubscriptionModel(Subscription::class);
    Cashier::useSubscriptionItemModel(SubscriptionItem::class);
}
```

<a name="quickstart"></a>
## Primeiros Passos

<a name="quickstart-selling-products"></a>
### Vendendo Produtos

> [!NOTE]
> Antes de utilizar o Stripe Checkout, você deve definir Produtos com preços fixos no seu painel do Stripe. Além disso, você deve [configurar o tratamento de webhooks do Cashier](#handling-stripe-webhooks).

Oferecer faturamento de produtos e assinaturas por meio da sua aplicação pode parecer intimidador. No entanto, graças ao Cashier e ao [Stripe Checkout](https://stripe.com/payments/checkout), você pode criar integrações de pagamento modernas e robustas com facilidade.

Para cobrar clientes por produtos de cobrança única e não recorrentes, utilizaremos o Cashier para direcionar os clientes ao Stripe Checkout, onde eles fornecerão seus dados de pagamento e confirmarão a compra. Depois que o pagamento for feito via Checkout, o cliente será redirecionado para uma URL de sucesso de sua escolha dentro da sua aplicação:

```php
use Illuminate\Http\Request;

Route::get('/checkout', function (Request $request) {
    $stripePriceId = 'price_deluxe_album';

    $quantity = 1;

    return $request->user()->checkout([$stripePriceId => $quantity], [
        'success_url' => route('checkout-success'),
        'cancel_url' => route('checkout-cancel'),
    ]);
})->name('checkout');

Route::view('/checkout/success', 'checkout.success')->name('checkout-success');
Route::view('/checkout/cancel', 'checkout.cancel')->name('checkout-cancel');
```

Como você pode ver no exemplo acima, utilizaremos o método `checkout` fornecido pelo Cashier para redirecionar o cliente ao Stripe Checkout para um determinado "identificador de preço". Ao usar o Stripe, "preços" se referem aos [preços definidos para produtos específicos](https://stripe.com/docs/products-prices/how-products-and-prices-work).

Se necessário, o método `checkout` criará automaticamente um cliente no Stripe e conectará esse registro de cliente do Stripe ao usuário correspondente no banco de dados da sua aplicação. Após concluir a sessão de checkout, o cliente será redirecionado para uma página dedicada de sucesso ou cancelamento, onde você pode exibir uma mensagem informativa ao cliente.

<a name="providing-meta-data-to-stripe-checkout"></a>
#### Fornecendo Metadados ao Stripe Checkout

Ao vender produtos, é comum acompanhar pedidos concluídos e produtos adquiridos por meio de models `Cart` e `Order` definidos pela sua própria aplicação. Ao redirecionar clientes ao Stripe Checkout para concluir uma compra, talvez você precise fornecer um identificador de pedido existente para poder associar a compra concluída ao pedido correspondente quando o cliente for redirecionado de volta à sua aplicação.

Para isso, você pode fornecer um array de `metadata` ao método `checkout`. Imagine que um `Order` pendente seja criado dentro da nossa aplicação quando um usuário inicia o processo de compra. Lembre-se de que os models `Cart` e `Order` neste exemplo são apenas ilustrativos e não são fornecidos pelo Cashier. Você é livre para implementar esses conceitos de acordo com as necessidades da sua própria aplicação:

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

    return $request->user()->checkout($order->price_ids, [
        'success_url' => route('checkout-success').'?session_id={CHECKOUT_SESSION_ID}',
        'cancel_url' => route('checkout-cancel'),
        'metadata' => ['order_id' => $order->id],
    ]);
})->name('checkout');
```

Como você pode ver no exemplo acima, quando um usuário inicia o processo de compra, forneceremos todos os identificadores de preço do Stripe associados ao carrinho / pedido ao método `checkout`. É claro que sua aplicação é responsável por associar esses itens ao "carrinho de compras" ou ao pedido à medida que o cliente os adiciona. Também fornecemos o ID do pedido à sessão do Stripe Checkout por meio do array `metadata`. Por fim, adicionamos a variável de template `CHECKOUT_SESSION_ID` à rota de sucesso do Checkout. Quando o Stripe redirecionar os clientes de volta à sua aplicação, essa variável de template será preenchida automaticamente com o ID da sessão do Checkout.

Em seguida, vamos construir a rota de sucesso do Checkout. Essa é a rota para a qual os usuários serão redirecionados depois que a compra for concluída via Stripe Checkout. Dentro dessa rota, podemos obter o ID da sessão do Stripe Checkout e a instância associada do Stripe Checkout para acessar nossos metadados fornecidos e atualizar o pedido do cliente adequadamente:

```php
use App\Models\Order;
use Illuminate\Http\Request;
use Laravel\Cashier\Cashier;

Route::get('/checkout/success', function (Request $request) {
    $sessionId = $request->get('session_id');

    if ($sessionId === null) {
        return;
    }

    $session = Cashier::stripe()->checkout->sessions->retrieve($sessionId);

    if ($session->payment_status !== 'paid') {
        return;
    }

    $orderId = $session['metadata']['order_id'] ?? null;

    $order = Order::findOrFail($orderId);

    $order->update(['status' => 'completed']);

    return view('checkout-success', ['order' => $order]);
})->name('checkout-success');
```

Consulte a documentação do Stripe para mais informações sobre os [dados contidos no objeto de sessão do Checkout](https://stripe.com/docs/api/checkout/sessions/object).

<a name="quickstart-selling-subscriptions"></a>
### Vendendo Assinaturas

> [!NOTE]
> Antes de utilizar o Stripe Checkout, você deve definir Produtos com preços fixos no seu painel do Stripe. Além disso, você deve [configurar o tratamento de webhooks do Cashier](#handling-stripe-webhooks).

Oferecer faturamento de produtos e assinaturas por meio da sua aplicação pode parecer intimidador. No entanto, graças ao Cashier e ao [Stripe Checkout](https://stripe.com/payments/checkout), você pode criar integrações de pagamento modernas e robustas com facilidade.

Para aprender como vender assinaturas usando o Cashier e o Stripe Checkout, vamos considerar o cenário simples de um serviço de assinatura com um plano mensal básico (`price_basic_monthly`) e um plano anual básico (`price_basic_yearly`). Esses dois preços poderiam ser agrupados em um produto "Basic" (`pro_basic`) no nosso painel do Stripe. Além disso, nosso serviço de assinatura pode oferecer um plano Expert como `pro_expert`.

Primeiro, vamos descobrir como um cliente pode assinar nossos serviços. É claro que você pode imaginar que o cliente clicaria em um botão "assine" para o plano Basic na página de preços da nossa aplicação. Esse botão ou link deve direcionar o usuário para uma rota do Laravel que crie a sessão do Stripe Checkout para o plano escolhido:

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_basic_monthly')
        ->trialDays(5)
        ->allowPromotionCodes()
        ->checkout([
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

Como você pode ver no exemplo acima, redirecionaremos o cliente para uma sessão do Stripe Checkout que permitirá que ele assine nosso plano Basic. Após um checkout bem-sucedido ou um cancelamento, o cliente será redirecionado de volta à URL que fornecemos ao método `checkout`. Para saber quando a assinatura realmente começou (já que alguns métodos de pagamento levam alguns segundos para serem processados), também precisaremos [configurar o tratamento de webhooks do Cashier](#handling-stripe-webhooks).

Agora que os clientes podem iniciar assinaturas, precisamos restringir certas partes da nossa aplicação para que apenas usuários assinantes possam acessá-las. É claro que sempre podemos determinar o status atual da assinatura de um usuário por meio do método `subscribed` fornecido pela trait `Billable` do Cashier:

```blade
@if ($user->subscribed())
    <p>You are subscribed.</p>
@endif
```

Também podemos determinar facilmente se um usuário é assinante de um produto ou preço específico:

```blade
@if ($user->subscribedToProduct('pro_basic'))
    <p>You are subscribed to our Basic product.</p>
@endif

@if ($user->subscribedToPrice('price_basic_monthly'))
    <p>You are subscribed to our monthly Basic plan.</p>
@endif
```

<a name="quickstart-building-a-subscribed-middleware"></a>
#### Criando um Middleware de Assinantes

Para sua conveniência, você pode criar um [middleware](/docs/{{version}}/middleware) que determine se a requisição recebida é de um usuário assinante. Depois que esse middleware for definido, você poderá atribuí-lo facilmente a uma rota para impedir que usuários não assinantes acessem a rota:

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
            return redirect('/billing');
        }

        return $next($request);
    }
}
```

Depois que o middleware for definido, você poderá atribuí-lo a uma rota:

```php
use App\Http\Middleware\Subscribed;

Route::get('/dashboard', function () {
    // ...
})->middleware([Subscribed::class]);
```

<a name="quickstart-allowing-customers-to-manage-their-billing-plan"></a>
#### Permitindo que Clientes Gerenciem seu Plano de Faturamento

É claro que os clientes podem querer alterar seu plano de assinatura para outro produto ou "nível". A maneira mais fácil de permitir isso é direcionar os clientes ao [Portal de Faturamento do Cliente](https://stripe.com/docs/no-code/customer-portal) do Stripe, que fornece uma interface de usuário hospedada que permite aos clientes baixar faturas, atualizar seu método de pagamento e alterar planos de assinatura.

Primeiro, defina um link ou botão dentro da sua aplicação que direcione os usuários para uma rota do Laravel que utilizaremos para iniciar uma sessão do Portal de Faturamento:

```blade
<a href="{{ route('billing') }}">
    Billing
</a>
```

Em seguida, vamos definir a rota que inicia uma sessão do Portal de Faturamento do Cliente do Stripe e redireciona o usuário ao Portal. O método `redirectToBillingPortal` aceita a URL para a qual os usuários devem retornar ao sair do Portal:

```php
use Illuminate\Http\Request;

Route::get('/billing', function (Request $request) {
    return $request->user()->redirectToBillingPortal(route('dashboard'));
})->middleware(['auth'])->name('billing');
```

> [!NOTE]
> Desde que você tenha configurado o tratamento de webhooks do Cashier, o Cashier manterá automaticamente as tabelas do banco de dados relacionadas ao Cashier da sua aplicação sincronizadas, inspecionando os webhooks recebidos do Stripe. Assim, por exemplo, quando um usuário cancela sua assinatura pelo Portal de Faturamento do Cliente do Stripe, o Cashier receberá o webhook correspondente e marcará a assinatura como "cancelada" no banco de dados da sua aplicação.

<a name="customers"></a>
## Clientes

<a name="retrieving-customers"></a>
### Obtendo Clientes

Você pode obter um cliente pelo seu ID do Stripe usando o método `Cashier::findBillable`. Esse método retornará uma instância do modelo faturável:

```php
use Laravel\Cashier\Cashier;

$user = Cashier::findBillable($stripeId);
```

<a name="creating-customers"></a>
### Criando Clientes

Ocasionalmente, você pode querer criar um cliente do Stripe sem iniciar uma assinatura. Você pode conseguir isso usando o método `createAsStripeCustomer`:

```php
$stripeCustomer = $user->createAsStripeCustomer();
```

Depois que o cliente for criado no Stripe, você poderá iniciar uma assinatura em uma data posterior. Você pode fornecer um array opcional `$options` para passar quaisquer [parâmetros adicionais de criação de cliente suportados pela API do Stripe](https://stripe.com/docs/api/customers/create):

```php
$stripeCustomer = $user->createAsStripeCustomer($options);
```

Você pode usar o método `asStripeCustomer` se quiser retornar o objeto cliente do Stripe para um modelo faturável:

```php
$stripeCustomer = $user->asStripeCustomer();
```

O método `createOrGetStripeCustomer` pode ser usado se você quiser obter o objeto cliente do Stripe para um determinado modelo faturável, mas não tiver certeza se o modelo faturável já é um cliente no Stripe. Esse método criará um novo cliente no Stripe se ele ainda não existir:

```php
$stripeCustomer = $user->createOrGetStripeCustomer();
```

<a name="updating-customers"></a>
### Atualizando Clientes

Ocasionalmente, você pode querer atualizar diretamente o cliente do Stripe com informações adicionais. Você pode conseguir isso usando o método `updateStripeCustomer`. Esse método aceita um array de [opções de atualização de cliente suportadas pela API do Stripe](https://stripe.com/docs/api/customers/update):

```php
$stripeCustomer = $user->updateStripeCustomer($options);
```

<a name="balances"></a>
### Saldos

O Stripe permite creditar ou debitar o "saldo" de um cliente. Posteriormente, esse saldo será creditado ou debitado em novas faturas. Para verificar o saldo total do cliente, você pode usar o método `balance`, disponível no seu modelo faturável. O método `balance` retornará uma representação formatada do saldo na moeda do cliente:

```php
$balance = $user->balance();
```

Para creditar o saldo de um cliente, você pode fornecer um valor ao método `creditBalance`. Se desejar, também pode fornecer uma descrição:

```php
$user->creditBalance(500, 'Premium customer top-up.');
```

Fornecer um valor ao método `debitBalance` debitará o saldo do cliente:

```php
$user->debitBalance(300, 'Bad usage penalty.');
```

O método `applyBalance` criará novas transações de saldo para o cliente. Você pode obter esses registros de transação usando o método `balanceTransactions`, o que pode ser útil para fornecer um log de créditos e débitos para o cliente revisar:

```php
// Retrieve all transactions...
$transactions = $user->balanceTransactions();

foreach ($transactions as $transaction) {
    // Transaction amount...
    $amount = $transaction->amount(); // $2.31

    // Recuperar a fatura relacionada quando disponível
    $invoice = $transaction->invoice();
}
```

<a name="tax-ids"></a>
### IDs Fiscais

O Cashier oferece uma maneira fácil de gerenciar os IDs fiscais de um cliente. Por exemplo, o método `taxIds` pode ser usado para obter todos os [IDs fiscais](https://stripe.com/docs/api/customer_tax_ids/object) atribuídos a um cliente como uma coleção:

```php
$taxIds = $user->taxIds();
```

Você também pode obter um ID fiscal específico de um cliente pelo seu identificador:

```php
$taxId = $user->findTaxId('txi_belgium');
```

Você pode criar um novo ID fiscal fornecendo um [tipo](https://stripe.com/docs/api/customer_tax_ids/object#tax_id_object-type) e um valor válidos ao método `createTaxId`:

```php
$taxId = $user->createTaxId('eu_vat', 'BE0123456789');
```

O método `createTaxId` adicionará imediatamente o ID de IVA à conta do cliente. [A verificação de IDs de IVA também é feita pelo Stripe](https://stripe.com/docs/invoicing/customer/tax-ids#validation); no entanto, esse é um processo assíncrono. Você pode receber notificações sobre atualizações de verificação ao se inscrever no evento de webhook `customer.tax_id.updated` e inspecionar [o parâmetro `verification` dos IDs de IVA](https://stripe.com/docs/api/customer_tax_ids/object#tax_id_object-verification). Para mais informações sobre o tratamento de webhooks, consulte a [documentação sobre como definir manipuladores de webhook](#handling-stripe-webhooks).

Você pode excluir um ID fiscal usando o método `deleteTaxId`:

```php
$user->deleteTaxId('txi_belgium');
```

<a name="syncing-customer-data-with-stripe"></a>
### Sincronizando Dados do Cliente com o Stripe

Normalmente, quando os usuários da sua aplicação atualizam seu nome, endereço de e-mail ou outras informações que também são armazenadas pelo Stripe, você deve informar o Stripe sobre as atualizações. Ao fazer isso, a cópia das informações mantida pelo Stripe ficará sincronizada com a da sua aplicação.

Para automatizar isso, você pode definir um listener de eventos no seu modelo faturável que reaja ao evento `updated` do model. Em seguida, dentro do listener de eventos, você pode invocar o método `syncStripeCustomerDetails` no model:

```php
use App\Models\User;
use function Illuminate\Events\queueable;

/**
 * The "booted" method of the model.
 */
protected static function booted(): void
{
    static::updated(queueable(function (User $customer) {
        if ($customer->hasStripeId()) {
            $customer->syncStripeCustomerDetails();
        }
    }));
}
```

Agora, toda vez que seu model de cliente for atualizado, suas informações serão sincronizadas com o Stripe. Por conveniência, o Cashier sincronizará automaticamente as informações do seu cliente com o Stripe na criação inicial do cliente.

Você pode personalizar as colunas usadas para sincronizar informações do cliente com o Stripe, sobrescrevendo vários métodos fornecidos pelo Cashier. Por exemplo, você pode sobrescrever o método `stripeName` para personalizar o atributo que deve ser considerado o "nome" do cliente quando o Cashier sincroniza informações do cliente com o Stripe:

```php
/**
 * Get the customer name that should be synced to Stripe.
 */
public function stripeName(): string|null
{
    return $this->company_name;
}
```

Da mesma forma, você pode sobrescrever os métodos `stripeEmail`, `stripePhone` (máximo de 20 caracteres), `stripeAddress` e `stripePreferredLocales`. Esses métodos sincronizarão informações com seus parâmetros correspondentes do cliente ao [atualizar o objeto cliente do Stripe](https://stripe.com/docs/api/customers/update). Se desejar ter controle total sobre o processo de sincronização das informações do cliente, você pode sobrescrever o método `syncStripeCustomerDetails`.

<a name="billing-portal"></a>
### Portal de Faturamento

O Stripe oferece [uma maneira fácil de configurar um portal de faturamento](https://stripe.com/docs/billing/subscriptions/customer-portal) para que seu cliente possa gerenciar sua assinatura, métodos de pagamento e ver seu histórico de faturamento. Você pode redirecionar seus usuários ao portal de faturamento invocando o método `redirectToBillingPortal` no modelo faturável a partir de um controlador ou rota:

```php
use Illuminate\Http\Request;

Route::get('/billing-portal', function (Request $request) {
    return $request->user()->redirectToBillingPortal();
});
```

Por padrão, quando o usuário terminar de gerenciar sua assinatura, ele poderá retornar à rota `home` da sua aplicação por meio de um link dentro do portal de faturamento do Stripe. Você pode fornecer uma URL personalizada para a qual o usuário deve retornar, passando a URL como argumento ao método `redirectToBillingPortal`:

```php
use Illuminate\Http\Request;

Route::get('/billing-portal', function (Request $request) {
    return $request->user()->redirectToBillingPortal(route('billing'));
});
```

Se desejar gerar a URL para o portal de faturamento sem gerar uma resposta de redirecionamento HTTP, você pode invocar o método `billingPortalUrl`:

```php
$url = $request->user()->billingPortalUrl(route('billing'));
```

<a name="payment-methods"></a>
## Métodos de Pagamento

<a name="storing-payment-methods"></a>
### Armazenando Métodos de Pagamento

Para criar assinaturas ou realizar cobranças "avulsas" com o Stripe, sua aplicação precisará coletar dados de pagamento do cliente de forma segura. A abordagem usada para isso difere conforme você planeje armazenar o método de pagamento para assinaturas futuras ou processar imediatamente uma cobrança única, então examinaremos ambas abaixo.

O [Payment Element](https://stripe.com/docs/payments/payment-element) do Stripe pode ser usado para suportar vários métodos de pagamento, como cartões, Apple Pay, Google Pay e iDEAL.

<a name="payment-element-for-subscriptions"></a>
#### Payment Element para Assinaturas

Primeiro, crie um Setup Intent e passe-o para sua view:

```php
return view('subscribe', [
    'intent' => $user->createSetupIntent()
]);
```

Monte o Payment Element usando o `client_secret` do Setup Intent:

```html
<div id="payment-element"></div>
<button id="submit">Subscribe</button>

<script src="https://js.stripe.com/v3/"></script>
<script>
    const stripe = Stripe('stripe-public-key');

    const elements = stripe.elements({
        clientSecret: '{{ $intent->client_secret }}'
    });

    const paymentElement = elements.create('payment');

    paymentElement.mount('#payment-element');

    document.getElementById('submit').addEventListener('click', async () => {
        const { error } = await stripe.confirmSetup({
            elements,
            confirmParams: {
                return_url: '{{ route("subscription.complete") }}',
            },
        });

        if (error) {
            // Exibir "error.message" para o usuário
        }
    });
</script>
```

Depois que o Stripe redirecionar para seu `return_url`, o ID `setup_intent` estará disponível como parâmetro da query string. Você pode usar esse valor para obter o método de pagamento e criar a assinatura:

```php
use Illuminate\Http\Request;

Route::get('/subscription/complete', function (Request $request) {
    $setupIntent = $request->user()->findSetupIntent(
        $request->setup_intent
    );

    $paymentMethod = $setupIntent->payment_method;

    $request->user()
        ->newSubscription('default', 'price_xxx')
        ->create($paymentMethod);

    return redirect('/dashboard');
})->name('subscription.complete');
```

Se você estiver usando o Payment Element para atualizar o método de pagamento padrão de um cliente em vez de criar uma assinatura, poderá passar o identificador do método de pagamento ao método [`updateDefaultPaymentMethod`](#updating-the-default-payment-method).

<a name="payment-element-for-single-charges"></a>
#### Payment Element para Cobranças Únicas

Para pagamentos avulsos, crie um Payment Intent usando o método `pay` do Cashier. Normalmente, você deve armazenar o ID do Payment Intent no pedido correspondente da sua aplicação para que o pedido possa ser obtido depois que o Stripe redirecionar o cliente de volta à sua aplicação. O exemplo a seguir pressupõe que sua aplicação tenha um model `Order` com as colunas `user_id`, `amount`, `status` e `stripe_payment_intent_id`:

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $amount = 1000;

    $payment = $request->user()->pay($amount);

    $order = Order::create([
        'user_id' => $request->user()->id,
        'amount' => $amount,
        'status' => 'pending',
        'stripe_payment_intent_id' => $payment->id,
    ]);

    return view('checkout', [
        'clientSecret' => $payment->client_secret,
        'order' => $order,
    ]);
});
```

Em seguida, monte o Payment Element e confirme o pagamento:

```html
<div id="payment-element"></div>
<button id="submit">Pay Now</button>

<script src="https://js.stripe.com/v3/"></script>
<script>
    const stripe = Stripe('stripe-public-key');

    const elements = stripe.elements({
        clientSecret: '{{ $clientSecret }}'
    });

    const paymentElement = elements.create('payment');

    paymentElement.mount('#payment-element');

    document.getElementById('submit').addEventListener('click', async () => {
        const { error } = await stripe.confirmPayment({
            elements,
            confirmParams: {
                return_url: '{{ route("payment.complete") }}',
            },
        });

        if (error) {
            // Exibir "error.message" para o usuário
        }
    });
</script>
```

Depois do redirecionamento, você pode usar o parâmetro da query string `payment_intent` para obter o pedido correspondente e o Payment Intent. Antes de atender ao pedido, verifique se o pedido pertence ao cliente autenticado e se o Payment Intent pertence ao cliente autenticado e foi concluído com sucesso:

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/payment/complete', function (Request $request) {
    $order = Order::where('user_id', $request->user()->id)
        ->where('stripe_payment_intent_id', $request->payment_intent)
        ->firstOrFail();

    $paymentIntent = $request->user()
        ->stripe()
        ->paymentIntents
        ->retrieve($request->payment_intent);

    if ($paymentIntent->customer === $request->user()->stripe_id &&
        $paymentIntent->status === 'succeeded') {
        $order->update(['status' => 'paid']);

        // Fulfill the order...
    }

    return redirect('/dashboard');
})->name('payment.complete');
```

<a name="retrieving-payment-methods"></a>
### Obtendo Métodos de Pagamento

O método `paymentMethods` na instância do modelo faturável retorna uma coleção de instâncias de `Laravel\Cashier\PaymentMethod`:

```php
$paymentMethods = $user->paymentMethods();
```

Por padrão, esse método retornará métodos de pagamento de todos os tipos. Para obter métodos de pagamento de um tipo específico, você pode passar o `type` como argumento ao método:

```php
$paymentMethods = $user->paymentMethods('sepa_debit');
```

Para obter o método de pagamento padrão do cliente, pode-se usar o método `defaultPaymentMethod`:

```php
$paymentMethod = $user->defaultPaymentMethod();
```

Você pode obter um método de pagamento específico vinculado ao modelo faturável usando o método `findPaymentMethod`:

```php
$paymentMethod = $user->findPaymentMethod($paymentMethodId);
```

<a name="payment-method-presence"></a>
### Presença de Método de Pagamento

Para determinar se um modelo faturável tem um método de pagamento padrão vinculado à sua conta, invoque o método `hasDefaultPaymentMethod`:

```php
if ($user->hasDefaultPaymentMethod()) {
    // ...
}
```

Você pode usar o método `hasPaymentMethod` para determinar se um modelo faturável tem pelo menos um método de pagamento vinculado à sua conta:

```php
if ($user->hasPaymentMethod()) {
    // ...
}
```

Esse método determinará se o modelo tem qualquer método de pagamento. Para determinar se existe um método de pagamento de um tipo específico para o model, você pode passar o `type` como argumento ao método:

```php
if ($user->hasPaymentMethod('sepa_debit')) {
    // ...
}
```

<a name="updating-the-default-payment-method"></a>
### Atualizando o Método de Pagamento Padrão

O método `updateDefaultPaymentMethod` pode ser usado para atualizar as informações do método de pagamento padrão de um cliente. Esse método aceita um identificador de método de pagamento do Stripe e atribuirá o novo método de pagamento como método de pagamento padrão de faturamento:

```php
$user->updateDefaultPaymentMethod($paymentMethod);
```

Para sincronizar as informações do seu método de pagamento padrão com as informações do método de pagamento padrão do cliente no Stripe, você pode usar o método `updateDefaultPaymentMethodFromStripe`:

```php
$user->updateDefaultPaymentMethodFromStripe();
```

> [!WARNING]
> O método de pagamento padrão de um cliente só pode ser usado para emissão de faturas e criação de novas assinaturas. Devido a limitações impostas pelo Stripe, ele não pode ser usado para cobranças únicas.

<a name="adding-payment-methods"></a>
### Adicionando Métodos de Pagamento

Para adicionar um novo método de pagamento, você pode chamar o método `addPaymentMethod` no modelo faturável, passando o identificador do método de pagamento:

```php
$user->addPaymentMethod($paymentMethod);
```

> [!NOTE]
> Para aprender como obter identificadores de método de pagamento, consulte a [documentação sobre armazenamento de métodos de pagamento](#storing-payment-methods).

<a name="deleting-payment-methods"></a>
### Excluindo Métodos de Pagamento

Para excluir um método de pagamento, você pode chamar o método `delete` na instância de `Laravel\Cashier\PaymentMethod` que deseja excluir:

```php
$paymentMethod->delete();
```

O método `deletePaymentMethod` excluirá um método de pagamento específico do modelo faturável:

```php
$user->deletePaymentMethod('pm_visa');
```

O método `deletePaymentMethods` excluirá todas as informações de método de pagamento do modelo faturável:

```php
$user->deletePaymentMethods();
```

Por padrão, esse método excluirá métodos de pagamento de todos os tipos. Para excluir métodos de pagamento de um tipo específico, você pode passar o `type` como argumento ao método:

```php
$user->deletePaymentMethods('sepa_debit');
```

> [!WARNING]
> Se um usuário tiver uma assinatura ativa, sua aplicação não deve permitir que ele exclua seu método de pagamento padrão.

<a name="subscriptions"></a>
## Assinaturas

As assinaturas fornecem uma maneira de configurar pagamentos recorrentes para seus clientes. As assinaturas do Stripe gerenciadas pelo Cashier oferecem suporte a vários preços de assinatura, quantidades de assinatura, períodos de teste e muito mais.

<a name="creating-subscriptions"></a>
### Criando Assinaturas

Para criar uma assinatura, primeiro obtenha uma instância do seu modelo faturável, que normalmente será uma instância de `App\Models\User`. Depois de obter a instância do model, você pode usar o método `newSubscription` para criar a assinatura do model:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription(
        'default', 'price_monthly'
    )->create($request->paymentMethodId);

    // ...
});
```

O primeiro argumento passado ao método `newSubscription` deve ser o tipo interno da assinatura. Se sua aplicação oferecer apenas uma única assinatura, você pode chamá-lo de `default` ou `primary`. Esse tipo de assinatura é apenas para uso interno da aplicação e não deve ser mostrado aos usuários. Além disso, ele não deve conter espaços e nunca deve ser alterado após a criação da assinatura. O segundo argumento é o preço específico ao qual o usuário está assinando. Esse valor deve corresponder ao identificador do preço no Stripe.

O método `create`, que aceita [um identificador de método de pagamento do Stripe](#storing-payment-methods) ou um objeto `PaymentMethod` do Stripe, iniciará a assinatura e também atualizará seu banco de dados com o ID de cliente do Stripe do modelo faturável e outras informações de faturamento relevantes.

> [!WARNING]
> Passar um identificador de método de pagamento diretamente ao método `create` da assinatura também o adicionará automaticamente aos métodos de pagamento armazenados do usuário.

<a name="collecting-recurring-payments-via-invoice-emails"></a>
#### Coletando Pagamentos Recorrentes via E-mails de Fatura

Em vez de coletar os pagamentos recorrentes do seu cliente automaticamente, você pode instruir o Stripe a enviar uma fatura por e-mail ao cliente toda vez que o pagamento recorrente vencer. Em seguida, o cliente pode pagar a fatura manualmente quando a receber. O cliente não precisa fornecer um método de pagamento desde o início ao coletar pagamentos recorrentes via faturas:

```php
$user->newSubscription('default', 'price_monthly')->createAndSendInvoice();
```

O prazo que o cliente tem para pagar sua fatura antes que sua assinatura seja cancelada é determinado pela opção `days_until_due`. Por padrão, esse valor é de 30 dias; no entanto, você pode fornecer um valor específico para essa opção, se desejar:

```php
$user->newSubscription('default', 'price_monthly')->createAndSendInvoice([], [
    'days_until_due' => 30
]);
```

<a name="subscription-quantities"></a>
#### Quantidades

Se você quiser definir uma [quantidade](https://stripe.com/docs/billing/subscriptions/quantities) específica para o preço ao criar a assinatura, invoque o método `quantity` no construtor da assinatura antes de criar a assinatura:

```php
$user->newSubscription('default', 'price_monthly')
    ->quantity(5)
    ->create($paymentMethod);
```

<a name="additional-details"></a>
#### Detalhes Adicionais

Se você quiser especificar opções adicionais de [cliente](https://stripe.com/docs/api/customers/create) ou de [assinatura](https://stripe.com/docs/api/subscriptions/create) suportadas pelo Stripe, pode fazê-lo passando-as como segundo e terceiro argumentos ao método `create`:

```php
$user->newSubscription('default', 'price_monthly')->create($paymentMethod, [
    'email' => $email,
], [
    'metadata' => ['note' => 'Some extra information.'],
]);
```

<a name="coupons"></a>
#### Cupons

Se você quiser aplicar um cupom ao criar a assinatura, pode usar o método `withCoupon`:

```php
$user->newSubscription('default', 'price_monthly')
    ->withCoupon('code')
    ->create($paymentMethod);
```

Ou, se você quiser aplicar um [código promocional do Stripe](https://stripe.com/docs/billing/subscriptions/discounts/codes), pode usar o método `withPromotionCode`:

```php
$user->newSubscription('default', 'price_monthly')
    ->withPromotionCode('promo_code_id')
    ->create($paymentMethod);
```

O ID do código promocional fornecido deve ser o ID da API do Stripe atribuído ao código promocional, e não o código promocional voltado ao cliente. Se precisar encontrar um ID de código promocional a partir de um código promocional voltado ao cliente, você pode usar o método `findPromotionCode`:

```php
// Find a promotion code ID by its customer facing code...
$promotionCode = $user->findPromotionCode('SUMMERSALE');

// Find an active promotion code ID by its customer facing code...
$promotionCode = $user->findActivePromotionCode('SUMMERSALE');
```

No exemplo acima, o objeto `$promotionCode` retornado é uma instância de `Laravel\Cashier\PromotionCode`. Essa classe decora um objeto `Stripe\PromotionCode` subjacente. Você pode obter o cupom relacionado ao código promocional invocando o método `coupon`:

```php
$coupon = $user->findPromotionCode('SUMMERSALE')->coupon();
```

A instância do cupom permite determinar o valor do desconto e se o cupom representa um desconto fixo ou um desconto baseado em porcentagem:

```php
if ($coupon->isPercentage()) {
    return $coupon->percentOff().'%'; // 21.5%
} else {
    return $coupon->amountOff(); // $5.99
}
```

Você também pode obter os descontos atualmente aplicados a um cliente ou assinatura:

```php
$discount = $billable->discount();

$discount = $subscription->discount();
```

As instâncias de `Laravel\Cashier\Discount` retornadas decoram uma instância de objeto `Stripe\Discount` subjacente. Você pode obter o cupom relacionado a esse desconto invocando o método `coupon`:

```php
$coupon = $subscription->discount()->coupon();
```

Se você quiser aplicar um novo cupom ou código promocional a um cliente ou assinatura, pode fazê-lo por meio dos métodos `applyCoupon` ou `applyPromotionCode`:

```php
$billable->applyCoupon('coupon_id');
$billable->applyPromotionCode('promotion_code_id');

$subscription->applyCoupon('coupon_id');
$subscription->applyPromotionCode('promotion_code_id');
```

Lembre-se: você deve usar o ID da API do Stripe atribuído ao código promocional, e não o código promocional voltado ao cliente. Apenas um cupom ou código promocional pode ser aplicado a um cliente ou assinatura por vez.

Para mais informações sobre esse assunto, consulte a documentação do Stripe sobre [cupons](https://stripe.com/docs/billing/subscriptions/coupons) e [códigos promocionais](https://stripe.com/docs/billing/subscriptions/coupons/codes).

<a name="adding-subscriptions"></a>
#### Adicionando Assinaturas

Se você quiser adicionar uma assinatura a um cliente que já tenha um método de pagamento padrão, pode invocar o método `add` no construtor da assinatura:

```php
use App\Models\User;

$user = User::find(1);

$user->newSubscription('default', 'price_monthly')->add();
```

<a name="creating-subscriptions-from-the-stripe-dashboard"></a>
#### Criando Assinaturas a partir do Painel do Stripe

Você também pode criar assinaturas a partir do próprio painel do Stripe. Ao fazer isso, o Cashier sincronizará as assinaturas recém-adicionadas e atribuirá a elas um tipo `default`. Para personalizar o tipo de assinatura atribuído a assinaturas criadas no painel, [defina manipuladores de eventos de webhook](#defining-webhook-event-handlers).

Além disso, você só pode criar um tipo de assinatura pelo painel do Stripe. Se sua aplicação oferecer várias assinaturas que usam tipos diferentes, apenas um tipo de assinatura poderá ser adicionado pelo painel do Stripe.

Por fim, garanta sempre adicionar apenas uma assinatura ativa por tipo de assinatura oferecido pela sua aplicação. Se um cliente tiver duas assinaturas `default`, apenas a assinatura adicionada mais recentemente será usada pelo Cashier, embora ambas sejam sincronizadas com o banco de dados da sua aplicação.

<a name="checking-subscription-status"></a>
### Verificando o Status da Assinatura

Depois que um cliente assina sua aplicação, você pode verificar facilmente o status da assinatura do cliente usando vários métodos convenientes. Primeiro, o método `subscribed` retorna `true` se o cliente tiver uma assinatura ativa, mesmo que a assinatura esteja atualmente no seu período de teste. O método `subscribed` aceita o tipo da assinatura como seu primeiro argumento:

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
        if ($request->user() && ! $request->user()->subscribed('default')) {
            // Este usuário não é um cliente pagante
            return redirect('/billing');
        }

        return $next($request);
    }
}
```

Se você quiser determinar se um usuário ainda está dentro do seu período de teste, pode usar o método `onTrial`. Esse método pode ser útil para determinar se você deve exibir um aviso ao usuário de que ele ainda está no período de teste:

```php
if ($user->subscription('default')->onTrial()) {
    // ...
}
```

O método `subscribedToProduct` pode ser usado para determinar se o usuário é assinante de um determinado produto com base no identificador de um produto do Stripe. No Stripe, produtos são coleções de preços. Neste exemplo, determinaremos se a assinatura `default` do usuário está ativa para o produto "premium" da aplicação. O identificador do produto do Stripe fornecido deve corresponder a um dos identificadores dos seus produtos no painel do Stripe:

```php
if ($user->subscribedToProduct('prod_premium', 'default')) {
    // ...
}
```

Ao passar um array ao método `subscribedToProduct`, você pode determinar se a assinatura `default` do usuário está ativa para o produto "basic" ou "premium" da aplicação:

```php
if ($user->subscribedToProduct(['prod_basic', 'prod_premium'], 'default')) {
    // ...
}
```

O método `subscribedToPrice` pode ser usado para determinar se a assinatura de um cliente corresponde a um determinado ID de preço:

```php
if ($user->subscribedToPrice('price_basic_monthly', 'default')) {
    // ...
}
```

O método `recurring` pode ser usado para determinar se o usuário é atualmente assinante e não está mais dentro do seu período de teste:

```php
if ($user->subscription('default')->recurring()) {
    // ...
}
```

> [!WARNING]
> Se um usuário tiver duas assinaturas com o mesmo tipo, a assinatura mais recente será sempre retornada pelo método `subscription`. Por exemplo, um usuário pode ter dois registros de assinatura com o tipo `default`; no entanto, uma das assinaturas pode ser uma assinatura antiga e expirada, enquanto a outra é a assinatura atual e ativa. A assinatura mais recente será sempre retornada, enquanto as assinaturas mais antigas são mantidas no banco de dados para revisão histórica.

<a name="cancelled-subscription-status"></a>
#### Status de Assinatura Cancelada

Para determinar se o usuário já foi um assinante ativo, mas cancelou sua assinatura, você pode usar o método `canceled`:

```php
if ($user->subscription('default')->canceled()) {
    // ...
}
```

Você também pode determinar se um usuário cancelou sua assinatura, mas ainda está no seu "período de cortesia" até a assinatura expirar completamente. Por exemplo, se um usuário cancela uma assinatura em 5 de março que estava programada para expirar em 10 de março, o usuário está no seu "período de cortesia" até 10 de março. Observe que o método `subscribed` ainda retorna `true` durante esse tempo:

```php
if ($user->subscription('default')->onGracePeriod()) {
    // ...
}
```

Para determinar se o usuário cancelou sua assinatura e não está mais dentro do seu "período de cortesia", você pode usar o método `ended`:

```php
if ($user->subscription('default')->ended()) {
    // ...
}
```

<a name="incomplete-and-past-due-status"></a>
#### Status Incompleto e em Atraso

Se uma assinatura exigir uma ação de pagamento secundária após a criação, ela será marcada como `incomplete`. Os status da assinatura são armazenados na coluna `stripe_status` da tabela `subscriptions` do banco de dados do Cashier.

Da mesma forma, se uma ação de pagamento secundária for exigida ao trocar preços, a assinatura será marcada como `past_due`. Quando sua assinatura estiver em qualquer um desses estados, ela não estará ativa até que o cliente tenha confirmado seu pagamento. Determinar se uma assinatura tem um pagamento incompleto pode ser feito usando o método `hasIncompletePayment` no modelo faturável ou em uma instância de assinatura:

```php
if ($user->hasIncompletePayment('default')) {
    // ...
}

if ($user->subscription('default')->hasIncompletePayment()) {
    // ...
}
```

Quando uma assinatura tiver um pagamento incompleto, você deve direcionar o usuário à página de confirmação de pagamento do Cashier, passando o identificador `latestPayment`. Você pode usar o método `latestPayment` disponível na instância da assinatura para obter esse identificador:

```html
<a href="{{ route('cashier.payment', $subscription->latestPayment()->id) }}">
    Please confirm your payment.
</a>
```

Se você quiser que a assinatura ainda seja considerada ativa quando estiver em estado `past_due` ou `incomplete`, pode usar os métodos `keepPastDueSubscriptionsActive` e `keepIncompleteSubscriptionsActive` fornecidos pelo Cashier. Normalmente, esses métodos devem ser chamados no método `register` do seu `App\Providers\AppServiceProvider`:

```php
use Laravel\Cashier\Cashier;

/**
 * Registrar quaisquer serviços da aplicação
 */
public function register(): void
{
    Cashier::keepPastDueSubscriptionsActive();
    Cashier::keepIncompleteSubscriptionsActive();
}
```

> [!WARNING]
> Quando uma assinatura estiver em estado `incomplete`, ela não pode ser alterada até que o pagamento seja confirmado. Portanto, os métodos `swap` e `updateQuantity` lançarão uma exceção quando a assinatura estiver em estado `incomplete`.

<a name="subscription-scopes"></a>
#### Escopos de Assinatura

A maioria dos estados da assinatura também está disponível como escopos de consulta, para que você possa consultar facilmente seu banco de dados em busca de assinaturas que estejam em um determinado estado:

```php
// Obter todas as assinaturas ativas
$subscriptions = Subscription::query()->active()->get();

// Get all of the canceled subscriptions for a user...
$subscriptions = $user->subscriptions()->canceled()->get();
```

Uma lista completa dos escopos disponíveis está abaixo:

```php
Subscription::query()->active();
Subscription::query()->canceled();
Subscription::query()->ended();
Subscription::query()->incomplete();
Subscription::query()->notCanceled();
Subscription::query()->notOnGracePeriod();
Subscription::query()->notOnTrial();
Subscription::query()->onGracePeriod();
Subscription::query()->onTrial();
Subscription::query()->pastDue();
Subscription::query()->recurring();
```

<a name="changing-prices"></a>
### Alterando Preços

Depois que um cliente assina sua aplicação, ele pode ocasionalmente querer mudar para um novo preço de assinatura. Para trocar um cliente para um novo preço, passe o identificador do preço do Stripe ao método `swap`. Ao trocar preços, presume-se que o usuário queira reativar sua assinatura, caso ela tenha sido cancelada anteriormente. O identificador do preço fornecido deve corresponder a um identificador de preço do Stripe disponível no painel do Stripe:

```php
use App\Models\User;

$user = App\Models\User::find(1);

$user->subscription('default')->swap('price_yearly');
```

Se o cliente estiver em período de teste, o período de teste será mantido. Além disso, se existir uma "quantidade" para a assinatura, essa quantidade também será mantida.

Se você quiser trocar preços e cancelar qualquer período de teste em que o cliente esteja atualmente, pode invocar o método `skipTrial`:

```php
$user->subscription('default')
    ->skipTrial()
    ->swap('price_yearly');
```

Se você quiser trocar preços e faturar imediatamente o cliente em vez de aguardar seu próximo ciclo de faturamento, pode usar o método `swapAndInvoice`:

```php
$user = User::find(1);

$user->subscription('default')->swapAndInvoice('price_yearly');
```

<a name="prorations"></a>
#### Rateios Proporcionais

Por padrão, o Stripe faz o rateio proporcional das cobranças ao trocar entre preços. O método `noProrate` pode ser usado para atualizar o preço da assinatura sem ratear proporcionalmente as cobranças:

```php
$user->subscription('default')->noProrate()->swap('price_yearly');
```

Para mais informações sobre rateio proporcional de assinaturas, consulte a [documentação do Stripe](https://stripe.com/docs/billing/subscriptions/prorations).

> [!WARNING]
> Executar o método `noProrate` antes do método `swapAndInvoice` não terá efeito sobre o rateio proporcional. Uma fatura será sempre emitida.

<a name="subscription-quantity"></a>
### Quantidade da Assinatura

Às vezes, as assinaturas são afetadas pela "quantidade". Por exemplo, uma aplicação de gerenciamento de projetos pode cobrar US$ 10 por mês por projeto. Você pode usar os métodos `incrementQuantity` e `decrementQuantity` para incrementar ou decrementar facilmente a quantidade da sua assinatura:

```php
use App\Models\User;

$user = User::find(1);

$user->subscription('default')->incrementQuantity();

// Adicionar cinco à quantidade atual da assinatura
$user->subscription('default')->incrementQuantity(5);

$user->subscription('default')->decrementQuantity();

// Subtract five from the subscription's current quantity...
$user->subscription('default')->decrementQuantity(5);
```

Alternativamente, você pode definir uma quantidade específica usando o método `updateQuantity`:

```php
$user->subscription('default')->updateQuantity(10);
```

O método `noProrate` pode ser usado para atualizar a quantidade da assinatura sem ratear proporcionalmente as cobranças:

```php
$user->subscription('default')->noProrate()->updateQuantity(10);
```

Para mais informações sobre quantidades de assinatura, consulte a [documentação do Stripe](https://stripe.com/docs/subscriptions/quantities).

<a name="quantities-for-subscription-with-multiple-products"></a>
#### Quantidades para Assinaturas com Vários Produtos

Se sua assinatura for uma [assinatura com vários produtos](#subscriptions-with-multiple-products), você deve passar o ID do preço cuja quantidade deseja incrementar ou decrementar como segundo argumento aos métodos de incremento / decremento:

```php
$user->subscription('default')->incrementQuantity(1, 'price_chat');
```

<a name="subscriptions-with-multiple-products"></a>
### Assinaturas com Vários Produtos

[Assinaturas com vários produtos](https://stripe.com/docs/billing/subscriptions/multiple-products) permitem atribuir vários produtos de faturamento a uma única assinatura. Por exemplo, imagine que você está construindo uma aplicação de "helpdesk" de atendimento ao cliente que tem um preço-base de assinatura de US$ 10 por mês, mas oferece um produto adicional de chat ao vivo por mais US$ 15 por mês. As informações sobre assinaturas com vários produtos são armazenadas na tabela `subscription_items` do banco de dados do Cashier.

Você pode especificar vários produtos para uma determinada assinatura passando um array de preços como segundo argumento ao método `newSubscription`:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default', [
        'price_monthly',
        'price_chat',
    ])->create($request->paymentMethodId);

    // ...
});
```

No exemplo acima, o cliente terá dois preços vinculados à sua assinatura `default`. Ambos os preços serão cobrados nos seus respectivos intervalos de faturamento. Se necessário, você pode usar o método `quantity` para indicar uma quantidade específica para cada preço:

```php
$user = User::find(1);

$user->newSubscription('default', ['price_monthly', 'price_chat'])
    ->quantity(5, 'price_chat')
    ->create($paymentMethod);
```

Se você quiser adicionar outro preço a uma assinatura existente, pode invocar o método `addPrice` da assinatura:

```php
$user = User::find(1);

$user->subscription('default')->addPrice('price_chat');
```

O exemplo acima adicionará o novo preço e o cliente será faturado por ele no próximo ciclo de faturamento. Se você quiser faturar o cliente imediatamente, pode usar o método `addPriceAndInvoice`:

```php
$user->subscription('default')->addPriceAndInvoice('price_chat');
```

Se você quiser adicionar um preço com uma quantidade específica, pode passar a quantidade como segundo argumento dos métodos `addPrice` ou `addPriceAndInvoice`:

```php
$user = User::find(1);

$user->subscription('default')->addPrice('price_chat', 5);
```

Você pode remover preços de assinaturas usando o método `removePrice`:

```php
$user->subscription('default')->removePrice('price_chat');
```

> [!WARNING]
> Você não pode remover o último preço de uma assinatura. Em vez disso, você deve simplesmente cancelar a assinatura.

<a name="swapping-prices"></a>
#### Trocando Preços

Você também pode alterar os preços vinculados a uma assinatura com vários produtos. Por exemplo, imagine que um cliente tenha uma assinatura `price_basic` com um produto adicional `price_chat` e você queira atualizar o cliente do preço `price_basic` para o preço `price_pro`:

```php
use App\Models\User;

$user = User::find(1);

$user->subscription('default')->swap(['price_pro', 'price_chat']);
```

Ao executar o exemplo acima, o item de assinatura subjacente com o `price_basic` é excluído e o item com o `price_chat` é mantido. Além disso, um novo item de assinatura para o `price_pro` é criado.

Você também pode especificar opções do item de assinatura passando um array de pares chave / valor ao método `swap`. Por exemplo, talvez você precise especificar as quantidades dos preços da assinatura:

```php
$user = User::find(1);

$user->subscription('default')->swap([
    'price_pro' => ['quantity' => 5],
    'price_chat'
]);
```

Se você quiser trocar um único preço em uma assinatura, pode fazê-lo usando o método `swap` no próprio item de assinatura. Essa abordagem é particularmente útil se você quiser preservar todos os metadados existentes nos outros preços da assinatura:

```php
$user = User::find(1);

$user->subscription('default')
    ->findItemOrFail('price_basic')
    ->swap('price_pro');
```

<a name="proration"></a>
#### Rateio Proporcional

Por padrão, o Stripe rateará proporcionalmente as cobranças ao adicionar ou remover preços de uma assinatura com vários produtos. Se você quiser fazer um ajuste de preço sem rateio proporcional, deve encadear o método `noProrate` à sua operação de preço:

```php
$user->subscription('default')->noProrate()->removePrice('price_chat');
```

<a name="swapping-quantities"></a>
#### Quantidades

Se você quiser atualizar quantidades em preços individuais da assinatura, pode fazê-lo usando os [métodos de quantidade existentes](#subscription-quantity) passando o ID do preço como argumento adicional ao método:

```php
$user = User::find(1);

$user->subscription('default')->incrementQuantity(5, 'price_chat');

$user->subscription('default')->decrementQuantity(3, 'price_chat');

$user->subscription('default')->updateQuantity(10, 'price_chat');
```

> [!WARNING]
> Quando uma assinatura tiver vários preços, os atributos `stripe_price` e `quantity` no model `Subscription` serão `null`. Para acessar os atributos individuais de preço, você deve usar o relacionamento `items` disponível no model `Subscription`.

<a name="subscription-items"></a>
#### Itens da Assinatura

Quando uma assinatura tiver vários preços, ela terá vários "itens" de assinatura armazenados na tabela `subscription_items` do banco de dados. Você pode acessá-los pelo relacionamento `items` da assinatura:

```php
use App\Models\User;

$user = User::find(1);

$subscriptionItem = $user->subscription('default')->items->first();

// Recuperar o preço e a quantidade do Stripe para um item específico
$stripePrice = $subscriptionItem->stripe_price;
$quantity = $subscriptionItem->quantity;
```

Você também pode obter um preço específico usando o método `findItemOrFail`:

```php
$user = User::find(1);

$subscriptionItem = $user->subscription('default')->findItemOrFail('price_chat');
```

<a name="multiple-subscriptions"></a>
### Várias Assinaturas

O Stripe permite que seus clientes tenham várias assinaturas simultaneamente. Por exemplo, você pode administrar uma academia que oferece uma assinatura de natação e uma assinatura de musculação, e cada assinatura pode ter preços diferentes. É claro que os clientes devem poder assinar um ou ambos os planos.

Quando sua aplicação cria assinaturas, você pode fornecer o tipo da assinatura ao método `newSubscription`. O tipo pode ser qualquer string que represente o tipo de assinatura que o usuário está iniciando:

```php
use Illuminate\Http\Request;

Route::post('/swimming/subscribe', function (Request $request) {
    $request->user()->newSubscription('swimming')
        ->price('price_swimming_monthly')
        ->create($request->paymentMethodId);

    // ...
});
```

Neste exemplo, iniciamos uma assinatura mensal de natação para o cliente. No entanto, ele pode querer trocar para uma assinatura anual em um momento posterior. Ao ajustar a assinatura do cliente, podemos simplesmente trocar o preço na assinatura `swimming`:

```php
$user->subscription('swimming')->swap('price_swimming_yearly');
```

É claro que você também pode cancelar a assinatura inteiramente:

```php
$user->subscription('swimming')->cancel();
```

<a name="usage-based-billing"></a>
### Cobrança Baseada no Uso

[Cobrança baseada no uso](https://stripe.com/docs/billing/subscriptions/metered-billing) permite cobrar clientes com base no uso do produto durante um ciclo de faturamento. Por exemplo, você pode cobrar clientes com base no número de mensagens de texto ou e-mails enviados por mês.

Para começar a usar a cobrança por uso, primeiro você precisará criar um novo produto no seu painel do Stripe com um [modelo de cobrança baseada no uso](https://docs.stripe.com/billing/subscriptions/usage-based/implementation-guide) e um [medidor](https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage#configure-meter). Depois de criar o medidor, armazene o nome do evento associado e o ID do medidor, que você precisará para relatar e obter o uso. Em seguida, use o método `meteredPrice` para adicionar o ID do preço medido a uma assinatura do cliente:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default')
        ->meteredPrice('price_metered')
        ->create($request->paymentMethodId);

    // ...
});
```

Você também pode iniciar uma assinatura medida pelo [Stripe Checkout](#checkout):

```php
$checkout = Auth::user()
    ->newSubscription('default', [])
    ->meteredPrice('price_metered')
    ->checkout();

return view('your-checkout-view', [
    'checkout' => $checkout,
]);
```

<a name="reporting-usage"></a>
#### Relatando o Uso

Conforme seu cliente usa sua aplicação, você relatará seu uso ao Stripe para que ele possa ser faturado com precisão. Para relatar o uso de um evento medido, você pode usar o método `reportMeterEvent` no seu model `Billable`:

```php
$user = User::find(1);

$user->reportMeterEvent('emails-sent');
```

Por padrão, uma "quantidade de uso" de 1 é adicionada ao período de faturamento. Alternativamente, você pode passar uma quantidade específica de "uso" para adicionar ao uso do cliente no período de faturamento:

```php
$user = User::find(1);

$user->reportMeterEvent('emails-sent', quantity: 15);
```

Para obter o resumo de eventos de um cliente para um medidor, você pode usar o método `meterEventSummaries` de uma instância `Billable`:

```php
$user = User::find(1);

$meterUsage = $user->meterEventSummaries($meterId);

$meterUsage->first()->aggregated_value; // 10
```

Consulte a [documentação do objeto Meter Event Summary](https://docs.stripe.com/api/billing/meter-event_summary/object) do Stripe para mais informações sobre resumos de eventos do medidor.

Para [listar todos os medidores](https://docs.stripe.com/api/billing/meter/list), você pode usar o método `meters` de uma instância `Billable`:

```php
$user = User::find(1);

$user->meters();
```

<a name="subscription-taxes"></a>
### Impostos da Assinatura

> [!NOTE]
> Em vez de calcular Taxas de Imposto manualmente, você pode [calcular impostos automaticamente usando o Stripe Tax](#tax-configuration)

Para especificar as taxas de imposto que um usuário paga em uma assinatura, você deve implementar o método `taxRates` no seu modelo faturável e retornar um array contendo os IDs das taxas de imposto do Stripe. Você pode definir essas taxas de imposto no [seu painel do Stripe](https://dashboard.stripe.com/test/tax-rates):

```php
/**
 * The tax rates that should apply to the customer's subscriptions.
 *
 * @return array<int, string>
 */
public function taxRates(): array
{
    return ['txr_id'];
}
```

O método `taxRates` permite aplicar uma taxa de imposto cliente por cliente, o que pode ser útil para uma base de usuários que abrange vários países e taxas de imposto.

Se você estiver oferecendo assinaturas com vários produtos, pode definir taxas de imposto diferentes para cada preço implementando um método `priceTaxRates` no seu modelo faturável:

```php
/**
 * The tax rates that should apply to the customer's subscriptions.
 *
 * @return array<string, array<int, string>>
 */
public function priceTaxRates(): array
{
    return [
        'price_monthly' => ['txr_id'],
    ];
}
```

> [!WARNING]
> O método `taxRates` se aplica apenas a cobranças de assinatura. Se você usar o Cashier para fazer cobranças "avulsas", precisará especificar manualmente a taxa de imposto na ocasião.

<a name="syncing-tax-rates"></a>
#### Sincronizando Taxas de Imposto

Ao alterar os IDs de taxas de imposto embutidos no código e retornados pelo método `taxRates`, as configurações de imposto de qualquer assinatura existente do usuário permanecerão as mesmas. Se você quiser atualizar o valor do imposto das assinaturas existentes com os novos valores de `taxRates`, deve chamar o método `syncTaxRates` na instância da assinatura do usuário:

```php
$user->subscription('default')->syncTaxRates();
```

Isso também sincronizará quaisquer taxas de imposto de itens de uma assinatura com vários produtos. Se sua aplicação estiver oferecendo assinaturas com vários produtos, garanta que seu modelo faturável implemente o método `priceTaxRates` [discutido acima](#subscription-taxes).

<a name="tax-exemption"></a>
#### Isenção Fiscal

O Cashier também oferece os métodos `isNotTaxExempt`, `isTaxExempt` e `reverseChargeApplies` para determinar se o cliente é isento de impostos. Esses métodos chamarão a API do Stripe para determinar o status de isenção fiscal de um cliente:

```php
use App\Models\User;

$user = User::find(1);

$user->isTaxExempt();
$user->isNotTaxExempt();
$user->reverseChargeApplies();
```

> [!WARNING]
> Esses métodos também estão disponíveis em qualquer objeto `Laravel\Cashier\Invoice`. No entanto, quando invocados em um objeto `Invoice`, os métodos determinarão o status de isenção no momento em que a fatura foi criada.

<a name="subscription-anchor-date"></a>
### Data de Referência da Assinatura

Por padrão, a referência do ciclo de faturamento é a data em que a assinatura foi criada ou, se um período de teste for usado, a data em que o período de teste termina. Se você quiser modificar a data de referência do ciclo de faturamento, pode usar o método `anchorBillingCycleOn`:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $anchor = Carbon::parse('first day of next month');

    $request->user()->newSubscription('default', 'price_monthly')
        ->anchorBillingCycleOn($anchor->startOfDay())
        ->create($request->paymentMethodId);

    // ...
});
```

Para mais informações sobre o gerenciamento de ciclos de faturamento de assinaturas, consulte a [documentação sobre o ciclo de faturamento do Stripe](https://stripe.com/docs/billing/subscriptions/billing-cycle)

<a name="cancelling-subscriptions"></a>
### Cancelando Assinaturas

Para cancelar uma assinatura, chame o método `cancel` na assinatura do usuário:

```php
$user->subscription('default')->cancel();
```

Quando uma assinatura é cancelada, o Cashier definirá automaticamente a coluna `ends_at` na sua tabela `subscriptions` do banco de dados. Essa coluna é usada para saber quando o método `subscribed` deve começar a retornar `false`.

Por exemplo, se um cliente cancela uma assinatura em 1º de março, mas a assinatura não estava programada para terminar antes de 5 de março, o método `subscribed` continuará retornando `true` até 5 de março. Isso ocorre porque um usuário normalmente pode continuar usando uma aplicação até o fim do seu ciclo de faturamento.

Você pode determinar se um usuário cancelou sua assinatura, mas ainda está no seu "período de cortesia", usando o método `onGracePeriod`:

```php
if ($user->subscription('default')->onGracePeriod()) {
    // ...
}
```

Se você quiser cancelar uma assinatura imediatamente, chame o método `cancelNow` na assinatura do usuário:

```php
$user->subscription('default')->cancelNow();
```

Se você quiser cancelar uma assinatura imediatamente e faturar qualquer uso medido restante não faturado ou novos itens de fatura de rateio proporcional pendentes, chame o método `cancelNowAndInvoice` na assinatura do usuário:

```php
$user->subscription('default')->cancelNowAndInvoice();
```

Você também pode optar por cancelar a assinatura em um momento específico:

```php
$user->subscription('default')->cancelAt(
    now()->plus(days: 10)
);
```

Por fim, você deve sempre cancelar as assinaturas do usuário antes de excluir o model do usuário associado:

```php
$user->subscription('default')->cancelNow();

$user->delete();
```

<a name="resuming-subscriptions"></a>
### Retomando Assinaturas

Se um cliente cancelou sua assinatura e você quiser retomá-la, pode invocar o método `resume` na assinatura. O cliente ainda deve estar dentro do seu "período de graça" para poder retomar uma assinatura:

```php
$user->subscription('default')->resume();
```

Se o cliente cancelar uma assinatura e depois retomá-la antes que a assinatura tenha expirado completamente, o cliente não será faturado imediatamente. Em vez disso, sua assinatura será reativada e ele será faturado no ciclo de faturamento original.

<a name="subscription-trials"></a>
## Períodos de Teste da Assinatura

<a name="with-payment-method-up-front"></a>
### Com Método de Pagamento desde o Início

Se você quiser oferecer períodos de teste aos seus clientes e ainda coletar informações do método de pagamento desde o início, deve usar o método `trialDays` ao criar suas assinaturas:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default', 'price_monthly')
        ->trialDays(10)
        ->create($request->paymentMethodId);

    // ...
});
```

Esse método definirá a data de término do período de teste no registro da assinatura dentro do banco de dados e instruirá o Stripe a não começar a faturar o cliente até depois dessa data. Ao usar o método `trialDays`, o Cashier substituirá qualquer período de teste padrão configurado para o preço no Stripe.

> [!WARNING]
> Se a assinatura do cliente não for cancelada antes da data de término do período de teste, ele será cobrado assim que o período de teste expirar, portanto certifique-se de notificar seus usuários sobre a data de término do período de teste.

O método `trialUntil` permite fornecer uma instância `DateTime` que especifica quando o período de teste deve terminar:

```php
use Illuminate\Support\Carbon;

$user->newSubscription('default', 'price_monthly')
    ->trialUntil(Carbon::now()->plus(days: 10))
    ->create($paymentMethod);
```

Você pode determinar se um usuário está dentro do seu período de teste usando o método `onTrial` da instância do usuário ou o método `onTrial` da instância da assinatura. Os dois exemplos abaixo são equivalentes:

```php
if ($user->onTrial('default')) {
    // ...
}

if ($user->subscription('default')->onTrial()) {
    // ...
}
```

Você pode usar o método `endTrial` para encerrar imediatamente um período de teste da assinatura:

```php
$user->subscription('default')->endTrial();
```

Para determinar se um período de teste existente expirou, você pode usar os métodos `hasExpiredTrial`:

```php
if ($user->hasExpiredTrial('default')) {
    // ...
}

if ($user->subscription('default')->hasExpiredTrial()) {
    // ...
}
```

<a name="defining-trial-days-in-stripe-cashier"></a>
#### Definindo Dias de Teste no Stripe / Cashier

Você pode escolher definir quantos dias de teste seu preço recebe no painel do Stripe ou sempre passá-los explicitamente usando o Cashier. Se escolher definir os dias de teste do seu preço no Stripe, saiba que novas assinaturas, incluindo novas assinaturas de um cliente que já teve uma assinatura no passado, sempre receberão um período de teste, a menos que você chame explicitamente o método `skipTrial()`.

<a name="without-payment-method-up-front"></a>
### Sem Método de Pagamento desde o Início

Se você quiser oferecer períodos de teste sem coletar as informações do método de pagamento do usuário desde o início, pode definir a coluna `trial_ends_at` no registro do usuário para a data de término do período de teste desejada. Isso normalmente é feito durante o registro do usuário:

```php
use App\Models\User;

$user = User::create([
    // ...
    'trial_ends_at' => now()->plus(days: 10),
]);
```

> [!WARNING]
> Não se esqueça de adicionar um [cast de data](/docs/{{version}}/eloquent-mutators#date-casting) para o atributo `trial_ends_at` dentro da definição da classe do seu modelo faturável.

O Cashier se refere a esse tipo de período de teste como "período de teste genérico", pois ele não está vinculado a nenhuma assinatura existente. O método `onTrial` na instância do modelo faturável retornará `true` se a data atual não tiver passado do valor de `trial_ends_at`:

```php
if ($user->onTrial()) {
    // User is within their trial period...
}
```

Quando estiver pronto para criar uma assinatura real para o usuário, você pode usar o método `newSubscription` como de costume:

```php
$user = User::find(1);

$user->newSubscription('default', 'price_monthly')->create($paymentMethod);
```

Para obter a data de término do período de teste do usuário, você pode usar o método `trialEndsAt`. Esse método retornará uma instância de data Carbon se um usuário estiver em um período de teste ou `null` se não estiver. Você também pode passar um parâmetro opcional de tipo de assinatura se quiser obter a data de término do período de teste de uma assinatura específica diferente da padrão:

```php
if ($user->onTrial()) {
    $trialEndsAt = $user->trialEndsAt('main');
}
```

Você também pode usar o método `onGenericTrial` se quiser saber especificamente que o usuário está dentro do seu período de teste "genérico" e ainda não criou uma assinatura real:

```php
if ($user->onGenericTrial()) {
    // User is within their "generic" trial period...
}
```

<a name="extending-trials"></a>
### Estendendo Períodos de Teste

O método `extendTrial` permite estender o período de teste de uma assinatura depois que ela foi criada. Se o período de teste já expirou e o cliente já está sendo faturado pela assinatura, você ainda pode oferecer a ele um período de teste estendido. O tempo gasto dentro do período de teste será deduzido da próxima fatura do cliente:

```php
use App\Models\User;

$subscription = User::find(1)->subscription('default');

// End the trial 7 days from now...
$subscription->extendTrial(
    now()->plus(days: 7)
);

// Add an additional 5 days to the trial...
$subscription->extendTrial(
    $subscription->trial_ends_at->plus(days: 5)
);
```

<a name="handling-stripe-webhooks"></a>
## Lidando com Webhooks do Stripe

> [!NOTE]
> Você pode usar [a Stripe CLI](https://stripe.com/docs/stripe-cli) para ajudar a testar webhooks durante o desenvolvimento local.

O Stripe pode notificar sua aplicação sobre vários eventos via webhooks. Por padrão, uma rota que aponta para o controlador de webhook do Cashier é registrada automaticamente pelo service provider do Cashier. Esse controlador tratará todas as requisições de webhook recebidas.

Por padrão, o controlador de webhook do Cashier tratará automaticamente o cancelamento de assinaturas que tiveram muitas cobranças com falha (conforme definido nas suas configurações do Stripe), atualizações de clientes, exclusões de clientes, atualizações de assinaturas e alterações de métodos de pagamento; no entanto, como veremos em breve, você pode estender esse controlador para lidar com qualquer evento de webhook do Stripe que desejar.

Para garantir que sua aplicação possa lidar com webhooks do Stripe, configure a URL do webhook no painel de controle do Stripe. Por padrão, o controlador de webhook do Cashier responde ao caminho de URL `/stripe/webhook`. A lista completa de todos os webhooks que você deve habilitar no painel de controle do Stripe é:

- `customer.subscription.created`
- `customer.subscription.updated`
- `customer.subscription.deleted`
- `customer.updated`
- `customer.deleted`
- `payment_method.automatically_updated`
- `invoice.payment_action_required`
- `invoice.payment_succeeded`

Por conveniência, o Cashier inclui um comando Artisan `cashier:webhook`. Esse comando criará um webhook no Stripe que escuta todos os eventos exigidos pelo Cashier:

```shell
php artisan cashier:webhook
```

Por padrão, o webhook criado apontará para a URL definida pela variável de ambiente `APP_URL` e para a rota `cashier.webhook` incluída no Cashier. Você pode fornecer a opção `--url` ao invocar o comando, se quiser usar uma URL diferente:

```shell
php artisan cashier:webhook --url "https://example.com/stripe/webhook"
```

O webhook criado usará a mesma versão da API do Stripe que o Cashier, que é determinada pela versão instalada de `stripe/stripe-php`. Se você quiser usar uma versão diferente do Stripe, pode fornecer a opção `--api-version`:

```shell
php artisan cashier:webhook --api-version="2019-12-03"
```

Depois da criação, o webhook ficará imediatamente ativo. Se você quiser criar o webhook, mas deixá-lo desativado até estar pronto, pode fornecer a opção `--disabled` ao invocar o comando:

```shell
php artisan cashier:webhook --disabled
```

> [!WARNING]
> Proteja as requisições de webhook do Stripe recebidas com o middleware de [verificação de assinatura de webhook](#verifying-webhook-signatures) incluído no Cashier.

<a name="webhooks-csrf-protection"></a>
#### Webhooks e Proteção CSRF

Como os webhooks do Stripe precisam contornar a [proteção CSRF](/docs/{{version}}/csrf) do Laravel, você deve garantir que o Laravel não tente validar o token CSRF para webhooks do Stripe recebidos. Para isso, você deve excluir `stripe/*` da proteção CSRF no arquivo `bootstrap/app.php` da sua aplicação:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'stripe/*',
    ]);
})
```

<a name="defining-webhook-event-handlers"></a>
### Definindo Manipuladores de Eventos de Webhook

O Cashier trata automaticamente cancelamentos de assinatura por cobranças com falha e outros eventos comuns de webhook do Stripe. No entanto, se você tiver eventos de webhook adicionais que queira tratar, pode fazê-lo ouvindo os seguintes eventos despachados pelo Cashier:

- `Laravel\Cashier\Events\WebhookReceived`
- `Laravel\Cashier\Events\WebhookHandled`

Ambos os eventos contêm o payload completo do webhook do Stripe. Por exemplo, se você quiser tratar o webhook `invoice.payment_succeeded`, pode registrar um [listener](/docs/{{version}}/events#defining-listeners) que tratará o evento:

```php
<?php

namespace App\Listeners;

use Laravel\Cashier\Events\WebhookReceived;

class StripeEventListener
{
    /**
     * Handle received Stripe webhooks.
     */
    public function handle(WebhookReceived $event): void
    {
        if ($event->payload['type'] === 'invoice.payment_succeeded') {
            // Handle the incoming event...
        }
    }
}
```

<a name="verifying-webhook-signatures"></a>
### Verificando Assinaturas de Webhook

Para proteger seus webhooks, você pode usar [assinaturas de webhook do Stripe](https://stripe.com/docs/webhooks/signatures). Por conveniência, o Cashier inclui automaticamente um middleware que valida se a requisição de webhook do Stripe recebida é válida.

Para habilitar a verificação de webhook, garanta que a variável de ambiente `STRIPE_WEBHOOK_SECRET` esteja definida no arquivo `.env` da sua aplicação. O `secret` do webhook pode ser obtido no painel da sua conta do Stripe.

<a name="single-charges"></a>
## Cobranças Únicas

<a name="simple-charge"></a>
### Cobrança Simples

Se você quiser fazer uma cobrança única a um cliente usando um identificador de método de pagamento, pode usar o método `charge` em uma instância do modelo faturável. Se precisar coletar dados de pagamento de um cliente antes de processar uma cobrança única, consulte a documentação sobre [Payment Element para Cobranças Únicas](#payment-element-for-single-charges):

```php
use Illuminate\Http\Request;

Route::post('/purchase', function (Request $request) {
    $payment = $request->user()->charge(
        100, $request->paymentMethodId
    );

    // ...
});
```

O método `charge` aceita um array como terceiro argumento, permitindo passar quaisquer opções desejadas à criação do Payment Intent subjacente do Stripe. Mais informações sobre as opções disponíveis ao criar Payment Intents podem ser encontradas na [documentação do Stripe](https://stripe.com/docs/api/payment_intents/create):

```php
$user->charge(100, $paymentMethod, [
    'custom_option' => $value,
]);
```

Você também pode usar o método `charge` sem um cliente ou usuário subjacente. Para isso, invoque o método `charge` em uma nova instância do modelo faturável da sua aplicação:

```php
use App\Models\User;

$payment = (new User)->charge(100, $paymentMethod);
```

O método `charge` lançará uma exceção se a cobrança falhar. Se a cobrança for bem-sucedida, uma instância de `Laravel\Cashier\Payment` será retornada pelo método:

```php
try {
    $payment = $user->charge(100, $paymentMethod);
} catch (Exception $e) {
    // ...
}
```

> [!WARNING]
> O método `charge` aceita o valor do pagamento na menor denominação da moeda usada pela sua aplicação. Por exemplo, se os clientes estiverem pagando em Dólares dos Estados Unidos, os valores devem ser especificados em centavos.

<a name="charge-with-invoice"></a>
### Cobrança com Fatura

Às vezes, você pode precisar fazer uma cobrança única e oferecer uma fatura em PDF ao seu cliente. O método `invoicePrice` permite fazer exatamente isso. Por exemplo, vamos faturar um cliente por cinco camisetas novas:

```php
$user->invoicePrice('price_tshirt', 5);
```

A fatura será cobrada imediatamente do método de pagamento padrão do usuário. O método `invoicePrice` também aceita um array como seu terceiro argumento. Esse array contém as opções de faturamento do item da fatura. O quarto argumento aceito pelo método também é um array que deve conter as opções de faturamento da própria fatura:

```php
$user->invoicePrice('price_tshirt', 5, [
    'discounts' => [
        ['coupon' => 'SUMMER21SALE']
    ],
], [
    'default_tax_rates' => ['txr_id'],
]);
```

Da mesma forma que `invoicePrice`, você pode usar o método `tabPrice` para criar uma cobrança única para vários itens (até 250 itens por fatura), adicionando-os à "conta" do cliente e, em seguida, faturando o cliente. Por exemplo, podemos faturar um cliente por cinco camisetas e duas canecas:

```php
$user->tabPrice('price_tshirt', 5);
$user->tabPrice('price_mug', 2);
$user->invoice();
```

Alternativamente, você pode usar o método `invoiceFor` para fazer uma cobrança "avulsa" do método de pagamento padrão do cliente:

```php
$user->invoiceFor('One Time Fee', 500);
```

Embora o método `invoiceFor` esteja disponível para você usar, recomendamos usar os métodos `invoicePrice` e `tabPrice` com preços pré-definidos. Ao fazer isso, você terá acesso a melhores análises e dados no seu painel do Stripe sobre suas vendas por produto.

> [!WARNING]
> Os métodos `invoice`, `invoicePrice` e `invoiceFor` criarão uma fatura do Stripe que tentará novamente cobranças com falha. Se você não quiser que as faturas tentem novamente cobranças com falha, precisará fechá-las usando a API do Stripe após a primeira cobrança com falha.

<a name="creating-payment-intents"></a>
### Criando Payment Intents

Você pode criar um novo payment intent do Stripe invocando o método `pay` em uma instância do modelo faturável. Chamar esse método criará um payment intent encapsulado em uma instância `Laravel\Cashier\Payment`:

```php
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $payment = $request->user()->pay(
        $request->get('amount')
    );

    return $payment->client_secret;
});
```

Depois de criar o payment intent, você pode retornar o segredo do cliente ao frontend da sua aplicação para que o usuário possa concluir o pagamento no navegador. Para ler mais sobre como construir fluxos completos de pagamento usando payment intents do Stripe, consulte a [documentação do Stripe](https://stripe.com/docs/payments/accept-a-payment?platform=web).

Ao usar o método `pay`, os métodos de pagamento padrão habilitados no seu painel do Stripe estarão disponíveis para o cliente. Alternativamente, se você só quiser permitir alguns métodos de pagamento específicos, pode usar o método `payWith`:

```php
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $payment = $request->user()->payWith(
        $request->get('amount'), ['card', 'bancontact']
    );

    return $payment->client_secret;
});
```

> [!WARNING]
> Os métodos `pay` e `payWith` aceitam o valor do pagamento na menor denominação da moeda usada pela sua aplicação. Por exemplo, se os clientes estiverem pagando em Dólares dos Estados Unidos, os valores devem ser especificados em centavos.

<a name="refunding-charges"></a>
### Reembolsando Cobranças

Se você precisar reembolsar um pagamento do Stripe, pode usar o método `refund`. Esse método aceita o ID do Payment Intent do Stripe como seu primeiro argumento:

```php
$payment = $user->charge(100, $paymentMethodId);

$user->refund($payment->id);
```

<a name="invoices"></a>
## Faturas

<a name="retrieving-invoices"></a>
### Obtendo Faturas

Você pode obter facilmente um array de faturas de um modelo faturável usando o método `invoices`. O método `invoices` retorna uma coleção de instâncias de `Laravel\Cashier\Invoice`:

```php
$invoices = $user->invoices();
```

Se você quiser incluir faturas pendentes nos resultados, pode usar o método `invoicesIncludingPending`:

```php
$invoices = $user->invoicesIncludingPending();
```

Você pode usar o método `findInvoice` para obter uma fatura específica pelo seu ID:

```php
$invoice = $user->findInvoice($invoiceId);
```

<a name="displaying-invoice-information"></a>
#### Exibindo Informações da Fatura

Ao listar as faturas do cliente, você pode usar os métodos da fatura para exibir as informações relevantes da fatura. Por exemplo, você pode querer listar cada fatura em uma tabela, permitindo que o usuário baixe facilmente qualquer uma delas:

```blade
<table>
    @foreach ($invoices as $invoice)
        <tr>
            <td>{{ $invoice->date()->toFormattedDateString() }}</td>
            <td>{{ $invoice->total() }}</td>
            <td><a href="/user/invoice/{{ $invoice->id }}">Download</a></td>
        </tr>
    @endforeach
</table>
```

<a name="upcoming-invoices"></a>
### Faturas Futuras

Para obter a fatura futura de um cliente, você pode usar o método `upcomingInvoice`:

```php
$invoice = $user->upcomingInvoice();
```

Da mesma forma, se o cliente tiver várias assinaturas, você também pode obter a fatura futura de uma assinatura específica:

```php
$invoice = $user->subscription('default')->upcomingInvoice();
```

<a name="previewing-subscription-invoices"></a>
### Visualizando Faturas da Assinatura

Usando o método `previewInvoice`, você pode visualizar uma fatura antes de fazer alterações de preço. Isso permitirá determinar como será a fatura do seu cliente quando uma determinada alteração de preço for feita:

```php
$invoice = $user->subscription('default')->previewInvoice('price_yearly');
```

Você pode passar um array de preços ao método `previewInvoice` para visualizar faturas com vários novos preços:

```php
$invoice = $user->subscription('default')->previewInvoice(['price_yearly', 'price_metered']);
```

<a name="generating-invoice-pdfs"></a>
### Gerando PDFs de Faturas

Antes de gerar PDFs de faturas, você deve usar o Composer para instalar a biblioteca Dompdf, que é o renderizador de faturas padrão do Cashier:

```shell
composer require dompdf/dompdf
```

De dentro de uma rota ou controlador, você pode usar o método `downloadInvoice` para gerar o download em PDF de uma determinada fatura. Esse método gerará automaticamente a resposta HTTP adequada necessária para baixar a fatura:

```php
use Illuminate\Http\Request;

Route::get('/user/invoice/{invoice}', function (Request $request, string $invoiceId) {
    return $request->user()->downloadInvoice($invoiceId);
});
```

Por padrão, todos os dados da fatura são derivados dos dados do cliente e da fatura armazenados no Stripe. O nome do arquivo é baseado no valor de configuração `app.name`. No entanto, você pode personalizar parte desses dados fornecendo um array como segundo argumento ao método `downloadInvoice`. Esse array permite personalizar informações como os detalhes da sua empresa e do produto:

```php
return $request->user()->downloadInvoice($invoiceId, [
    'vendor' => 'Your Company',
    'product' => 'Your Product',
    'street' => 'Main Str. 1',
    'location' => '2000 Antwerp, Belgium',
    'phone' => '+32 499 00 00 00',
    'email' => 'info@example.com',
    'url' => 'https://example.com',
    'vendorVat' => 'BE123456789',
]);
```

O método `downloadInvoice` também permite um nome de arquivo personalizado por meio do seu terceiro argumento. Esse nome de arquivo terá o sufixo `.pdf` adicionado automaticamente:

```php
return $request->user()->downloadInvoice($invoiceId, [], 'my-invoice');
```

<a name="custom-invoice-render"></a>
#### Renderizador de Faturas Personalizado

O Cashier também possibilita usar um renderizador de faturas personalizado. Por padrão, o Cashier usa a implementação `DompdfInvoiceRenderer`, que utiliza a biblioteca PHP [dompdf](https://github.com/dompdf/dompdf) para gerar as faturas do Cashier. No entanto, você pode usar qualquer renderizador desejado implementando a interface `Laravel\Cashier\Contracts\InvoiceRenderer`. Por exemplo, você pode querer renderizar um PDF de fatura usando uma chamada de API a um serviço de terceiros de renderização de PDFs:

```php
use Illuminate\Support\Facades\Http;
use Laravel\Cashier\Contracts\InvoiceRenderer;
use Laravel\Cashier\Invoice;

class ApiInvoiceRenderer implements InvoiceRenderer
{
    /**
     * Renderizar a fatura fornecida e retornar os bytes brutos do PDF
     */
    public function render(Invoice $invoice, array $data = [], array $options = []): string
    {
        $html = $invoice->view($data)->render();

        return Http::get('https://example.com/html-to-pdf', ['html' => $html])->get()->body();
    }
}
```

Depois de implementar o contrato do renderizador de faturas, você deve atualizar o valor de configuração `cashier.invoices.renderer` no arquivo de configuração `config/cashier.php` da sua aplicação. Esse valor de configuração deve ser definido como o nome da classe da sua implementação personalizada do renderizador.

<a name="checkout"></a>
## Checkout

O Cashier Stripe também oferece suporte ao [Stripe Checkout](https://stripe.com/payments/checkout). O Stripe Checkout elimina a dificuldade de implementar páginas personalizadas para aceitar pagamentos, oferecendo uma página de pagamento pré-construída e hospedada.

A documentação a seguir contém informações sobre como começar a usar o Stripe Checkout com o Cashier. Para saber mais sobre o Stripe Checkout, considere também revisar [a documentação própria do Stripe sobre Checkout](https://stripe.com/docs/payments/checkout).

<a name="product-checkouts"></a>
### Checkouts de Produtos

Você pode realizar um checkout para um produto existente criado no seu painel do Stripe usando o método `checkout` em um modelo faturável. O método `checkout` iniciará uma nova sessão do Stripe Checkout. Por padrão, você deve passar um ID de preço do Stripe:

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout('price_tshirt');
});
```

Se necessário, você também pode especificar uma quantidade do produto:

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 15]);
});
```

Quando um cliente visita essa rota, ele será redirecionado à página de Checkout do Stripe. Por padrão, quando um usuário conclui com sucesso uma compra ou a cancela, ele será redirecionado ao local da sua rota `home`, mas você pode especificar URLs de retorno personalizadas usando as opções `success_url` e `cancel_url`:

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 1], [
        'success_url' => route('your-success-route'),
        'cancel_url' => route('your-cancel-route'),
    ]);
});
```

Ao definir sua opção de checkout `success_url`, você pode instruir o Stripe a adicionar o ID da sessão de checkout como parâmetro da query string ao invocar sua URL. Para isso, adicione a string literal `{CHECKOUT_SESSION_ID}` à query string do seu `success_url`. O Stripe substituirá esse marcador de posição pelo ID real da sessão de checkout:

```php
use Illuminate\Http\Request;
use Stripe\Checkout\Session;
use Stripe\Customer;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 1], [
        'success_url' => route('checkout-success').'?session_id={CHECKOUT_SESSION_ID}',
        'cancel_url' => route('checkout-cancel'),
    ]);
});

Route::get('/checkout-success', function (Request $request) {
    $checkoutSession = $request->user()->stripe()->checkout->sessions->retrieve($request->get('session_id'));

    return view('checkout.success', ['checkoutSession' => $checkoutSession]);
})->name('checkout-success');
```

<a name="checkout-promotion-codes"></a>
#### Códigos Promocionais

Por padrão, o Stripe Checkout não permite [códigos promocionais resgatáveis pelo usuário](https://stripe.com/docs/billing/subscriptions/discounts/codes). Felizmente, existe uma maneira fácil de habilitá-los para sua página de Checkout. Para isso, você pode invocar o método `allowPromotionCodes`:

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()
        ->allowPromotionCodes()
        ->checkout('price_tshirt');
});
```

<a name="single-charge-checkouts"></a>
### Checkouts de Cobrança Única

Você também pode realizar uma cobrança simples para um produto avulso que não tenha sido criado no seu painel do Stripe. Para isso, você pode usar o método `checkoutCharge` em um modelo faturável e passar a ele um valor cobrável, um nome de produto e uma quantidade opcional. Quando um cliente visita essa rota, ele será redirecionado à página de Checkout do Stripe:

```php
use Illuminate\Http\Request;

Route::get('/charge-checkout', function (Request $request) {
    return $request->user()->checkoutCharge(1200, 'T-Shirt', 5);
});
```

> [!WARNING]
> Ao usar o método `checkoutCharge`, o Stripe sempre criará um novo produto e preço no seu painel do Stripe. Portanto, recomendamos criar os produtos desde o início no seu painel do Stripe e usar o método `checkout` em vez disso.

<a name="subscription-checkouts"></a>
### Checkouts de Assinatura

> [!WARNING]
> Usar o Stripe Checkout para assinaturas exige habilitar o webhook `customer.subscription.created` no seu painel do Stripe. Esse webhook criará o registro da assinatura no seu banco de dados e armazenará todos os itens de assinatura relevantes.

Você também pode usar o Stripe Checkout para iniciar assinaturas. Depois de definir sua assinatura com os métodos do construtor de assinatura do Cashier, você pode chamar o método `checkout `. Quando um cliente visita essa rota, ele será redirecionado à página de Checkout do Stripe:

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->checkout();
});
```

Assim como nos checkouts de produtos, você pode personalizar as URLs de sucesso e cancelamento:

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->checkout([
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

É claro que você também pode habilitar códigos promocionais para checkouts de assinatura:

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->allowPromotionCodes()
        ->checkout();
});
```

> [!WARNING]
> Infelizmente, o Stripe Checkout não suporta todas as opções de faturamento de assinatura ao iniciar assinaturas. Usar o método `anchorBillingCycleOn` no construtor da assinatura, definir o comportamento de rateio proporcional ou definir o comportamento de pagamento não terá efeito durante as sessões do Stripe Checkout. Consulte a [documentação da API da Sessão do Stripe Checkout](https://stripe.com/docs/api/checkout/sessions/create) para revisar quais parâmetros estão disponíveis.

<a name="stripe-checkout-trial-periods"></a>
#### Stripe Checkout e Períodos de Teste

É claro que você pode definir um período de teste ao construir uma assinatura que será concluída usando o Stripe Checkout:

```php
$checkout = Auth::user()->newSubscription('default', 'price_monthly')
    ->trialDays(3)
    ->checkout();
```

No entanto, o período de teste deve ser de pelo menos 48 horas, que é o tempo mínimo de teste suportado pelo Stripe Checkout.

<a name="stripe-checkout-subscriptions-and-webhooks"></a>
#### Assinaturas e Webhooks

Lembre-se: o Stripe e o Cashier atualizam os status das assinaturas via webhooks, então existe a possibilidade de uma assinatura ainda não estar ativa quando o cliente retornar à aplicação depois de inserir seus dados de pagamento. Para lidar com esse cenário, talvez você queira exibir uma mensagem informando ao usuário que seu pagamento ou assinatura está pendente.

<a name="collecting-tax-ids"></a>
### Coletando IDs Fiscais

O Checkout também suporta coletar o ID Fiscal de um cliente. Para habilitar isso em uma sessão de checkout, invoque o método `collectTaxIds` ao criar a sessão:

```php
$checkout = $user->collectTaxIds()->checkout('price_tshirt');
```

Quando esse método é invocado, uma nova caixa de seleção ficará disponível para o cliente indicar se está comprando como empresa. Se estiver, ele terá a oportunidade de fornecer seu número de ID Fiscal.

> [!NOTE]
> Se você já tiver configurado a [coleta automática de impostos](#tax-configuration) no service provider da sua aplicação, esse recurso será habilitado automaticamente e não há necessidade de invocar o método `collectTaxIds`.

<a name="guest-checkouts"></a>
### Checkouts como Convidado

Usando o método `Checkout::guest`, você pode iniciar sessões de checkout para convidados da sua aplicação que não tenham uma "conta":

```php
use Illuminate\Http\Request;
use Laravel\Cashier\Checkout;

Route::get('/product-checkout', function (Request $request) {
    return Checkout::guest()->create('price_tshirt', [
        'success_url' => route('your-success-route'),
        'cancel_url' => route('your-cancel-route'),
    ]);
});
```

Da mesma forma que ao criar sessões de checkout para usuários existentes, você pode utilizar métodos adicionais disponíveis na instância `Laravel\Cashier\CheckoutBuilder` para personalizar a sessão de checkout como convidado:

```php
use Illuminate\Http\Request;
use Laravel\Cashier\Checkout;

Route::get('/product-checkout', function (Request $request) {
    return Checkout::guest()
        ->withPromotionCode('promo-code')
        ->create('price_tshirt', [
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

Depois que um checkout como convidado for concluído, o Stripe pode despachar um evento de webhook `checkout.session.completed`, portanto certifique-se de [configurar seu webhook do Stripe](https://dashboard.stripe.com/webhooks) para realmente enviar esse evento à sua aplicação. Depois que o webhook for habilitado no painel do Stripe, você pode [tratá-lo com o Cashier](#handling-stripe-webhooks). O objeto contido no payload do webhook será um [objeto de checkout](https://stripe.com/docs/api/checkout/sessions/object) que você pode inspecionar para atender ao pedido do seu cliente.

<a name="handling-failed-payments"></a>
## Lidando com Pagamentos com Falha

Às vezes, pagamentos de assinaturas ou cobranças únicas podem falhar. Quando isso acontece, o Cashier lançará uma exceção `Laravel\Cashier\Exceptions\IncompletePayment` que informa que isso ocorreu. Depois de capturar essa exceção, você tem duas opções de como prosseguir.

Primeiro, você pode redirecionar seu cliente à página dedicada de confirmação de pagamento incluída no Cashier. Essa página já tem uma rota nomeada associada registrada pelo service provider do Cashier. Assim, você pode capturar a exceção `IncompletePayment` e redirecionar o usuário à página de confirmação de pagamento:

```php
use Laravel\Cashier\Exceptions\IncompletePayment;

try {
    $subscription = $user->newSubscription('default', 'price_monthly')
        ->create($paymentMethod);
} catch (IncompletePayment $exception) {
    return redirect()->route(
        'cashier.payment',
        [$exception->payment->id, 'redirect' => route('home')]
    );
}
```

Na página de confirmação de pagamento, o cliente deverá inserir novamente as informações do seu cartão de crédito e executar quaisquer ações adicionais exigidas pelo Stripe, como a confirmação "3D Secure". Depois de confirmar o pagamento, o usuário será redirecionado à URL fornecida pelo parâmetro `redirect` especificado acima. No redirecionamento, as variáveis da query string `message` (string) e `success` (inteiro) serão adicionadas à URL. A página de pagamento atualmente suporta os seguintes tipos de método de pagamento:

<div class="content-list" markdown="1">

- Cartões de Crédito
- Alipay
- Bancontact
- BECS Direct Debit
- EPS
- Giropay
- iDEAL
- SEPA Direct Debit

</div>

Alternativamente, você pode permitir que o Stripe cuide da confirmação do pagamento para você. Nesse caso, em vez de redirecionar à página de confirmação de pagamento, você pode [configurar os e-mails automáticos de faturamento do Stripe](https://dashboard.stripe.com/account/billing/automatic) no seu painel do Stripe. No entanto, se uma exceção `IncompletePayment` for capturada, você ainda deve informar ao usuário que ele receberá um e-mail com mais instruções de confirmação de pagamento.

Exceções de pagamento podem ser lançadas pelos seguintes métodos: `charge`, `invoiceFor` e `invoice` em models que usam a trait `Billable`. Ao interagir com assinaturas, o método `create` no `SubscriptionBuilder`, e os métodos `incrementAndInvoice` e `swapAndInvoice` nos models `Subscription` e `SubscriptionItem` podem lançar exceções de pagamento incompleto.

Determinar se uma assinatura existente tem um pagamento incompleto pode ser feito usando o método `hasIncompletePayment` no modelo faturável ou em uma instância de assinatura:

```php
if ($user->hasIncompletePayment('default')) {
    // ...
}

if ($user->subscription('default')->hasIncompletePayment()) {
    // ...
}
```

Você pode derivar o status específico de um pagamento incompleto inspecionando a propriedade `payment` na instância da exceção:

```php
use Laravel\Cashier\Exceptions\IncompletePayment;

try {
    $user->charge(1000, 'pm_card_threeDSecure2Required');
} catch (IncompletePayment $exception) {
    // Get the payment intent status...
    $exception->payment->status;

    // Verificar condições específicas
    if ($exception->payment->requiresPaymentMethod()) {
        // ...
    } elseif ($exception->payment->requiresConfirmation()) {
        // ...
    }
}
```

<a name="confirming-payments"></a>
### Confirmando Pagamentos

Alguns métodos de pagamento exigem dados adicionais para confirmar pagamentos. Por exemplo, métodos de pagamento SEPA exigem dados adicionais de "mandato" durante o processo de pagamento. Você pode fornecer esses dados ao Cashier usando o método `withPaymentConfirmationOptions`:

```php
$subscription->withPaymentConfirmationOptions([
    'mandate_data' => '...',
])->swap('price_xxx');
```

Você pode consultar a [documentação da API do Stripe](https://stripe.com/docs/api/payment_intents/confirm) para revisar todas as opções aceitas ao confirmar pagamentos.

<a name="strong-customer-authentication"></a>
## Autenticação Forte do Cliente

Se sua empresa ou um dos seus clientes estiver baseado na Europa, você precisará cumprir os regulamentos de Autenticação Forte do Cliente (SCA) da UE. Esses regulamentos foram impostos em setembro de 2019 pela União Europeia para prevenir fraudes em pagamentos. Felizmente, o Stripe e o Cashier estão preparados para criar aplicações em conformidade com o SCA.

> [!NOTE]
> Antes de começar, revise [o guia do Stripe sobre PSD2 e SCA](https://stripe.com/guides/strong-customer-authentication) e sua [documentação sobre as novas APIs de SCA](https://stripe.com/docs/strong-customer-authentication).

<a name="payments-requiring-additional-confirmation"></a>
### Pagamentos que Exigem Confirmação Adicional

Os regulamentos de SCA frequentemente exigem verificação extra para confirmar e processar um pagamento. Quando isso acontece, o Cashier lançará uma exceção `Laravel\Cashier\Exceptions\IncompletePayment` que informa que verificação extra é necessária. Mais informações sobre como tratar essas exceções podem ser encontradas na documentação sobre [lidar com pagamentos com falha](#handling-failed-payments).

As telas de confirmação de pagamento apresentadas pelo Stripe ou pelo Cashier podem ser adaptadas ao fluxo de pagamento de um banco ou emissor de cartão específico e podem incluir confirmação adicional do cartão, uma pequena cobrança temporária, autenticação em dispositivo separado ou outras formas de verificação.

<a name="incomplete-and-past-due-state"></a>
#### Estado Incompleto e em Atraso

Quando um pagamento precisa de confirmação adicional, a assinatura permanecerá em estado `incomplete` ou `past_due`, conforme indicado pela sua coluna `stripe_status` do banco de dados. O Cashier ativará automaticamente a assinatura do cliente assim que a confirmação do pagamento for concluída e sua aplicação for notificada pelo Stripe via webhook sobre sua conclusão.

Para mais informações sobre os estados `incomplete` e `past_due`, consulte [nossa documentação adicional sobre esses estados](#incomplete-and-past-due-status).

<a name="off-session-payment-notifications"></a>
### Notificações de Pagamento Fora da Sessão

Como os regulamentos de SCA exigem que os clientes verifiquem ocasionalmente seus dados de pagamento mesmo enquanto sua assinatura está ativa, o Cashier pode enviar uma notificação ao cliente quando a confirmação de pagamento fora da sessão for exigida. Por exemplo, isso pode ocorrer quando uma assinatura está sendo renovada. A notificação de pagamento do Cashier pode ser habilitada definindo a variável de ambiente `CASHIER_PAYMENT_NOTIFICATION` como uma classe de notificação. Por padrão, essa notificação está desativada. É claro que o Cashier inclui uma classe de notificação que você pode usar para esse fim, mas você é livre para fornecer sua própria classe de notificação, se desejar:

```ini
CASHIER_PAYMENT_NOTIFICATION=Laravel\Cashier\Notifications\ConfirmPayment
```

Para garantir que as notificações de confirmação de pagamento fora da sessão sejam entregues, verifique se [os webhooks do Stripe estão configurados](#handling-stripe-webhooks) para sua aplicação e se o webhook `invoice.payment_action_required` está habilitado no seu painel do Stripe. Além disso, seu model `Billable` também deve usar a trait `Illuminate\Notifications\Notifiable` do Laravel.

> [!WARNING]
> As notificações serão enviadas mesmo quando os clientes estiverem fazendo manualmente um pagamento que exige confirmação adicional. Infelizmente, não há como o Stripe saber se o pagamento foi feito manualmente ou "fora da sessão". Mas o cliente simplesmente verá uma mensagem "Pagamento Bem-sucedido" se visitar a página de pagamento depois de já ter confirmado seu pagamento. O cliente não poderá confirmar acidentalmente o mesmo pagamento duas vezes e incorrer em uma segunda cobrança acidental.

<a name="stripe-sdk"></a>
## Stripe SDK

Muitos dos objetos do Cashier são wrappers em torno de objetos do SDK do Stripe. Se você quiser interagir diretamente com os objetos do Stripe, pode obtê-los convenientemente usando o método `asStripe`:

```php
$stripeSubscription = $subscription->asStripeSubscription();

$stripeSubscription->application_fee_percent = 5;

$stripeSubscription->save();
```

Você também pode usar o método `updateStripeSubscription` para atualizar diretamente uma assinatura do Stripe:

```php
$subscription->updateStripeSubscription(['application_fee_percent' => 5]);
```

Você pode invocar o método `stripe` na classe `Cashier` se quiser usar diretamente o cliente `Stripe\StripeClient`. Por exemplo, você pode usar esse método para acessar a instância `StripeClient` e obter uma lista de preços da sua conta do Stripe:

```php
use Laravel\Cashier\Cashier;

$prices = Cashier::stripe()->prices->all();
```

<a name="testing"></a>
## Testes

Ao testar uma aplicação que usa o Cashier, você pode mockar as requisições HTTP reais à API do Stripe; no entanto, isso exige reimplementar parcialmente o próprio comportamento do Cashier. Portanto, recomendamos permitir que seus testes acessem a API real do Stripe. Embora isso seja mais lento, oferece mais confiança de que sua aplicação está funcionando como esperado, e quaisquer testes lentos podem ser colocados em seu próprio grupo de testes do Pest / PHPUnit.

Ao testar, lembre-se de que o próprio Cashier já tem uma excelente suíte de testes, portanto você deve focar apenas em testar o fluxo de assinatura e pagamento da sua própria aplicação, e não todos os comportamentos subjacentes do Cashier.

Para começar, adicione a versão de **testes** do seu segredo do Stripe ao seu arquivo `phpunit.xml`:

```xml
<env name="STRIPE_SECRET" value="sk_test_<your-key>"/>
```

Agora, sempre que você interagir com o Cashier durante os testes, ele enviará requisições reais de API ao seu ambiente de testes do Stripe. Por conveniência, você deve pré-preencher sua conta de testes do Stripe com assinaturas / preços que poderá usar durante os testes.

> [!NOTE]
> Para testar uma variedade de cenários de faturamento, como recusas e falhas de cartão de crédito, você pode usar a ampla gama de [números e tokens de cartão para testes](https://stripe.com/docs/testing) fornecida pelo Stripe.
