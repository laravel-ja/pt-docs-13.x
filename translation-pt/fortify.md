# Laravel Fortify

- [Introdução](#introduction)
    - [O que é o Fortify?](#what-is-fortify)
    - [Quando devo usar o Fortify?](#when-should-i-use-fortify)
- [Instalação](#installation)
    - [Recursos do Fortify](#fortify-features)
    - [Desativando Views](#disabling-views)
- [Autenticação](#authentication)
    - [Personalizando a Autenticação de Usuário](#customizing-user-authentication)
    - [Personalizando o Pipeline de Autenticação](#customizing-the-authentication-pipeline)
    - [Personalizando Redirecionamentos](#customizing-authentication-redirects)
- [Autenticação de Dois Fatores](#two-factor-authentication)
    - [Ativando a Autenticação de Dois Fatores](#enabling-two-factor-authentication)
    - [Autenticando com Autenticação de Dois Fatores](#authenticating-with-two-factor-authentication)
    - [Desativando a Autenticação de Dois Fatores](#disabling-two-factor-authentication)
- [Passkeys](#passkeys)
    - [Ativando Passkeys](#enabling-passkeys)
    - [Cliente JavaScript](#passkeys-javascript-client)
    - [Autenticando com Passkeys](#authenticating-with-passkeys)
    - [Confirmando a Senha com Passkeys](#confirming-password-with-passkeys)
    - [Registrando Passkeys](#registering-passkeys)
    - [Excluindo Passkeys](#deleting-passkeys)
- [Registro](#registration)
    - [Personalizando o Registro](#customizing-registration)
- [Redefinição de Senha](#password-reset)
    - [Solicitando um Link de Redefinição de Senha](#requesting-a-password-reset-link)
    - [Redefinindo a Senha](#resetting-the-password)
    - [Personalizando Redefinições de Senha](#customizing-password-resets)
- [Verificação de E-mail](#email-verification)
    - [Protegendo Rotas](#protecting-routes)
- [Confirmação de Senha](#password-confirmation)

<a name="introduction"></a>
## Introdução

[Laravel Fortify](https://github.com/laravel/fortify) é uma implementação de backend de autenticação agnóstica em relação ao frontend para Laravel. O Fortify registra as rotas e os controladores necessários para implementar todos os recursos de autenticação do Laravel, incluindo login, registro, redefinição de senha, verificação de e-mail e muito mais. Depois de instalar o Fortify, você pode executar o comando Artisan `route:list` para ver as rotas registradas pelo Fortify.

Como o Fortify não fornece sua própria interface de usuário, ele foi feito para ser usado em conjunto com a sua própria interface de usuário, que faz requisições às rotas registradas por ele. Discutiremos exatamente como fazer requisições a essas rotas no restante desta documentação.

> [!NOTE]
> Lembre-se: o Fortify é um pacote feito para dar a você um impulso inicial na implementação dos recursos de autenticação do Laravel. **Você não é obrigado a usá-lo.** Você é sempre livre para interagir manualmente com os serviços de autenticação do Laravel seguindo a documentação disponível em [autenticação](/docs/{{version}}/authentication), [redefinição de senha](/docs/{{version}}/passwords) e [verificação de e-mail](/docs/{{version}}/verification).

<a name="what-is-fortify"></a>
### O que é o Fortify?

Como mencionado anteriormente, o Laravel Fortify é uma implementação de backend de autenticação agnóstica em relação ao frontend para Laravel. O Fortify registra as rotas e os controladores necessários para implementar todos os recursos de autenticação do Laravel, incluindo login, registro, redefinição de senha, verificação de e-mail e muito mais.

**Você não é obrigado a usar o Fortify para usar os recursos de autenticação do Laravel.** Você é sempre livre para interagir manualmente com os serviços de autenticação do Laravel seguindo a documentação disponível em [autenticação](/docs/{{version}}/authentication), [redefinição de senha](/docs/{{version}}/passwords) e [verificação de e-mail](/docs/{{version}}/verification).

Se você é novo no Laravel, talvez queira explorar [nossos kits iniciais de aplicação](/docs/{{version}}/starter-kits). Os kits iniciais de aplicação do Laravel usam o Fortify internamente para fornecer a estrutura de autenticação da sua aplicação, incluindo uma interface de usuário construída com [Tailwind CSS](https://tailwindcss.com). Isso permite que você estude e se familiarize com os recursos de autenticação do Laravel.

O Laravel Fortify essencialmente pega as rotas e os controladores dos nossos kits iniciais de aplicação e os oferece como um pacote que não inclui uma interface de usuário. Isso permite que você ainda crie rapidamente a estrutura da implementação de backend da camada de autenticação da sua aplicação, sem ficar preso a opiniões particulares sobre o frontend.

<a name="when-should-i-use-fortify"></a>
### Quando devo usar o Fortify?

Você pode estar se perguntando quando é apropriado usar o Laravel Fortify. Primeiro, se você estiver usando um dos [kits iniciais de aplicação](/docs/{{version}}/starter-kits) do Laravel, você não precisa instalar o Laravel Fortify, pois todos os kits iniciais de aplicação do Laravel usam o Fortify e já fornecem uma implementação completa de autenticação.

Se você não estiver usando um kit inicial de aplicação e a sua aplicação precisar de recursos de autenticação, você tem duas opções: implementar manualmente os recursos de autenticação da sua aplicação ou usar o Laravel Fortify para fornecer a implementação de backend desses recursos.

Se você optar por instalar o Fortify, a sua interface de usuário fará requisições às rotas de autenticação do Fortify detalhadas nesta documentação para autenticar e registrar usuários.

Se você optar por interagir manualmente com os serviços de autenticação do Laravel em vez de usar o Fortify, você pode fazer isso seguindo a documentação disponível em [autenticação](/docs/{{version}}/authentication), [redefinição de senha](/docs/{{version}}/passwords) e [verificação de e-mail](/docs/{{version}}/verification).

<a name="laravel-fortify-and-laravel-sanctum"></a>
#### Laravel Fortify e Laravel Sanctum

Alguns desenvolvedores ficam confusos quanto à diferença entre [Laravel Sanctum](/docs/{{version}}/sanctum) e o Laravel Fortify. Como os dois pacotes resolvem dois problemas diferentes, mas relacionados, o Laravel Fortify e o Laravel Sanctum não são pacotes mutuamente exclusivos nem concorrentes.

O Laravel Sanctum se preocupa apenas com o gerenciamento de tokens de API e a autenticação de usuários existentes usando cookies de sessão ou tokens. O Sanctum não fornece nenhuma rota que trate de registro de usuários, redefinição de senha, etc.

Se você estiver tentando construir manualmente a camada de autenticação de uma aplicação que oferece uma API ou que serve como backend para uma aplicação de página única, é totalmente possível que você utilize tanto o Laravel Fortify (para registro de usuários, redefinição de senha, etc.) quanto o Laravel Sanctum (gerenciamento de tokens de API, autenticação por sessão).

<a name="installation"></a>
## Instalação

Para começar, instale o Fortify usando o gerenciador de pacotes Composer:

```shell
composer require laravel/fortify
```

Em seguida, publique os recursos do Fortify usando o comando Artisan `fortify:install`:

```shell
php artisan fortify:install
```

Esse comando publicará as actions do Fortify no diretório `app/Actions` da sua aplicação, que será criado caso não exista. Além disso, o `FortifyServiceProvider`, o arquivo de configuração e todas as migrações de banco de dados necessárias serão publicados.

Em seguida, você deve migrar o seu banco de dados:

```shell
php artisan migrate
```

<a name="fortify-features"></a>
### Recursos do Fortify

O arquivo de configuração `fortify` contém um array de configuração `features`. Esse array define quais rotas / recursos de backend o Fortify exporá por padrão. Recomendamos que você ative apenas os recursos a seguir, que são os recursos básicos de autenticação fornecidos pela maioria das aplicações Laravel:

```php
'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),
],
```

<a name="disabling-views"></a>
### Desativando Views

Por padrão, o Fortify define rotas destinadas a retornar views, como uma tela de login ou uma tela de registro. No entanto, se você estiver construindo uma aplicação de página única orientada a JavaScript, talvez você não precise dessas rotas. Por esse motivo, você pode desativar essas rotas completamente definindo o valor de configuração `views` dentro do arquivo de configuração `config/fortify.php` da sua aplicação como `false`:

```php
'views' => false,
```

<a name="disabling-views-and-password-reset"></a>
#### Desativando Views e Redefinição de Senha

Se você optar por desativar as views do Fortify e for implementar recursos de redefinição de senha para a sua aplicação, você ainda deve definir uma rota chamada `password.reset` que seja responsável por exibir a view de "redefinição de senha" da sua aplicação. Isso é necessário porque a notificação `Illuminate\Auth\Notifications\ResetPassword` do Laravel gerará a URL de redefinição de senha por meio da rota nomeada `password.reset`.

<a name="authentication"></a>
## Autenticação

Para começar, precisamos instruir o Fortify sobre como retornar a nossa view de "login". Lembre-se: o Fortify é uma biblioteca de autenticação headless. Se você quiser uma implementação de frontend dos recursos de autenticação do Laravel já concluída para você, você deve usar um [kit inicial de aplicação](/docs/{{version}}/starter-kits).

Toda a lógica de renderização da view de autenticação pode ser personalizada usando os métodos apropriados disponíveis por meio da classe `Laravel\Fortify\Fortify`. Normalmente, você deve chamar esse método a partir do método `boot` da classe `App\Providers\FortifyServiceProvider` da sua aplicação. O Fortify cuidará de definir a rota `/login` que retorna essa view:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Fortify::loginView(function () {
        return view('auth.login');
    });

    // ...
}
```

Seu template de login deve incluir um formulário que faça uma requisição POST para `/login`. O endpoint `/login` espera uma string `email` / `username` e uma `password`. O nome do campo de e-mail / nome de usuário deve corresponder ao valor `username` dentro do arquivo de configuração `config/fortify.php`. Além disso, um campo booleano `remember` pode ser fornecido para indicar que o usuário gostaria de usar a funcionalidade "lembre-me" fornecida pelo Laravel.

Se a tentativa de login for bem-sucedida, o Fortify redirecionará você para a URI configurada por meio da opção de configuração `home` dentro do arquivo de configuração `fortify` da sua aplicação. Se a requisição de login foi uma requisição XHR, uma resposta HTTP 200 será retornada.

Se a requisição não for bem-sucedida, o usuário será redirecionado de volta para a tela de login e os erros de validação estarão disponíveis para você por meio da variável compartilhada `$errors` [variável de template Blade](/docs/{{version}}/validation#quick-displaying-the-validation-errors). Ou, no caso de uma requisição XHR, os erros de validação serão retornados com a resposta HTTP 422.

<a name="customizing-user-authentication"></a>
### Personalizando a Autenticação de Usuário

O Fortify recuperará e autenticará automaticamente o usuário com base nas credenciais fornecidas e no guard de autenticação configurado para a sua aplicação. No entanto, às vezes você pode desejar controle total sobre como as credenciais de login são autenticadas e como os usuários são recuperados. Felizmente, o Fortify permite que você faça isso facilmente usando o método `Fortify::authenticateUsing`.

Esse método aceita uma closure que recebe a requisição HTTP recebida. A closure é responsável por validar as credenciais de login anexadas à requisição e retornar a instância de usuário associada. Se as credenciais forem inválidas ou nenhum usuário puder ser encontrado, `null` ou `false` deve ser retornado pela closure. Normalmente, esse método deve ser chamado a partir do método `boot` do seu `FortifyServiceProvider`:

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Laravel\Fortify\Fortify;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Fortify::authenticateUsing(function (Request $request) {
        $user = User::where('email', $request->email)->first();

        if ($user &&
            Hash::check($request->password, $user->password)) {
            return $user;
        }
    });

    // ...
}
```

<a name="authentication-guard"></a>
#### Guard de Autenticação

Você pode personalizar o guard de autenticação usado pelo Fortify dentro do arquivo de configuração `fortify` da sua aplicação. No entanto, você deve garantir que o guard configurado seja uma implementação de `Illuminate\Contracts\Auth\StatefulGuard`. Se você estiver tentando usar o Laravel Fortify para autenticar uma SPA, você deve usar o guard `web` padrão do Laravel em combinação com o [Laravel Sanctum](https://laravel.com/docs/sanctum).

<a name="customizing-the-authentication-pipeline"></a>
### Personalizando o Pipeline de Autenticação

O Laravel Fortify autentica requisições de login por meio de um pipeline de classes invocáveis. Se você quiser, você pode definir um pipeline personalizado de classes pelas quais as requisições de login devem passar. Cada classe deve ter um método `__invoke` que recebe a instância de `Illuminate\Http\Request` e, assim como [middleware](/docs/{{version}}/middleware), uma variável `$next` que é invocada para passar a requisição para a próxima classe no pipeline.

Para definir o seu pipeline personalizado, você pode usar o método `Fortify::authenticateThrough`. Esse método aceita uma closure que deve retornar o array de classes pelas quais a requisição de login deve passar. Normalmente, esse método deve ser chamado a partir do método `boot` da classe `App\Providers\FortifyServiceProvider` da sua aplicação.

O exemplo abaixo contém a definição do pipeline padrão que você pode usar como ponto de partida ao fazer as suas próprias modificações:

```php
use Laravel\Fortify\Actions\AttemptToAuthenticate;
use Laravel\Fortify\Actions\CanonicalizeUsername;
use Laravel\Fortify\Actions\EnsureLoginIsNotThrottled;
use Laravel\Fortify\Actions\PrepareAuthenticatedSession;
use Laravel\Fortify\Actions\RedirectIfTwoFactorAuthenticatable;
use Laravel\Fortify\Features;
use Laravel\Fortify\Fortify;
use Illuminate\Http\Request;

Fortify::authenticateThrough(function (Request $request) {
    return array_filter([
            config('fortify.limiters.login') ? null : EnsureLoginIsNotThrottled::class,
            config('fortify.lowercase_usernames') ? CanonicalizeUsername::class : null,
            Features::enabled(Features::twoFactorAuthentication()) ? RedirectIfTwoFactorAuthenticatable::class : null,
            AttemptToAuthenticate::class,
            PrepareAuthenticatedSession::class,
    ]);
});
```

#### Limitação de Taxa de Autenticação

Por padrão, o Fortify limitará a taxa das tentativas de autenticação usando o middleware `EnsureLoginIsNotThrottled`. Esse middleware limita a taxa de tentativas exclusivas por combinação de nome de usuário e endereço IP.

Algumas aplicações podem exigir uma abordagem diferente para limitar a taxa das tentativas de autenticação, como limitar a taxa apenas pelo endereço IP. Portanto, o Fortify permite que você especifique o seu próprio [limitador de taxa](/docs/{{version}}/routing#rate-limiting) por meio da opção de configuração `fortify.limiters.login`.

Quando um limitador de taxa de login personalizado é configurado, o Fortify aplica automaticamente o middleware `throttle` correspondente à sua rota de login, então você não precisa anexar esse middleware manualmente.

Essa opção de configuração está disponível no arquivo de configuração `config/fortify.php` da sua aplicação.

> [!NOTE]
> Utilizar uma combinação de limitação de taxa, [autenticação de dois fatores](/docs/{{version}}/fortify#two-factor-authentication) e um firewall de aplicativo web (WAF) externo fornecerá a defesa mais robusta para os usuários legítimos da sua aplicação.

<a name="customizing-authentication-redirects"></a>
### Personalizando Redirecionamentos

Se a tentativa de login for bem-sucedida, o Fortify redirecionará você para a URI configurada por meio da opção de configuração `home` dentro do arquivo de configuração `fortify` da sua aplicação. Se a requisição de login foi uma requisição XHR, uma resposta HTTP 200 será retornada. Depois que um usuário encerra a sessão da aplicação, o usuário será redirecionado para a URI `/`.

Se você precisar de personalização avançada desse comportamento, você pode vincular implementações dos contratos `LoginResponse` e `LogoutResponse` ao [service container](/docs/{{version}}/container) do Laravel. Normalmente, isso deve ser feito dentro do método `register` da classe `App\Providers\FortifyServiceProvider` da sua aplicação:

```php
use Laravel\Fortify\Contracts\LogoutResponse;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->instance(LogoutResponse::class, new class implements LogoutResponse {
        public function toResponse($request)
        {
            return redirect('/');
        }
    });
}
```

<a name="two-factor-authentication"></a>
## Autenticação de Dois Fatores

Quando o recurso de autenticação de dois fatores do Fortify é ativado, o usuário é obrigado a inserir um token numérico de seis dígitos durante o processo de autenticação. Esse token é gerado usando uma senha de uso único baseada em tempo (TOTP) que pode ser recuperada de qualquer aplicativo móvel de autenticação compatível com TOTP, como o Google Authenticator.

Antes de começar, você deve primeiro garantir que o modelo `App\Models\User` da sua aplicação use a trait `Laravel\Fortify\TwoFactorAuthenticatable`:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Fortify\TwoFactorAuthenticatable;

class User extends Authenticatable
{
    use Notifiable, TwoFactorAuthenticatable;
}
```

Em seguida, você deve construir uma tela dentro da sua aplicação onde os usuários possam gerenciar suas configurações de autenticação de dois fatores. Essa tela deve permitir que o usuário ative e desative a autenticação de dois fatores, bem como regenere seus códigos de recuperação de autenticação de dois fatores.

> Por padrão, o array `features` do arquivo de configuração `fortify` instrui as configurações de autenticação de dois fatores do Fortify a exigirem confirmação de senha antes da modificação. Portanto, a sua aplicação deve implementar o recurso de [confirmação de senha](#password-confirmation) do Fortify antes de continuar.

<a name="enabling-two-factor-authentication"></a>
### Ativando a Autenticação de Dois Fatores

Para começar a ativar a autenticação de dois fatores, a sua aplicação deve fazer uma requisição POST para o endpoint `/user/two-factor-authentication` definido pelo Fortify. Se a requisição for bem-sucedida, o usuário será redirecionado de volta para a URL anterior e a variável de sessão `status` será definida como `two-factor-authentication-enabled`. Você pode detectar essa variável de sessão `status` dentro dos seus templates para exibir a mensagem de sucesso apropriada. Se a requisição foi uma requisição XHR, uma resposta HTTP `200` será retornada.

Depois de optar por ativar a autenticação de dois fatores, o usuário ainda deve "confirmar" a sua configuração de autenticação de dois fatores fornecendo um código válido de autenticação de dois fatores. Portanto, a sua mensagem de "sucesso" deve instruir o usuário de que a confirmação da autenticação de dois fatores ainda é necessária:

```html
@if (session('status') == 'two-factor-authentication-enabled')
    <div class="mb-4 font-medium text-sm">
        Please finish configuring two-factor authentication below.
    </div>
@endif
```

Em seguida, você deve exibir o código QR de autenticação de dois fatores para o usuário escanear no aplicativo autenticador dele. Se você estiver usando o Blade para renderizar o frontend da sua aplicação, você pode recuperar o SVG do código QR usando o método `twoFactorQrCodeSvg` disponível na instância do usuário:

```php
$request->user()->twoFactorQrCodeSvg();
```

Se você estiver construindo um frontend com JavaScript, você pode fazer uma requisição XHR GET para o endpoint `/user/two-factor-qr-code` para recuperar o código QR de autenticação de dois fatores do usuário. Esse endpoint retornará um objeto JSON contendo uma chave `svg`.

<a name="confirming-two-factor-authentication"></a>
#### Confirmando a Autenticação de Dois Fatores

Além de exibir o código QR de autenticação de dois fatores do usuário, você deve fornecer um campo de texto onde o usuário possa informar um código de autenticação válido para "confirmar" a sua configuração de autenticação de dois fatores. Esse código deve ser fornecido à aplicação Laravel por meio de uma requisição POST para o endpoint `/user/confirmed-two-factor-authentication` definido pelo Fortify.

Se a requisição for bem-sucedida, o usuário será redirecionado de volta para a URL anterior e a variável de sessão `status` será definida como `two-factor-authentication-confirmed`:

```html
@if (session('status') == 'two-factor-authentication-confirmed')
    <div class="mb-4 font-medium text-sm">
        Two-factor authentication confirmed and enabled successfully.
    </div>
@endif
```

Se a requisição ao endpoint de confirmação da autenticação de dois fatores foi feita por meio de uma requisição XHR, uma resposta HTTP `200` será retornada.

<a name="displaying-the-recovery-codes"></a>
#### Exibindo os Códigos de Recuperação

Você também deve exibir os códigos de recuperação de dois fatores do usuário. Esses códigos de recuperação permitem que o usuário se autentique caso perca o acesso ao dispositivo móvel. Se você estiver usando o Blade para renderizar o frontend da sua aplicação, você pode acessar os códigos de recuperação por meio da instância do usuário autenticado:

```php
(array) $request->user()->recoveryCodes();
```

Se você estiver construindo um frontend com JavaScript, você pode fazer uma requisição XHR GET para o endpoint `/user/two-factor-recovery-codes`. Esse endpoint retornará um array JSON contendo os códigos de recuperação do usuário.

Para regenerar os códigos de recuperação do usuário, a sua aplicação deve fazer uma requisição POST para o endpoint `/user/two-factor-recovery-codes`.

<a name="authenticating-with-two-factor-authentication"></a>
### Autenticando com Autenticação de Dois Fatores

Durante o processo de autenticação, o Fortify redirecionará automaticamente o usuário para a tela de desafio de autenticação de dois fatores da sua aplicação. No entanto, se a sua aplicação estiver fazendo uma requisição de login XHR, a resposta JSON retornada após uma tentativa de autenticação bem-sucedida conterá um objeto JSON que possui uma propriedade booleana `two_factor`. Você deve inspecionar esse valor para saber se deve redirecionar para a tela de desafio de autenticação de dois fatores da sua aplicação.

Para começar a implementar a funcionalidade de autenticação de dois fatores, precisamos instruir o Fortify sobre como retornar a nossa view de desafio de autenticação de dois fatores. Toda a lógica de renderização das views de autenticação do Fortify pode ser personalizada usando os métodos apropriados disponíveis por meio da classe `Laravel\Fortify\Fortify`. Normalmente, você deve chamar esse método a partir do método `boot` da classe `App\Providers\FortifyServiceProvider` da sua aplicação:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Fortify::twoFactorChallengeView(function () {
        return view('auth.two-factor-challenge');
    });

    // ...
}
```

O Fortify cuidará de definir a rota `/two-factor-challenge` que retorna essa view. Seu template `two-factor-challenge` deve incluir um formulário que faça uma requisição POST para o endpoint `/two-factor-challenge`. A ação `/two-factor-challenge` espera um campo `code` que contenha um token TOTP válido ou um campo `recovery_code` que contenha um dos códigos de recuperação do usuário.

Se a tentativa de login for bem-sucedida, o Fortify redirecionará o usuário para a URI configurada por meio da opção de configuração `home` dentro do arquivo de configuração `fortify` da sua aplicação. Se a requisição de login foi uma requisição XHR, uma resposta HTTP 204 será retornada.

Se a requisição não for bem-sucedida, o usuário será redirecionado de volta para a tela de desafio de dois fatores e os erros de validação estarão disponíveis para você por meio da variável compartilhada `$errors` [variável de template Blade](/docs/{{version}}/validation#quick-displaying-the-validation-errors). Ou, no caso de uma requisição XHR, os erros de validação serão retornados com uma resposta HTTP 422.

<a name="disabling-two-factor-authentication"></a>
### Desativando a Autenticação de Dois Fatores

Para desativar a autenticação de dois fatores, a sua aplicação deve fazer uma requisição DELETE para o endpoint `/user/two-factor-authentication`. Lembre-se: os endpoints de autenticação de dois fatores do Fortify exigem [confirmação de senha](#password-confirmation) antes de serem chamados.

<a name="passkeys"></a>
## Passkeys

O Fortify oferece suporte à autenticação por passkey usando WebAuthn. As passkeys permitem que os usuários se autentiquem sem senhas usando autenticadores de plataforma como Face ID, Touch ID, Windows Hello ou chaves de segurança por hardware.

<a name="enabling-passkeys"></a>
### Ativando Passkeys

Para começar, garanta que o recurso `passkeys` esteja ativado no arquivo de configuração `fortify` da sua aplicação:

```php
use Laravel\Fortify\Features;

'features' => [
    // ...
    Features::passkeys([
        'confirmPassword' => true,
    ]),
],
```

A opção `confirmPassword` determina se o Fortify exige [confirmação de senha](#password-confirmation) antes que as passkeys possam ser registradas ou excluídas.

Em seguida, garanta que o modelo `App\Models\User` da sua aplicação implemente `Laravel\Fortify\Contracts\PasskeyUser` e use a trait `Laravel\Fortify\PasskeyAuthenticatable`:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Fortify\Contracts\PasskeyUser;
use Laravel\Fortify\PasskeyAuthenticatable;

class User extends Authenticatable implements PasskeyUser
{
    use Notifiable, PasskeyAuthenticatable;
}
```

As opções de configuração de passkeys do Fortify podem ser personalizadas usando o array de configuração `passkeys` no arquivo `config/fortify.php` da sua aplicação:

```php
'passkeys' => [
    'relying_party_id' => parse_url(config('app.url'), PHP_URL_HOST),
    'allowed_origins' => [config('app.url')],
    'user_handle_secret' => config('app.key'),
    'timeout' => 60000,
],
```

> [!NOTE]
> O Fortify encapsula o pacote Composer `laravel/passkeys` e o configura para você. Se você estiver usando o recurso de passkeys do Fortify, você deve configurar as passkeys usando o arquivo `config/fortify.php` da sua aplicação. Você não precisa publicar o arquivo de configuração `laravel/passkeys`, e quaisquer valores definidos nele serão substituídos pelo Fortify.

A opção `relying_party_id` deve corresponder ao domínio da sua aplicação. O array `allowed_origins` lista as origens do navegador que podem concluir o registro e a autenticação por passkey. A opção `user_handle_secret` é usada para derivar identificadores de usuário opacos, garantindo que o mesmo usuário seja reconhecido entre registros de passkey. A opção `timeout` controla por quanto tempo as operações de registro e autenticação por passkey podem permanecer ativas.

O Fortify aplica um limitador de taxa dedicado a passkeys às suas rotas de login, confirmação e registro por passkey. Se necessário, você pode personalizá-lo usando a opção de configuração `fortify.limiters.passkeys` e uma definição correspondente de `RateLimiter::for(...)`.

<a name="passkeys-javascript-client"></a>
### Cliente JavaScript

Se você estiver construindo um frontend personalizado, incluindo uma aplicação Blade com scripts no navegador, você pode usar o pacote oficial [`@laravel/passkeys`](https://www.npmjs.com/package/@laravel/passkeys). Esse pacote trata das cerimônias WebAuthn no navegador e envia requisições aos endpoints de passkey do Fortify.

Instale o pacote via npm:

```shell
npm install @laravel/passkeys
```

Então, você pode iniciar o registro e a verificação por passkey a partir do seu frontend:

```js
import { Passkeys } from "@laravel/passkeys";

await Passkeys.register({ name: "MacBook Pro" });
await Passkeys.verify();
```

Se a sua aplicação usar URIs de endpoint de passkey personalizadas, você pode substituir as rotas em cada chamada:

```js
await Passkeys.verify({
    routes: {
        options: "/passkeys/confirm/options",
        submit: "/passkeys/confirm",
    },
});

await Passkeys.register({
    name: "MacBook Pro",
    routes: {
        options: "/user/passkeys/options",
        submit: "/user/passkeys",
    },
});
```

O pacote também fornece funções auxiliares para React, Vue e Svelte por meio de `@laravel/passkeys/react`, `@laravel/passkeys/vue` e `@laravel/passkeys/svelte`.

<a name="authenticating-with-passkeys"></a>
### Autenticando com Passkeys

Para autenticar um usuário com uma passkey, a sua aplicação deve primeiro fazer uma requisição GET para o endpoint `/passkeys/login/options`. Esse endpoint retorna as opções de desafio WebAuthn que o seu frontend deve passar para `navigator.credentials.get(...)`.

Depois que o navegador retornar uma credencial, a sua aplicação deve fazer uma requisição POST para `/passkeys/login` com o payload da credencial. Você também pode incluir um campo booleano `remember`.

Se a requisição for bem-sucedida, o Fortify fará login do usuário no guard configurado e retornará um dos seguintes:

<div class="content-list" markdown="1">

- Uma resposta de redirecionamento para o seu destino pretendido em requisições padrão.
- Uma resposta HTTP `200` contendo um payload JSON com uma chave `redirect` para requisições XHR.

</div>

<a name="confirming-password-with-passkeys"></a>
### Confirmando a Senha com Passkeys

Para sessões autenticadas, o Fortify fornece endpoints de confirmação por passkey que satisfazem o requisito de confirmação de senha do Laravel para a sessão atual.

Para confirmar com uma passkey, a sua aplicação deve primeiro fazer uma requisição GET para `/passkeys/confirm/options`. Esse endpoint retorna as opções de desafio WebAuthn que o seu frontend deve passar para `navigator.credentials.get(...)`.

Depois que o navegador retornar uma credencial, a sua aplicação deve fazer uma requisição POST para `/passkeys/confirm` com o payload da credencial.

Se a requisição for bem-sucedida, o Fortify marca a sessão atual como de senha confirmada e retorna um dos seguintes:

<div class="content-list" markdown="1">

- Uma resposta de redirecionamento para o seu destino pretendido em requisições padrão.
- Uma resposta HTTP `200` contendo um payload JSON com uma chave `redirect` para requisições XHR.

</div>

<a name="registering-passkeys"></a>
### Registrando Passkeys

Para registrar uma passkey para um usuário autenticado, a sua aplicação deve primeiro fazer uma requisição GET para `/user/passkeys/options`. Esse endpoint retorna as opções de criação WebAuthn que o seu frontend deve passar para `navigator.credentials.create(...)`.

Depois que o navegador retornar uma credencial, a sua aplicação deve fazer uma requisição POST para `/user/passkeys` com um campo `name` e um campo `credential` contendo o objeto [`PublicKeyCredential`](https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredential) serializado retornado por `navigator.credentials.create(...)`.

Se a requisição for bem-sucedida, o Fortify retornará um dos seguintes:

<div class="content-list" markdown="1">

- Uma resposta de redirecionamento de volta com um status `passkey-registered` na sessão para requisições padrão.
- Uma resposta HTTP `200` com um payload JSON contendo uma chave `status`, juntamente com o `id` e o `name` da passkey recém-registrada.

</div>

<a name="deleting-passkeys"></a>
### Excluindo Passkeys

Para excluir uma passkey, a sua aplicação deve fazer uma requisição DELETE para `/user/passkeys/{passkey}`.

Se a requisição for bem-sucedida, o Fortify retornará um dos seguintes:

<div class="content-list" markdown="1">

- Uma resposta de redirecionamento de volta com um status `passkey-deleted` na sessão para requisições padrão.
- Uma resposta HTTP `200` com um payload JSON contendo uma chave `status` para requisições XHR.

</div>

<a name="registration"></a>
## Registro

Para começar a implementar a funcionalidade de registro da nossa aplicação, precisamos instruir o Fortify sobre como retornar a nossa view de "registro". Lembre-se: o Fortify é uma biblioteca de autenticação headless. Se você gostaria de uma implementação de frontend dos recursos de autenticação do Laravel já concluída para você, você deve usar um [kit inicial de aplicação](/docs/{{version}}/starter-kits).

Toda a lógica de renderização das views do Fortify pode ser personalizada usando os métodos apropriados disponíveis por meio da classe `Laravel\Fortify\Fortify`. Normalmente, você deve chamar esse método a partir do método `boot` da classe `App\Providers\FortifyServiceProvider` da sua aplicação:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Fortify::registerView(function () {
        return view('auth.register');
    });

    // ...
}
```

O Fortify cuidará de definir a rota `/register` que retorna essa view. Seu template `register` deve incluir um formulário que faça uma requisição POST para o endpoint `/register` definido pelo Fortify.

O endpoint `/register` espera uma string `name`, uma string de e-mail / nome de usuário, e os campos `password` e `password_confirmation`. O nome do campo de e-mail / nome de usuário deve corresponder ao valor de configuração `username` definido dentro do arquivo de configuração `fortify` da sua aplicação.

Se a tentativa de registro for bem-sucedida, o Fortify redirecionará o usuário para a URI configurada por meio da opção de configuração `home` dentro do arquivo de configuração `fortify` da sua aplicação. Se a requisição foi uma requisição XHR, uma resposta HTTP 201 será retornada.

Se a requisição não for bem-sucedida, o usuário será redirecionado de volta para a tela de registro e os erros de validação estarão disponíveis para você por meio da variável compartilhada `$errors` [variável de template Blade](/docs/{{version}}/validation#quick-displaying-the-validation-errors). Ou, no caso de uma requisição XHR, os erros de validação serão retornados com uma resposta HTTP 422.

<a name="customizing-registration"></a>
### Personalizando o Registro

O processo de validação e criação do usuário pode ser personalizado modificando a action `App\Actions\Fortify\CreateNewUser` que foi gerada quando você instalou o Laravel Fortify.

<a name="password-reset"></a>
## Redefinição de Senha

<a name="requesting-a-password-reset-link"></a>
### Solicitando um Link de Redefinição de Senha

Para começar a implementar a funcionalidade de redefinição de senha da nossa aplicação, precisamos instruir o Fortify sobre como retornar a nossa view de "esqueci a senha". Lembre-se: o Fortify é uma biblioteca de autenticação headless. Se você gostaria de uma implementação de frontend dos recursos de autenticação do Laravel já concluída para você, você deve usar um [kit inicial de aplicação](/docs/{{version}}/starter-kits).

Toda a lógica de renderização das views do Fortify pode ser personalizada usando os métodos apropriados disponíveis por meio da classe `Laravel\Fortify\Fortify`. Normalmente, você deve chamar esse método a partir do método `boot` da classe `App\Providers\FortifyServiceProvider` da sua aplicação:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Fortify::requestPasswordResetLinkView(function () {
        return view('auth.forgot-password');
    });

    // ...
}
```

O Fortify cuidará de definir o endpoint `/forgot-password` que retorna essa view. Seu template `forgot-password` deve incluir um formulário que faça uma requisição POST para o endpoint `/forgot-password`.

O endpoint `/forgot-password` espera um campo `email` em string. O nome desse campo / coluna do banco de dados deve corresponder ao valor `email` dentro do arquivo de configuração `fortify` da sua aplicação.

<a name="handling-the-password-reset-link-request-response"></a>
#### Tratando a Resposta da Solicitação do Link de Redefinição de Senha

Se a solicitação do link de redefinição de senha for bem-sucedida, o Fortify redirecionará o usuário de volta para o endpoint `/forgot-password` e enviará um e-mail ao usuário com um link seguro que ele pode usar para redefinir a senha. Se a requisição foi uma requisição XHR, uma resposta HTTP 200 será retornada.

Depois de ser redirecionado de volta para o endpoint `/forgot-password` após uma solicitação bem-sucedida, a variável de sessão `status` pode ser usada para exibir o status da tentativa de solicitação do link de redefinição de senha.

O valor da variável de sessão `$status` corresponderá a uma das strings de tradução definidas dentro do [arquivo de idioma](/docs/{{version}}/localization) `passwords` da sua aplicação. Se você gostaria de personalizar esse valor e não publicou os arquivos de idioma do Laravel, você pode fazê-lo por meio do comando Artisan `lang:publish`:

```html
@if (session('status'))
    <div class="mb-4 font-medium text-sm text-green-600">
        {{ session('status') }}
    </div>
@endif
```

Se a requisição não for bem-sucedida, o usuário será redirecionado de volta para a tela de solicitação do link de redefinição de senha e os erros de validação estarão disponíveis para você por meio da variável compartilhada `$errors` [variável de template Blade](/docs/{{version}}/validation#quick-displaying-the-validation-errors). Ou, no caso de uma requisição XHR, os erros de validação serão retornados com uma resposta HTTP 422.

<a name="resetting-the-password"></a>
### Redefinindo a Senha

Para concluir a implementação da funcionalidade de redefinição de senha da nossa aplicação, precisamos instruir o Fortify sobre como retornar a nossa view de "redefinição de senha".

Toda a lógica de renderização das views do Fortify pode ser personalizada usando os métodos apropriados disponíveis por meio da classe `Laravel\Fortify\Fortify`. Normalmente, você deve chamar esse método a partir do método `boot` da classe `App\Providers\FortifyServiceProvider` da sua aplicação:

```php
use Laravel\Fortify\Fortify;
use Illuminate\Http\Request;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Fortify::resetPasswordView(function (Request $request) {
        return view('auth.reset-password', ['request' => $request]);
    });

    // ...
}
```

O Fortify cuidará de definir a rota para exibir essa view. Seu template `reset-password` deve incluir um formulário que faça uma requisição POST para `/reset-password`.

O endpoint `/reset-password` espera um campo `email` em string, um campo `password`, um campo `password_confirmation` e um campo oculto chamado `token` que contém o valor de `request()->route('token')`. O nome do campo "email" / coluna do banco de dados deve corresponder ao valor `email` definido dentro do arquivo de configuração `fortify` da sua aplicação.

<a name="handling-the-password-reset-response"></a>
#### Tratando a Resposta da Redefinição de Senha

Se a solicitação de redefinição de senha for bem-sucedida, o Fortify redirecionará de volta para a rota `/login` para que o usuário possa fazer login com a nova senha. Além disso, uma variável de sessão `status` será definida para que você possa exibir o status bem-sucedido da redefinição na sua tela de login:

```blade
@if (session('status'))
    <div class="mb-4 font-medium text-sm text-green-600">
        {{ session('status') }}
    </div>
@endif
```

Se a requisição foi uma requisição XHR, uma resposta HTTP 200 será retornada.

Se a requisição não for bem-sucedida, o usuário será redirecionado de volta para a tela de redefinição de senha e os erros de validação estarão disponíveis para você por meio da variável compartilhada `$errors` [variável de template Blade](/docs/{{version}}/validation#quick-displaying-the-validation-errors). Ou, no caso de uma requisição XHR, os erros de validação serão retornados com uma resposta HTTP 422.

<a name="customizing-password-resets"></a>
### Personalizando Redefinições de Senha

O processo de redefinição de senha pode ser personalizado modificando a action `App\Actions\Fortify\ResetUserPassword` que foi gerada quando você instalou o Laravel Fortify.

<a name="email-verification"></a>
## Verificação de E-mail

Depois do registro, talvez você queira que os usuários verifiquem seu endereço de e-mail antes de continuarem acessando a sua aplicação. Para começar, garanta que o recurso `emailVerification` esteja ativado no array `features` do arquivo de configuração `fortify`. Em seguida, você deve garantir que a classe `App\Models\User` implemente a interface `Illuminate\Contracts\Auth\MustVerifyEmail`.

Depois que essas duas etapas de configuração forem concluídas, os usuários recém-registrados receberão um e-mail solicitando que verifiquem a propriedade do endereço de e-mail. No entanto, precisamos informar ao Fortify como exibir a tela de verificação de e-mail, que informa ao usuário que ele precisa clicar no link de verificação no e-mail.

Toda a lógica de renderização da view do Fortify pode ser personalizada usando os métodos apropriados disponíveis por meio da classe `Laravel\Fortify\Fortify`. Normalmente, você deve chamar esse método a partir do método `boot` da classe `App\Providers\FortifyServiceProvider` da sua aplicação:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Fortify::verifyEmailView(function () {
        return view('auth.verify-email');
    });

    // ...
}
```

O Fortify cuidará de definir a rota que exibe essa view quando um usuário é redirecionado para o endpoint `/email/verify` pelo middleware `verified` integrado do Laravel.

Seu template `verify-email` deve incluir uma mensagem informativa instruindo o usuário a clicar no link de verificação de e-mail enviado para o endereço de e-mail dele.

<a name="resending-email-verification-links"></a>
#### Reenviando Links de Verificação de E-mail

Se você quiser, você pode adicionar um botão ao template `verify-email` da sua aplicação que dispare uma requisição POST para o endpoint `/email/verification-notification`. Quando esse endpoint recebe uma requisição, um novo link de verificação por e-mail será enviado ao usuário, permitindo que o usuário obtenha um novo link de verificação caso o anterior tenha sido excluído acidentalmente ou perdido.

Se a requisição para reenviar o e-mail do link de verificação for bem-sucedida, o Fortify redirecionará o usuário de volta para o endpoint `/email/verify` com uma variável de sessão `status`, permitindo que você exiba uma mensagem informativa ao usuário informando que a operação foi bem-sucedida. Se a requisição foi uma requisição XHR, uma resposta HTTP 202 será retornada:

```blade
@if (session('status') == 'verification-link-sent')
    <div class="mb-4 font-medium text-sm text-green-600">
        A new email verification link has been emailed to you!
    </div>
@endif
```

<a name="protecting-routes"></a>
### Protegendo Rotas

Para especificar que uma rota ou um grupo de rotas exige que o usuário tenha verificado seu endereço de e-mail, você deve anexar o middleware `verified` integrado do Laravel à rota. O alias do middleware `verified` é registrado automaticamente pelo Laravel e serve como um alias para o middleware `Illuminate\Auth\Middleware\EnsureEmailIsVerified`:

```php
Route::get('/dashboard', function () {
    // ...
})->middleware(['verified']);
```

<a name="password-confirmation"></a>
## Confirmação de Senha

Ao construir a sua aplicação, você ocasionalmente pode ter ações que devem exigir que o usuário confirme a senha antes que a ação seja executada. Normalmente, essas rotas são protegidas pelo middleware `password.confirm` integrado do Laravel.

Para começar a implementar a funcionalidade de confirmação de senha, precisamos instruir o Fortify sobre como retornar a view de "confirmação de senha" da nossa aplicação. Lembre-se: o Fortify é uma biblioteca de autenticação headless. Se você gostaria de uma implementação de frontend dos recursos de autenticação do Laravel já concluída para você, você deve usar um [kit inicial de aplicação](/docs/{{version}}/starter-kits).

Toda a lógica de renderização das views do Fortify pode ser personalizada usando os métodos apropriados disponíveis por meio da classe `Laravel\Fortify\Fortify`. Normalmente, você deve chamar esse método a partir do método `boot` da classe `App\Providers\FortifyServiceProvider` da sua aplicação:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Fortify::confirmPasswordView(function () {
        return view('auth.confirm-password');
    });

    // ...
}
```

O Fortify cuidará de definir o endpoint `/user/confirm-password` que retorna essa view. Seu template `confirm-password` deve incluir um formulário que faça uma requisição POST para o endpoint `/user/confirm-password`. O endpoint `/user/confirm-password` espera um campo `password` que contenha a senha atual do usuário.

Se a senha corresponder à senha atual do usuário, o Fortify redirecionará o usuário para a rota que ele estava tentando acessar. Se a requisição foi uma requisição XHR, uma resposta HTTP 201 será retornada.

Se a requisição não for bem-sucedida, o usuário será redirecionado de volta para a tela de confirmação de senha e os erros de validação estarão disponíveis para você por meio da variável de template Blade compartilhada `$errors`. Ou, no caso de uma requisição XHR, os erros de validação serão retornados com uma resposta HTTP 422.
