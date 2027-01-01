# Laravel AI SDK

- [Introdução](#introduction)
- [Instalação](#installation)
    - [Configuração](#configuration)
    - [URLs Base Personalizadas](#custom-base-urls)
    - [Providers Compatíveis com OpenAI](#openai-compatible-providers)
    - [Providers Sob Demanda](#on-demand-providers)
    - [Suporte a Providers](#provider-support)
- [Agentes](#agents)
    - [Enviando Prompts](#prompting)
    - [Contexto da Conversa](#conversation-context)
    - [Saída Estruturada](#structured-output)
    - [Anexos](#attachments)
    - [Streaming](#streaming)
    - [Broadcasting](#broadcasting)
    - [Enfileiramento](#queueing)
    - [Ferramentas](#tools)
    - [Carregamento Diferido de Ferramentas](#deferred-tool-loading)
    - [Ferramentas de Armazenamento de Arquivos](#file-storage-tools)
    - [Ferramentas MCP](#mcp-tools)
    - [Skills](#skills)
    - [Ferramentas do Provider](#provider-tools)
    - [Subagentes](#sub-agents)
    - [Middleware](#middleware)
    - [Agentes Anônimos](#anonymous-agents)
    - [Configuração do Agente](#agent-configuration)
    - [Opções do Provider](#provider-options)
    - [Cache de Prompts](#prompt-caching)
- [Aprovação Humana de Ferramentas](#human-tool-approval)
    - [Fluxo Completo de Aprovação](#complete-approval-flow)
- [Imagens](#images)
- [Áudio (TTS)](#audio)
- [Transcrição (STT)](#transcription)
- [Resumo de Texto](#text-summarization)
- [Embeddings](#embeddings)
    - [Embeddings Multimodais](#multimodal-embeddings)
    - [Consultando Embeddings](#querying-embeddings)
    - [Cache de Embeddings](#caching-embeddings)
- [Reordenação](#reranking)
    - [Reordenando Coleções](#reranking-collections)
- [Classificação](#classification)
    - [Classificando Imagens](#classifying-images)
    - [Decisões de Sim ou Não](#yes-or-no-decisions)
    - [Escolhendo em Coleções](#choosing-from-collections)
- [Arquivos](#files)
    - [Usando Arquivos Armazenados em Conversas](#using-stored-files-in-conversations)
- [Stores Vetoriais](#vector-stores)
    - [Adicionando Arquivos às Stores](#adding-files-to-stores)
    - [Listando Documentos da Store](#listing-store-documents)
- [Uso](#usage)
- [Failover](#failover)
- [Testes](#testing)
    - [Agentes](#testing-agents)
    - [Imagens](#testing-images)
    - [Áudio](#testing-audio)
    - [Transcrições](#testing-transcriptions)
    - [Embeddings](#testing-embeddings)
    - [Reordenação](#testing-reranking)
    - [Classificação](#testing-classification)
    - [Arquivos](#testing-files)
    - [Stores Vetoriais](#testing-vector-stores)
- [Eventos](#events)

<a name="introduction"></a>
## Introdução

O [Laravel AI SDK](https://github.com/laravel/ai) fornece uma API unificada e expressiva para interagir com providers de IA como OpenAI, Anthropic, Gemini e outros. Com o AI SDK, você pode criar agentes inteligentes com ferramentas e saída estruturada, gerar imagens, sintetizar e transcrever áudio, criar embeddings vetoriais e muito mais — tudo usando uma interface consistente e amigável ao Laravel.

Para conectar seus agentes ao Slack, Telegram, GitHub ou chat web, use o [Laravel Converse](/docs/{{version}}/converse). Para iniciar um novo agente com tudo já conectado, use o [Agent Kit](/docs/{{version}}/agent-kit).

<a name="installation"></a>
## Instalação

Você pode instalar o Laravel AI SDK via Composer:

```shell
composer require laravel/ai
```

Em seguida, você deve publicar os arquivos de configuração e de migração do AI SDK usando o comando Artisan `vendor:publish`:

```shell
php artisan vendor:publish --provider="Laravel\Ai\AiServiceProvider"
```

Por fim, você deve executar as migrações do banco de dados da sua aplicação. Isso criará as tabelas `agent_conversations` e `agent_conversation_messages` usadas pelo AI SDK para armazenar as conversas:

```shell
php artisan migrate
```

<a name="configuration"></a>
### Configuração

Você pode definir suas credenciais de provider de IA no arquivo de configuração `config/ai.php` da sua aplicação ou como variáveis de ambiente no arquivo `.env` da sua aplicação:

```ini
ANTHROPIC_API_KEY=
AZURE_OPENAI_API_KEY=
COHERE_API_KEY=
DEEPSEEK_API_KEY=
ELEVENLABS_API_KEY=
GEMINI_API_KEY=
GROQ_API_KEY=
LARAVEL_CLOUD_MODEL_GATEWAY_API_KEY=
MISTRAL_API_KEY=
OLLAMA_API_KEY=
OPENAI_API_KEY=
OPENAI_COMPATIBLE_API_KEY=
OPENAI_COMPATIBLE_URL=
OPENROUTER_API_KEY=
JINA_API_KEY=
TYPESAFE_API_KEY=
VOYAGEAI_API_KEY=
XAI_API_KEY=
```

Os modelos padrão usados para texto, imagens, áudio, transcrição e embeddings também podem ser configurados no arquivo de configuração `config/ai.php` da sua aplicação.

<a name="custom-base-urls"></a>
### URLs Base Personalizadas

Por padrão, o Laravel AI SDK se conecta diretamente ao endpoint público da API de cada provider. No entanto, você pode precisar rotear as requisições por um endpoint diferente — por exemplo, ao usar um serviço de proxy para centralizar o gerenciamento de chaves de API, implementar limitação de taxa ou rotear o tráfego por um gateway corporativo.

Você pode configurar URLs base personalizadas adicionando um parâmetro `url` à configuração do seu provider:

```php
'providers' => [
    'openai' => [
        'driver' => 'openai',
        'key' => env('OPENAI_API_KEY'),
        'url' => env('OPENAI_URL'),
    ],

    'anthropic' => [
        'driver' => 'anthropic',
        'key' => env('ANTHROPIC_API_KEY'),
        'url' => env('ANTHROPIC_URL'),
    ],
],
```

Isso é útil ao rotear requisições por um serviço de proxy (como LiteLLM ou Azure OpenAI Gateway) ou ao usar endpoints alternativos.

URLs base personalizadas são suportadas pelos seguintes providers: OpenAI, Anthropic, Gemini, Groq, Cohere, DeepSeek, xAI, OpenRouter e TypeSafe.

<a name="openai-compatible-providers"></a>
### Providers Compatíveis com OpenAI

Se você estiver usando uma API compatível com OpenAI, como LM Studio, vLLM, Together, Fireworks ou um gateway local, você pode configurar um provider `openai-compatible`. A opção `url` é obrigatória, enquanto a opção `key` é opcional e será enviada como um token bearer quando presente:

```php
'providers' => [
    'local' => [
        'driver' => 'openai-compatible',
        'url' => env('LOCAL_AI_URL'),
        'key' => env('LOCAL_AI_API_KEY'),
    ],
],
```

Uma vez configurado, você pode usar o provider nomeado como qualquer outro provider:

```php
agent()->prompt('What is Laravel?', provider: 'local', model: 'local-model');
```

Você também pode configurar um modelo de texto padrão para o provider para não precisar passar um modelo explicitamente:

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'text' => [
            'default' => env('LOCAL_AI_MODEL'),
        ],
    ],
],
```

Você pode adicionar cabeçalhos HTTP personalizados a cada requisição enviada ao provider definindo um array `headers` na sua configuração. Isso é útil quando um endpoint exige um cabeçalho adicional de identificação ou autenticação além do token bearer:

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'headers' => [
        'X-Tenant-Id' => env('LOCAL_AI_TENANT_ID'),
    ],
],
```

Providers compatíveis com OpenAI suportam geração de texto, streaming, ferramentas, saída estruturada, anexos de imagem, embeddings, transcrição e classificação. Se o seu endpoint exigir campos adicionais no corpo da requisição, forneça-os usando as [opções do provider](#provider-options).

<a name="openai-compatible-embeddings"></a>
#### Embeddings Compatíveis com OpenAI

Como endpoints arbitrários não têm modelos conhecidos, você deve configurar um modelo de embeddings padrão para usar `embeddings()` com um provider compatível com OpenAI. Você também pode configurar um valor fixo de dimensões; se omitido, a requisição é enviada sem um parâmetro `dimensions` e as dimensões nativas do modelo são utilizadas.

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'embeddings' => [
            'default' => 'text-embedding-qwen3-embedding-0.6b',
            'dimensions' => 1024, // optional
        ],
    ],
],
```

<a name="openai-compatible-transcriptions"></a>
#### Transcrições Compatíveis com OpenAI

Da mesma forma, você deve configurar um modelo de transcrição padrão para usar `Transcription` com um provider compatível com OpenAI. O áudio será enviado para a rota `/audio/transcriptions` do endpoint como uma requisição multipart padrão:

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'transcription' => [
            'default' => 'whisper-1',
        ],
    ],
],
```

> [!NOTE]
> Providers compatíveis com OpenAI e Groq não suportam diarização. Invocar o método `diarize` ao usar esses providers lançará uma exceção.

<a name="openai-compatible-classification"></a>
#### Classificação Compatível com OpenAI

Se o seu endpoint implementar o endpoint de decisões da OpenAI, você pode usar a [classificação](#classification) com um provider compatível com OpenAI. O SDK envia as perguntas para a rota `/decisions` do endpoint e suporta [anexos de imagem](#classifying-images). Como o SDK não sabe quais modelos o seu endpoint suporta, configure um modelo de classificação padrão ou passe um modelo para o método `classify`:

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'classification' => [
            'default' => env('LOCAL_AI_MODEL'),
        ],
    ],
],
```

<a name="on-demand-providers"></a>
### Providers Sob Demanda

Às vezes, você pode precisar usar credenciais de provider que não estão definidas no arquivo de configuração da sua aplicação, como chaves de API armazenadas no seu banco de dados para cada tenant de uma aplicação multitenant. Você pode usar o método `Ai::build` para criar um provider a partir de um array de configuração. O array deve ter a mesma estrutura de uma entrada de provider no arquivo de configuração `config/ai.php` da sua aplicação:

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Ai;

$response = (new SalesCoach)->prompt('Analyze this sales transcript...', provider: [
    Ai::build([
        'driver' => 'anthropic',
        'key' => $user->anthropic_key,
    ]),
]);
```

Providers sob demanda podem ser usados em qualquer lugar em que um provider seja aceito, incluindo listas de [failover](#failover) e ao gerar imagens, áudio, transcrições e embeddings. Para especificar um modelo para um provider sob demanda, inclua um array `models` na sua configuração:

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...', provider: [
    Ai::build(['driver' => 'anthropic', 'key' => $user->anthropic_key]),
    Ai::build([
        'driver' => 'openai',
        'key' => $user->openai_key,
        'models' => ['text' => ['default' => 'gpt-6']],
    ]),
]);
```

Quando um agente deve sempre usar um provider sob demanda, você pode retornar o provider a partir do método `provider` do agente. Como o provider é reconstruído quando o agente é usado, essa abordagem também funciona bem para agentes [enfileirados](#queueing):

```php
use Laravel\Ai\Ai;
use Laravel\Ai\Providers\Provider;

public function provider(): Provider
{
    return Ai::build($this->user->aiConfiguration());
}
```

> [!NOTE]
> Você deve passar providers sob demanda dentro de um array, como mostrado nos exemplos acima. Se você der um `name` a um provider sob demanda no seu array de configuração, o nome pode não corresponder a um provider integrado ou a um provider definido no seu arquivo de configuração `config/ai.php`.

<a name="provider-support"></a>
### Suporte a Providers

O AI SDK suporta uma variedade de providers em seus recursos. A tabela a seguir resume quais providers estão disponíveis para cada recurso:

<div class="overflow-auto">

| Recurso | Providers |
|---|---|
| Texto | OpenAI, OpenAI Compatible, Anthropic, Gemini, Azure, Bedrock, Groq, xAI, DeepSeek, Mistral, Ollama, OpenRouter, Cohere, Laravel Cloud |
| Imagens | OpenAI, Gemini, xAI, Azure, Bedrock, OpenRouter |
| TTS | OpenAI, ElevenLabs, Gemini, Mistral, OpenRouter |
| STT | OpenAI, OpenAI Compatible, ElevenLabs, Groq, Mistral, Gemini, OpenRouter |
| Embeddings | OpenAI, OpenAI Compatible, Gemini, Azure, Bedrock, Cohere, Mistral, Jina, VoyageAI, Ollama, OpenRouter, Laravel Cloud |
| Reordenação | Cohere, Jina, VoyageAI, Bedrock, OpenRouter |
| Classificação | OpenAI, OpenAI Compatible, Gemini, TypeSafe, OpenRouter, Laravel Cloud |
| Arquivos | OpenAI, Anthropic, Gemini, Azure, OpenRouter |

</div>

O enum `Laravel\Ai\Enums\Lab` pode ser usado para referenciar providers em todo o seu código em vez de usar strings simples:

```php
use Laravel\Ai\Enums\Lab;

Lab::Anthropic;
Lab::OpenAI;
Lab::OpenAICompatible;
Lab::Gemini;
// ...
```

<a name="agents"></a>
## Agentes

Agentes são o bloco fundamental para interagir com providers de IA no Laravel AI SDK. Cada agente é uma classe PHP dedicada que encapsula as instruções, o contexto da conversa, as ferramentas e o esquema de saída necessários para interagir com um modelo de linguagem grande. Pense em um agente como um assistente especializado — um treinador de vendas, um analisador de documentos, um bot de suporte — que você configura uma vez e aciona com prompts conforme necessário em toda a sua aplicação.

Você pode criar um agente via o comando Artisan `make:agent`:

```shell
php artisan make:agent SalesCoach

php artisan make:agent SalesCoach --structured
```

Dentro da classe do agente gerada, você pode definir o prompt do sistema / instruções, o contexto das mensagens, as ferramentas disponíveis e o esquema de saída (se aplicável):

```php
<?php

namespace App\Ai\Agents;

use App\Ai\Tools\RetrievePreviousTranscripts;
use App\Models\History;
use App\Models\User;
use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Messages\Message;
use Laravel\Ai\Promptable;
use Stringable;

class SalesCoach implements Agent, Conversational, HasTools, HasStructuredOutput
{
    use Promptable;

    public function __construct(public User $user) {}

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return 'You are a sales coach, analyzing transcripts and providing feedback and an overall sales strength score.';
    }

    /**
     * Obter a lista de mensagens que compõem a conversa até o momento
     */
    public function messages(): iterable
    {
        return History::where('user_id', $this->user->id)
            ->latest()
            ->limit(50)
            ->get()
            ->reverse()
            ->map(function ($message) {
                return new Message($message->role, $message->content);
            })->all();
    }

    /**
     * Obter as ferramentas disponíveis para o agente
     *
     * @return Tool[]
     */
    public function tools(): iterable
    {
        return [
            new RetrievePreviousTranscripts,
        ];
    }

    /**
     * Obter a definição de esquema de saída estruturada do agente
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'feedback' => $schema->string()->required(),
            'score' => $schema->integer()->min(1)->max(10)->required(),
        ];
    }
}
```

<a name="prompting"></a>
### Enviando Prompts

Para enviar um prompt a um agente, primeiro crie uma instância usando o método `make` ou a instanciação padrão e, em seguida, chame `prompt`:

```php
$response = (new SalesCoach)
    ->prompt('Analyze this sales transcript...');

return (string) $response;
```

O método `make` resolve seu agente a partir do container, permitindo a injeção automática de dependências. Você também pode passar argumentos para o construtor do agente:

```php
$agent = SalesCoach::make(user: $user);
```

Ao passar argumentos adicionais para o método `prompt`, você pode substituir o provider, o modelo ou o timeout HTTP padrão ao enviar o prompt:

```php
$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: Lab::Anthropic,
    model: 'claude-sonnet-5',
    timeout: 120,
);
```

<a name="raw-http-responses"></a>
#### Respostas HTTP Brutas

Toda resposta retornada por um agente gerador de texto expõe a resposta HTTP bruta da chamada subjacente à API do provider por meio de uma propriedade `raw`. Isso dá acesso a informações específicas do provider que não fazem parte da resposta genérica do AI SDK — cabeçalhos de limitação de taxa, IDs de requisição ou outros campos exatos do payload:

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

$response->raw; // Illuminate\Http\Client\Response|null

$response->raw->header('X-RateLimit-Remaining-Requests');
$response->raw->json('id');
```

Em um loop de chamada de ferramentas, cada etapa retém a resposta bruta da sua própria requisição:

```php
foreach ($response->steps as $step) {
    $step->raw?->header('X-RateLimit-Remaining-Requests');
}
```

Respostas de imagem, transcrição, embeddings, reordenação, classificação e arquivos expõem a mesma propriedade `raw`. Por exemplo, você pode ler o custo que a OpenRouter relata para uma requisição:

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for(['Hello world'])->generate(provider: 'openrouter');

$response->raw?->json('usage.cost');
```

> **Nota:** A propriedade `raw` é `null` ao transmitir uma resposta em streaming, ao usar o provider Bedrock (que realiza suas chamadas de API por meio do AWS SDK em vez de um cliente HTTP), em embeddings servidos integralmente a partir do [cache](#caching-embeddings), em respostas serializadas e em respostas simuladas, a menos que uma seja fornecida explicitamente via `withRawResponse`.

<a name="conversation-context"></a>
### Contexto da Conversa

Se o seu agente implementar a interface `Conversational`, você pode usar o método `messages` para retornar o contexto da conversa anterior, se aplicável:

```php
/**
 * Get the list of messages comprising the conversation so far.
 */
public function messages(): iterable
{
    return $this->user->history()
        ->latest()
        ->limit(50)
        ->get()
        ->reverse()
        ->map(fn ($message) => new Message(
            $message->role, $message->content,
        ))->all();
}
```

Se o seu agente não implementar a interface `Conversational`, você pode usar o método `withMessages` para fornecer o histórico da conversa para uma única execução, como um histórico publicado pelo frontend da sua aplicação:

```php
use Laravel\Ai\Messages\Message;

$response = (new SalesCoach)
    ->withMessages([
        new Message('user', 'Analyze this sales transcript...'),
        new Message('assistant', 'The rep never asked for the close.'),
    ])
    ->prompt('What should they say next time?');
```

Agentes que implementam a interface `Conversational` carregam seu próprio histórico, portanto, combinar as duas abordagens lançará uma `LogicException`.

<a name="remembering-conversations"></a>
#### Lembrando Conversas

> **Aviso:** Antes de usar a trait `RemembersConversations`, você deve publicar e executar as migrações do AI SDK usando o comando Artisan `vendor:publish`. Essas migrações criarão as tabelas necessárias no banco de dados para armazenar as conversas.

Se você quiser que o Laravel armazene e recupere automaticamente o histórico de conversas do seu agente, você pode usar a trait `RemembersConversations`. Essa trait fornece uma maneira simples de persistir mensagens da conversa no banco de dados sem implementar manualmente a interface `Conversational`:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, Conversational
{
    use Promptable, RemembersConversations;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): string
    {
        return 'You are a sales coach...';
    }
}
```

Ao usar a trait `RemembersConversations`, não defina manualmente um método `messages` na classe do seu agente. Se um método `messages` estiver presente, ele terá precedência sobre a implementação da trait e o histórico da conversa não será carregado a partir do banco de dados.

Para iniciar uma nova conversa para um usuário, chame o método `forUser` antes de enviar o prompt:

```php
$response = (new SalesCoach)->forUser($user)->prompt('Hello!');

$conversationId = $response->conversationId;
```

O ID da conversa é retornado na resposta e pode ser armazenado para referência futura. Se você quiser recuperar todas as conversas de um usuário usando o Eloquent, você pode adicionar a trait `HasConversations` ao seu model de usuário:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Laravel\Ai\Concerns\HasConversations;

class User extends Authenticatable
{
    use HasConversations;
}
```

Uma vez adicionada a trait ao seu model, você pode recuperar e consultar as conversas do usuário por meio do relacionamento `conversations`:

```php
$conversations = $user->conversations()
    ->latest('updated_at')
    ->paginate(20);
```

Para continuar uma conversa existente, use o método `continue`:

```php
$response = (new SalesCoach)
    ->continue($conversationId, as: $user)
    ->prompt('Tell me more about that.');
```

O método `continueOrStart` pode ser usado para continuar a conversa indicada ou iniciar uma nova conversa se o ID dado for `null`:

```php
$response = (new SalesCoach)
    ->continueOrStart($conversationId, as: $user)
    ->prompt('Hello!');
```

Ao usar a trait `RemembersConversations`, as mensagens anteriores são carregadas automaticamente e incluídas no contexto da conversa ao enviar o prompt. Novas mensagens (tanto do usuário quanto do assistente) são armazenadas automaticamente após cada interação. Cada resposta também contém os IDs da conversa e das mensagens que foram armazenadas:

```php
$response->conversationId;
$response->userMessageId;
$response->assistantMessageId;
```

Por padrão, o AI SDK gera um título para cada nova conversa fazendo uma requisição adicional à IA. Se você quiser desativar os títulos de conversa gerados por IA, poderá definir a opção de configuração `ai.conversations.generate_title` como `false` no arquivo de configuração `config/ai.php` da sua aplicação:

```php
'conversations' => [
    'generate_title' => false,
],
```

Quando os títulos de conversa gerados por IA estiverem desativados, uma versão truncada do prompt inicial será usada como título da conversa.

<a name="conversation-participants"></a>
#### Participantes da Conversa

Embora os usuários sejam os participantes de conversa mais comuns, as conversas podem pertencer a qualquer model Eloquent. Use o método `forParticipant` para iniciar uma conversa para outro tipo de model:

```php
$response = (new SalesCoach)
    ->forParticipant($team)
    ->prompt('Review our latest sales results.');
```

A classe morph e a chave primária do participante são armazenadas junto com a conversa. Portanto, models de tipos diferentes que têm a mesma chave primária, como `User` ID `1` e `Team` ID `1`, têm históricos de conversa separados. O método `forUser` é um alias de `forParticipant`.

Você pode continuar a conversa mais recente do participante com o agente usando o método `continueLastConversation`. As conversas têm escopo restrito ao agente, portanto, somente conversas das quais o agente participou serão continuadas:

```php
$response = (new SalesCoach)
    ->continueLastConversation($team)
    ->prompt('Tell me more about that.');
```

Ao continuar uma conversa específica, passe o participante para o método `continue`:

```php
$response = (new SalesCoach)
    ->continue($conversationId, as: $team)
    ->prompt('Tell me more about that.');
```

A trait `HasConversations` pode ser adicionada a qualquer model Eloquent que participe de conversas. O relacionamento `conversations` resultante é um relacionamento polimórfico com escopo no tipo e na chave primária desse model. Você também pode acessar o participante que possui uma conversa por meio do seu relacionamento inverso:

```php
$conversations = $team->conversations;

$participant = $conversation->participant;
```

Se a sua aplicação usar vários tipos de model de participante, você deve considerar definir um [morph map do Eloquent](/docs/{{version}}/eloquent-relationships#custom-polymorphic-types) para que os tipos de participante armazenados não fiquem acoplados aos nomes das classes dos seus models.

> [!WARNING]
> Os métodos `continue` e `continueOrStart` não verificam se o participante indicado possui a conversa. A sua aplicação deve autorizar o acesso à conversa antes de continuá-la.

<a name="inspecting-stored-conversations"></a>
#### Inspecionando Conversas Armazenadas

Ao exibir uma conversa aos seus usuários, você geralmente precisa de detalhes como IDs de mensagens, timestamps e chamadas de ferramentas. Você pode resolver o store de conversa a partir do service container para ler as mensagens armazenadas sem consultar diretamente as tabelas do AI SDK:

```php
use Laravel\Ai\Contracts\ConversationStore;

$store = app(ConversationStore::class);
```

As mensagens são paginadas da mais recente para a mais antiga usando um cursor e são retornadas como instâncias de `StoredMessage`, que contêm o ID, os timestamps, o uso, os metadados e os anexos de cada mensagem:

```php
$messages = $store->paginateConversationMessages($conversationId, perPage: 25);

foreach ($messages as $message) {
    $message->id;
    $message->role;
    $message->content;
    $message->createdAt;
    $message->usage;
    $message->status;
}
```

Cada turno, que consiste em um prompt do usuário e na resposta do assistente, é armazenado como uma lista de etapas. Uma etapa é uma única requisição ao provider, portanto, um turno em que o modelo chama ferramentas conterá várias etapas. Cada resultado de ferramenta é registrado na chamada de ferramenta que o produziu. Os métodos `toolCalls`, `providerToolCalls` e `toolResults` achatam essas etapas em ordem, para que você não precise percorrê-las manualmente:

```php
$message->steps;

$message->toolCalls();
$message->providerToolCalls();
$message->toolResults();
```

Uma chamada de ferramenta contém um `result` quando foi executada. Chamadas de ferramenta que contêm um `approval_reason`, mas nenhum `result`, ainda estão aguardando uma [aprovação de ferramenta](#human-tool-approval).

A propriedade `status` contém uma instância de `Laravel\Ai\Enums\MessageStatus`. Um turno que falhou no meio do caminho é armazenado como `Failed` junto com as etapas que já havia concluído, para que as chamadas de ferramenta executadas antes da falha permaneçam no histórico. Quando a conversa continua, qualquer chamada de ferramenta sem um resultado registrado é enviada ao modelo marcada como interrompida, pois o Laravel não consegue determinar se ela foi executada.

Antes de continuar uma conversa por meio de um ID fornecido pelo frontend da sua aplicação, você deve verificar se a conversa foi armazenada para o participante indicado:

```php
abort_unless($store->conversationBelongsTo(
    $conversationId, $user->getMorphClass(), $user->getKey()
), 403);
```

Se o turno mais recente estiver pausado aguardando [aprovação de ferramenta](#human-tool-approval), você pode renderizar suas chamadas de ferramenta pendentes após um recarregamento da página sem retomar a execução:

```php
foreach ($store->pendingApprovalsFor($conversationId) as $approval) {
    // $approval->id, $approval->tool, $approval->arguments, $approval->reason...
}
```

Esses métodos são definidos pelos contratos `PaginatesConversations`, `VerifiesConversationOwnership` e `ResolvesPendingApprovals`. O store de banco de dados incluído implementa os três, enquanto um store personalizado pode implementar apenas os contratos de que necessita.

<a name="structured-output"></a>
### Saída Estruturada

Se você quiser que o seu agente retorne saída estruturada, implemente a interface `HasStructuredOutput`, que exige que o seu agente defina um método `schema`:

```php
<?php

namespace App\Ai\Agents;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasStructuredOutput
{
    use Promptable;

    // ...

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'score' => $schema->integer()->required(),
        ];
    }
}
```

Ao enviar um prompt a um agente que retorna saída estruturada, você pode acessar o `StructuredAgentResponse` retornado como um array:

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

return $response['score'];
```

<a name="structured-output-nested-objects"></a>
#### Objetos Aninhados

Para definir saída estruturada aninhada, use o método `object` com uma closure:

```php
<?php

namespace App\Ai\Agents;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasStructuredOutput
{
    use Promptable;

    // ...

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'score' => $schema->integer()->required(),
            'metadata' => $schema->object(fn ($schema) => [
                'confidence' => $schema->string()->enum(['low', 'medium', 'high'])->required(),
                'language' => $schema->string()->required(),
            ])->required(),
        ];
    }
}
```

<a name="structured-output-arrays-of-objects"></a>
#### Arrays de Objetos

Se o seu agente deve retornar uma lista de itens estruturados, combine os métodos `array` e `object`:

```php
public function schema(JsonSchema $schema): array
{
    return [
        'feedback' => $schema->array()
            ->items(
                $schema->object(fn ($schema) => [
                    'comment' => $schema->string()->required(),
                    'score' => $schema->integer()->required(),
                ])
            )
            ->required(),
    ];
}
```

Se um valor puder corresponder a um de vários esquemas, use o método `anyOf`:

```php
public function schema(JsonSchema $schema): array
{
    return [
        'content' => $schema->anyOf([
            $schema->object(fn ($schema) => [
                'type' => $schema->string()->enum(['article'])->required(),
                'title' => $schema->string()->required(),
            ]),
            $schema->object(fn ($schema) => [
                'type' => $schema->string()->enum(['image'])->required(),
                'url' => $schema->string()->required(),
            ]),
        ])->required(),
    ];
}
```

<a name="attachments"></a>
### Anexos

Ao enviar um prompt, você também pode passar anexos junto com o prompt para permitir que o modelo inspecione imagens e documentos:

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Files;

$response = (new SalesCoach)->prompt(
    'Analyze the attached sales transcript...',
    attachments: [
        Files\Document::fromStorage('transcript.pdf'), // Attach a document from a filesystem disk...
        Files\Document::fromPath('/home/laravel/transcript.md'), // Attach a document from a local path...
        $request->file('transcript'), // Attach an uploaded file...
    ]
);
```

Da mesma forma, a classe `Laravel\Ai\Files\Image` pode ser usada para anexar imagens a um prompt:

```php
use App\Ai\Agents\ImageAnalyzer;
use Laravel\Ai\Files;

$response = (new ImageAnalyzer)->prompt(
    'What is in this image?',
    attachments: [
        Files\Image::fromStorage('photo.jpg'), // Attach an image from a filesystem disk...
        Files\Image::fromPath('/home/laravel/photo.jpg'), // Attach an image from a local path...
        $request->file('photo'), // Attach an uploaded file...
    ]
);
```

<a name="streaming"></a>
### Streaming

Você pode transmitir a resposta de um agente em streaming invocando o método `stream`. O `StreamableAgentResponse` retornado pode ser retornado de uma rota para enviar automaticamente uma resposta em streaming (SSE) ao cliente:

```php
use App\Ai\Agents\SalesCoach;

Route::get('/coach', function () {
    return (new SalesCoach)->stream('Analyze this sales transcript...');
});
```

O método `then` pode ser usado para fornecer uma closure que será invocada quando toda a resposta tiver sido transmitida em streaming ao cliente:

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Responses\StreamedAgentResponse;

Route::get('/coach', function () {
    return (new SalesCoach)
        ->stream('Analyze this sales transcript...')
        ->then(function (StreamedAgentResponse $response) {
            // $response->text, $response->events, $response->usage...
        });
});
```

Como alternativa, você pode iterar manualmente pelos eventos transmitidos em streaming:

```php
$stream = (new SalesCoach)->stream('Analyze this sales transcript...');

foreach ($stream as $event) {
    // ...
}
```

A resposta também contém o raciocínio do modelo e quaisquer fontes que ele tenha citado. Ambos são armazenados junto com a mensagem do assistente ao usar a trait `RemembersConversations`:

```php
use Laravel\Ai\Responses\StreamedAgentResponse;

(new SalesCoach)
    ->stream('Analyze this sales transcript...')
    ->then(function (StreamedAgentResponse $response) {
        $response->reasoning; // '' a menos que o modelo tenha retornado texto de raciocínio
        $response->meta->citations;
    });
```

O raciocínio também está disponível nas respostas retornadas pelo método `prompt`.

<a name="streaming-using-the-vercel-ai-sdk-protocol"></a>
<a name="stream-protocols"></a>
#### Protocolos de Stream

Por padrão, as respostas transmitidas em streaming usam o próprio formato de eventos do AI SDK. No entanto, você pode usar um protocolo de streaming de frontend, o que permite parear o seu agente com uma interface de chat existente em vez de criar a sua própria.

Você pode transmitir os eventos em streaming usando o [protocolo de stream do Vercel AI SDK](https://ai-sdk.dev/docs/ai-sdk-ui/stream-protocol) invocando o método `usingVercelDataProtocol` na resposta em stream:

```php
use App\Ai\Agents\SalesCoach;

Route::get('/coach', function () {
    return (new SalesCoach)
        ->stream('Analyze this sales transcript...')
        ->usingVercelDataProtocol();
});
```

Você pode passar um ID de mensagem se o frontend da sua aplicação atribuir o seu próprio:

```php
->usingVercelDataProtocol($request->string('messageId'));
```

Como alternativa, o método `usingAgentUserInteractionProtocol` pode ser usado para transmitir em streaming usando o [protocolo Agent User Interaction (AG-UI)](https://docs.ag-ui.com):

```php
Route::post('/coach', function (Request $request) {
    return (new SalesCoach)
        ->forUser($request->user())
        ->stream($request->string('prompt'))
        ->usingAgentUserInteractionProtocol();
});
```

Os argumentos `threadId` e `runId` são opcionais e, por padrão, assumem os valores do ID da conversa e do ID da invocação:

```php
->usingAgentUserInteractionProtocol(
    threadId: $request->input('threadId'),
    runId: $request->input('runId'),
);
```

Para usar um protocolo que o AI SDK não implementa, você pode passar sua própria implementação de `Laravel\Ai\Streaming\Protocols\StreamProtocol` para o método `usingProtocol`:

```php
use App\Ai\Protocols\CustomProtocol;

return (new SalesCoach)
    ->stream('Analyze this sales transcript...')
    ->usingProtocol(new CustomProtocol);
```

<a name="chat-requests"></a>
<a name="frontend-integration"></a>
#### Integração com o Frontend

Para adicionar uma interface de chat às páginas da sua aplicação, use o [chat web do Laravel Converse](/docs/{{version}}/converse#web-chat).

Se você estiver construindo sua própria interface com uma biblioteca como `useChat` da Vercel ou o CopilotKit, sua aplicação só precisa lidar com as requisições que ela envia. Cada requisição contém o histórico da conversa, a mensagem do usuário mais recente e quaisquer respostas de aprovação de ferramentas.

Os métodos `Vercel::chat` e `AgentUserInteraction::chat` convertem uma requisição desse tipo em um objeto que pode ser passado diretamente para o método `stream` de um agente:

```php
use Laravel\Ai\Vercel\Vercel;

Route::post('/chat', function (Request $request) {
    $chat = Vercel::chat($request);

    return (new SupportAgent)
        ->withMessages($chat->history())
        ->stream($chat)
        ->usingProtocol($chat->protocol());
});
```

Se a requisição contiver [decisões de aprovação](#human-tool-approval), o agente retomará a execução usando essas decisões. Caso contrário, o agente recebe como prompt a mensagem do usuário mais recente e os anexos da requisição. O método `protocol` retorna o protocolo usado pelo cliente.

> [!NOTE]
> Agentes que implementam a interface `Conversational` carregam seu próprio histórico, portanto, o método `withMessages` pode ser omitido.

O método `AgentUserInteraction::chat` fornece a mesma API para clientes AG-UI, além dos IDs de thread e de execução da requisição:

```php
use Laravel\Ai\AgentUserInteraction\AgentUserInteraction;

$chat = AgentUserInteraction::chat($request);

$chat->threadId();
$chat->runId();
```

Você também pode converter mensagens armazenadas de volta para o formato que um cliente espera, permitindo que o cliente exiba uma conversa anterior, por exemplo, após um recarregamento da página:

```php
$messages = $conversation->messages()->oldest()->get();

return ['messages' => Vercel::toUiMessages($messages)];
```

O método `AgentUserInteraction::toClientState` realiza a mesma conversão para clientes AG-UI, além de retornar quaisquer interrupções por aprovação pendente:

```php
return AgentUserInteraction::toClientState($messages);
```

<a name="broadcasting"></a>
### Broadcasting

Você pode transmitir eventos em streaming por broadcasting de algumas maneiras diferentes. Primeiro, você pode simplesmente invocar o método `broadcast` ou `broadcastNow` em um evento transmitido em streaming:

```php
use App\Ai\Agents\SalesCoach;
use Illuminate\Broadcasting\Channel;

$stream = (new SalesCoach)->stream('Analyze this sales transcript...');

foreach ($stream as $event) {
    $event->broadcast(new Channel('channel-name'));
}
```

Ou você pode invocar o método `broadcastOnQueue` de um agente para enfileirar a operação do agente e transmitir os eventos em streaming por broadcasting conforme eles ficam disponíveis:

```php
(new SalesCoach)->broadcastOnQueue(
    'Analyze this sales transcript...',
    new Channel('channel-name'),
);
```

Cada evento é transmitido por broadcasting sob o seu tipo, como `stream_start`, `text_delta`, `tool_call`, `tool_result` e `stream_end`. Erros retornados pelo provider são sempre transmitidos por broadcasting como `error`, e o código de erro do próprio provider está disponível na chave `type` do payload. Quando um broadcasting enfileirado falha, um evento `stream_failed` é transmitido para que o seu frontend possa parar de aguardar a resposta. Como esses são [nomes de broadcast personalizados](/docs/{{version}}/broadcasting#broadcast-name), você deve prefixá-los com um `.` ao [escutar com o Laravel Echo](/docs/{{version}}/broadcasting#listening-for-events):

```js
Echo.channel('channel-name')
    .listen('.text_delta', (event) => {
        // event.delta...
    })
    .listen('.error', (event) => {
        // event.type, event.message...
    })
    .listen('.stream_failed', (event) => {
        // ...
    });
```

<a name="skipping-oversized-events"></a>
#### Ignorando Eventos de Tamanho Excessivo

Algumas plataformas de broadcasting limitam mensagens WebSocket a aproximadamente 10 KB. Eventos de stream com muitos dados, como grandes resultados de ferramentas, podem exceder esse limite e fazer o broadcasting falhar. Você pode excluir tipos de evento específicos do broadcasting usando o atributo `WithoutBroadcasting`:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Attributes\WithoutBroadcasting;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;
use Laravel\Ai\Streaming\Events\ToolCall;
use Laravel\Ai\Streaming\Events\ToolResult;

#[WithoutBroadcasting(ToolCall::class, ToolResult::class)]
class SearchAgent implements Agent, HasTools
{
    use Promptable;

    // ...
}
```

Os eventos excluídos nunca são transmitidos por broadcasting, mas ainda são persistidos na tabela `agent_conversation_messages`, para que o seu frontend possa carregar os dados completos das ferramentas após a conclusão do stream. Isso funciona tanto para broadcasting enfileirado (`broadcastOnQueue`) quanto síncrono (`broadcast` / `broadcastNow`).

<a name="queueing"></a>
### Enfileiramento

Usando o método `queue` de um agente, você pode enviar um prompt ao agente e permitir que ele processe a resposta em segundo plano, sem deixar de manter sua aplicação rápida e responsiva. Os métodos `then` e `catch` podem ser usados para registrar closures que serão invocadas quando uma resposta estiver disponível ou se ocorrer uma exceção:

```php
use Illuminate\Http\Request;
use Laravel\Ai\Responses\AgentResponse;
use Throwable;

Route::post('/coach', function (Request $request) {
    (new SalesCoach)
        ->queue($request->input('transcript'))
        ->then(function (AgentResponse $response) {
            // ...
        })
        ->catch(function (Throwable $e) {
            // ...
        });

    return back();
});
```

<a name="tools"></a>
### Ferramentas

Ferramentas podem ser usadas para dar aos agentes funcionalidades adicionais que eles podem utilizar ao responder a prompts. Ferramentas podem ser criadas usando o comando Artisan `make:tool`:

```shell
php artisan make:tool RandomNumberGenerator
```

A ferramenta gerada será colocada no diretório `app/Ai/Tools` da sua aplicação. Cada ferramenta contém um método `handle` que será invocado pelo agente quando ele precisar utilizar a ferramenta:

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class RandomNumberGenerator implements Tool
{
    /**
     * Obter a descrição da finalidade da ferramenta
     */
    public function description(): Stringable|string
    {
        return 'This tool may be used to generate cryptographically secure random numbers.';
    }

    /**
     * Execute the tool.
     */
    public function handle(Request $request): Stringable|string
    {
        return (string) random_int($request['min'], $request['max']);
    }

    /**
     * Obter a definição de esquema da ferramenta
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'min' => $schema->integer()->min(0)->required(),
            'max' => $schema->integer()->required(),
        ];
    }
}
```

Uma vez definida a sua ferramenta, você pode retorná-la do método `tools` de qualquer um dos seus agentes:

```php
use App\Ai\Tools\RandomNumberGenerator;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        new RandomNumberGenerator,
    ];
}
```

<a name="runtime-tool-overrides"></a>
#### Substituições de Ferramentas em Tempo de Execução

O método `withTools` pode ser usado para substituir as ferramentas declaradas por uma instância de agente. Isso é útil para conjuntos de ferramentas por tenant ou controlados por feature flags:

```php
$response = (new SupportAgent)
    ->withTools([new LookupOrder])
    ->prompt('Where is order 12345?');
```

Você também pode passar uma closure, que recebe as ferramentas declaradas do agente, permitindo anexar ou filtrar essas ferramentas:

```php
$response = (new SupportAgent)
    ->withTools(fn (array $tools) => [...$tools, new LookupOrder])
    ->prompt('Where is order 12345?');
```

<a name="validating-tool-arguments"></a>
#### Validando Argumentos de Ferramentas

Embora o esquema da sua ferramenta restrinja os argumentos que um modelo pode fornecer, você pode validar os argumentos recebidos usando o método `validate` da requisição:

```php
public function handle(Request $request): Stringable|string
{
    $validated = $request->validate([
        'city' => 'required|string',
        'days' => 'required|integer|max:7',
    ]);

    return $this->forecast($validated['city'], $validated['days']);
}
```

Quando a validação falha, as mensagens de validação são retornadas ao modelo como o resultado da ferramenta, permitindo que ele corrija os argumentos e chame a ferramenta novamente.

<a name="repairing-tool-calls"></a>
#### Reparando Chamadas de Ferramentas

Use o atributo `RepairToolCalls` para permitir que um agente se recupere quando um modelo chama uma ferramenta local desconhecida. O Laravel devolve ao modelo a chamada que falhou, junto com os nomes das ferramentas locais disponíveis, permitindo que ele a corrija:

```php
use Laravel\Ai\Attributes\RepairToolCalls;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;

#[RepairToolCalls]
class SupportAgent implements Agent, HasTools
{
    use Promptable;

    // ...
}
```

Quando o Laravel deriva o número máximo de etapas automaticamente, esse atributo adiciona uma etapa para a chamada reparada. Limites explícitos de `MaxSteps` permanecem inalterados.

<a name="handling-tool-failures"></a>
#### Tratando Falhas de Ferramentas

Quando uma ferramenta lança uma exceção, a execução do agente continua. A exceção é relatada ao manipulador de exceções da sua aplicação, um [evento](#events) `ToolFailed` é despachado e o modelo recebe a falha como o resultado da ferramenta, permitindo que ele explique o que deu errado ou tente outra abordagem. Por exemplo, se uma ferramenta lançar uma exceção com a mensagem "O pedido 1234 não pode mais ser reembolsado.", o modelo recebe:

```text
The tool call failed: Order 1234 can no longer be refunded.
```

O resultado com falha está disponível por meio de `toolResults` da resposta, e respostas em streaming o emitem como um evento `tool_result` com falha. [Subagentes](#sub-agents) usados como ferramentas são tratados da mesma maneira quando lançam exceções.

<a name="similarity-search"></a>
#### Busca por Similaridade

A ferramenta `SimilaritySearch` permite que os agentes pesquisem documentos semelhantes a uma consulta usando embeddings vetoriais armazenados no seu banco de dados. Isso é útil para a geração aumentada por recuperação (RAG) quando você quer dar aos agentes acesso para pesquisar os dados da sua aplicação.

A maneira mais simples de criar uma ferramenta de busca por similaridade é usando o método `usingModel` com um model Eloquent que tenha embeddings vetoriais:

```php
use App\Models\Document;
use Laravel\Ai\Tools\SimilaritySearch;

public function tools(): iterable
{
    return [
        SimilaritySearch::usingModel(Document::class, 'embedding'),
    ];
}
```

O primeiro argumento é a classe do model Eloquent e o segundo argumento é a coluna que contém os embeddings vetoriais.

Você também pode fornecer um limiar mínimo de similaridade entre `0.0` e `1.0` e uma closure para personalizar a consulta:

```php
SimilaritySearch::usingModel(
    model: Document::class,
    column: 'embedding',
    minSimilarity: 0.7,
    limit: 10,
    query: fn ($query) => $query->where('published', true),
),
```

Para mais controle, você pode criar uma ferramenta de busca por similaridade com uma closure personalizada que retorna os resultados da busca:

```php
use App\Models\Document;
use Laravel\Ai\Tools\SimilaritySearch;

public function tools(): iterable
{
    return [
        new SimilaritySearch(using: function (string $query) {
            return Document::query()
                ->where('user_id', $this->user->id)
                ->whereVectorSimilarTo('embedding', $query)
                ->limit(10)
                ->get();
        }),
    ];
}
```

Você pode personalizar a descrição da ferramenta usando o método `withDescription`:

```php
SimilaritySearch::usingModel(Document::class, 'embedding')
    ->withDescription('Search the knowledge base for relevant articles.'),
```

<a name="deferred-tool-loading"></a>
### Carregamento Diferido de Ferramentas

Por padrão, cada ferramenta exposta por um agente é enviada ao provider a cada requisição. Quando um agente fornece um grande número de ferramentas, isso consome tokens e pode reduzir a precisão da seleção de ferramentas do modelo. Usando a ferramenta do provider `ToolSearch` com OpenAI, Azure ou Anthropic, você pode adiar as definições de ferramentas para que o provider só as carregue quando forem necessárias:

```php
use App\Ai\Tools\RefundOrder;
use App\Ai\Tools\SearchInvoices;
use App\Ai\Tools\Weather;
use Laravel\Ai\Providers\Tools\ToolSearch;

public function tools(): iterable
{
    return [
        new Weather,
        new ToolSearch(tools: [
            new SearchInvoices,
            new RefundOrder,
        ]),
    ];
}
```

As ferramentas encapsuladas não requerem nenhuma modificação. O provider pesquisará e carregará essas ferramentas quando forem relevantes para o prompt, após o que o agente poderá chamá-las como qualquer outra ferramenta.

Ao usar o Anthropic, o argumento `strategy` pode ser usado para determinar como o provider deve pesquisar as ferramentas diferidas. As estratégias suportadas são `regex` (padrão) e `bm25`:

```php
new ToolSearch(tools: [new SearchInvoices], strategy: 'bm25'),
```

Ao usar o Anthropic, opções adicionais específicas do provider podem ser passadas para a ferramenta de busca usando o método `withProviderOptions`:

```php
(new ToolSearch(tools: [new SearchInvoices]))
    ->withProviderOptions(['cache_control' => ['type' => 'ephemeral']]),
```

> [!WARNING]
> Providers que não suportam busca de ferramentas lançarão uma exceção em vez de descartar silenciosamente as ferramentas diferidas. Além disso, o Anthropic exige que pelo menos uma ferramenta seja fornecida fora do encapsulamento `ToolSearch`.

<a name="file-storage-tools"></a>
### Ferramentas de Armazenamento de Arquivos

A factory de ferramentas `FileStorage` permite dar aos agentes acesso a um [disco de filesystem](/docs/{{version}}/filesystem) do Laravel. O método `all` retorna ferramentas que permitem ao agente listar, ler, inspecionar, gerar URLs de arquivos, escrever, excluir, copiar e mover arquivos no disco informado:

```php
use Laravel\Ai\Tools\FileStorage;

public function tools(): iterable
{
    return FileStorage::all('local');
}
```

Se o seu agente puder apenas inspecionar arquivos, use o método `readOnly`:

```php
return FileStorage::readOnly('local');
```

Esses métodos retornam um `Illuminate\Support\Collection`, permitindo filtrar ainda mais as ferramentas fornecidas ao agente:

```php
use Laravel\Ai\Tools\Filesystem\DeleteFile;

return FileStorage::all('s3')
    ->reject(fn ($tool) => $tool instanceof DeleteFile);
```

<a name="mcp-tools"></a>
### Ferramentas MCP

Se a sua aplicação usar o [Laravel MCP](/docs/{{version}}/mcp), você pode dar aos seus agentes ferramentas expostas por servidores [Model Context Protocol](https://modelcontextprotocol.io). Usando o [cliente MCP do Laravel](/docs/{{version}}/mcp#client), você pode se conectar a um servidor MCP remoto ou local e passar suas ferramentas diretamente para o seu agente.

> [!NOTE]
> Ferramentas MCP exigem que o pacote [Laravel MCP](/docs/{{version}}/mcp) esteja instalado na sua aplicação.

Como o método `tools` de um cliente MCP retorna uma coleção, espalhe-a no array `tools` do seu agente usando o operador `...`:

```php
use App\Ai\Tools\RandomNumberGenerator;
use Laravel\Mcp\Client;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Client::web('https://mcp.example.com')
            ->withToken($token)
            ->tools(),

        new RandomNumberGenerator,
    ];
}
```

O AI SDK encapsula automaticamente cada ferramenta MCP para que o agente possa chamá-la como qualquer outra ferramenta. Você também pode usar um [cliente MCP nomeado](/docs/{{version}}/mcp#named-clients):

```php
use Laravel\Mcp\Facades\Mcp;

public function tools(): iterable
{
    return [
        ...Mcp::client('github')->tools(),
    ];
}
```

Ou conecte-se a um [servidor MCP local](/docs/{{version}}/mcp#client-connecting):

```php
use Laravel\Mcp\Client;

public function tools(): iterable
{
    return [
        ...Client::local('php', ['artisan', 'mcp:start'])->tools(),
    ];
}
```

Para mais informações sobre como criar e autenticar clientes MCP, incluindo tokens bearer e OAuth, consulte a [documentação do cliente MCP](/docs/{{version}}/mcp#client).

<a name="skills"></a>
### Skills

[Agent Skills](https://agentskills.io) são pastas de instruções e arquivos de suporte que ensinam a um agente como executar uma tarefa específica. Como as skills seguem um padrão aberto, a mesma skill pode ser compartilhada entre os agentes da sua aplicação e os agentes de codificação que você usa para construir a sua aplicação.

Cada skill é um diretório dentro do diretório `resources/skills` da sua aplicação que contém um arquivo `SKILL.md`. Quaisquer outros arquivos no diretório, como documentos de referência, são agrupados junto com a skill:

```text
resources/skills/
└── refund-policy/
    ├── SKILL.md
    └── references/EDGE-CASES.md
```

O arquivo `SKILL.md` começa com um frontmatter YAML contendo o `name` da skill e uma `description` de quando a skill deve ser usada, seguido pelas instruções da skill:

```markdown
---
name: refund-policy
description: Use when a customer asks for a refund or disputes a charge.
---

# Refund Policy

Customers may request a full refund within 30 days of purchase...
```

Se o `name` for omitido, o nome do diretório da skill será usado. Skills sem uma `description` são ignoradas.

Para dar a um agente acesso às suas skills, implemente a interface `HasSkills` e retorne suas origens de skills a partir do método `skills`:

```php
use Laravel\Ai\Contracts\HasSkills;
use Laravel\Ai\Skills\Skill;

class SupportAgent implements Agent, HasSkills
{
    use Promptable;

    public function skills(): iterable
    {
        return [
            resource_path('skills'),
            base_path('.agents/skills'),
            new Skill('house-style', 'Use when you write copy for a customer.', view('skills.house-style')),
            fn () => $this->user->team->skills->map(
                fn ($skill) => new Skill($skill->name, $skill->description, $skill->instructions)
            ),
        ];
    }
}
```

As origens podem ser diretórios, instâncias de `Skill` ou closures que retornam skills, que só são invocadas quando o agente precisa delas. Quando duas skills compartilham um nome, a origem listada primeiro tem precedência.

O agente recebe uma ferramenta `LoadSkill` que lista o nome e a descrição de cada skill, carregando as instruções completas e os arquivos de texto agrupados de uma skill somente quando um prompt exige isso. Arquivos binários e arquivos maiores que 256 KB não são retornados.

<a name="provider-tools"></a>
### Ferramentas do Provider

Ferramentas do provider são ferramentas especiais implementadas nativamente pelos providers de IA, oferecendo recursos como busca na web, obtenção de URLs e busca de arquivos. Diferentemente das ferramentas regulares, as ferramentas do provider são executadas pelo próprio provider, e não pela sua aplicação.

Ferramentas do provider podem ser retornadas pelo método `tools` do seu agente.

<a name="web-search"></a>
#### Busca na Web

A ferramenta do provider `WebSearch` permite que os agentes pesquisem na web informações em tempo real. Isso é útil para responder a perguntas sobre eventos atuais, dados recentes ou tópicos que podem ter mudado desde a data de corte do treinamento do modelo.

**Providers suportados:** Anthropic, OpenAI, Azure, Gemini, xAI, Groq, OpenRouter

```php
use Laravel\Ai\Providers\Tools\WebSearch;

public function tools(): iterable
{
    return [
        new WebSearch,
    ];
}
```

Você pode configurar a ferramenta de busca na web para limitar o número de buscas ou restringir os resultados a domínios específicos:

```php
(new WebSearch)->max(5)->allow(['laravel.com', 'php.net']),
```

Para refinar os resultados da busca com base na localização do usuário, use o método `location`:

```php
(new WebSearch)->location(
    city: 'New York',
    region: 'NY',
    country: 'US'
);
```

> [!NOTE]
> A Groq suporta busca na web apenas em seus modelos GPT-OSS e ignora os métodos `max`, `allow` e `location`.

<a name="web-fetch"></a>
#### Obtenção na Web

A ferramenta do provider `WebFetch` permite que os agentes obtenham e leiam o conteúdo de páginas web. Isso é útil quando você precisa que o agente analise URLs específicas ou recupere informações detalhadas de páginas web conhecidas.

**Providers suportados:** Anthropic, Gemini, OpenRouter

```php
use Laravel\Ai\Providers\Tools\WebFetch;

public function tools(): iterable
{
    return [
        new WebFetch,
    ];
}
```

Você pode configurar a ferramenta de obtenção na web para limitar o número de buscas ou restringir a domínios específicos:

```php
(new WebFetch)->max(3)->allow(['docs.laravel.com']),
```

<a name="file-search"></a>
#### Busca de Arquivos

A ferramenta do provider `FileSearch` permite que os agentes pesquisem [arquivos](#files) armazenados em [stores vetoriais](#vector-stores). Isso possibilita a geração aumentada por recuperação (RAG) ao permitir que o agente pesquise seus documentos enviados em busca de informações relevantes.

**Providers suportados:** OpenAI, Azure, Gemini, xAI

```php
use Laravel\Ai\Providers\Tools\FileSearch;

public function tools(): iterable
{
    return [
        new FileSearch(stores: ['store_id']),
    ];
}
```

Você pode fornecer vários IDs de stores vetoriais para pesquisar em várias stores:

```php
new FileSearch(stores: ['store_1', 'store_2']);
```

Se os seus arquivos tiverem [metadados](#adding-files-to-stores), você pode filtrar os resultados da busca fornecendo um argumento `where`. Para filtros simples de igualdade, passe um array:

```php
new FileSearch(stores: ['store_id'], where: [
    'author' => 'Taylor Otwell',
    'year' => 2026,
]);
```

Para filtros mais complexos, você pode passar uma closure que recebe uma instância de `FileSearchQuery`:

```php
use Laravel\Ai\Providers\Tools\FileSearchQuery;

new FileSearch(stores: ['store_id'], where: fn (FileSearchQuery $query) =>
    $query->where('author', 'Taylor Otwell')
        ->whereNot('status', 'draft')
        ->whereIn('category', ['news', 'updates'])
);
```

<a name="code-execution"></a>
#### Execução de Código

A ferramenta do provider `CodeExecution` permite que os agentes executem código em um sandbox hospedado pelo provider de IA. Isso é útil para realizar cálculos e analisar dados.

**Providers suportados:** Anthropic, OpenAI, Azure, Gemini, xAI, Groq

```php
use Laravel\Ai\Providers\Tools\CodeExecution;

public function tools(): iterable
{
    return [new CodeExecution];
}
```

Ao usar OpenAI ou Azure, você pode disponibilizar [arquivos armazenados](#files) ao sandbox por meio das opções do provider:

```php
(new CodeExecution)->withProviderOptions([
    'container' => ['type' => 'auto', 'file_ids' => ['file_123']],
]);
```

> [!NOTE]
> A Groq suporta execução de código apenas em seus modelos GPT-OSS.

<a name="sub-agents"></a>
### Subagentes

Agentes também podem ser retornados a partir do método `tools` de outro agente. Quando um agente é retornado como uma ferramenta, o agente pai pode delegar uma tarefa específica ao subagente e usar a resposta do subagente ao responder ao prompt original. Isso é útil quando um agente de propósito geral precisa de acesso a agentes especializados com suas próprias instruções, ferramentas, configuração de modelo ou preferências de provider.

Por exemplo, um agente de suporte ao cliente poderia delegar perguntas sobre elegibilidade para reembolso a um agente dedicado de reembolsos:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;

class CustomerSupportAgent implements Agent, HasTools
{
    use Promptable;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): string
    {
        return 'You help customers with account, order, and billing questions. Delegate refund policy questions to the refunds specialist.';
    }

    /**
     * Obter as ferramentas disponíveis para o agente
     *
     * @return Tool[]
     */
    public function tools(): iterable
    {
        return [
            new RefundsAgent,
        ];
    }
}
```

Para personalizar como o subagente é exposto ao agente pai, implemente a interface `CanActAsTool` no subagente e defina um nome e uma descrição orientados ao uso como ferramenta:

```php
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Contracts\CanActAsTool;
use Laravel\Ai\Enums\Lab;

#[Provider(Lab::Anthropic)]
class RefundsAgent implements Agent, CanActAsTool, HasTools
{
    /**
     * Get the agent's tool name.
     */
    public function name(): string
    {
        return 'refunds_specialist';
    }

    /**
     * Obter a descrição da ferramenta do agente
     */
    public function description(): string
    {
        return 'Determine whether an order is eligible for a refund and explain the next step.';
    }

    // ...
}
```

Se um subagente não implementar `CanActAsTool`, o Laravel usará o nome-base da classe do agente como nome da ferramenta e uma descrição genérica que pede ao agente pai para passar uma descrição de tarefa clara e autossuficiente. Cada invocação de subagente é executada isoladamente e não recebe o histórico de conversa do agente pai.

> [!WARNING]
> Subagentes atualmente não suportam ferramentas que exigem [aprovação humana](#human-tool-approval). Se a ferramenta de um subagente exigir aprovação, o subagente pausa. No entanto, o agente pai recebe um resultado de ferramenta normal e continua sua execução sem notificar a sua aplicação sobre a aprovação pendente. Registre ferramentas que exigem aprovação no agente de nível superior.

Quando o agente pai está [transmitindo em streaming](#streaming), seus subagentes também transmitem em streaming, a menos que produzam [saída estruturada](#structured-output). Para subagentes em streaming, o agente pai emite eventos `ToolResult` preliminares contendo o texto que o subagente já produziu. O resultado final da chamada de ferramenta segue esses eventos, portanto, você pode ignorar os eventos preliminares ao iterar os eventos manualmente:

```php
use Laravel\Ai\Streaming\Events\ToolResult;

foreach ($stream as $event) {
    if ($event instanceof ToolResult && $event->preliminary) {
        continue;
    }

    // ...
}
```

Valores da resposta como `text`, `usage` e `toolResults` ignoram os eventos preliminares. O [protocolo Vercel](#stream-protocols) os renderiza como saída de ferramenta em streaming nativa, para que o `useChat` exiba o progresso sem nenhum código personalizado, enquanto o protocolo AG-UI os relata como snapshots de atividade. O texto final do subagente se torna o resultado da chamada de ferramenta, que está disponível por meio de `toolResults` da resposta concluída. O `text`, `reasoning`, `citations` e `usage` da resposta concluída incluem apenas a própria saída do agente pai. Para rastrear o uso de um subagente, você pode escutar o [evento](#events) `AgentStreamed` e comparar o `prompt->parentInvocationId` do evento com o `invocationId` da resposta do pai.

<a name="middleware"></a>
### Middleware

Agentes suportam middleware, permitindo interceptar e modificar cada etapa de geração antes que ela seja enviada ao provider. O middleware é invocado uma vez por etapa, portanto, uma execução que leva três etapas o invocará três vezes. Middleware pode ser criado usando o comando Artisan `make:agent-middleware`:

```shell
php artisan make:agent-middleware LogPrompts
```

O middleware gerado será colocado no diretório `app/Ai/Middleware` da sua aplicação. Para adicionar middleware a um agente, implemente a interface `HasMiddleware` e defina um método `middleware` que retorna um array de classes de middleware:

```php
<?php

namespace App\Ai\Agents;

use App\Ai\Middleware\LogPrompts;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasMiddleware;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasMiddleware
{
    use Promptable;

    // ...

    /**
     * Get the agent's middleware.
     */
    public function middleware(): array
    {
        return [
            new LogPrompts,
        ];
    }
}
```

Cada classe de middleware deve definir um método `handle` que recebe um `PendingStep` e uma `Closure` que passa a etapa para o próximo middleware:

```php
<?php

namespace App\Ai\Middleware;

use Closure;
use Illuminate\Support\Facades\Log;
use Laravel\Ai\PendingStep;

class LogPrompts
{
    /**
     * Handle the pending generation step.
     */
    public function handle(PendingStep $step, Closure $next)
    {
        Log::info('Prompting agent', ['model' => $step->model]);

        return $next($step);
    }
}
```

Além do `provider`, `model`, `instructions`, `messages` e `tools` prestes a serem enviados, a etapa expõe as etapas que já foram concluídas, seu uso combinado e o progresso da execução:

```php
$step->steps;
$step->usage;

$step->number;
$step->isFirstStep();
$step->isFinalStep;
```

Os métodos `withModel`, `withInstructions`, `withMessages`, `withTools`, `onlyTools`, `withoutTools`, `withToolChoice`, `withMaxTokens` e `withProviderOptions` retornam cada um uma cópia da etapa. Por exemplo, você pode remover uma ferramenta cara depois que o agente a tiver usado:

```php
public function handle(PendingStep $step, Closure $next)
{
    if (! $step->isFirstStep()) {
        $step = $step->withoutTools('SearchDocumentation');
    }

    return $next($step);
}
```

Ou você pode manter um longo loop de chamada de ferramentas dentro da janela de contexto resumindo o meio da conversa:

```php
use App\Ai\Agents\Summarizer;
use Laravel\Ai\Messages\UserMessage;

public function handle(PendingStep $step, Closure $next)
{
    if (count($step->messages) > 40) {
        $summary = (new Summarizer)->prompt(
            collect(array_slice($step->messages, 1, -10))->map->content->implode("\n"),
        )->text;

        $step = $step->withMessages([
            $step->messages[0],
            new UserMessage("Summary of the conversation so far: {$summary}"),
            ...array_slice($step->messages, -10),
        ]);
    }

    return $next($step);
}
```

Mensagens passadas para o método `withMessages` alteram apenas o que é enviado para a etapa atual. Etapas posteriores e a conversa armazenada continuam usando o histórico completo e não resumido.

Você pode usar o método `then` para executar código depois que o modelo tiver respondido à etapa, antes que suas chamadas de ferramenta sejam executadas. Isso funciona tanto para respostas síncronas quanto em streaming:

```php
use Laravel\Ai\Gateway\StepResponse;

public function handle(PendingStep $step, Closure $next)
{
    return $next($step)->then(function (StepResponse $response) {
        Log::info('Agent responded', ['text' => $response->text]);
    });
}
```

O middleware deve retornar o resultado de `$next`, um `StepResponse` ou `StepResult::stop()`. Retorne um `StepResponse` para responder à etapa sem invocar o modelo, como ao servir uma resposta em cache. Retorne `StepResult::stop()` para encerrar a execução. Qualquer outro valor de retorno causa uma `LogicException`.

<a name="stopping-runs"></a>
#### Encerrando Execuções

Para encerrar a execução de um agente antes da próxima chamada ao modelo, use o middleware `Stop`. Por exemplo, você pode interromper uma execução quando um usuário pressiona um botão "stop" ou quando a execução atinge um orçamento de tokens de entrada. A resposta retém as etapas concluídas e seu uso combinado:

```php
use Illuminate\Support\Facades\Cache;
use Laravel\Ai\Contracts\HasMiddleware;
use Laravel\Ai\Middleware\Stop;
use Laravel\Ai\PendingStep;

public function middleware(): array
{
    return [
        // Stop when the user has pressed the "stop" button...
        Stop::when(fn (PendingStep $step) => Cache::has("chat:{$this->user->id}:stopped")),

        // Parar quando a execução tiver usado pelo menos 50,000 tokens de entrada
        Stop::unless(fn (PendingStep $step) => $step->usage->inputTokens < 50_000),
    ];
}
```

Antes de cada etapa, `when` interrompe a execução se a condição for verdadeira, e `unless` interrompe a execução se a condição for falsa. Uma execução em streaming interrompida tem um motivo de término `cancelled`.

Middleware personalizado também pode encerrar a execução retornando `StepResult::stop()` em vez do resultado de `$next`:

```php
use Laravel\Ai\Gateway\StepResult;

public function handle(PendingStep $step, Closure $next)
{
    return $this->cancelled($step) ? StepResult::stop() : $next($step);
}
```

<a name="anonymous-agents"></a>
### Agentes Anônimos

Às vezes, você pode querer interagir rapidamente com um modelo sem criar uma classe de agente dedicada. Você pode criar um agente anônimo ad hoc usando a função `agent`:

```php
use function Laravel\Ai\{agent};

$response = agent(
    instructions: 'You are an expert at software development.',
    messages: [],
    tools: [],
)->prompt('Tell me about Laravel');
```

Agentes anônimos também podem produzir saída estruturada:

```php
use Illuminate\Contracts\JsonSchema\JsonSchema;

use function Laravel\Ai\{agent};

$response = agent(
    schema: fn (JsonSchema $schema) => [
        'number' => $schema->integer()->required(),
    ],
)->prompt('Generate a random number less than 100');
```

<a name="agent-configuration"></a>
### Configuração do Agente

Você pode configurar opções de geração de texto para um agente usando atributos PHP. Os seguintes atributos estão disponíveis:

- `MaxSteps`: O número máximo de etapas que o agente pode realizar ao usar ferramentas.
- `MaxTokens`: O número máximo de tokens que o modelo pode gerar.
- `Model`: O modelo que o agente deve usar.
- `Provider`: O provider de IA (ou providers para failover) a ser usado pelo agente.
- `Temperature`: A temperatura de amostragem a ser usada para a geração (0.0 a 1.0).
- `Timeout`: O timeout HTTP em segundos para requisições do agente (padrão: 60).
- `TopP`: A probabilidade de amostragem de nucleus a ser usada para a geração (0.0 a 1.0).
- `UseCheapestModel`: Use o modelo de texto mais barato do provider para otimizar custos.
- `UseSmartestModel`: Use o modelo de texto mais capaz do provider para tarefas complexas.

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Attributes\MaxSteps;
use Laravel\Ai\Attributes\MaxTokens;
use Laravel\Ai\Attributes\Model;
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Attributes\Temperature;
use Laravel\Ai\Attributes\Timeout;
use Laravel\Ai\Attributes\TopP;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;

#[Provider(Lab::Anthropic)]
#[Model('claude-sonnet-5')]
#[MaxSteps(10)]
#[MaxTokens(4096)]
#[Temperature(0.7)]
#[Timeout(120)]
#[TopP(0.9)]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

Os atributos `UseCheapestModel` e `UseSmartestModel` permitem selecionar automaticamente o modelo mais econômico ou mais capaz de um determinado provider sem especificar um nome de modelo. Isso é útil quando você quer otimizar custo ou capacidade em diferentes providers:

```php
use Laravel\Ai\Attributes\UseCheapestModel;
use Laravel\Ai\Attributes\UseSmartestModel;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Promptable;

#[UseCheapestModel]
class SimpleSummarizer implements Agent
{
    use Promptable;

    // Will use the cheapest model (e.g., Haiku)...
}

#[UseSmartestModel]
class ComplexReasoner implements Agent
{
    use Promptable;

    // Usará o modelo mais capaz (por exemplo, Opus)
}
```

> [!NOTE]
> O modelo subjacente selecionado por `UseCheapestModel` e `UseSmartestModel` pode mudar entre versões do Laravel AI SDK conforme os providers lançam novos modelos. Trocar de modelos pode introduzir mudanças de comportamento, parâmetros descontinuados e diferenças significativas de custo. Se você precisa de um modelo e de preços estáveis e previsíveis, especifique o modelo explicitamente usando o atributo `Model`.

<a name="provider-options"></a>
### Opções do Provider

Se o seu agente precisar passar opções específicas do provider (como o esforço de raciocínio ou configurações de penalidade da OpenAI), implemente o contrato `HasProviderOptions` e defina um método `providerOptions`:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasProviderOptions;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasProviderOptions
{
    use Promptable;

    // ...

    /**
     * Get provider-specific generation options.
     */
    public function providerOptions(Lab|string $provider): array
    {
        return match ($provider) {
            Lab::OpenAI => [
                'reasoning' => ['effort' => 'low'],
                'frequency_penalty' => 0.5,
                'presence_penalty' => 0.3,
            ],
            Lab::Anthropic => [
                'thinking' => ['budget_tokens' => 1024],
                'cache_control' => ['type' => 'ephemeral'],
            ],
            default => [],
        };
    }
}
```

O método `providerOptions` recebe o provider atualmente em uso (enum `Lab` ou string), permitindo retornar opções diferentes por provider. Isso é especialmente útil ao usar [failover](#failover), pois cada provider reserva pode receber sua própria configuração.

O exemplo da Anthropic acima também habilita o [cache de prompts](#prompt-caching) via `cache_control`.

Os builders de [imagem](#images), [áudio](#audio), [transcrição](#transcription), [embedding](#embeddings) e [reordenação](#reranking) também aceitam opções do provider:

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')
    ->withProviderOptions(['speed' => 1.25])
    ->generate();
```

Você também pode passar uma closure em vez de um array, que receberá o provider atualmente em uso.

<a name="custom-http-headers"></a>
#### Cabeçalhos HTTP Personalizados

Cabeçalhos configurados para um provider dentro do arquivo de configuração `config/ai.php` da sua aplicação são enviados com cada requisição que esse provider faz. Para enviar cabeçalhos por requisição, como metadados usados por um gateway de IA, você pode usar o método `withHeaders`, disponível nos builders de imagem, áudio, transcrição, embedding e reordenação, bem como em [uploads de arquivos](#files):

```php
use Laravel\Ai\Embeddings;

$embeddings = Embeddings::for($chunks)
    ->withHeaders(['cf-aig-metadata' => json_encode(['team' => $team->id])])
    ->withProviderOptions(['dimensions' => 1024])
    ->generate();
```

Cabeçalhos também podem ser fornecidos como uma closure, que recebe o provider atualmente em uso. Cabeçalhos não são incluídos no corpo da requisição e não afetam as [chaves de cache de embeddings](#caching-embeddings).

<a name="prompt-caching"></a>
### Cache de Prompts

A maioria dos providers faz cache automaticamente de prefixos de prompt repetidos e cobra a parte em cache com desconto. OpenAI, Gemini, Groq, DeepSeek e xAI não exigem configuração, e você pode inspecionar as economias por meio do uso da resposta:

```php
$response->usage->cacheReadInputTokens;
$response->usage->cacheWriteInputTokens;
```

Ambas as contagens são subconjuntos do total de tokens de entrada, discutido mais detalhadamente na [documentação de uso](#usage).

Os providers `anthropic` e `bedrock` só fazem cache quando solicitados. Os atributos `CacheInstructions` e `CacheToolDefinitions` colocam um breakpoint de cache no final das instruções e das definições de ferramentas do seu agente, para que cada conversa leia esse prefixo do cache em vez de escrevê-lo novamente:

```php
use Laravel\Ai\Attributes\CacheInstructions;
use Laravel\Ai\Attributes\CacheToolDefinitions;

#[CacheInstructions]
#[CacheToolDefinitions]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

Se as suas instruções mudarem a cada requisição, como quando incorporam a data atual, use apenas `CacheToolDefinitions`. Fazer cache de um prefixo que muda a cada requisição cria uma nova entrada de cache a cada vez, portanto, você paga para escrever no cache sem nunca reutilizá-lo.

Providers que não suportam esses atributos os ignoram, portanto, um agente pode declará-los com segurança ao usar [failover](#failover).

Prefixos em cache são mantidos por cinco minutos por padrão. A Anthropic pode mantê-los por uma hora se você passar um TTL ao atributo:

```php
#[CacheInstructions('1h')]
#[CacheToolDefinitions('1h')]
```

Como alternativa, o cache automático da Anthropic pode ser habilitado por meio de uma [opção de provider](#provider-options) `cache_control` no nível superior. Isso coloca um único breakpoint após o último bloco da requisição, de modo que o breakpoint avança conforme a conversa cresce e cada turno lê os turnos anteriores do cache. Ambos os mecanismos podem ser combinados.

O atributo `CacheMessages` é o equivalente do cache automático na forma de atributo. Ele coloca um breakpoint após a última mensagem, de modo que o breakpoint avança conforme a conversa cresce, e aceita um TTL opcional de `'1h'`. Ele é suportado pelos providers `anthropic`, `bedrock` e `openrouter`:

```php
use Laravel\Ai\Attributes\CacheMessages;
use Laravel\Ai\Attributes\CacheToolDefinitions;

#[CacheToolDefinitions]
#[CacheMessages]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

Se você também passar uma opção de provider `cache_control` no nível superior, ela terá precedência sobre o atributo `CacheMessages`.

> [!WARNING]
> Os providers montam os prompts na ordem ferramentas, instruções e mensagens, portanto, um breakpoint de uma hora pode não vir após um breakpoint de menor duração. Por exemplo, `#[CacheToolDefinitions('1h')]` com `#[CacheInstructions('5m')]` é permitido, mas `#[CacheInstructions('1h')]` com `#[CacheToolDefinitions('5m')]` lança uma `InvalidArgumentException`. Da mesma forma, um atributo `CacheMessages` de uma hora ou uma opção `cache_control` de nível superior lança uma exceção se as suas instruções ou definições de ferramentas forem armazenadas em cache por menos de uma hora.

<a name="human-tool-approval"></a>
## Aprovação Humana de Ferramentas

> [!WARNING]
> A aprovação de ferramentas exige que o histórico do turno pausado esteja disponível quando a execução for retomada. Você deve usar um agente `Conversational`, como um que usa a trait `RemembersConversations`, ou fornecer o histórico a partir do frontend da sua aplicação usando o [método `withMessages`](#conversation-context). Agentes que não fazem nenhuma dessas duas coisas lançarão uma `ApprovalNotResumableException` quando uma ferramenta pausar.

Ferramentas que executam ações sensíveis ou irreversíveis podem exigir aprovação humana antes de serem executadas. Para tornar uma ferramenta aprovável, implemente o contrato `Approvable` e use a trait `InteractsWithApprovals`. Ferramentas aprováveis exigem aprovação por padrão:

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\Storage;
use Laravel\Ai\Concerns\InteractsWithApprovals;
use Laravel\Ai\Contracts\Approvable;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class DeleteFile implements Approvable, Tool
{
    use InteractsWithApprovals;

    /**
     * Obter a descrição da finalidade da ferramenta
     */
    public function description(): Stringable|string
    {
        return 'Delete a file from storage.';
    }

    /**
     * Executar a ferramenta
     */
    public function handle(Request $request): Stringable|string
    {
        Storage::delete($request['path']);

        return "Deleted [{$request['path']}].";
    }

    /**
     * Obter a definição de esquema da ferramenta
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'path' => $schema->string()->required(),
        ];
    }
}
```

Para determinar se uma aprovação é necessária com base nos argumentos da chamada de ferramenta, defina um método `needsApproval` na ferramenta. Esse método pode retornar um booleano ou uma instância de `Approval` que inclui um motivo para a solicitação de aprovação:

```php
use Laravel\Ai\Approvals\Approval;

/**
 * Determine whether the tool needs approval for the given request.
 */
protected function needsApproval(Request $request): Approval|bool
{
    return str_starts_with($request['path'], 'temporary/')
        ? false
        : Approval::required('This will permanently delete a file.');
}
```

Você pode substituir a exigência de aprovação de uma ferramenta ao retorná-la a partir do método `tools` de um agente:

```php
public function tools(): iterable
{
    return [
        (new SendNotification)->withoutApproval(),
        (new DeleteFile)->requireApproval('Deletion review required.'),
    ];
}
```

Quando uma ferramenta aprovável é chamada, o agente pausa antes de executá-la. Você pode inspecionar as aprovações pendentes da resposta, que contêm o ID de cada chamada de ferramenta, o nome da ferramenta, os argumentos e o motivo da aprovação:

```php
$response = (new FileAssistant)
    ->forUser($user)
    ->prompt('Delete the old invoice.');

if ($response->hasPendingApprovals()) {
    foreach ($response->pendingApprovals as $approval) {
        // $approval->id
        // $approval->tool
        // $approval->arguments
        // $approval->reason
    }
}
```

Para retomar o agente, continue a conversa e forneça uma instância de `Decisions` contendo uma decisão para cada chamada de ferramenta pendente. As decisões podem aprovar a chamada, rejeitá-la ou editar seus argumentos antes da execução:

```php
use Laravel\Ai\Approvals\Decision;
use Laravel\Ai\Approvals\Decisions;

$response = (new FileAssistant)
    ->continue($conversationId, as: $user)
    ->prompt(Decisions::from([
        'call_abc' => Decision::approve(),
        'call_ghi' => Decision::reject('The invoice must be retained.'),
    ]));
```

> [!WARNING]
> Turnos pausados são correspondidos pela sua conversa e pelas chamadas de ferramentas pendentes, e não pelo participante que os pausou. Portanto, a sua aplicação deve autorizar o acesso à conversa antes de retomá-la, como demonstrado no [fluxo completo de aprovação](#complete-approval-flow), ou verificar o acesso usando o método `conversationBelongsTo` do store de conversa.

Os valores booleanos `true` e `false` podem ser usados como forma abreviada para aprovação e rejeição. Cada chamada de ferramenta pendente deve receber uma decisão. IDs de chamada de ferramenta desconhecidos, ausentes ou previamente resolvidos causarão o lançamento de uma `ApprovalMismatchException`. Você pode fornecer um padrão para chamadas sem uma decisão explícita usando os métodos `approveRemaining` ou `rejectRemaining`:

```php
$decisions = Decisions::from([
    'call_abc' => true,
])->rejectRemaining('Not approved.');

$response = (new FileAssistant)
    ->continue($conversationId, as: $user)
    ->prompt($decisions);
```

Uma rejeição com um resultado, como `Decision::reject('Não aprovado.')`, é retornada ao modelo para que ele possa continuar respondendo. Uma rejeição sem um resultado interrompe o loop de geração após registrar a rejeição.

A aprovação de ferramentas é suportada pelos métodos `prompt`, `stream`, `queue`, `broadcast`, `broadcastNow` e `broadcastOnQueue`.

Durante streaming e broadcasting, uma pausa é representada por um evento `tool_approval_request`. Ao usar o [protocolo de stream do Vercel AI SDK](#stream-protocols), solicitações de aprovação e resultados são emitidos usando as partes nativas de aprovação de ferramentas do protocolo, e o protocolo Agent User Interaction os relata como interrupções.

Clientes que usam qualquer um dos protocolos publicam suas decisões junto com o restante da conversa, portanto, uma [requisição de chat](#frontend-integration) pode ser passada diretamente ao agente:

```php
$chat = Vercel::chat($request);

return (new FileAssistant)
    ->continue($conversationId, as: $request->user())
    ->stream($chat)
    ->usingProtocol($chat->protocol());
```

Quando um turno pausado é retomado, as etapas retomadas são mescladas nesse turno, de modo que cada turno é armazenado como uma única mensagem do assistente. O `assistantMessageId` da resposta contém o ID da mensagem pausada, e o uso dessa mensagem inclui tanto a pausa quanto a retomada.

Para agentes enfileirados, a resposta resultante é passada para o callback `then`, e o Laravel também despacha um evento `ToolApprovalRequested`.

O Laravel armazena o resultado de uma ferramenta aprovada antes de pedir ao modelo para continuar. Se a geração então falhar, a aprovação já terá sido resolvida. Continue a conversa com um prompt de texto normal em vez de enviar as mesmas decisões de aprovação novamente.

<a name="complete-approval-flow"></a>
### Fluxo Completo de Aprovação

A rota a seguir demonstra um fluxo completo de aprovação, aceitando um novo prompt de texto ou decisões de aprovação da tela de chat. Este exemplo pressupõe que o modelo `User` da aplicação usa a trait `HasConversations`:

```php
use App\Ai\Agents\FileAssistant;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Route;
use Illuminate\Validation\Rule;
use Laravel\Ai\Approvals\Decision;
use Laravel\Ai\Approvals\Decisions;
use Laravel\Ai\Models\Conversation;

Route::post('/chat/{conversation}', function (Request $request, Conversation $conversation) {
    Gate::authorize('view', $conversation);

    $validated = $request->validate([
        'message' => ['nullable', 'string', 'required_without:decisions', 'prohibits:decisions'],
        'decisions' => ['nullable', 'array', 'required_without:message', 'prohibits:message'],
        'decisions.*.action' => ['required_with:decisions', Rule::in(['approve', 'reject'])],
        'decisions.*.result' => ['nullable', 'string'],
    ]);

    $prompt = isset($validated['decisions'])
        ? Decisions::from(collect($validated['decisions'])->map(
            fn (array $decision) => match ($decision['action']) {
                'approve' => Decision::approve(),
                'reject' => Decision::reject($decision['result'] ?? null),
            }
        )->all())
        : $validated['message'];

    $response = (new FileAssistant)
        ->continue($conversation->id, as: $request->user())
        ->prompt($prompt);

    return [
        'conversation_id' => $response->conversationId,
        'status' => $response->hasPendingApprovals() ? 'awaiting_approval' : 'complete',
        'message' => $response->text,
        'approvals' => $response->pendingApprovals,
    ];
})->middleware('auth');
```

Quando o status da resposta for `awaiting_approval`, a tela de chat deve renderizar as aprovações pendentes e enviar as escolhas do usuário para o mesmo endpoint usando o ID da chamada de ferramenta como chave de cada decisão. Caso contrário, a tela pode enviar um valor simples de `message`:

```json
{
    "decisions": {
        "call_abc": {
            "action": "approve"
        },
        "call_def": {
            "action": "reject",
            "result": "The invoice must be retained."
        }
    }
}
```

<a name="images"></a>
## Imagens

A classe `Laravel\Ai\Image` pode ser usada para gerar imagens usando os providers `openai`, `gemini` ou `xai`:

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')->generate();

$rawContent = (string) $image;
```

Os métodos `square`, `portrait` e `landscape` podem ser usados para controlar a proporção da imagem, enquanto o método `quality` pode ser usado para orientar o modelo sobre a qualidade final da imagem (`high`, `medium`, `low`). O método `timeout` pode ser usado para especificar o timeout HTTP em segundos:

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')
    ->quality('high')
    ->landscape()
    ->timeout(120)
    ->generate();
```

Você pode anexar imagens de referência usando o método `attachments`:

```php
use Laravel\Ai\Files;
use Laravel\Ai\Image;

$image = Image::of('Update this photo of me to be in the style of an impressionist painting.')
    ->attachments([
        Files\Image::fromStorage('photo.jpg'),
        // Files\Image::fromPath('/home/laravel/photo.jpg'),
        // Files\Image::fromUrl('https://example.com/photo.jpg'),
        // $request->file('photo'),
    ])
    ->landscape()
    ->generate();
```

Alguns providers podem gerar várias imagens em uma única requisição. OpenAI, Azure e xAI aceitam uma [opção de provider](#provider-options) `n`, e a resposta conterá todas as imagens retornadas:

```php
$response = Image::of('A donut sitting on the kitchen counter')
    ->withProviderOptions(['n' => 4])
    ->generate();

count($response);           // 4
$response->images;          // A collection of generated images...
$response->firstImage();    // The first generated image...
```

Imagens geradas podem ser facilmente armazenadas no disco padrão configurado no arquivo de configuração `config/filesystems.php` da sua aplicação:

```php
$image = Image::of('A donut sitting on the kitchen counter')->generate();

$path = $image->store();
$path = $image->storeAs('image.jpg');
$path = $image->storePublicly();
$path = $image->storePubliclyAs('image.jpg');
```

A geração de imagens também pode ser enfileirada:

```php
use Laravel\Ai\Image;
use Laravel\Ai\Responses\ImageResponse;

Image::of('A donut sitting on the kitchen counter')
    ->portrait()
    ->queue()
    ->then(function (ImageResponse $image) {
        $path = $image->store();

        // ...
    });
```

<a name="audio"></a>
## Áudio

A classe `Laravel\Ai\Audio` pode ser usada para gerar áudio a partir do texto dado:

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')->generate();

$rawContent = (string) $audio;
```

Você também pode gerar áudio a partir de uma string usando o método `toAudio` disponível por meio da classe `Stringable` do Laravel:

```php
use Illuminate\Support\Str;

$audio = Str::of('I love coding with Laravel.')->toAudio();
```

Os métodos `male`, `female` e `voice` podem ser usados para determinar a voz do áudio gerado:

```php
$audio = Audio::of('I love coding with Laravel.')
    ->female()
    ->generate();

$audio = Audio::of('I love coding with Laravel.')
    ->voice('voice-id-or-name')
    ->generate();
```

Da mesma forma, o método `instructions` pode ser usado para orientar dinamicamente o modelo sobre como o áudio gerado deve soar:

```php
$audio = Audio::of('I love coding with Laravel.')
    ->female()
    ->instructions('Said like a pirate')
    ->generate();
```

Áudio gerado pode ser facilmente armazenado no disco padrão configurado no arquivo de configuração `config/filesystems.php` da sua aplicação:

```php
$audio = Audio::of('I love coding with Laravel.')->generate();

$path = $audio->store();
$path = $audio->storeAs('audio.mp3');
$path = $audio->storePublicly();
$path = $audio->storePubliclyAs('audio.mp3');
```

A geração de áudio também pode ser enfileirada:

```php
use Laravel\Ai\Audio;
use Laravel\Ai\Responses\AudioResponse;

Audio::of('I love coding with Laravel.')
    ->queue()
    ->then(function (AudioResponse $audio) {
        $path = $audio->store();

        // ...
    });
```

<a name="transcription"></a>
## Transcrições

A classe `Laravel\Ai\Transcription` pode ser usada para gerar uma transcrição do áudio dado:

```php
use Laravel\Ai\Transcription;

$transcript = Transcription::fromPath('/home/laravel/audio.mp3')->generate();
$transcript = Transcription::fromStorage('audio.mp3')->generate();
$transcript = Transcription::fromUpload($request->file('audio'))->generate();

return (string) $transcript;
```

O método `diarize` pode ser usado para indicar que você gostaria que a resposta incluísse a transcrição diarizada além da transcrição de texto bruto, permitindo acessar a transcrição segmentada por falante:

```php
$transcript = Transcription::fromStorage('audio.mp3')
    ->diarize()
    ->generate();
```

A geração de transcrições também pode ser enfileirada:

```php
use Laravel\Ai\Transcription;
use Laravel\Ai\Responses\TranscriptionResponse;

Transcription::fromStorage('audio.mp3')
    ->queue()
    ->then(function (TranscriptionResponse $transcript) {
        // ...
    });
```

<a name="text-summarization"></a>
## Resumo de Texto

Você pode resumir texto usando o método `summarize` disponível por meio da classe `Stringable` do Laravel. Por padrão, o resumo conterá no máximo três frases e será gerado usando o modelo de texto mais barato do provider configurado:

```php
use Illuminate\Support\Str;

$summary = Str::of($article)->summarize();
```

Você pode especificar o número máximo de frases, o provider, o modelo e o timeout usados para gerar o resumo. A classe `Str` também oferece uma versão estática do método:

```php
use Laravel\Ai\Enums\Lab;

$summary = Str::of($article)->summarize(
    sentences: 4,
    provider: Lab::Anthropic,
    model: 'claude-sonnet-5',
    timeout: 30,
);

$summary = Str::summarize($article, sentences: 4);
```

<a name="embeddings"></a>
## Embeddings

Você pode gerar facilmente embeddings vetoriais para qualquer string usando o novo método `toEmbeddings` disponível por meio da classe `Stringable` do Laravel:

```php
use Illuminate\Support\Str;

$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

Como alternativa, você pode usar a classe `Embeddings` para gerar embeddings para várias entradas de uma só vez:

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for([
    'Napa Valley has great wine.',
    'Laravel is a PHP framework.',
])->generate();

$response->embeddings; // [[0.123, 0.456, ...], [0.789, 0.012, ...]]
```

Você pode especificar as dimensões e o provider dos embeddings:

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->dimensions(1536)
    ->generate(Lab::OpenAI, 'text-embedding-3-small');
```

<a name="multimodal-embeddings"></a>
### Embeddings Multimodais

Além de strings, o método `Embeddings::for` aceita entradas de imagem, áudio, documento e vídeo, permitindo gerar embeddings para conteúdo que não é texto. A Gemini suporta embeddings de imagem, áudio, documento e vídeo, enquanto a VoyageAI suporta embeddings de imagem e vídeo:

```php
use Laravel\Ai\Embeddings;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Files\Image;
use Laravel\Ai\Files\Video;

$response = Embeddings::for([
    'A vineyard at sunset.',
    Image::fromStorage('vineyard.jpg'),
    Video::fromPath('/home/laravel/tour.mp4'),
])->generate(Lab::Gemini);
```

Entradas multimodais usam as mesmas [classes de arquivo usadas para anexos](#attachments). Esses arquivos podem ser criados a partir de um caminho local, de um disco do sistema de arquivos, de uma URL remota ou de conteúdo codificado em Base64. Imagens, documentos e vídeos também podem ser criados a partir de arquivos enviados, enquanto documentos podem ser criados a partir de conteúdo de string bruto:

```php
use Laravel\Ai\Files\Audio;
use Laravel\Ai\Files\Document;
use Laravel\Ai\Files\Image;
use Laravel\Ai\Files\Video;

Image::fromPath('/home/laravel/photo.jpg');
Image::fromStorage('photo.jpg');
Image::fromUpload($request->file('photo'));

Audio::fromPath('/home/laravel/clip.mp3');
Audio::fromStorage('clip.mp3');

Video::fromPath('/home/laravel/video.mp4');
Video::fromStorage('video.mp4');
Video::fromUpload($request->file('video'));

Document::fromUrl('https://example.com/report.pdf');
Document::fromString('Laravel is a PHP framework.', 'text/plain');
Document::fromUpload($request->file('report'));
```

> [!NOTE]
> A VoyageAI não permite misturar mídias de URL remota e mídias codificadas em Base64 em uma única requisição. Arquivos locais, armazenados e enviados são enviados como conteúdo codificado em Base64, e entradas de texto podem ser combinadas com qualquer uma das fontes de mídia. Consulte a documentação do seu provider para determinar quais modelos e entradas multimodais estão disponíveis.

<a name="querying-embeddings"></a>
### Consultando Embeddings

Uma vez gerados os embeddings, você geralmente os armazenará em uma coluna `vector` no seu banco de dados para consulta posterior. O Laravel fornece suporte nativo para colunas vetoriais no PostgreSQL por meio da extensão `pgvector` e no MariaDB. Para começar, defina uma coluna `vector` na sua migração, especificando o número de dimensões:

```php
Schema::ensureVectorExtensionExists();

Schema::create('documents', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('content');
    $table->vector('embedding', dimensions: 1536);
    $table->timestamps();
});
```

Você também pode adicionar um índice vetorial para acelerar buscas por similaridade. Ao chamar `index` em uma coluna vetorial, o Laravel criará automaticamente um índice HNSW com distância cosseno:

```php
$table->vector('embedding', dimensions: 1536)->index();
```

No seu model Eloquent, você deve converter a coluna vetorial usando o cast `AsVector`:

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

Para consultar registros semelhantes, use o método `whereVectorSimilarTo`. Esse método filtra os resultados por uma similaridade cosseno mínima (entre `0.0` e `1.0`, em que `1.0` é idêntico) e ordena os resultados por similaridade:

```php
use App\Models\Document;

$documents = Document::query()
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

O `$queryEmbedding` pode ser um array de floats ou uma string simples. Quando uma string é dada, o Laravel gerará automaticamente embeddings para ela:

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', 'best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

Se você precisar de mais controle, você pode usar os métodos de nível mais baixo `whereVectorDistanceLessThan`, `selectVectorDistance` e `orderByVectorDistance` de forma independente:

```php
$documents = Document::query()
    ->select('*')
    ->selectVectorDistance('embedding', $queryEmbedding, as: 'distance')
    ->whereVectorDistanceLessThan('embedding', $queryEmbedding, maxDistance: 0.3)
    ->orderByVectorDistance('embedding', $queryEmbedding)
    ->limit(10)
    ->get();
```

Se você quiser dar a um agente a capacidade de realizar buscas por similaridade como uma ferramenta, consulte a documentação da ferramenta [Busca por Similaridade](#similarity-search).

> [!NOTE]
> Consultas vetoriais atualmente são suportadas em conexões PostgreSQL usando a extensão `pgvector`, ou no MariaDB 11.7 ou posterior usando seu suporte vetorial nativo.

<a name="caching-embeddings"></a>
### Cache de Embeddings

A geração de embeddings pode ser colocada em cache para evitar chamadas de API redundantes para entradas idênticas. Para habilitar o cache, defina a opção de configuração `ai.caching.embeddings.cache` como `true`:

```php
'caching' => [
    'embeddings' => [
        'cache' => true,
        'store' => env('CACHE_STORE', 'database'),
        'individually' => true,
        // ...
    ],
],
```

Quando o cache está habilitado, os embeddings ficam em cache por 30 dias. A chave de cache é baseada no provider, no modelo, nas dimensões e no conteúdo de entrada, garantindo que requisições idênticas retornem resultados em cache, enquanto configurações diferentes geram embeddings novos.

Por padrão, o embedding de cada entrada é armazenado em cache sob sua própria chave, portanto, uma requisição posterior pode atingir o cache para entradas que já viu, mesmo quando o conjunto de entradas ou sua ordem mudou. Já para armazenar em cache o conjunto inteiro de entradas sob uma única chave, defina a opção de configuração `ai.caching.embeddings.individually` como `false`.

Você também pode habilitar o cache para uma requisição específica usando o método `cache`, mesmo quando o cache global está desabilitado:

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->cache()
    ->generate();
```

Você pode especificar uma duração personalizada de cache em segundos:

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->cache(seconds: 3600) // Cache for 1 hour
    ->generate();
```

O método Stringable `toEmbeddings` também aceita um argumento `cache`:

```php
// Armazenar em cache com duração padrão
$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings(cache: true);

// Cache for a specific duration...
$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings(cache: 3600);
```

<a name="reranking"></a>
## Reordenação

A reordenação permite reordenar uma lista de documentos com base em sua relevância para uma consulta específica. Isso é útil para melhorar os resultados de busca usando compreensão semântica:

A classe `Laravel\Ai\Reranking` pode ser usada para reordenar documentos:

```php
use Laravel\Ai\Reranking;

$response = Reranking::of([
    'Django is a Python web framework.',
    'Laravel is a PHP web application framework.',
    'React is a JavaScript library for building user interfaces.',
])->rerank('PHP frameworks');

// Acessar o resultado principal
$response->first()->document; // "Laravel is a PHP web application framework."
$response->first()->score;    // 0.95
$response->first()->index;    // 1 (posição original)
```

O método `limit` pode ser usado para restringir o número de resultados retornados, enquanto o método `timeout` pode ser usado para especificar o timeout HTTP em segundos, que por padrão é 30:

```php
$response = Reranking::of($documents)
    ->limit(5)
    ->timeout(60)
    ->rerank('search query');
```

<a name="reranking-collections"></a>
### Reordenando Coleções

Por conveniência, coleções do Laravel podem ser reordenadas usando a macro `rerank`. O primeiro argumento especifica quais campo(s) usar para a reordenação, e o segundo argumento é a consulta:

```php
// Rerank by a single field...
$posts = Post::all()
    ->rerank('body', 'Laravel tutorials');

// Reordenar por vários campos (enviados como JSON)
$reranked = $posts->rerank(['title', 'body'], 'Laravel tutorials');

// Reordenar usando uma closure para construir o documento
$reranked = $posts->rerank(
    fn ($post) => $post->title.': '.$post->body,
    'Laravel tutorials'
);
```

Você também pode limitar o número de resultados e especificar um provider:

```php
$reranked = $posts->rerank(
    by: 'content',
    query: 'Laravel tutorials',
    limit: 10,
    provider: Lab::Cohere,
    timeout: 60,
);
```

<a name="classification"></a>
## Classificação

> [!WARNING]
> A classificação atualmente é experimental e sua API pode mudar em futuras versões menores do AI SDK.

A classificação permite fazer um conjunto fixo de perguntas sobre uma string ou um array de dados específico e receber uma resposta tipada, respaldada por uma probabilidade, para cada pergunta em vez de texto livre. Isso é útil para roteamento, moderação e pontuação, em que você precisa comparar uma resposta com um limiar ou fazer asserções sobre ela nos seus testes.

A classe `Laravel\Ai\Classification` pode ser usada para classificar conteúdo. Cada pergunta recebe uma chave, e a resposta correspondente pode ser recuperada da resposta usando essa chave:

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Classification\Boolean;
use Laravel\Ai\Classification\Choice;
use Laravel\Ai\Classification\Score;

$result = Classification::of($supportRequest)
    ->questions([
        'urgent' => new Boolean('Does this request need an immediate response?', [
            'true' => 'Explicitly time-sensitive',
            'false' => 'No urgency expressed',
        ]),
        'department' => new Choice('Which team should handle this request?', [
            'billing' => 'Payments, invoices, and refunds',
            'technical' => 'Bugs, outages, and integrations',
            'sales' => 'Pricing, plans, and upgrades',
        ]),
        'frustration' => new Score('How frustrated is the customer?', [
            'Calm',
            'Frustrated',
            'Very angry',
        ]),
    ])
    ->classify();
```

Perguntas `Boolean` retornam a probabilidade de a resposta ser "true". O método `isTrue` pode ser usado para determinar se essa probabilidade atinge um limiar dado, que por padrão é `0.5`:

```php
$result['urgent']->probability;             // 0.94
$result['urgent']->isTrue(threshold: 0.8);  // true
```

Perguntas `Choice` retornam uma das opções dadas junto com a probabilidade de cada opção. A propriedade `confidence` indica o quão confiante o provider está em todo o conjunto de probabilidades e será `null` quando o provider não conseguir medi-la:

```php
$result['department']->choice;                      // 'technical'
$result['department']->probabilityOf('technical');  // 0.87
$result['department']->probabilities;               // ['billing' => 0.08, 'technical' => 0.87, 'sales' => 0.05]
$result['department']->confidence;                  // 0.82
```

Perguntas `Score` retornam uma posição entre os níveis ordenados fornecidos. A propriedade `score` é ponderada pela probabilidade e pode ficar entre dois níveis, enquanto os métodos `level` e `label` descrevem o nível mais provável:

```php
$result['frustration']->score;          // 1.24, the probability-weighted level
$result['frustration']->level();        // 1, the most probable level
$result['frustration']->label();        // 'Frustrated'
$result['frustration']->normalized();   // 0.62, the score as a fraction of the highest level
$result['frustration']->probabilities;  // [0.12, 0.52, 0.36]
```

Os critérios dados a uma pergunta `Boolean`, as descrições das opções dadas a uma pergunta `Choice` e os níveis dados a uma pergunta `Score` podem cada um ser um array quando uma única frase não é suficiente. Perguntas `Choice` exigem pelo menos duas opções, enquanto perguntas `Score` exigem pelo menos dois níveis.

A resposta pode ser iterada, contada e acessada como um array. Além disso, o método `answer` pode ser usado para recuperar uma única resposta, enquanto o método `collect` retorna todas as respostas como uma [coleção](/docs/{{version}}/collections):

```php
$result->answer('urgent');
$result->collect();

$result->usage;
$result->meta->provider;
```

<a name="classifying-images"></a>
### Classificando Imagens

Ao usar os providers OpenAI, OpenAI Compatible, Gemini, TypeSafe, OpenRouter ou Laravel Cloud, imagens podem ser classificadas junto com o conteúdo fornecido, ao passá-las como segundo argumento do método `of`. As imagens podem ser criadas usando as mesmas [classes de arquivo usadas para anexos](#attachments):

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Classification\Boolean;
use Laravel\Ai\Files\Image;

$result = Classification::of('Inspect the product in this photo.', [
    Image::fromPath($photo),
])
    ->question('damaged', new Boolean('Does the product have visible damage?'))
    ->classify(provider: 'openai');
```

Para se referir a uma imagem específica em uma pergunta, anexe as imagens com chaves de string. O SDK envia a chave de cada imagem ao provider como seu nome:

```php
$result = Classification::of('Inspect the products in these photos.', [
    'front' => Image::fromPath($front),
    'back' => Image::fromPath($back),
])
    ->question('damaged', new Boolean('Is the product in `front` or `back` damaged?'))
    ->classify();
```

<a name="yes-or-no-decisions"></a>
### Decisões de Sim ou Não

Para uma única decisão de sim ou não, você pode usar o método `decide` disponível por meio da classe `Stringable` do Laravel, que retorna um booleano em vez de uma resposta completa. Você pode descrever o que um "sim" e um "não" significam e especificar a probabilidade que a resposta deve atingir, que por padrão é `0.5`:

```php
use Illuminate\Support\Str;

if (Str::of($message)->decide('Is this spam?')) {
    // ...
}

$spam = Str::of($message)->decide('Is this spam?', criteria: [
    'true' => 'Unsolicited bulk mail.',
    'false' => 'A genuine message from a customer.',
], threshold: 0.9);
```

<a name="choosing-from-collections"></a>
### Escolhendo em Coleções

Para escolher rapidamente um único item de uma lista de opções, você pode usar o método `decide` disponível na classe `Collection` do Laravel. O método aceita uma pergunta e o texto a ser classificado e retorna o item escolhido da coleção.

Coleções de strings e enums podem ser usadas diretamente, enquanto outros itens devem ser nomeados usando o argumento `by`. Você também pode fornecer um campo, um array de campos ou uma closure por meio do argumento `describe` para dar ao modelo mais detalhes sobre cada opção:

```php
$department = collect(['billing', 'technical', 'sales'])
    ->decide('Which team should handle this request?', $ticket->body);

$priority = collect(Priority::cases())
    ->decide('How urgent is this request?', $ticket->body);

$department = Department::all()->decide(
    'Which department should handle this request?',
    $ticket->body,
    by: 'name',
    describe: 'description',
);
```

A descrição definida por meio do argumento `describe` serve como o critério que o modelo usa para determinar se o texto corresponde àquela opção, o que é útil quando apenas o nome de uma opção é ambíguo. Quando uma closure é fornecida ao argumento `describe`, ela recebe cada item e deve retornar uma string ou um array descrevendo-o:

```php
$priority = collect(Priority::cases())->decide(
    'How urgent is this request?',
    $ticket->body,
    describe: fn (Priority $priority) => $priority->description(),
);
```

Quando uma coleção de strings é indexada por strings, suas chaves são usadas como as opções e seus valores como suas descrições, e a chave escolhida é retornada. Se um `threshold` for dado e a probabilidade da opção escolhida estiver abaixo dele, `null` é retornado:

```php
$department = collect([
    'billing' => 'Payments, invoices, and refunds',
    'technical' => 'Bugs, outages, and integrations',
])->decide('Which team should handle this request?', $ticket->body, threshold: 0.6) ?? 'triage';
```

<a name="files"></a>
## Arquivos

A classe `Laravel\Ai\Files` ou as classes de arquivo individuais podem ser usadas para armazenar arquivos no seu provider de IA para uso posterior em conversas. Isso é útil para documentos grandes ou arquivos que você quer referenciar várias vezes sem reenviar:

```php
use Laravel\Ai\Files\Document;
use Laravel\Ai\Files\Image;

// Store a file from a local path...
$response = Document::fromPath('/home/laravel/document.pdf')->put();
$response = Image::fromPath('/home/laravel/photo.jpg')->put();

// Store a file that is stored on a filesystem disk...
$response = Document::fromStorage('document.pdf', disk: 'local')->put();
$response = Image::fromStorage('photo.jpg', disk: 'local')->put();

// Store a file that is stored on a remote URL...
$response = Document::fromUrl('https://example.com/document.pdf')->put();
$response = Image::fromUrl('https://example.com/photo.jpg')->put();

return $response->id;
```

Você também pode armazenar conteúdo bruto ou arquivos enviados:

```php
use Laravel\Ai\Files;
use Laravel\Ai\Files\Document;

// Store raw content...
$stored = Document::fromString('Hello, World!', 'text/plain')->put();

// Store an uploaded file...
$stored = Document::fromUpload($request->file('document'))->put();
```

Uma vez armazenado um arquivo, você pode referenciar o arquivo ao gerar texto por meio de agentes em vez de reenviar o arquivo:

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Files;

$response = (new SalesCoach)->prompt(
    'Analyze the attached sales transcript...',
    attachments: [
        Files\Document::fromId('file-id') // Attach a stored document...
    ]
);
```

Para recuperar um arquivo armazenado anteriormente, use o método `get` em uma instância de arquivo:

```php
use Laravel\Ai\Files\Document;

$file = Document::fromId('file-id')->get();

$file->id;
$file->mimeType();
```

Para excluir um arquivo do provider, use o método `delete`:

```php
Document::fromId('file-id')->delete();
```

Por padrão, a classe `Files` usa o provider de IA padrão configurado no arquivo de configuração `config/ai.php` da sua aplicação. Para a maioria das operações, você pode especificar um provider diferente usando o argumento `provider`:

```php
$response = Document::fromPath(
    '/home/laravel/document.pdf'
)->put(provider: Lab::Anthropic);
```

Você pode passar opções de upload específicas do provider usando o método `withProviderOptions`. Por exemplo, você pode definir o `purpose` do arquivo na OpenAI:

```php
use Laravel\Ai\Files\Document;

$response = Document::fromPath('/home/laravel/knowledge.txt')
    ->withProviderOptions(['purpose' => 'assistants'])
    ->put();
```

Para delimitar opções por provider, passe uma closure que recebe o provider atual:

```php
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Files\Document;

$response = Document::fromPath('/home/laravel/training.jsonl')
    ->withProviderOptions(fn (Lab|string $provider) => match ($provider) {
        Lab::OpenAI => ['purpose' => 'fine-tune'],
        default => [],
    })
    ->put();
```

<a name="using-stored-files-in-conversations"></a>
### Usando Arquivos Armazenados em Conversas

Uma vez armazenado um arquivo em um provider, você pode referenciá-lo em conversas de agentes usando o método `fromId` nas classes `Document` ou `Image`:

```php
use App\Ai\Agents\DocumentAnalyzer;
use Laravel\Ai\Files;
use Laravel\Ai\Files\Document;

$stored = Document::fromPath('/path/to/report.pdf')->put();

$response = (new DocumentAnalyzer)->prompt(
    'Summarize this document.',
    attachments: [
        Document::fromId($stored->id),
    ],
);
```

Da mesma forma, imagens armazenadas podem ser referenciadas usando a classe `Image`:

```php
use Laravel\Ai\Files;
use Laravel\Ai\Files\Image;

$stored = Image::fromPath('/path/to/photo.jpg')->put();

$response = (new ImageAnalyzer)->prompt(
    'What is in this image?',
    attachments: [
        Image::fromId($stored->id),
    ],
);
```

<a name="vector-stores"></a>
## Stores Vetoriais

Stores vetoriais permitem criar coleções pesquisáveis de arquivos que podem ser usadas para geração aumentada por recuperação (RAG). A classe `Laravel\Ai\Stores` fornece métodos para criar, recuperar e excluir stores vetoriais:

```php
use Laravel\Ai\Stores;

// Create a new vector store...
$store = Stores::create('Knowledge Base');

// Create a store with additional options...
$store = Stores::create(
    name: 'Knowledge Base',
    description: 'Documentation and reference materials.',
    expiresWhenIdleFor: days(30),
);

return $store->id;
```

Para recuperar uma store vetorial existente por seu ID, use o método `get`:

```php
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

$store->id;
$store->name;
$store->fileCounts;
$store->ready;
```

Para excluir uma store vetorial, use o método `delete` na classe `Stores` ou na instância da store:

```php
use Laravel\Ai\Stores;

// Delete by ID...
Stores::delete('store_id');

// Or delete via a store instance...
$store = Stores::get('store_id');

$store->delete();
```

<a name="adding-files-to-stores"></a>
### Adicionando Arquivos às Stores

Uma vez que você tenha uma store vetorial, você pode adicionar [arquivos](#files) a ela usando o método `add`. Arquivos adicionados a uma store são indexados automaticamente para busca semântica usando a [ferramenta do provider de busca de arquivos](#file-search):

```php
use Laravel\Ai\Files\Document;
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

// Add a file that has already been stored with the provider...
$document = $store->add('file_id');
$document = $store->add(Document::fromId('file_id'));

// Or, store and add a file in one step...
$document = $store->add(Document::fromPath('/path/to/document.pdf'));
$document = $store->add(Document::fromStorage('manual.pdf'));
$document = $store->add($request->file('document'));

$document->id;
$document->fileId;
```

> **Nota:** Normalmente, ao adicionar arquivos previamente armazenados a stores vetoriais, o ID de documento retornado corresponderá ao ID atribuído anteriormente ao arquivo; no entanto, alguns providers de armazenamento vetorial podem retornar um novo "ID de documento" diferente. Portanto, recomenda-se sempre armazenar ambos os IDs no seu banco de dados para referência futura.

Ao adicionar um arquivo a uma store da Gemini, o Laravel aguarda a conclusão da importação para que o documento seja pesquisável quando a chamada retornar. Uma `Laravel\Ai\Exceptions\AiException` será lançada se a importação falhar ou exceder cinco minutos, portanto, convém adicionar arquivos da Gemini a partir de um [job enfileirado](/docs/{{version}}/queues).

Você pode anexar metadados aos arquivos ao adicioná-los a uma store. Esses metadados podem ser posteriormente usados para filtrar os resultados da busca ao usar a [ferramenta do provider de busca de arquivos](#file-search):

```php
$store->add(Document::fromPath('/path/to/document.pdf'), metadata: [
    'author' => 'Taylor Otwell',
    'department' => 'Engineering',
    'year' => 2026,
]);
```

Para remover um arquivo de uma store, use o método `remove`:

```php
$store->remove('file_id');
```

Remover um arquivo de uma store vetorial não o remove do [armazenamento de arquivos](#files) do provider. Para remover um arquivo da store vetorial e excluí-lo permanentemente do armazenamento de arquivos, use o argumento `deleteFile`:

```php
$store->remove('file_abc123', deleteFile: true);
```

<a name="listing-store-documents"></a>
### Listando Documentos da Store

**Providers suportados:** OpenAI, Azure, Gemini

Para listar os documentos em uma store, use o método `documents`. Esse método retorna uma [coleção preguiçosa](/docs/{{version}}/collections#lazy-collections), portanto cada página de documentos só é solicitada ao provider à medida que você itera sobre a coleção:

```php
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

foreach ($store->documents() as $document) {
    $document->id;
    $document->fileId;
    $document->status;
    $document->metadata;
}
```

A propriedade `status` é um valor do enum `Laravel\Ai\Enums\StoreDocumentStatus` de `Completed`, `Pending` ou `Failed`, ou `null` se o provider não relatar um status. Você pode usar o método `completed` para determinar se o provider concluiu o processamento de um documento. Quaisquer metadados anexados quando o arquivo foi adicionado são retornados como um array.

O ID de um documento nem sempre é o mesmo que o ID do arquivo a partir do qual ele foi criado, portanto você deve passar o próprio documento, ou seu `id`, para o método `remove`. O Gemini não retorna o ID do arquivo original, portanto a propriedade `fileId` será `null` para stores do Gemini.

Como remover documentos altera as páginas retornadas pelo provider, você deve reunir os documentos que deseja remover usando o método `collect` antes de removê-los:

```php
use Laravel\Ai\Enums\StoreDocumentStatus;
use Laravel\Ai\Responses\Data\StoreDocument;

$store->documents()
    ->filter(fn (StoreDocument $document) => $document->status === StoreDocumentStatus::Failed)
    ->collect()
    ->each(fn (StoreDocument $document) => $store->remove($document));
```

<a name="usage"></a>
## Uso

Toda resposta contém uma propriedade `usage` contendo as contagens de tokens relatadas pelo provider. As contagens de entrada e saída são totais, portanto, tokens contados como tokens em cache ou de raciocínio também estão incluídos no total ao qual pertencem:

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

$response->usage->inputTokens;
$response->usage->outputTokens;
$response->usage->totalTokens();
```

A geração de texto retorna uma instância de `Laravel\Ai\Responses\Data\TextUsage`, que detalha ainda mais esses totais. Cada um desses valores será `null`, e não `0`, quando o provider não o relatar:

```php
$response->usage->cacheReadInputTokens; // Subset of the input tokens read from a prompt cache...
$response->usage->cacheWriteInputTokens; // Subset of the input tokens written to a prompt cache...
$response->usage->reasoningTokens; // Subset of the output tokens spent on reasoning...

$response->usage->uncachedInputTokens(); // Input tokens that were neither read from nor written to the cache...
```

Leituras de cache, escritas em cache e entradas não armazenadas em cache são cobradas a taxas diferentes, portanto, você deve precificar essas três contagens separadamente em vez de usar apenas o total de entrada.

As demais capacidades retornam um objeto de uso contendo as contagens específicas delas:

<div class="overflow-auto">

| Capacidade | Objeto de uso | Adiciona |
|---|---|---|
| Texto, classificação | `TextUsage` | Tokens de leitura de cache, escrita em cache e raciocínio |
| Imagens | `ImageUsage` | `imageInputTokens` e `imageOutputTokens` |
| Transcrição | `TranscriptionUsage` | `audioSeconds`, a duração do áudio transcrito |
| Reordenação | `RerankingUsage` | `searchUnits`, que alguns providers cobram em vez de tokens |
| Áudio, embeddings | `Usage` | |

</div>

Nem todo provider relata todas as contagens, e contagens que um provider não relata serão `null`:

```php
use Laravel\Ai\Image;
use Laravel\Ai\Transcription;

Image::of('A donut sitting on the kitchen counter')->generate()->usage->imageOutputTokens;

Transcription::fromPath('/home/laravel/meeting.mp3')->generate()->usage->audioSeconds;
```

<a name="failover"></a>
## Failover

Ao enviar prompts ou gerar outras mídias, você pode fornecer um array de providers / modelos para fazer failover automaticamente para um provider / modelo reserva caso ocorra uma interrupção de serviço ou limitação de taxa no provider principal:

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Image;

$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: [Lab::OpenAI, Lab::Anthropic],
);

$image = Image::of('A donut sitting on the kitchen counter')
    ->generate(provider: [Lab::Gemini, Lab::xAI]);
```

O failover só ocorre quando uma `FailoverableException` é lançada — como uma limitação de taxa (`RateLimitedException`), um provider sobrecarregado ou indisponível (`ProviderOverloadedException`) ou créditos insuficientes (`InsufficientCreditsException`). Erros comuns, como um erro de validação ou de requisição inválida, não acionarão o failover.

Quando você passa uma lista simples de providers, como `[Lab::OpenAI, Lab::Anthropic]`, cada provider usa seu modelo padrão. Para especificar um modelo específico para cada provider na cadeia de failover, passe um array associativo indexado pelo provider, usando o `value` do enum `Lab` como a chave (casos de enum não podem ser usados diretamente como chaves de array PHP):

```php
use Laravel\Ai\Enums\Lab;

$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: [
        Lab::Gemini->value => 'gemini-3-flash-preview',
        Lab::DeepSeek->value => 'deepseek-v4-pro',
    ],
);
```

<a name="testing"></a>
## Testes

Ao simular a geração enfileirada de imagem, áudio, transcrição ou embeddings, qualquer callback `then` registrado na geração enfileirada será invocado com a resposta simulada, permitindo testar a lógica contida no callback. Se você preferir que esses callbacks não sejam invocados, você também pode simular a fila usando `Queue::fake()`.

<a name="testing-agents"></a>
### Agentes

Para simular as respostas de um agente durante os testes, chame o método `fake` na classe do agente. Você pode opcionalmente fornecer um array de respostas ou uma closure:

```php
use App\Ai\Agents\SalesCoach;

// Gerar automaticamente uma resposta fixa para cada prompt
SalesCoach::fake();

// Provide a list of prompt responses...
SalesCoach::fake([
    'First response',
    'Second response',
]);

// Manipular dinamicamente as respostas de prompt com base no prompt recebido
SalesCoach::fake(function (string $prompt) {
    return 'Response for: '.$prompt;
});
```

Ao simular um agente que retorna saída estruturada, você pode fornecer arrays como respostas. O agente retornará uma resposta estruturada contendo os dados fornecidos:

```php
SalesCoach::fake([
    ['score' => 87],
]);
```

Você também pode simular uma resposta que está aguardando aprovação de ferramenta:

```php
use Laravel\Ai\Approvals\PendingApproval;
use Laravel\Ai\Responses\AgentResponse;

FileAssistant::fake([
    AgentResponse::fakeWithPendingApprovals([
        new PendingApproval(
            id: 'call_abc',
            tool: 'DeleteFile',
            arguments: ['path' => 'invoice.pdf'],
            reason: 'This will permanently delete a file.',
        ),
    ]),
]);

$response = (new FileAssistant)->prompt('Delete the invoice.');

$response->hasPendingApprovals(); // true
```

Além disso, você pode simular uma resposta que inclui raciocínio. A simulação emite eventos de raciocínio, portanto, o raciocínio também é relatado em execuções em streaming:

```php
use Laravel\Ai\Responses\AgentResponse;

SalesCoach::fake([
    AgentResponse::fakeWithReasoning('They asked about pricing.', 'Plans start at $10.'),
]);

$response = (new SalesCoach)->stream('What does it cost?');

foreach ($response as $event) {
    // ...
}

$response->reasoning; // 'They asked about pricing.'
```

> **Nota:** Quando `Agent::fake()` é invocado em um agente que retorna saída estruturada e nenhuma saída simulada foi fornecida explicitamente, o Laravel gerará automaticamente dados simulados que correspondem ao esquema de saída definido pelo seu agente.

Após enviar o prompt ao agente, você pode fazer asserções sobre os prompts recebidos:

```php
use Laravel\Ai\Prompts\AgentPrompt;

SalesCoach::assertPrompted('Analyze this...');

SalesCoach::assertPrompted(function (AgentPrompt $prompt) {
    return $prompt->contains('Analyze');
});

SalesCoach::assertPromptedTimes(3);

SalesCoach::assertNotPrompted('Missing prompt');

SalesCoach::assertNeverPrompted();
```

Ao fazer asserções sobre uma continuação de aprovação, você pode inspecionar as decisões de aprovação do prompt:

```php
use Laravel\Ai\Approvals\Decisions;
use Laravel\Ai\Prompts\AgentPrompt;

FileAssistant::fake();

(new FileAssistant)->prompt(Decisions::from([
    'call_abc' => true,
]));

FileAssistant::assertPrompted(function (AgentPrompt $prompt) {
    return $prompt->hasApprovalDecisions()
        && $prompt->approvalDecisions->get('call_abc')->isApproved();
});
```

Para invocações enfileiradas de agentes, use os métodos de asserção enfileirada:

```php
use Laravel\Ai\QueuedAgentPrompt;

SalesCoach::assertQueued('Analyze this...');

SalesCoach::assertQueued(function (QueuedAgentPrompt $prompt) {
    return $prompt->contains('Analyze');
});

SalesCoach::assertNotQueued('Missing prompt');

SalesCoach::assertNeverQueued();
```

Para garantir que todas as invocações de agentes tenham uma resposta simulada correspondente, você pode usar `preventStrayPrompts`. Se um agente for invocado sem uma resposta simulada definida, uma exceção será lançada:

```php
SalesCoach::fake()->preventStrayPrompts();
```

<a name="testing-images"></a>
### Imagens

Gerações de imagem podem ser simuladas invocando o método `fake` na classe `Image`. Uma vez simulada a imagem, várias asserções podem ser realizadas sobre os prompts de geração de imagem registrados:

```php
use Laravel\Ai\Image;
use Laravel\Ai\Prompts\ImagePrompt;
use Laravel\Ai\Prompts\QueuedImagePrompt;

// Gerar automaticamente uma resposta fixa para cada prompt
Image::fake();

// Provide a list of prompt responses...
Image::fake([
    base64_encode($firstImage),
    base64_encode($secondImage),
]);

// Dynamically handle prompt responses based on the incoming prompt...
Image::fake(function (ImagePrompt $prompt) {
    return base64_encode('...');
});
```

Após gerar imagens, você pode fazer asserções sobre os prompts recebidos:

```php
Image::assertGenerated(function (ImagePrompt $prompt) {
    return $prompt->contains('sunset') && $prompt->isLandscape();
});

Image::assertNotGenerated(
    fn (ImagePrompt $prompt) => $prompt->contains('Missing prompt')
);

Image::assertNothingGenerated();
```

Para gerações enfileiradas de imagens, use os métodos de asserção enfileirada:

```php
Image::assertQueued(
    fn (QueuedImagePrompt $prompt) => $prompt->contains('sunset')
);

Image::assertNotQueued(
    fn (QueuedImagePrompt $prompt) => $prompt->contains('Missing prompt')
);

Image::assertNothingQueued();
```

Para garantir que todas as gerações de imagem tenham uma resposta simulada correspondente, você pode usar `preventStrayImages`. Se uma imagem for gerada sem uma resposta simulada definida, uma exceção será lançada:

```php
Image::fake()->preventStrayImages();
```

<a name="testing-audio"></a>
### Áudio

Gerações de áudio podem ser simuladas invocando o método `fake` na classe `Audio`. Uma vez simulado o áudio, várias asserções podem ser realizadas sobre os prompts de geração de áudio registrados:

```php
use Laravel\Ai\Audio;
use Laravel\Ai\Prompts\AudioPrompt;
use Laravel\Ai\Prompts\QueuedAudioPrompt;

// Gerar automaticamente uma resposta fixa para cada prompt
Audio::fake();

// Provide a list of prompt responses...
Audio::fake([
    base64_encode($firstAudio),
    base64_encode($secondAudio),
]);

// Dynamically handle prompt responses based on the incoming prompt...
Audio::fake(function (AudioPrompt $prompt) {
    return base64_encode('...');
});
```

Após gerar áudio, você pode fazer asserções sobre os prompts recebidos:

```php
Audio::assertGenerated(function (AudioPrompt $prompt) {
    return $prompt->contains('Hello') && $prompt->isFemale();
});

Audio::assertNotGenerated(
    fn (AudioPrompt $prompt) => $prompt->contains('Missing prompt')
);

Audio::assertNothingGenerated();
```

Para gerações enfileiradas de áudio, use os métodos de asserção enfileirada:

```php
Audio::assertQueued(
    fn (QueuedAudioPrompt $prompt) => $prompt->contains('Hello')
);

Audio::assertNotQueued(
    fn (QueuedAudioPrompt $prompt) => $prompt->contains('Missing prompt')
);

Audio::assertNothingQueued();
```

Para garantir que todas as gerações de áudio tenham uma resposta simulada correspondente, você pode usar `preventStrayAudio`. Se um áudio for gerado sem uma resposta simulada definida, uma exceção será lançada:

```php
Audio::fake()->preventStrayAudio();
```

<a name="testing-transcriptions"></a>
### Transcrições

Gerações de transcrição podem ser simuladas invocando o método `fake` na classe `Transcription`. Uma vez simulada a transcrição, várias asserções podem ser realizadas sobre os prompts de geração de transcrição registrados:

```php
use Laravel\Ai\Transcription;
use Laravel\Ai\Prompts\TranscriptionPrompt;
use Laravel\Ai\Prompts\QueuedTranscriptionPrompt;

// Gerar automaticamente uma resposta fixa para cada prompt
Transcription::fake();

// Provide a list of prompt responses...
Transcription::fake([
    'First transcription text.',
    'Second transcription text.',
]);

// Manipular dinamicamente as respostas de prompt com base no prompt recebido
Transcription::fake(function (TranscriptionPrompt $prompt) {
    return 'Transcribed text...';
});
```

Após gerar transcrições, você pode fazer asserções sobre os prompts recebidos:

```php
Transcription::assertGenerated(function (TranscriptionPrompt $prompt) {
    return $prompt->language === 'en' && $prompt->isDiarized();
});

Transcription::assertNotGenerated(
    fn (TranscriptionPrompt $prompt) => $prompt->language === 'fr'
);

Transcription::assertNothingGenerated();
```

Para gerações enfileiradas de transcrição, use os métodos de asserção enfileirada:

```php
Transcription::assertQueued(
    fn (QueuedTranscriptionPrompt $prompt) => $prompt->isDiarized()
);

Transcription::assertNotQueued(
    fn (QueuedTranscriptionPrompt $prompt) => $prompt->language === 'fr'
);

Transcription::assertNothingQueued();
```

Para garantir que todas as gerações de transcrição tenham uma resposta simulada correspondente, você pode usar `preventStrayTranscriptions`. Se uma transcrição for gerada sem uma resposta simulada definida, uma exceção será lançada:

```php
Transcription::fake()->preventStrayTranscriptions();
```

<a name="testing-embeddings"></a>
### Embeddings

Gerações de embeddings podem ser simuladas invocando o método `fake` na classe `Embeddings`. Uma vez simulados os embeddings, várias asserções podem ser realizadas sobre os prompts de geração de embeddings registrados:

```php
use Laravel\Ai\Embeddings;
use Laravel\Ai\Prompts\EmbeddingsPrompt;
use Laravel\Ai\Prompts\QueuedEmbeddingsPrompt;

// Automatically generate fake embeddings of the proper dimensions for every prompt...
Embeddings::fake();

// Fornecer uma lista de respostas de prompt
Embeddings::fake([
    [$firstEmbeddingVector],
    [$secondEmbeddingVector],
]);

// Manipular dinamicamente as respostas de prompt com base no prompt recebido
Embeddings::fake(function (EmbeddingsPrompt $prompt) {
    return array_map(
        fn () => Embeddings::fakeEmbedding($prompt->dimensions),
        $prompt->inputs
    );
});
```

Após gerar embeddings, você pode fazer asserções sobre os prompts recebidos:

```php
Embeddings::assertGenerated(function (EmbeddingsPrompt $prompt) {
    return $prompt->contains('Laravel') && $prompt->dimensions === 1536;
});

Embeddings::assertNotGenerated(
    fn (EmbeddingsPrompt $prompt) => $prompt->contains('Other')
);

Embeddings::assertNothingGenerated();
```

Para gerações enfileiradas de embeddings, use os métodos de asserção enfileirada:

```php
Embeddings::assertQueued(
    fn (QueuedEmbeddingsPrompt $prompt) => $prompt->contains('Laravel')
);

Embeddings::assertNotQueued(
    fn (QueuedEmbeddingsPrompt $prompt) => $prompt->contains('Other')
);

Embeddings::assertNothingQueued();
```

Para garantir que todas as gerações de embeddings tenham uma resposta simulada correspondente, você pode usar `preventStrayEmbeddings`. Se embeddings forem gerados sem uma resposta simulada definida, uma exceção será lançada:

```php
Embeddings::fake()->preventStrayEmbeddings();
```

<a name="testing-reranking"></a>
### Reordenação

Operações de reordenação podem ser simuladas invocando o método `fake` na classe `Reranking`:

```php
use Laravel\Ai\Reranking;
use Laravel\Ai\Prompts\RerankingPrompt;
use Laravel\Ai\Responses\Data\RankedDocument;

// Automatically generate a fake reranked responses...
Reranking::fake();

// Fornecer respostas personalizadas
Reranking::fake([
    [
        new RankedDocument(index: 0, document: 'First', score: 0.95),
        new RankedDocument(index: 1, document: 'Second', score: 0.80),
    ],
]);
```

Após reordenar, você pode fazer asserções sobre as operações realizadas:

```php
Reranking::assertReranked(function (RerankingPrompt $prompt) {
    return $prompt->contains('Laravel') && $prompt->limit === 5;
});

Reranking::assertNotReranked(
    fn (RerankingPrompt $prompt) => $prompt->contains('Django')
);

Reranking::assertNothingReranked();
```

<a name="testing-classification"></a>
### Classificação

A classificação pode ser simulada invocando o método `fake` na classe `Classification`. Se nenhuma resposta personalizada for fornecida, o Laravel gerará automaticamente respostas que correspondem ao formato de cada pergunta:

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Prompts\ClassificationPrompt;
use Laravel\Ai\Responses\Data\BooleanAnswer;
use Laravel\Ai\Responses\Data\ChoiceAnswer;

// Automatically generate fake answers...
Classification::fake();

// Fornecer respostas para perguntas específicas
Classification::fake([
    [
        'urgent' => new BooleanAnswer(0.94),
        'department' => new ChoiceAnswer('technical', [
            'billing' => 0.08,
            'technical' => 0.87,
            'sales' => 0.05,
        ], confidence: 0.82),
    ],
]);

// Construir respostas a partir do prompt
Classification::fake(fn (ClassificationPrompt $prompt) => [
    'urgent' => new BooleanAnswer($prompt->contains('ASAP') ? 1.0 : 0.0),
]);
```

Perguntas omitidas de uma resposta simulada ainda receberão uma resposta gerada, portanto, seus testes só precisam fornecer as respostas sobre as quais você faz asserções.

Após classificar, você pode fazer asserções sobre as operações realizadas:

```php
Classification::assertClassified(function (ClassificationPrompt $prompt) {
    return $prompt->contains('refund') && $prompt->asks('department');
});

Classification::assertNotClassified(
    fn (ClassificationPrompt $prompt) => $prompt->asks('sentiment')
);

Classification::assertNothingClassified();
```

<a name="testing-files"></a>
### Arquivos

Operações com arquivos podem ser simuladas invocando o método `fake` na classe `Files`:

```php
use Laravel\Ai\Files;

Files::fake();
```

Uma vez simuladas as operações com arquivos, você pode fazer asserções sobre os uploads e exclusões que ocorreram:

```php
use Laravel\Ai\Contracts\Files\StorableFile;
use Laravel\Ai\Files\Document;

// Store files...
Document::fromString('Hello, Laravel!', mimeType: 'text/plain')
    ->as('hello.txt')
    ->put();

// Fazer asserções
Files::assertStored(fn (StorableFile $file) =>
    (string) $file === 'Hello, Laravel!' &&
        $file->mimeType() === 'text/plain'
);

Files::assertNotStored(fn (StorableFile $file) =>
    (string) $file === 'Hello, World!'
);

Files::assertNothingStored();
```

Para fazer asserções sobre exclusões de arquivos, você pode passar um ID de arquivo:

```php
Files::assertDeleted('file-id');
Files::assertNotDeleted('file-id');
Files::assertNothingDeleted();
```

<a name="testing-vector-stores"></a>
### Stores Vetoriais

Operações com stores vetoriais podem ser simuladas invocando o método `fake` na classe `Stores`. Simular stores também simulará [operações com arquivos](#files) automaticamente:

```php
use Laravel\Ai\Stores;

Stores::fake();
```

Uma vez simuladas as operações com stores, você pode fazer asserções sobre as stores criadas ou excluídas:

```php
use Laravel\Ai\Stores;

// Create store...
$store = Stores::create('Knowledge Base');

// Make assertions...
Stores::assertCreated('Knowledge Base');

Stores::assertCreated(fn (string $name, ?string $description) =>
    $name === 'Knowledge Base'
);

Stores::assertNotCreated('Other Store');

Stores::assertNothingCreated();
```

Para fazer asserções sobre exclusões de stores, você pode fornecer o ID da store:

```php
Stores::assertDeleted('store_id');
Stores::assertNotDeleted('other_store_id');
Stores::assertNothingDeleted();
```

Para afirmar que arquivos foram adicionados ou removidos de uma store, use os métodos de asserção em uma determinada instância de `Store`:

```php
Stores::fake();

$store = Stores::get('store_id');

// Add / remove files...
$store->add('added_id');
$store->remove('removed_id');

// Make assertions...
$store->assertAdded('added_id');
$store->assertRemoved('removed_id');

$store->assertNotAdded('other_file_id');
$store->assertNotRemoved('other_file_id');
```

Se um arquivo for armazenado no [armazenamento de arquivos](#files) do provider e adicionado a uma store vetorial na mesma requisição, você pode não saber o ID do arquivo no provider. Nesse caso, você pode passar uma closure para o método `assertAdded` para afirmar sobre o conteúdo do arquivo adicionado:

```php
use Laravel\Ai\Contracts\Files\StorableFile;
use Laravel\Ai\Files\Document;

$store->add(Document::fromString('Hello, World!', 'text/plain')->as('hello.txt'));

$store->assertAdded(fn (StorableFile $file) => $file->name() === 'hello.txt');
$store->assertAdded(fn (StorableFile $file) => $file->content() === 'Hello, World!');
```

Quando as operações da store são simuladas, os arquivos adicionados a uma store são retornados pelo método `documents` da store, e os arquivos removidos não são. Você também pode popular uma store simulada com documentos usando o método `withDocuments`, que aceita IDs de arquivo ou instâncias de `StoreDocument`:

```php
use Laravel\Ai\Enums\StoreDocumentStatus;
use Laravel\Ai\Responses\Data\StoreDocument;
use Laravel\Ai\Stores;

Stores::fake()->withDocuments('store_id', [
    'file_id',
    new StoreDocument('document_id', status: StoreDocumentStatus::Pending),
]);

$documents = Stores::get('store_id')->documents();
```

<a name="events"></a>
## Eventos

O Laravel AI SDK despacha uma variedade de [eventos](/docs/{{version}}/events), incluindo:

- `AddingFileToStore`
- `AddingFileToStoreFailed`
- `AgentFailed`
- `AgentFailedOver`
- `AgentPrompted`
- `AgentStreamed`
- `AudioFailed`
- `AudioGenerated`
- `ClassificationFailed`
- `Classified`
- `Classifying`
- `CreatingStore`
- `CreatingStoreFailed`
- `EmbeddingsFailed`
- `EmbeddingsGenerated`
- `FileAddedToStore`
- `FileDeleted`
- `FileRemovedFromStore`
- `FileStored`
- `GeneratingAudio`
- `GeneratingEmbeddings`
- `GeneratingImage`
- `GeneratingTranscription`
- `ImageFailed`
- `ImageGenerated`
- `InvokingTool`
- `PromptingAgent`
- `ProviderFailedOver`
- `RemovingFileFromStore`
- `RemovingFileFromStoreFailed`
- `Reranked`
- `Reranking`
- `RerankingFailed`
- `StartingStep`
- `StepCompleted`
- `StepFailed`
- `StoreCreated`
- `StoreDeleted`
- `StoringFile`
- `StoringFileFailed`
- `StreamingAgent`
- `ToolApprovalRequested`
- `ToolApprovalResolved`
- `ToolFailed`
- `ToolInvoked`
- `TranscriptionFailed`
- `TranscriptionGenerated`

Você pode escutar qualquer um desses eventos para registrar ou armazenar informações de uso do AI SDK.
