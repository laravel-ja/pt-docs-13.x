# Notas de Lançamento

- [Esquema de Versionamento](#versioning-scheme)
- [Política de Suporte](#support-policy)
- [Laravel 13](#laravel-13)

<a name="versioning-scheme"></a>
## Esquema de Versionamento

O Laravel e seus outros pacotes first-party seguem o [Versionamento Semântico](https://semver.org). As versões principais do framework são lançadas todos os anos (~1º trimestre), enquanto as versões menores e de correções podem ser lançadas semanalmente. Versões menores e de correções **nunca** devem conter alterações que quebram a compatibilidade.

Ao referenciar o framework Laravel ou seus componentes a partir da sua aplicação ou pacote, você deve usar sempre uma restrição de versão como `^13.0`, já que os lançamentos principais do Laravel incluem alterações que quebram a compatibilidade. No entanto, nós nos esforçamos para garantir que você sempre possa atualizar para um novo lançamento principal em um dia ou menos.

<a name="named-arguments"></a>
#### Argumentos Nomeados

[Argumentos nomeados](https://www.php.net/manual/en/functions.arguments.php#functions.named-arguments) não são cobertos pelas diretrizes de compatibilidade retroativa do Laravel. Podemos optar por renomear argumentos de funções quando necessário para aprimorar a base de código do Laravel. Portanto, usar argumentos nomeados ao chamar métodos do Laravel deve ser feito com cautela e com o entendimento de que os nomes dos parâmetros podem mudar no futuro.

<a name="support-policy"></a>
## Política de Suporte

Para todos os lançamentos do Laravel, correções de bugs são fornecidas por 18 meses e correções de segurança são fornecidas por 2 anos. Para todas as bibliotecas adicionais, apenas o lançamento principal mais recente recebe correções de bugs. Além disso, consulte as versões do banco de dados [suportadas pelo Laravel](/docs/{{version}}/database#introduction).

<div class="overflow-auto">

| Versão | PHP (*)   | Lançamento         | Correções de Bugs Até | Correções de Segurança Até |
| ------- |-----------| ------------------- | ------------------- | -------------------- |
| 10      | 8.1 - 8.3 | 14 de fevereiro de 2023 | 6 de agosto de 2024    | 4 de fevereiro de 2025   |
| 11      | 8.2 - 8.4 | 12 de março de 2024    | 3 de setembro de 2025 | 12 de março de 2026     |
| 12      | 8.2 - 8.5 | 24 de fevereiro de 2025 | 13 de agosto de 2026   | 24 de fevereiro de 2027  |
| 13      | 8.3 - 8.6 | 17 de março de 2026    | 3º trimestre de 2027             | 17 de março de 2028     |

</div>

<div class="version-colors">
    <div class="end-of-life">
        <div class="color-box"></div>
        <div>End of life</div>
    </div>
    <div class="security-fixes">
        <div class="color-box"></div>
        <div>Security fixes only</div>
    </div>
</div>

(*) Versões do PHP suportadas

<a name="laravel-13"></a>
## Laravel 13

O Laravel 13 mantém a cadência anual de lançamentos do Laravel, com foco em fluxos de trabalho nativos de IA, padrões predefinidos mais robustos e APIs de desenvolvedor mais expressivas. Este lançamento inclui primitivas de IA first-party, recursos JSON:API, recursos de busca semântica / vetorial e melhorias incrementais em filas, cache e segurança.

<a name="minimal-breaking-changes"></a>
### Alterações Incompatíveis Mínimas

Grande parte do nosso foco neste ciclo de lançamento tem sido minimizar alterações incompatíveis. Em vez disso, nos dedicamos a entregar continuamente melhorias de qualidade de vida ao longo do ano, que não quebram aplicações existentes.

Portanto, o lançamento do Laravel 13 é uma atualização relativamente pequena em termos de esforço, ao mesmo tempo em que entrega novos recursos substanciais. Diante disso, a maioria das aplicações Laravel pode atualizar para o Laravel 13 sem alterar muito o código da aplicação.

<a name="php-8"></a>
### PHP 8.3

O Laravel 13.x requer uma versão mínima do PHP de 8.3.

<a name="ai-sdk"></a>
### Laravel AI SDK

O Laravel 13 apresenta o [Laravel AI SDK](https://laravel.com/ai) first-party, oferecendo uma API unificada para geração de texto, agentes com chamada de ferramentas, embeddings, áudio, imagens e integrações com armazenamento vetorial.

Com o AI SDK, você pode construir recursos de IA independentes do provider, mantendo uma experiência de desenvolvedor consistente e nativa do Laravel.

Por exemplo, um agente básico pode receber um prompt com uma única chamada:

```php
use App\Ai\Agents\SalesCoach;

$response = SalesCoach::make()->prompt('Analyze this sales transcript...');

return (string) $response;
```

O Laravel AI SDK também pode gerar imagens, áudio e embeddings:

Para casos de uso de geração visual, o SDK oferece uma API simples para criar imagens a partir de prompts em linguagem simples:

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')->generate();

$rawContent = (string) $image;
```

Para experiências de voz, você pode sintetizar áudio com som natural a partir de texto para assistentes, narrações e recursos de acessibilidade:

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')->generate();

$rawContent = (string) $audio;
```

E para fluxos de trabalho de busca semântica e recuperação, você pode gerar embeddings diretamente a partir de strings:

```php
use Illuminate\Support\Str;

$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

<a name="json-api"></a>
### Recursos JSON:API

O Laravel agora inclui recursos [JSON:API](/docs/{{version}}/eloquent-resources#jsonapi-resources) first-party, tornando simples retornar respostas em conformidade com a especificação JSON:API.

Os recursos JSON:API tratam da serialização de objetos de recurso, inclusão de relacionamentos, fieldsets esparsos, links e cabeçalhos de resposta em conformidade com JSON:API.

<a name="request-forgery-protection"></a>
### Proteção contra Falsificação de Requisições

Por segurança, o middleware de [proteção contra falsificação de requisições](/docs/{{version}}/csrf#preventing-csrf-requests) do Laravel foi aprimorado e formalizado como `PreventRequestForgery`, adicionando verificação de requisições consciente da origem, ao mesmo tempo em que preserva a compatibilidade com a proteção CSRF baseada em token.

<a name="queue-routing"></a>
### Roteamento de Filas

O Laravel 13 adiciona [roteamento de filas por classe](/docs/{{version}}/queues#queue-routing) via `Queue::route(...)`, permitindo que você defina regras padrão de roteamento de fila / conexão para jobs específicos em um local central:

```php
Queue::route(ProcessPodcast::class, connection: 'redis', queue: 'podcasts');
```

<a name="php-attributes"></a>
### Atributos PHP Expandidos

O Laravel 13 continua expandindo o suporte a atributos PHP first-party em todo o framework, tornando aspectos comuns de configuração e comportamento mais declarativos e colocados junto às suas classes e métodos.

Adições notáveis incluem atributos de controlador e de autorização como [`#[Middleware]`](/docs/{{version}}/controllers#controller-middleware) e [`#[Authorize]`](/docs/{{version}}/controllers#authorization-attributes), bem como controles de jobs orientados a filas como [`#[Tries]`](/docs/{{version}}/queues#max-job-attempts-and-timeout), [`#[Backoff]`](/docs/{{version}}/queues#dealing-with-failed-jobs), [`#[Timeout]`](/docs/{{version}}/queues#max-job-attempts-and-timeout) e [`#[FailOnTimeout]`](/docs/{{version}}/queues#failing-on-timeout).

Por exemplo, middleware de controlador e verificações de policy agora podem ser declarados diretamente em classes e métodos:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Comment;
use App\Models\Post;
use Illuminate\Routing\Attributes\Controllers\Authorize;
use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
class CommentController
{
    #[Middleware('subscribed')]
    #[Authorize('create', [Comment::class, 'post'])]
    public function store(Post $post)
    {
        // ...
    }
}
```

Atributos adicionais também foram introduzidos em APIs de Eloquent, eventos, notificações, validação, testes e serialização de recursos, oferecendo a você uma opção consistente baseada em atributos em mais áreas do framework.

<a name="cache-touch"></a>
### Extensão de TTL do Cache

O Laravel agora inclui [`Cache::touch(...)`](/docs/{{version}}/cache), que permite estender o TTL de um item de cache existente sem recuperar e armazenar novamente seu valor.

<a name="semantic-search"></a>
### Busca Semântica / Vetorial

O Laravel 13 aprofunda seus recursos de busca semântica com suporte nativo a consultas vetoriais, fluxos de trabalho de embeddings e APIs relacionadas documentadas em [busca](/docs/{{version}}/search#semantic-vector-search), [consultas](/docs/{{version}}/queries#vector-similarity-clauses) e o [AI SDK](/docs/{{version}}/ai-sdk#embeddings).

Esses recursos tornam simples construir experiências de busca potencializadas por IA usando PostgreSQL + `pgvector`, incluindo busca por similaridade em embeddings gerados diretamente a partir de strings.

Por exemplo, você pode executar buscas de similaridade semântica diretamente a partir do construtor de consultas:

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', 'Best wineries in Napa Valley')
    ->limit(10)
    ->get();
```
