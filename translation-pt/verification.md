# Verificação de E-mail

- [Introdução](#introduction)
    - [Preparação do Modelo](#model-preparation)
    - [Preparação do Banco de Dados](#database-preparation)
- [Roteamento](#verification-routing)
    - [O Aviso de Verificação de E-mail](#the-email-verification-notice)
    - [O Manipulador de Verificação de E-mail](#the-email-verification-handler)
    - [Reenviando o E-mail de Verificação](#resending-the-verification-email)
    - [Protegendo Rotas](#protecting-routes)
- [Personalização](#customization)
- [Eventos](#events)

<a name="introduction"></a>
## Introdução

Muitas aplicações web exigem que os usuários verifiquem seus endereços de e-mail antes de usar a aplicação. Em vez de obrigar você a reimplementar esse recurso manualmente em cada aplicação que criar, o Laravel oferece serviços integrados convenientes para enviar e verificar requisições de verificação de e-mail.

> [!NOTE]
> Quer começar rápido? Instale um dos [kits iniciais de aplicação Laravel](/docs/{{version}}/starter-kits) em uma aplicação Laravel nova. Os kits iniciais cuidarão de criar toda a estrutura do seu sistema de autenticação, incluindo suporte à verificação de e-mail.

<a name="model-preparation"></a>
### Preparação do Modelo

Antes de começar, verifique se o seu modelo `App\Models\User` implementa o contrato `Illuminate\Contracts\Auth\MustVerifyEmail`:

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable implements MustVerifyEmail
{
    use Notifiable;

    // ...
}
```

Depois que essa interface for adicionada ao seu modelo, os usuários recém-registrados receberão automaticamente um e-mail contendo um link de verificação de e-mail. Isso acontece de forma transparente porque o Laravel registra automaticamente o [listener](/docs/{{version}}/events) `Illuminate\Auth\Listeners\SendEmailVerificationNotification` para o evento `Illuminate\Auth\Events\Registered`.

Se você estiver implementando o registro manualmente na sua aplicação em vez de usar [um kit inicial](/docs/{{version}}/starter-kits), certifique-se de despachar o evento `Illuminate\Auth\Events\Registered` depois que o registro do usuário for concluído com sucesso:

```php
use Illuminate\Auth\Events\Registered;

event(new Registered($user));
```

<a name="database-preparation"></a>
### Preparação do Banco de Dados

Em seguida, sua tabela `users` deve conter uma coluna `email_verified_at` para armazenar a data e hora em que o endereço de e-mail do usuário foi verificado. Normalmente, isso já está incluído na migração padrão `0001_01_01_000000_create_users_table.php` do banco de dados do Laravel.

<a name="verification-routing"></a>
## Roteamento

Para implementar corretamente a verificação de e-mail, três rotas precisarão ser definidas. Primeiro, será necessária uma rota para exibir um aviso ao usuário informando que ele deve clicar no link de verificação de e-mail contido no e-mail de verificação que o Laravel enviou após o registro.

Segundo, será necessária uma rota para tratar as requisições geradas quando o usuário clica no link de verificação de e-mail no e-mail.

Terceiro, será necessária uma rota para reenviar um link de verificação caso o usuário perca acidentalmente o primeiro link de verificação.

<a name="the-email-verification-notice"></a>
### O Aviso de Verificação de E-mail

Como mencionado anteriormente, uma rota deve ser definida para retornar uma view que instrua o usuário a clicar no link de verificação de e-mail que o Laravel enviou para ele após o registro. Essa view será exibida aos usuários quando eles tentarem acessar outras partes da aplicação sem antes verificar seu endereço de e-mail. Lembre-se: o link é enviado automaticamente por e-mail ao usuário, desde que o seu modelo `App\Models\User` implemente a interface `MustVerifyEmail`:

```php
Route::get('/email/verify', function () {
    return view('auth.verify-email');
})->middleware('auth')->name('verification.notice');
```

A rota que retorna o aviso de verificação de e-mail deve ser nomeada `verification.notice`. É importante que a rota receba exatamente esse nome, pois o middleware `verified` [incluído no Laravel](#protecting-routes) redirecionará automaticamente para esse nome de rota se um usuário não tiver verificado seu endereço de e-mail.

> [!NOTE]
> Ao implementar manualmente a verificação de e-mail, você precisará definir você mesmo o conteúdo da view do aviso de verificação. Se você quiser uma criação de estrutura que inclua todas as views necessárias de autenticação e verificação, confira os [kits iniciais de aplicação Laravel](/docs/{{version}}/starter-kits).

<a name="the-email-verification-handler"></a>
### O Manipulador de Verificação de E-mail

Em seguida, precisamos definir uma rota que tratará as requisições geradas quando o usuário clicar no link de verificação de e-mail enviado para ele. Essa rota deve ser nomeada `verification.verify` e receber os middlewares `auth` e `signed`:

```php
use Illuminate\Foundation\Auth\EmailVerificationRequest;

Route::get('/email/verify/{id}/{hash}', function (EmailVerificationRequest $request) {
    $request->fulfill();

    return redirect('/home');
})->middleware(['auth', 'signed'])->name('verification.verify');
```

Antes de continuar, vamos analisar essa rota mais de perto. Primeiro, você notará que estamos usando um tipo de requisição `EmailVerificationRequest` em vez da instância típica de `Illuminate\Http\Request`. O `EmailVerificationRequest` é uma [requisição de formulário](/docs/{{version}}/validation#form-request-validation) que já vem incluída no Laravel. Essa requisição cuidará automaticamente da validação dos parâmetros `id` e `hash` da requisição.

Em seguida, podemos prosseguir diretamente para chamar o método `fulfill` na requisição. Esse método chamará o método `markEmailAsVerified` no usuário autenticado e despachará o evento `Illuminate\Auth\Events\Verified`. O método `markEmailAsVerified` está disponível para o modelo padrão `App\Models\User` por meio da classe base `Illuminate\Foundation\Auth\User`. Depois que o endereço de e-mail do usuário tiver sido verificado, você pode redirecioná-lo para onde quiser.

<a name="resending-the-verification-email"></a>
### Reenviando o E-mail de Verificação

Às vezes, um usuário pode extraviar ou excluir acidentalmente o e-mail de verificação do endereço de e-mail. Para atender a essa situação, talvez você queira definir uma rota que permita ao usuário solicitar o reenvio do e-mail de verificação. Você pode então fazer uma requisição a essa rota colocando um simples botão de envio de formulário dentro da sua [view do aviso de verificação](#the-email-verification-notice):

```php
use Illuminate\Http\Request;

Route::post('/email/verification-notification', function (Request $request) {
    $request->user()->sendEmailVerificationNotification();

    return back()->with('message', 'Verification link sent!');
})->middleware(['auth', 'throttle:6,1'])->name('verification.send');
```

<a name="protecting-routes"></a>
### Protegendo Rotas

Os [middlewares de rota](/docs/{{version}}/middleware) podem ser usados para permitir que apenas usuários verificados acessem uma determinada rota. O Laravel inclui um [alias de middleware](/docs/{{version}}/middleware#middleware-aliases) `verified`, que é um alias para a classe de middleware `Illuminate\Auth\Middleware\EnsureEmailIsVerified`. Como esse alias já é registrado automaticamente pelo Laravel, tudo o que você precisa fazer é anexar o middleware `verified` a uma definição de rota. Normalmente, esse middleware é combinado com o middleware `auth`:

```php
Route::get('/profile', function () {
    // Only verified users may access this route...
})->middleware(['auth', 'verified']);
```

Se um usuário não verificado tentar acessar uma rota à qual esse middleware foi atribuído, ele será redirecionado automaticamente para a [rota nomeada](/docs/{{version}}/routing#named-routes) `verification.notice`.

<a name="customization"></a>
## Personalização

<a name="verification-email-customization"></a>
#### Personalização do E-mail de Verificação

Embora a notificação padrão de verificação de e-mail deva atender aos requisitos da maioria das aplicações, o Laravel permite que você personalize como a mensagem de e-mail de verificação é construída.

Para começar, passe um closure para o método `toMailUsing` fornecido pela notificação `Illuminate\Auth\Notifications\VerifyEmail`. O closure receberá a instância do modelo notificável que está recebendo a notificação, bem como a URL assinada de verificação de e-mail que o usuário deve acessar para verificar seu endereço de e-mail. O closure deve retornar uma instância de `Illuminate\Notifications\Messages\MailMessage`. Normalmente, você deve chamar o método `toMailUsing` a partir do método `boot` da classe `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Auth\Notifications\VerifyEmail;
use Illuminate\Notifications\Messages\MailMessage;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    // ...

    VerifyEmail::toMailUsing(function (object $notifiable, string $url) {
        return (new MailMessage)
            ->subject('Verify Email Address')
            ->line('Click the button below to verify your email address.')
            ->action('Verify Email Address', $url);
    });
}
```

> [!NOTE]
> Para saber mais sobre notificações por e-mail, consulte a [documentação de notificações por e-mail](/docs/{{version}}/notifications#mail-notifications).

<a name="events"></a>
## Eventos

Ao usar os [kits iniciais de aplicação Laravel](/docs/{{version}}/starter-kits), o Laravel despacha um [evento](/docs/{{version}}/events) `Illuminate\Auth\Events\Verified` durante o processo de verificação de e-mail. Se você estiver tratando manualmente a verificação de e-mail da sua aplicação, talvez queira despachar manualmente esses eventos após a conclusão da verificação.
