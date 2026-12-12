# Proteção CSRF

- [Introdução](#csrf-introduction)
- [Prevenindo Requisições CSRF](#preventing-csrf-requests)
    - [Verificação de Origem](#origin-verification)
    - [Excluindo URIs](#csrf-excluding-uris)
- [X-CSRF-Token](#csrf-x-csrf-token)
- [X-XSRF-Token](#csrf-x-xsrf-token)

<a name="csrf-introduction"></a>
## Introdução

Falsificações de requisição cross-site são um tipo de exploração maliciosa em que comandos não autorizados são executados em nome de um usuário autenticado. Felizmente, o Laravel facilita a proteção da sua aplicação contra ataques de [falsificação de requisição cross-site](https://en.wikipedia.org/wiki/Cross-site_request_forgery) (CSRF).

<a name="csrf-explanation"></a>
#### Uma Explicação da Vulnerabilidade

Se você não estiver familiarizado com falsificações de requisição cross-site, vamos discutir um exemplo de como essa vulnerabilidade pode ser explorada. Imagine que sua aplicação tenha uma rota `/user/email` que aceita uma requisição `POST` para alterar o endereço de e-mail do usuário autenticado. Provavelmente, essa rota espera que um campo de entrada `email` contenha o endereço de e-mail que o usuário gostaria de começar a usar.

Sem a proteção CSRF, um site malicioso poderia criar um formulário HTML que aponta para a rota `/user/email` da sua aplicação e envia o próprio endereço de e-mail do usuário malicioso:

```blade
<form action="https://your-application.com/user/email" method="POST">
    <input type="email" value="malicious-email@example.com">
</form>

<script>
    document.forms[0].submit();
</script>
```

Se o site malicioso enviar automaticamente o formulário quando a página for carregada, o usuário malicioso só precisa atrair um usuário desavisado da sua aplicação para visitar o site dele e o endereço de e-mail dele será alterado na sua aplicação.

Para evitar essa vulnerabilidade, precisamos inspecionar toda requisição `POST`, `PUT`, `PATCH`, `DELETE` ou `QUERY` recebida em busca de um valor secreto de sessão ao qual a aplicação maliciosa não consegue acessar.

<a name="preventing-csrf-requests"></a>
## Prevenindo Requisições CSRF

O [middleware](/docs/{{version}}/middleware) `Illuminate\Foundation\Http\Middleware\PreventRequestForgery`, incluído no grupo de middleware `web` por padrão, protege sua aplicação contra falsificações de requisição cross-site usando uma abordagem em duas camadas.

Primeiro, o middleware verifica o cabeçalho `Sec-Fetch-Site` do navegador. Navegadores modernos definem automaticamente esse cabeçalho em toda requisição, indicando se ela se originou da mesma origem, do mesmo site ou de uma fonte cross-site. Se o cabeçalho indicar que a requisição veio da mesma origem, a requisição é permitida imediatamente, sem qualquer verificação de token.

Se a verificação de origem não for aprovada — por exemplo, porque a requisição vem de um navegador mais antigo que não envia o cabeçalho `Sec-Fetch-Site` ou porque a conexão não é segura — o middleware recorre à validação tradicional de token CSRF.

O Laravel gera automaticamente um "token" CSRF para cada [sessão de usuário](/docs/{{version}}/session) ativa gerenciada pela aplicação. Esse token é usado para verificar que o usuário autenticado é realmente a pessoa que está fazendo as requisições à aplicação. Como esse token é armazenado na sessão do usuário e muda a cada vez que a sessão é regenerada, uma aplicação maliciosa não consegue acessá-lo.

O token CSRF da sessão atual pode ser acessado pela sessão da requisição ou pela função auxiliar `csrf_token`:

```php
use Illuminate\Http\Request;

Route::get('/token', function (Request $request) {
    $token = $request->session()->token();

    $token = csrf_token();

    // ...
});
```

Sempre que você definir um formulário HTML "POST", "PUT", "PATCH" ou "DELETE" na sua aplicação, você deve incluir um campo oculto `_token` CSRF no formulário para que o middleware de proteção CSRF possa validar a requisição. Para sua conveniência, você pode usar a diretiva Blade `@csrf` para gerar o campo de entrada oculto do token:

```blade
<form method="POST" action="/profile">
    @csrf

    <!-- Equivalent to... -->
    <input type="hidden" name="_token" value="{{ csrf_token() }}" />
</form>
```

<a name="csrf-tokens-and-spas"></a>
#### Tokens CSRF e SPAs

Se você estiver criando um SPA que utiliza o Laravel como backend de API, consulte a [documentação do Laravel Sanctum](/docs/{{version}}/sanctum) para obter informações sobre como autenticar na sua API e se proteger contra vulnerabilidades CSRF.

<a name="origin-verification"></a>
### Verificação de Origem

Como discutido acima, o middleware de falsificação de requisição do Laravel primeiro verifica o cabeçalho `Sec-Fetch-Site` para determinar se a requisição é da mesma origem. Por padrão, se essa verificação não for aprovada, o middleware recorre à validação de token CSRF.

No entanto, se você quiser depender apenas da verificação de origem e desativar completamente o fallback do token CSRF, você pode fazer isso usando o método `preventRequestForgery` no arquivo `bootstrap/app.php` da sua aplicação:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(originOnly: true);
})
```

Ao usar o modo somente origem, as requisições que falharem na verificação de origem receberão uma resposta HTTP `403` em vez da resposta `419` tipicamente associada a incompatibilidades de token CSRF.

> [!WARNING]
> O cabeçalho `Sec-Fetch-Site` só é enviado por navegadores em conexões seguras (HTTPS). Se sua aplicação não for servida por HTTPS, a verificação de origem não estará disponível e o middleware recorrerá à validação de token CSRF.

Se sua aplicação precisar aceitar requisições de subdomínios (por exemplo, `dashboard.example.com` aceitando requisições de `example.com`), você pode permitir requisições do mesmo site além das requisições da mesma origem:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(allowSameSite: true);
})
```

<a name="csrf-excluding-uris"></a>
### Excluindo URIs da Proteção CSRF

Às vezes você pode querer excluir um conjunto de URIs da proteção CSRF. Por exemplo, se você estiver usando o [Stripe](https://stripe.com) para processar pagamentos e utilizando o sistema de webhooks deles, será necessário excluir a rota do manipulador de webhook do Stripe da proteção CSRF, já que o Stripe não saberá qual token CSRF enviar às suas rotas.

Normalmente, você deve colocar esse tipo de rota fora do grupo de middleware `web` que o Laravel aplica a todas as rotas no arquivo `routes/web.php`. No entanto, você também pode excluir rotas específicas fornecendo seus URIs ao método `preventRequestForgery` no arquivo `bootstrap/app.php` da sua aplicação:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'stripe/*',
        'http://example.com/foo/bar',
        'http://example.com/foo/*',
    ]);
})
```

> [!NOTE]
> Para sua conveniência, o middleware CSRF é desativado automaticamente para todas as rotas ao [executar testes](/docs/{{version}}/testing).

<a name="csrf-x-csrf-token"></a>
## X-CSRF-TOKEN

Além de verificar o token CSRF como parâmetro POST, o middleware `PreventRequestForgery` também verificará o cabeçalho de requisição `X-CSRF-TOKEN`. Você poderia, por exemplo, armazenar o token em uma tag `meta` HTML:

```blade
<meta name="csrf-token" content="{{ csrf_token() }}">
```

Depois, você pode instruir uma biblioteca como o jQuery a adicionar automaticamente o token a todos os cabeçalhos de requisição. Isso oferece proteção CSRF simples e conveniente para suas aplicações baseadas em AJAX usando tecnologia JavaScript legada:

```js
$.ajaxSetup({
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    }
});
```

<a name="csrf-x-xsrf-token"></a>
## X-XSRF-TOKEN

O Laravel armazena o token CSRF atual em um cookie `XSRF-TOKEN` criptografado que é incluído em cada resposta gerada pelo framework. Você pode usar o valor do cookie para definir o cabeçalho de requisição `X-XSRF-TOKEN`.

Esse cookie é enviado principalmente como uma conveniência para o desenvolvedor, já que alguns frameworks e bibliotecas JavaScript, como Angular e Axios, colocam automaticamente seu valor no cabeçalho `X-XSRF-TOKEN` em requisições da mesma origem.
