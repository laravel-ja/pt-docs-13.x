# Agent Kit

- [Introdução](#introduction)
- [Criando uma Aplicação](#creating-an-application)
    - [Configurando seu Provider de IA](#configuring-your-ai-provider)
    - [Estrutura da Aplicação](#application-structure)
- [Criando seu Primeiro Agente](#building-your-first-agent)
    - [Escrevendo as Instruções](#writing-the-instructions)
    - [Dando uma Ferramenta ao Agente](#giving-the-agent-a-tool)
    - [Registrando o Bot](#registering-the-bot)
    - [Conversando com o Agente](#chatting-with-the-agent)
    - [Avaliando o Agente](#evaluating-the-agent)
    - [Implantando o Agente](#deploying-the-agent)
    - [Conectando o Agente ao Slack](#connecting-the-agent-to-slack)
- [Próximas Etapas](#next-steps)

<a name="introduction"></a>
## Introdução

O [Agent Kit](https://github.com/laravel/agent-kit) é um kit inicial do Laravel para construir agentes de IA que trabalham ao lado da sua equipe no Slack, Telegram, GitHub e Microsoft Teams. Ele reúne o [Laravel AI SDK](/docs/{{version}}/ai-sdk) para escrever seus agentes e ferramentas, o [Laravel Converse](/docs/{{version}}/converse) para conectá-los a plataformas de chat e o [Laravel MCP](/docs/{{version}}/mcp) para chamar ferramentas em servidores MCP externos. A memória de conversa, o roteamento de webhooks e o processamento em fila já estão configurados, então você pode se concentrar no que seu agente faz.

O Agent Kit não inclui frontend web nem autenticação de usuários. Se você quer que os usuários conversem com seu agente nas próprias páginas da sua aplicação, comece a partir de um dos [kits iniciais](/docs/{{version}}/starter-kits) full-stack do Laravel e siga em vez disso o [guia de chat web](/docs/{{version}}/converse#web-chat) do Converse.

<a name="creating-an-application"></a>
## Criando uma Aplicação

O Agent Kit requer o PHP 8.4 ou superior. Crie uma nova aplicação usando o comando `create-project` do Composer:

```shell
composer create-project laravel/agent-kit my-agent
```

Este comando instala as dependências da sua aplicação, cria seu arquivo `.env` e banco de dados SQLite, gera uma chave da aplicação e executa suas migrações de banco de dados. Em seguida, ele executa o instalador do [Laravel Boost](/docs/{{version}}/boost), que pergunta quais agentes de codificação você usa, como Claude Code ou Cursor, e configura diretrizes para o AI SDK, Converse e Agent Kit.

<a name="configuring-your-ai-provider"></a>
### Configurando seu Provider de IA

Uma nova aplicação usa a OpenAI por padrão. Adicione sua chave de API da OpenAI ao `.env`:

```ini
OPENAI_API_KEY=sk-your-key
```

Você pode usar qualquer provider que o [AI SDK suporta](/docs/{{version}}/ai-sdk#provider-support). Por exemplo, se preferir usar a Anthropic, defina `ANTHROPIC_API_KEY` no `.env` e altere a opção `default` em `config/ai.php` para `anthropic`.

<a name="application-structure"></a>
### Estrutura da Aplicação

O Agent Kit segue a [estrutura de diretórios](/docs/{{version}}/structure) do Laravel, simplificada para agentes com alguns acréscimos:

<div class="content-list" markdown="1">

- `app/Ai/Agents` contém seus agentes. Uma nova aplicação começa com um agente `Assistant`.
- `app/Ai/Tools` contém as ferramentas que seus agentes podem chamar. O Artisan cria esse diretório na primeira vez que você executa `make:tool`.
- `routes/bot.php` registra os bots que conectam seus agentes a plataformas de chat.
- `tests/Evals` contém suas evals, que enviam prompts reais aos seus agentes e avaliam suas respostas.

</div>

<a name="building-your-first-agent"></a>
## Criando seu Primeiro Agente

Para ver como as peças se encaixam, vamos construir um agente de clima que responde a perguntas no Slack. Você escreverá suas instruções, dará a ele uma ferramenta que busca dados de clima em tempo real, conversará com ele no seu terminal, verificará suas respostas com uma eval e o conectará ao Slack.

<a name="writing-the-instructions"></a>
### Escrevendo as Instruções

Uma nova aplicação começa com um agente `Assistant` em `app/Ai/Agents/Assistant.php`. A classe define as instruções que o agente segue e as ferramentas que ele pode chamar:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Promptable;
use Laravel\Ai\Providers\Tools\ProviderTool;
use Stringable;

class Assistant implements Agent, Conversational, HasTools
{
    use Promptable, RemembersConversations;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return <<<'MD'
        You are a helpful assistant.
        MD;
    }

    /**
     * Obter as ferramentas disponíveis para o agente
     *
     * @return list<Agent|Tool|ProviderTool>
     */
    public function tools(): iterable
    {
        return [
            // ...Mcp::client('github')->tools(),
        ];
    }
}
```

A trait [`RemembersConversations`](/docs/{{version}}/ai-sdk#remembering-conversations) armazena cada conversa no seu banco de dados, então o agente mantém mensagens anteriores de um tópico do Slack no seu histórico de conversas.

O método `instructions` de um agente pode retornar uma string simples ou uma [view Blade](/docs/{{version}}/blade). Retornar uma view permite incluir dados em tempo real da aplicação, como a data de hoje, diretamente no prompt. Como uma nova aplicação não inclui um diretório `resources`, crie `resources/views/instructions/assistant.blade.php`:

```blade
You are a weather assistant for a team spread across many cities.

Answer questions about the weather and nothing else. Keep replies to a
sentence or two. You are talking in a chat window, not writing a report.
Always name the city a reading is for.

Today is {{ now()->toFormattedDateString() }}.
```

Em seguida, atualize `app/Ai/Agents/Assistant.php` para que seu método `instructions` retorne essa view:

```php
/**
 * Get the instructions that the agent should follow.
 */
public function instructions(): Stringable|string
{
    return view('instructions.assistant');
}
```

<a name="giving-the-agent-a-tool"></a>
### Dando uma Ferramenta ao Agente

As ferramentas permitem que um agente busque dados em tempo real e execute ações. Sem uma ferramenta, o modelo só pode recorrer ao que aprendeu durante o treinamento, então ele não tem como verificar o clima de hoje. Gere uma ferramenta de clima usando o comando Artisan `make:tool`:

```shell
php artisan make:tool CurrentWeatherTool
```

Cada ferramenta define três métodos: `description` explica o que a ferramenta faz, `schema` declara os argumentos que ela aceita e `handle` é executado quando o modelo a chama. Esta ferramenta busca dados de clima em tempo real do [Open-Meteo](https://open-meteo.com), que é gratuito e não requer uma chave de API. Substitua o conteúdo de `app/Ai/Tools/CurrentWeatherTool.php` pelo seguinte:

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\Http;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class CurrentWeatherTool implements Tool
{
    /**
     * Obter a descrição da finalidade da ferramenta
     */
    public function description(): Stringable|string
    {
        return 'Get the current weather in a city.';
    }

    /**
     * Executar a ferramenta
     */
    public function handle(Request $request): Stringable|string
    {
        $city = $request->string('city')->trim()->toString();

        $place = Http::get('https://geocoding-api.open-meteo.com/v1/search', [
            'name' => $city,
            'count' => 1,
        ])->json('results.0');

        if ($place === null) {
            return "No city named [{$city}] could be found. Ask the user to confirm the spelling.";
        }

        $current = Http::get('https://api.open-meteo.com/v1/forecast', [
            'latitude' => $place['latitude'],
            'longitude' => $place['longitude'],
            'current' => 'temperature_2m,wind_speed_10m',
        ])->json('current');

        return "{$place['name']}, {$place['country']}: {$current['temperature_2m']}°C, wind {$current['wind_speed_10m']} km/h.";
    }

    /**
     * Obter a definição de esquema da ferramenta
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'city' => $schema->string()
                ->description('The city to look up, such as "Lisbon" or "Austin, Texas".')
                ->required(),
        ];
    }
}
```

A primeira requisição resolve as coordenadas da cidade e a segunda busca a temperatura atual e a velocidade do vento nessas coordenadas. Se o Open-Meteo não encontrar a cidade, a ferramenta retorna uma mensagem simples para que o modelo possa pedir ao usuário que verifique a ortografia. O modelo lê `description` e as descrições dos argumentos em `schema` para decidir quando chamar a ferramenta e quais argumentos passar.

Em seguida, registre a ferramenta em `app/Ai/Agents/Assistant.php` retornando-a do método `tools`:

```php
use App\Ai\Tools\CurrentWeatherTool;

/**
 * Get the tools available to the agent.
 *
 * @return list<Agent|Tool|ProviderTool>
 */
public function tools(): iterable
{
    return [
        new CurrentWeatherTool,
    ];
}
```

O AI SDK passa cada ferramenta ao modelo sob o nome da sua classe, então você pode se referir a `CurrentWeatherTool` pelo nome no seu prompt. Atualize `resources/views/instructions/assistant.blade.php` para exigir a ferramenta para cada pergunta sobre clima:

```blade
You are a weather assistant for a team spread across many cities.

Use the `CurrentWeatherTool` tool before answering any question about the weather.
It is your only source, so never answer from memory.

Answer questions about the weather and nothing else. Keep replies to a
sentence or two. You are talking in a chat window, not writing a report.
Always name the city a reading is for.

Today is {{ now()->toFormattedDateString() }}.
```

<a name="registering-the-bot"></a>
### Registrando o Bot

Um [bot](/docs/{{version}}/converse#defining-bots) conecta um agente a uma ou mais plataformas de chat. Você registra bots em `routes/bot.php`, dando a cada bot um nome, uma classe de agente e as conexões nas quais ele escuta. Uma nova aplicação registra `Assistant` como `assistant` sem nenhuma conexão de plataforma. Substitua `routes/bot.php` para nomear o bot `weather` e habilitar a conexão `slack`:

```php
<?php

use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('weather', Assistant::class)
    ->connection('slack');
```

O nome do bot se torna parte do caminho do seu webhook, então este bot recebe eventos do Slack em `/converse/weather/slack`. Depois de conectado, o bot responde a mensagens diretas e menções em canais. Depois que alguém menciona o bot em um tópico de canal, o Converse inscreve o bot nesse tópico para que respostas subsequentes não precisem de outra menção.

Para verificar o registro do seu bot, execute o comando Artisan `converse:list`:

```shell
php artisan converse:list
```

A saída lista `weather` como um bot do tipo `agent` escutando em `slack` e `terminal`. O Converse anexa a conexão `terminal` a cada bot automaticamente para que você possa conversar com ele pela linha de comando:

```text
+---------+-------+-------------------------+-----------------+----------+-----------+
| Bot     | Kind  | Handlers                | Connections     | Debounce | Schedules |
+---------+-------+-------------------------+-----------------+----------+-----------+
| weather | agent | App\Ai\Agents\Assistant | slack, terminal | 0s       | -         |
+---------+-------+-------------------------+-----------------+----------+-----------+
```

<a name="chatting-with-the-agent"></a>
### Conversando com o Agente

Antes de conectar seu agente ao Slack, teste-o localmente no seu terminal com `converse:chat`. O chat no terminal é executado de forma síncrona no seu shell, então ele não precisa de um worker de fila, de uma implantação ou de um Slack App:

```shell
php artisan converse:chat weather
```

Faça uma pergunta sobre o clima. Conforme o agente responde, o terminal imprime cada chamada de ferramenta e sua saída, seguido da resposta do agente, da contagem de tokens e do tempo decorrido:

```text
 ┌ You ─────────────────────────────────────────────────────────┐
 │ Do I need a jacket in Lisbon?                                │
 └──────────────────────────────────────────────────────────────┘

  ⋮ is thinking...
  ⋮ Running CurrentWeatherTool...
  ⏺ CurrentWeatherTool(city: "Lisbon") 812ms
    ⎿ Lisbon, Portugal: 18.4°C, wind 12.6 km/h.

  weather ───────────────────────────────────────────────────────
  It is 18°C and breezy in Lisbon, so a light jacket is enough.

  498 tokens · 2.4s
```

Digite `exit` ou pressione Escape para sair do chat.

<a name="evaluating-the-agent"></a>
### Avaliando o Agente

Como a redação de um agente varia de uma execução para outra, asserções de string exatas são frágeis. As evals enviam prompts reais ao seu agente e pedem para que um modelo avalie se cada resposta atende aos critérios que você descreve. O Agent Kit inclui o plugin de evals do [Pest](https://pestphp.com), que fornece a expectativa `toSatisfy`. Substitua a eval de exemplo em `tests/Evals/AssistantTest.php` por um teste para seu agente de clima:

```php
<?php

use App\Ai\Agents\Assistant;

it('reports the weather for a city', function () {
    expect(Assistant::class)
        ->prompt('Do I need a jacket in Lisbon?')
        ->toSatisfy('Gives the current temperature in Lisbon');
});
```

Como esta eval chama `Assistant` diretamente em vez de por meio de um tópico do Converse, o agente não recebe as [ferramentas integradas que o Converse adiciona](/docs/{{version}}/converse#agent-tools) durante o chat, como `ListMessages`.

O Pest ignora evals durante execuções normais de testes para que seus testes unitários permaneçam rápidos e sem custo. Execute suas evals passando `--evals` ao script Composer `test`:

```shell
composer test -- --evals
```

> [!WARNING]
> As evals enviam requisições reais ao seu provider de IA e avaliam cada resposta com a OpenAI por padrão, então cada execução incorre em custos de API. Para avaliar respostas usando um provider diferente, defina `PEST_EVALS_LARAVEL_SCORING_PROVIDER` e `PEST_EVALS_LARAVEL_SCORING_MODEL` no `.env`.

<a name="deploying-the-agent"></a>
### Implantando o Agente

Antes de conectar seu bot ao Slack, sua aplicação deve estar acessível em uma URL HTTPS pública para que o Slack possa verificar seu endpoint de webhook e entregar eventos. A maneira mais rápida de colocar seu agente no ar é implantá-lo no [Laravel Cloud](https://cloud.laravel.com), que fornece a cada ambiente um domínio `laravel.cloud` gratuito com HTTPS e permite anexar um domínio personalizado posteriormente.

Envie sua aplicação para um repositório Git no GitHub, GitLab ou Bitbucket e depois crie uma aplicação Laravel Cloud a partir desse repositório. Nas configurações do seu ambiente, anexe um banco de dados, habilite um worker de fila e adicione sua variável de ambiente `OPENAI_API_KEY` antes de implantar. O Converse processa cada evento do Slack que chega na sua fila, então um worker de fila deve estar em execução para que o bot responda.

Uma vez implantado, a URL de webhook do Slack do seu bot é o domínio do seu ambiente seguido do caminho de webhook do bot:

```text
https://weather-agent.laravel.cloud/converse/weather/slack
```

> [!NOTE]
> Se preferir experimentar seu agente no Slack antes de implantar, execute `composer run dev` para iniciar um servidor de desenvolvimento local e um worker de fila juntos. Exponha esse servidor com um túnel como [Expose](https://expose.dev), [ngrok](https://ngrok.com) ou [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) e digite a URL HTTPS do túnel quando o `converse:setup` pedir a URL da sua aplicação.

<a name="connecting-the-agent-to-slack"></a>
### Conectando o Agente ao Slack

O Converse conecta seu bot a uma plataforma de chat por meio do comando Artisan `converse:setup`. Certifique-se de que seu bot já esteja registrado na conexão `slack` em `routes/bot.php`, porque o Converse responde com um código de status `404` a webhooks de qualquer conexão na qual um bot não esteja registrado. Execute o comando de configuração para o Slack:

```shell
php artisan converse:setup slack
```

O comando orienta você na criação do Slack App, grava suas credenciais no seu arquivo `.env` local e aponta o Slack App para a URL de webhook do seu bot. Copie as variáveis que o `converse:setup` gravou para as variáveis do seu ambiente Laravel Cloud e faça uma nova implantação. Em seguida, execute `php artisan converse:setup slack` novamente e digite sua URL implantada. Execute este comando novamente sempre que a URL da sua aplicação mudar.

Em seguida, convide o bot para cada canal que ele deve ler enviando `/invite @weather` no canal. O bot recebe mensagens diretas sem um convite.

Agora mencione `@weather` em um canal para o qual você o convidou. Enquanto `CurrentWeatherTool` é executada, o Slack mostra o status "Running CurrentWeatherTool...", e o bot então responde no tópico.

Se seu bot usa comandos slash, adicione-os na página **Slash Commands** do seu Slack App, já que o `converse:setup` não os cria para você. Executar `converse:setup slack` novamente também atualiza seus comandos slash existentes para apontar para a nova URL.

> [!NOTE]
> Se o bot não responder a uma menção, verifique se seu ambiente tem um worker de fila em execução e se `OPENAI_API_KEY` está definida.

<a name="next-steps"></a>
## Próximas Etapas

Agora que seu agente de clima está respondendo a perguntas no Slack, você está pronto para expandir o que ele pode fazer. Para retornar saída estruturada, exigir [aprovação humana de ferramentas](/docs/{{version}}/ai-sdk#human-tool-approval), configurar failover de provider ou simular agentes nos seus testes, consulte a [documentação do AI SDK](/docs/{{version}}/ai-sdk).

Para enviar cartões interativos, lidar com comandos slash ou reagir a mensagens no chat, consulte a [documentação do Converse](/docs/{{version}}/converse). A seção [Agentes de IA](/docs/{{version}}/converse#ai-agents) dele explica as [ferramentas integradas do agente](/docs/{{version}}/converse#agent-tools), as [aprovações de ferramentas](/docs/{{version}}/converse#tool-approvals) e os [turnos agendados](/docs/{{version}}/converse#scheduled-turns).

Você também pode conectar seu bot ao [Telegram](/docs/{{version}}/converse#telegram), [GitHub](/docs/{{version}}/converse#github) ou [Microsoft Teams](/docs/{{version}}/converse#microsoft-teams). Adicione as conexões em `routes/bot.php`:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('weather', Assistant::class)
    ->connection('slack', 'telegram', 'github', 'teams');
```

Em seguida, execute `converse:setup` para cada nova conexão, como `php artisan converse:setup telegram`.

O Agent Kit também inclui o [Laravel MCP](/docs/{{version}}/mcp), e `config/mcp.php` já define clientes para GitHub, Linear e Playwright. Para dar ao seu agente as [ferramentas de um servidor MCP](/docs/{{version}}/ai-sdk#mcp-tools), retorne-as do método `tools` dele em `app/Ai/Agents/Assistant.php`:

```php
use App\Ai\Tools\CurrentWeatherTool;
use Laravel\Mcp\Facades\Mcp;

/**
 * Get the tools available to the agent.
 *
 * @return list<Agent|Tool|ProviderTool>
 */
public function tools(): iterable
{
    return [
        new CurrentWeatherTool,
        ...Mcp::client('github')->tools(),
    ];
}
```

O cliente `github` autentica com um token de acesso pessoal do GitHub, então defina `MCP_GITHUB_TOKEN` no `.env` antes de retornar suas ferramentas.
