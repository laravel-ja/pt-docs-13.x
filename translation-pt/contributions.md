# Guia de Contribuição

- [Relatos de Bugs](#bug-reports)
- [Perguntas de Suporte](#support-questions)
- [Qual Branch?](#which-branch)
- [Assets Compilados](#compiled-assets)
- [Contribuições Geradas por IA](#ai-generated-contributions)
- [Vulnerabilidades de Segurança](#security-vulnerabilities)
- [Estilo de Código](#coding-style)
    - [PHPDoc](#phpdoc)
    - [StyleCI](#styleci)
- [Código de Conduta](#code-of-conduct)

<a name="bug-reports"></a>
## Relatos de Bugs

Para incentivar uma colaboração ativa, o Laravel incentiva fortemente pull requests que tratem de problemas, e não issues do GitHub. As issues do GitHub estão desativadas na maioria dos nossos pacotes oficiais.

Se você descobrir um problema, crie um pull request que trate do problema. Seu pull request deve conter um título e uma descrição clara do problema e da solução. Você também deve incluir o máximo de informações relevantes possível e um exemplo de código que demonstre o problema. O objetivo de um pull request é facilitar para você — e para outras pessoas — entender o problema e verificar a correção.

Se você não souber como corrigir o problema, descreva o problema para um agente de codificação e utilize-o para tentar criar um pull request.

Pull requests só serão revisados quando forem marcados como "ready for review" (e não estiverem no estado "draft") e quando todos os testes de novos recursos estiverem passando. Pull requests pendentes e inativos deixados no estado "draft" serão fechados após alguns dias.

O código-fonte do Laravel é gerenciado no GitHub, e há repositórios para cada um dos projetos do Laravel:

<div class="content-list" markdown="1">

- [Laravel AI SDK](https://github.com/laravel/ai)
- [Laravel Application](https://github.com/laravel/laravel)
- [Laravel Art](https://github.com/laravel/art)
- [Laravel Boost](https://github.com/laravel/boost)
- [Laravel Documentation](https://github.com/laravel/docs)
- [Laravel Dusk](https://github.com/laravel/dusk)
- [Laravel Cashier Stripe](https://github.com/laravel/cashier)
- [Laravel Cashier Paddle](https://github.com/laravel/cashier-paddle)
- [Laravel Echo](https://github.com/laravel/echo)
- [Laravel Envoy](https://github.com/laravel/envoy)
- [Laravel Folio](https://github.com/laravel/folio)
- [Laravel Framework](https://github.com/laravel/framework)
- [Laravel Horizon](https://github.com/laravel/horizon)
- [Laravel Passport](https://github.com/laravel/passport)
- [Laravel Pennant](https://github.com/laravel/pennant)
- [Laravel Pint](https://github.com/laravel/pint)
- [Laravel Prompts](https://github.com/laravel/prompts)
- [Laravel Reverb](https://github.com/laravel/reverb)
- [Laravel Sail](https://github.com/laravel/sail)
- [Laravel Sanctum](https://github.com/laravel/sanctum)
- [Laravel Scout](https://github.com/laravel/scout)
- [Laravel Socialite](https://github.com/laravel/socialite)
- [Laravel Telescope](https://github.com/laravel/telescope)
- [Laravel Starter Kits (Maestro)](https://github.com/laravel/maestro)

</div>

<a name="support-questions"></a>
## Perguntas de Suporte

Os rastreadores de issues do GitHub do Laravel não foram criados para fornecer ajuda ou suporte ao Laravel. Em vez disso, utilize um dos seguintes canais:

<div class="content-list" markdown="1">

- [GitHub Discussions](https://github.com/laravel/framework/discussions)
- [Laracasts Forums](https://laracasts.com/discuss)
- [Laravel.io Forums](https://laravel.io/forum)
- [StackOverflow](https://stackoverflow.com/questions/tagged/laravel)
- [Larachat](https://larachat.co)
- [IRC](https://web.libera.chat/?nick=artisan&channels=#laravel)

</div>

<a name="which-branch"></a>
## Qual Branch?

**Todas** as correções de bugs devem ser enviadas para a versão mais recente que recebe correções de bugs (atualmente `13.x`). As correções de bugs **nunca** devem ser enviadas para a branch `master`, a menos que corrijam recursos que existam apenas na próxima versão.

Recursos **menores** que sejam **totalmente compatíveis com versões anteriores** à versão atual podem ser enviados para a branch estável mais recente (atualmente `13.x`).

Novos recursos **maiores** ou recursos com alterações incompatíveis devem ser sempre enviados para a branch `master`, que contém a próxima versão.

<a name="compiled-assets"></a>
## Assets Compilados

Se você estiver enviando uma alteração que afetará um arquivo compilado, como a maioria dos arquivos em `resources/css` ou `resources/js` do repositório `laravel/laravel`, não faça commit dos arquivos compilados. Devido ao seu tamanho grande, eles não podem ser revisados de forma realista por um mantenedor. Isso poderia ser explorado como uma forma de injetar código malicioso no Laravel. Para evitar isso de forma defensiva, todos os arquivos compilados serão gerados e enviados em commit pelos mantenedores do Laravel.

<a name="ai-generated-contributions"></a>
## Contribuições Geradas por IA

Agradecemos cada pull request enviado ao Laravel. No entanto, contribuições substanciais geradas principalmente por IA, sem uma revisão humana criteriosa e reflexão, não são aceitáveis.

Se você optar por usar ferramentas de IA para ajudar com contribuições grandes ou complexas para o framework, o código resultante **deve** ser minuciosamente revisado, testado e compreendido por você antes do envio.

As descrições dos pull requests **devem** ser escritas inteiramente pelo contribuidor. Pull requests com descrições geradas por IA serão fechados.

**A abertura em massa de issues ou pull requests totalmente gerados por IA não será tolerada.** Esses pull requests serão fechados sem revisão, e o usuário que contribuiu poderá ser bloqueado no repositório.

Incentivamos os contribuidores a se familiarizarem com a base de código existente, interagirem com a comunidade e enviarem pull requests que reflitam sua própria compreensão e uma consideração cuidadosa do problema que estão resolvendo.

<a name="security-vulnerabilities"></a>
## Vulnerabilidades de Segurança

Se você descobrir uma vulnerabilidade de segurança no Laravel, envie um e-mail para nossa equipe de segurança em <a href="mailto:security@laravel.com">security@laravel.com</a>. Todas as vulnerabilidades de segurança serão tratadas prontamente.

<a name="coding-style"></a>
## Estilo de Código

O Laravel segue o padrão de codificação [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) e o padrão de autoloading [PSR-4](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md).

<a name="phpdoc"></a>
### PHPDoc

Abaixo está um exemplo de um bloco de documentação válido do Laravel. Observe que o atributo `@param` é seguido por dois espaços, o tipo do argumento, mais dois espaços e, por fim, o nome da variável:

```php
/**
 * Register a binding with the container.
 *
 * @param  string|array  $abstract
 * @param  \Closure|string|null  $concrete
 * @param  bool  $shared
 * @return void
 *
 * @throws \Exception
 */
public function bind($abstract, $concrete = null, $shared = false)
{
    // ...
}
```

Quando os atributos `@param` ou `@return` forem redundantes devido ao uso de tipos nativos, eles poderão ser removidos:

```php
/**
 * Execute the job.
 * [tl! remove]
 * @return void [tl! remove]
 */
public function handle(AudioProcessor $processor): void
{
    // ...
}
```

No entanto, quando o tipo nativo for genérico, indique o tipo genérico usando os atributos `@param` ou `@return`:

```php
/**
 * Get the attachments for the message.
 * [tl! add]
 * @return array<int, \Illuminate\Mail\Mailables\Attachment> [tl! add]
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file'),
    ];
}
```

<a name="styleci"></a>
### StyleCI

Não se preocupe se o estilo do seu código não estiver perfeito! O [StyleCI](https://styleci.io/) mesclará automaticamente quaisquer correções de estilo no repositório do Laravel após a mesclagem dos pull requests. Isso nos permite focar no conteúdo da contribuição, e não no estilo do código.

<a name="code-of-conduct"></a>
## Código de Conduta

O código de conduta do Laravel deriva do código de conduta do Ruby. Qualquer violação do código de conduta pode ser relatada a Taylor Otwell (taylor@laravel.com):

<div class="content-list" markdown="1">

- Os participantes serão tolerantes com pontos de vista opostos.
- Os participantes devem garantir que sua linguagem e ações estejam isentas de ataques pessoais e comentários pessoais depreciativos.
- Ao interpretar as palavras e ações de outras pessoas, os participantes devem presumir sempre boas intenções.
- Comportamentos que possam ser razoavelmente considerados assédio não serão tolerados.

</div>
