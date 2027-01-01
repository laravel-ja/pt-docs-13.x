# Laravel MCP

- [Introdução](#introduction)
- [Instalação](#installation)
    - [Publicando Rotas](#publishing-routes)
- [Criando Servidores](#creating-servers)
    - [Registro do Servidor](#server-registration)
    - [Servidores Web](#web-servers)
    - [Servidores Locais](#local-servers)
    - [Dicas de Cache](#cache-hints)
- [Ferramentas](#tools)
    - [Criando Ferramentas](#creating-tools)
    - [Catálogos de Ferramentas Pesquisáveis](#searchable-tool-catalogs)
    - [Esquemas de Entrada das Ferramentas](#tool-input-schemas)
    - [Esquemas de Saída das Ferramentas](#tool-output-schemas)
    - [Validando Argumentos das Ferramentas](#validating-tool-arguments)
    - [Injeção de Dependência das Ferramentas](#tool-dependency-injection)
    - [Anotações das Ferramentas](#tool-annotations)
    - [Registro Condicional de Ferramentas](#conditional-tool-registration)
    - [Respostas das Ferramentas](#tool-responses)
- [Prompts](#prompts)
    - [Criando Prompts](#creating-prompts)
    - [Argumentos do Prompt](#prompt-arguments)
    - [Validando Argumentos do Prompt](#validating-prompt-arguments)
    - [Injeção de Dependência do Prompt](#prompt-dependency-injection)
    - [Registro Condicional de Prompts](#conditional-prompt-registration)
    - [Respostas do Prompt](#prompt-responses)
- [Recursos](#resources)
    - [Criando Recursos](#creating-resources)
    - [Templates de Recursos](#resource-templates)
    - [URI e Tipo MIME do Recurso](#resource-uri-and-mime-type)
    - [Requisição do Recurso](#resource-request)
    - [Injeção de Dependência do Recurso](#resource-dependency-injection)
    - [Anotações do Recurso](#resource-annotations)
    - [Registro Condicional de Recursos](#conditional-resource-registration)
    - [Respostas do Recurso](#resource-responses)
- [Apps](#apps)
    - [Criando Recursos de App](#creating-app-resources)
    - [Renderizando Apps a partir de Ferramentas](#rendering-apps-from-tools)
    - [Visibilidade das Ferramentas do App](#app-tool-visibility)
    - [Configuração do App](#app-configuration)
    - [Criando Apps com o Boost](#building-apps-with-boost)
- [Skills](#skills)
- [Metadados](#metadata)
- [Ícones](#icons)
- [Capacidades do Cliente](#client-capabilities)
- [Autenticação](#authentication)
    - [OAuth 2.1](#oauth)
    - [Sanctum](#sanctum)
- [Autorização](#authorization)
- [Cliente MCP](#client)
    - [Conectando-se a Servidores](#client-connecting)
    - [Clientes Nomeados](#named-clients)
    - [Autenticação do Cliente](#client-authentication)
    - [Ferramentas](#client-tools)
    - [Prompts](#client-prompts)
    - [Recursos](#client-resources)
- [Testando Servidores](#testing-servers)
    - [MCP Inspector](#mcp-inspector)
    - [Testes Unitários](#unit-tests)

<a name="introduction"></a>
## Introdução

O [Laravel MCP](https://github.com/laravel/mcp) fornece uma maneira simples e elegante para que os clientes de IA interajam com sua aplicação Laravel por meio do [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro). Ele oferece uma interface expressiva e fluente para definir servidores, ferramentas, recursos e prompts que permitem interações potencializadas por IA com sua aplicação.

<a name="installation"></a>
## Instalação

Para começar, instale o Laravel MCP no seu projeto usando o gerenciador de pacotes Composer:

```shell
composer require laravel/mcp
```

<a name="publishing-routes"></a>
### Publicando Rotas

Depois de instalar o Laravel MCP, execute o comando Artisan `vendor:publish` para publicar o arquivo `routes/ai.php`, onde você definirá seus servidores MCP:

```shell
php artisan vendor:publish --tag=ai-routes
```

Este comando cria o arquivo `routes/ai.php` no diretório `routes` da sua aplicação, que você usará para registrar seus servidores MCP.

<a name="creating-servers"></a>
## Criando Servidores

Você pode criar um servidor MCP usando o comando Artisan `make:mcp-server`. Os servidores atuam como o ponto central de comunicação que expõe capacidades do MCP, como ferramentas, recursos e prompts, aos clientes de IA:

```shell
php artisan make:mcp-server WeatherServer
```

Este comando criará uma nova classe de servidor no diretório `app/Mcp/Servers`. A classe de servidor gerada estende a classe base `Laravel\Mcp\Server` do Laravel MCP e fornece atributos e propriedades para configurar o servidor e registrar ferramentas, recursos e prompts:

```php
<?php

namespace App\Mcp\Servers;

use Laravel\Mcp\Server\Attributes\Instructions;
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Version;
use Laravel\Mcp\Server;

#[Name('Weather Server')]
#[Version('1.0.0')]
#[Instructions('This server provides weather information and forecasts.')]
class WeatherServer extends Server
{
    /**
     * As ferramentas registradas neste servidor MCP
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Tool>>
     */
    protected array $tools = [
        // GetCurrentWeatherTool::class,
    ];

    /**
     * The resources registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Resource>>
     */
    protected array $resources = [
        // WeatherGuidelinesResource::class,
    ];

    /**
     * The prompts registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Prompt>>
     */
    protected array $prompts = [
        // DescribeWeatherPrompt::class,
    ];
}
```

<a name="server-registration"></a>
### Registro do Servidor

Depois de criar um servidor, você deve registrá-lo no arquivo `routes/ai.php` para torná-lo acessível. O Laravel MCP fornece dois métodos para registrar servidores: `web` para servidores acessíveis via HTTP e `local` para servidores de linha de comando.

<a name="web-servers"></a>
### Servidores Web

Servidores web são os tipos de servidor mais comuns e podem ser acessados por meio de requisições HTTP POST, o que os torna ideais para clientes de IA remotos ou integrações baseadas na web. Registre um servidor web usando o método `web`:

```php
use App\Mcp\Servers\WeatherServer;
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp/weather', WeatherServer::class);
```

Assim como nas rotas normais, você pode aplicar middleware para proteger seus servidores web:

```php
Mcp::web('/mcp/weather', WeatherServer::class)
    ->middleware(['throttle:mcp']);
```

<a name="local-servers"></a>
### Servidores Locais

Servidores locais são executados como comandos Artisan, perfeitos para criar integrações locais de assistentes de IA como o [Laravel Boost](/docs/{{version}}/installation#installing-laravel-boost). Registre um servidor local usando o método `local`:

```php
use App\Mcp\Servers\WeatherServer;
use Laravel\Mcp\Facades\Mcp;

Mcp::local('weather', WeatherServer::class);
```

Depois de registrado, você normalmente não precisará executar manualmente o comando Artisan `mcp:start`. Em vez disso, configure seu cliente MCP (agente de IA) para iniciar o servidor ou use o [MCP Inspector](#mcp-inspector).

<a name="cache-hints"></a>
### Dicas de Cache

O Laravel MCP inclui dicas de cache nas respostas que podem ser armazenadas em cache, como a descoberta de servidores, listagens de primitivas e leituras de recursos. Por padrão, essas respostas são marcadas como privadas, com tempo de vida (time to live) de zero milissegundos.

Você pode personalizar a dica de cache padrão de um servidor usando o atributo `Cacheable`:

```php
use Laravel\Mcp\Enums\CacheScope;
use Laravel\Mcp\Server\Attributes\Cacheable;

#[Cacheable(ttlMs: 60_000, scope: CacheScope::Public)]
class WeatherServer extends Server
{
    /**
     * Obter as dicas de cache para métodos MCP individuais
     *
     * @return array<string, \Laravel\Mcp\Server\Attributes\Cacheable>
     */
    protected function cacheHints(): array
    {
        return [
            'tools/list' => new Cacheable(ttlMs: 30_000, scope: CacheScope::Public),
        ];
    }
}
```

O escopo `CacheScope::Private` limita as respostas armazenadas em cache ao mesmo contexto de autorização, enquanto `CacheScope::Public` permite que as respostas sejam compartilhadas entre usuários. As dicas de cache são apenas indicativas; o cliente MCP ou o host determina se uma resposta é realmente armazenada em cache. As dicas específicas de método retornadas por `cacheHints` têm precedência sobre o atributo `Cacheable` do servidor.

Você pode substituir a dica de cache do servidor para um recurso individual aplicando o atributo `Cacheable` à classe do recurso:

```php
#[Cacheable(ttlMs: 300_000, scope: CacheScope::Public)]
class WeatherGuidelinesResource extends Resource
{
    // ...
}
```

O atributo `Cacheable` de um recurso tem precedência tanto sobre a dica específica de método quanto sobre a dica padrão do servidor.

<a name="tools"></a>
## Ferramentas

As ferramentas permitem que o seu servidor exponha funcionalidades que os clientes de IA podem chamar. Elas permitem que os modelos de linguagem realizem ações, executem código ou interajam com sistemas externos:

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Tool;

#[Description('Fetches the current weather forecast for a specified location.')]
class CurrentWeatherTool extends Tool
{
    /**
     * Manipular a requisição da ferramenta
     */
    public function handle(Request $request): Response
    {
        $location = $request->get('location');

        // Get weather...

        return Response::text('The weather is...');
    }

    /**
     * Obter o esquema de entrada da ferramenta
     *
     * @return array<string, \Illuminate\JsonSchema\Types\Type>
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'location' => $schema->string()
                ->description('The location to get the weather for.')
                ->required(),
        ];
    }
}
```

<a name="creating-tools"></a>
### Criando Ferramentas

Para criar uma ferramenta, execute o comando Artisan `make:mcp-tool`:

```shell
php artisan make:mcp-tool CurrentWeatherTool
```

Depois de criar uma ferramenta, registre-a na propriedade `$tools` do seu servidor:

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Tools\CurrentWeatherTool;
use Laravel\Mcp\Server;

class WeatherServer extends Server
{
    /**
     * The tools registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Tool>>
     */
    protected array $tools = [
        CurrentWeatherTool::class,
    ];
}
```

<a name="searchable-tool-catalogs"></a>
### Catálogos de Ferramentas Pesquisáveis

Servidores com muitas ferramentas podem colocar algumas ferramentas em um catálogo pesquisável em vez de divulgar todas as ferramentas ao cliente de IA. Um catálogo pesquisável expõe duas ferramentas: `search_tools`, que pesquisa o catálogo por nome da ferramenta, descrição e esquema de entrada; e `execute_tools`, que invoca uma ou mais ferramentas retornadas por uma pesquisa.

Para criar um catálogo pesquisável, use a classe `ToolSearch` como chave de array na propriedade `$tools` do seu servidor:

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Tools\CurrentWeatherTool;
use App\Mcp\Tools\HistoricalWeatherTool;
use App\Mcp\Tools\WeatherAlertsTool;
use Laravel\Mcp\Server;
use Laravel\Mcp\Server\Tools\ToolSearch;

class WeatherServer extends Server
{
    /**
     * The tools registered with this MCP server.
     *
     * @var array<int|string, \Laravel\Mcp\Server\Tool|class-string<\Laravel\Mcp\Server\Tool>|array<int, \Laravel\Mcp\Server\Tool|class-string<\Laravel\Mcp\Server\Tool>>>
     */
    protected array $tools = [
        CurrentWeatherTool::class,

        ToolSearch::class => [
            HistoricalWeatherTool::class,
            WeatherAlertsTool::class,
        ],
    ];
}
```

Neste exemplo, `CurrentWeatherTool` é anunciada diretamente, enquanto as ferramentas de previsão histórica do tempo e de alertas de tempo ficam disponíveis por meio do catálogo pesquisável. O registro condicional de ferramentas continua sendo respeitado quando as ferramentas do catálogo são pesquisadas ou executadas.

O número máximo de ferramentas que podem ser executadas em uma chamada `execute_tools` e o tamanho máximo da resposta são controlados pelos valores de configuração `mcp.tool_search.max_tool_calls` e `mcp.tool_search.max_output_bytes`.

<a name="tool-name-title-description"></a>
#### Nome, Título e Descrição da Ferramenta

Por padrão, o nome e o título da ferramenta são derivados do nome da classe. Por exemplo, `CurrentWeatherTool` terá o nome `current-weather-tool` e o título `Current Weather Tool`. Você pode personalizar esses valores usando os atributos `Name` e `Title`:

```php
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Title;

#[Name('get-optimistic-weather')]
#[Title('Get Optimistic Weather Forecast')]
class CurrentWeatherTool extends Tool
{
    // ...
}
```

As descrições das ferramentas não são geradas automaticamente. Você deve sempre fornecer uma descrição significativa usando o atributo `Description`:

```php
use Laravel\Mcp\Server\Attributes\Description;

#[Description('Fetches the current weather forecast for a specified location.')]
class CurrentWeatherTool extends Tool
{
    //
}
```

> [!NOTE]
> A descrição é uma parte crítica dos metadados da ferramenta, pois ajuda os modelos de IA a entender quando e como usar a ferramenta de forma eficaz.

<a name="tool-input-schemas"></a>
### Esquemas de Entrada das Ferramentas

As ferramentas podem definir esquemas de entrada para especificar quais argumentos elas aceitam dos clientes de IA. Use o construtor `Illuminate\Contracts\JsonSchema\JsonSchema` do Laravel para definir os requisitos de entrada da sua ferramenta:

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Get the tool's input schema.
     *
     * @return array<string, \Illuminate\JsonSchema\Types\Type>
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'location' => $schema->string()
                ->description('The location to get the weather for.')
                ->required(),

            'units' => $schema->string()
                ->enum(['celsius', 'fahrenheit'])
                ->description('The temperature units to use.')
                ->default('celsius'),
        ];
    }
}
```

<a name="tool-output-schemas"></a>
### Esquemas de Saída das Ferramentas

As ferramentas podem definir [esquemas de saída](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#output-schema) para especificar a estrutura de suas respostas. Isso permite uma melhor integração com clientes de IA que precisam de resultados de ferramentas analisáveis. Use o método `outputSchema` para definir a estrutura de saída da sua ferramenta:

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Get the tool's output schema.
     *
     * @return array<string, \Illuminate\JsonSchema\Types\Type>
     */
    public function outputSchema(JsonSchema $schema): array
    {
        return [
            'temperature' => $schema->number()
                ->description('Temperature in Celsius')
                ->required(),

            'conditions' => $schema->string()
                ->description('Weather conditions')
                ->required(),

            'humidity' => $schema->integer()
                ->description('Humidity percentage')
                ->required(),
        ];
    }
}
```

<a name="validating-tool-arguments"></a>
### Validando Argumentos das Ferramentas

As definições de JSON Schema fornecem uma estrutura básica para os argumentos das ferramentas, mas você também pode querer impor regras de validação mais complexas.

O Laravel MCP se integra perfeitamente aos [recursos de validação](/docs/{{version}}/validation) do Laravel. Você pode validar os argumentos recebidos das ferramentas dentro do método `handle` da sua ferramenta:

```php
<?php

namespace App\Mcp\Tools;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Handle the tool request.
     */
    public function handle(Request $request): Response
    {
        $validated = $request->validate([
            'location' => 'required|string|max:100',
            'units' => 'in:celsius,fahrenheit',
        ]);

        // Obter dados meteorológicos usando os argumentos validados
    }
}
```

Em caso de falha na validação, os clientes de IA agirão com base nas mensagens de erro que você fornecer. Portanto, é fundamental fornecer mensagens de erro claras e acionáveis:

```php
$validated = $request->validate([
    'location' => ['required','string','max:100'],
    'units' => 'in:celsius,fahrenheit',
],[
    'location.required' => 'You must specify a location to get the weather for. For example, "New York City" or "Tokyo".',
    'units.in' => 'You must specify either "celsius" or "fahrenheit" for the units.',
]);
```

<a name="tool-dependency-injection"></a>
#### Injeção de Dependência das Ferramentas

O [service container](/docs/{{version}}/container) do Laravel é usado para resolver todas as ferramentas. Como resultado, você pode declarar o type-hint de quaisquer dependências de que a sua ferramenta possa precisar no construtor. As dependências declaradas serão resolvidas e injetadas automaticamente na instância da ferramenta:

```php
<?php

namespace App\Mcp\Tools;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Criar uma nova instância de ferramenta
     */
    public function __construct(
        protected WeatherRepository $weather,
    ) {}

    // ...
}
```

Além da injeção por construtor, você também pode declarar o type-hint de dependências no método `handle()` da sua ferramenta. O service container resolverá e injetará as dependências automaticamente quando o método for chamado:

```php
<?php

namespace App\Mcp\Tools;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Handle the tool request.
     */
    public function handle(Request $request, WeatherRepository $weather): Response
    {
        $location = $request->get('location');

        $forecast = $weather->getForecastFor($location);

        // ...
    }
}
```

<a name="tool-annotations"></a>
### Anotações das Ferramentas

Você pode aprimorar suas ferramentas com [anotações](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations) para fornecer metadados adicionais aos clientes de IA. Essas anotações ajudam os modelos de IA a entender o comportamento e as capacidades da ferramenta. As anotações são adicionadas às ferramentas por meio de atributos:

```php
<?php

namespace App\Mcp\Tools;

use Laravel\Mcp\Server\Tools\Annotations\IsIdempotent;
use Laravel\Mcp\Server\Tools\Annotations\IsReadOnly;
use Laravel\Mcp\Server\Tool;

#[IsIdempotent]
#[IsReadOnly]
class CurrentWeatherTool extends Tool
{
    //
}
```

As anotações disponíveis incluem:

<div class="overflow-auto">

| Anotação         | Tipo    | Descrição                                                                                  |
| ------------------ | ------- | -------------------------------------------------------------------------------------------- |
| `#[IsReadOnly]`    | boolean | Indica que a ferramenta não modifica o seu ambiente.                                          |
| `#[IsDestructive]` | boolean | Indica que a ferramenta pode realizar atualizações destrutivas (só faz sentido quando não é somente leitura).     |
| `#[IsIdempotent]`  | boolean | Indica que chamadas repetidas com os mesmos argumentos não têm efeito adicional (quando não é somente leitura). |
| `#[IsOpenWorld]`   | boolean | Indica que a ferramenta pode interagir com entidades externas.                                      |

</div>

Os valores das anotações podem ser definidos explicitamente usando argumentos booleanos:

```php
use Laravel\Mcp\Server\Tools\Annotations\IsReadOnly;
use Laravel\Mcp\Server\Tools\Annotations\IsDestructive;
use Laravel\Mcp\Server\Tools\Annotations\IsOpenWorld;
use Laravel\Mcp\Server\Tools\Annotations\IsIdempotent;
use Laravel\Mcp\Server\Tool;

#[IsReadOnly(true)]
#[IsDestructive(false)]
#[IsOpenWorld(false)]
#[IsIdempotent(true)]
class CurrentWeatherTool extends Tool
{
    //
}
```

<a name="conditional-tool-registration"></a>
### Registro Condicional de Ferramentas

Você pode registrar ferramentas condicionalmente em tempo de execução implementando o método `shouldRegister` na sua classe de ferramenta. Esse método permite determinar se uma ferramenta deve estar disponível com base no estado da aplicação, na configuração ou em parâmetros da requisição:

```php
<?php

namespace App\Mcp\Tools;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Determinar se a ferramenta deve ser registrada
     */
    public function shouldRegister(Request $request): bool
    {
        return $request?->user()?->subscribed() ?? false;
    }
}
```

Quando o método `shouldRegister` de uma ferramenta retorna `false`, ela não aparecerá na lista de ferramentas disponíveis e não poderá ser invocada por clientes de IA.

<a name="tool-responses"></a>
### Respostas das Ferramentas

As ferramentas devem retornar uma instância de `Laravel\Mcp\Response`. A classe Response fornece vários métodos convenientes para criar diferentes tipos de respostas:

Para respostas de texto simples, use o método `text`:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    // ...

    return Response::text('Weather Summary: Sunny, 72°F');
}
```

Para indicar que ocorreu um erro durante a execução da ferramenta, use o método `error`:

```php
return Response::error('Unable to fetch weather data. Please try again.');
```

Para retornar conteúdo de imagem ou áudio, use os métodos `image` e `audio`:

```php
return Response::image(file_get_contents(storage_path('weather/radar.png')), 'image/png');

return Response::audio(file_get_contents(storage_path('weather/alert.mp3')), 'audio/mp3');
```

Você também pode carregar conteúdo de imagem e áudio diretamente de um disco de filesystem do Laravel usando o método `fromStorage`. O tipo MIME será detectado automaticamente a partir do arquivo:

```php
return Response::fromStorage('weather/radar.png');
```

Se necessário, você pode especificar um disco específico ou substituir o tipo MIME:

```php
return Response::fromStorage('weather/radar.png', disk: 's3');

return Response::fromStorage('weather/radar.png', mimeType: 'image/webp');
```

<a name="multiple-content-responses"></a>
#### Respostas com Vários Conteúdos

As ferramentas podem retornar vários conteúdos por meio de um array de instâncias de `Response`:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 *
 * @return array<int, \Laravel\Mcp\Response>
 */
public function handle(Request $request): array
{
    // ...

    return [
        Response::text('Weather Summary: Sunny, 72°F'),
        Response::text("**Detailed Forecast**\n- Morning: 65°F\n- Afternoon: 78°F\n- Evening: 70°F")
    ];
}
```

<a name="embedded-resource-responses"></a>
#### Respostas com Recurso Incorporado

Ferramentas e prompts podem incorporar diretamente o conteúdo de um recurso em sua resposta usando o método `embeddedResource`. A URI, o tipo MIME, as anotações e o conteúdo são obtidos do método `handle` do recurso, portanto o cliente de IA recebe o mesmo conteúdo que receberia ao ler o recurso, sem fazer uma requisição separada:

```php
return Response::embeddedResource(WeatherGuidelinesResource::class);
```

Ao incorporar um [template de recurso](#resource-templates), passe as variáveis do template como segundo argumento. Você também pode substituir as anotações do recurso usando o argumento `annotations`:

```php
return Response::embeddedResource(UserFileResource::class, ['userId' => 42, 'fileId' => 'notes.md']);

return Response::embeddedResource(WeatherGuidelinesResource::class, annotations: ['priority' => 0.9]);
```

Para incorporar conteúdo de texto ou blob que não pertença a uma classe de recurso, encadeie o método `asResource` em uma resposta `text` ou `blob`, fornecendo a URI e um tipo MIME opcional:

```php
return Response::text($report)->asResource('file:///reports/weather.md', 'text/markdown');

return Response::blob($radar)->asResource('file:///images/radar.png', 'image/png');
```

<a name="structured-responses"></a>
#### Respostas Estruturadas

As ferramentas podem retornar [conteúdo estruturado](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#structured-content) usando o método `structured`. Isso fornece dados analisáveis para clientes de IA ao mesmo tempo em que mantém a compatibilidade retroativa com uma representação de texto codificada em JSON:

```php
return Response::structured([
    'temperature' => 22.5,
    'conditions' => 'Partly cloudy',
    'humidity' => 65,
]);
```

Se você precisar fornecer texto personalizado junto com o conteúdo estruturado, use o método `withStructuredContent` na fábrica de respostas:

```php
return Response::make(
    Response::text('Weather is 22.5°C and sunny')
)->withStructuredContent([
    'temperature' => 22.5,
    'conditions' => 'Sunny',
]);
```

<a name="streaming-responses"></a>
#### Respostas em Streaming

Para operações de longa duração ou streaming de dados em tempo real, as ferramentas podem retornar um [gerador](https://www.php.net/manual/en/language.generators.overview.php) a partir do método `handle`. Isso permite enviar atualizações intermediárias ao cliente antes da resposta final:

```php
<?php

namespace App\Mcp\Tools;

use Generator;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Handle the tool request.
     *
     * @return \Generator<int, \Laravel\Mcp\Response>
     */
    public function handle(Request $request): Generator
    {
        $locations = $request->array('locations');

        foreach ($locations as $index => $location) {
            yield Response::notification('processing/progress', [
                'current' => $index + 1,
                'total' => count($locations),
                'location' => $location,
            ]);

            yield Response::text($this->forecastFor($location));
        }
    }
}
```

Ao usar servidores baseados na web, as respostas em streaming abrem automaticamente um stream SSE (Server-Sent Events), enviando cada mensagem produzida como um evento ao cliente.

Para emitir notificações de progresso padrão do MCP (`notifications/progress`), produza `Response::progress` a partir do seu gerador. Você pode fornecer o valor atual do progresso junto com os argumentos opcionais `total` e `message`:

```php
<?php

namespace App\Mcp\Tools;

use Generator;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class ImportFilesTool extends Tool
{
    /**
     * Handle the tool request.
     *
     * @return \Generator<int, \Laravel\Mcp\Response>
     */
    public function handle(Request $request): Generator
    {
        $files = $request->array('files');

        foreach ($files as $index => $file) {
            yield Response::progress(
                $index + 1,
                total: count($files),
                message: "Importing {$file}...",
            );

            $this->import($file);
        }

        yield Response::text('All files imported.');
    }
}
```

O servidor anexa automaticamente o `_meta.progressToken` da requisição a cada notificação de progresso. Se o cliente não tiver incluído um `progressToken` na requisição, as notificações de progresso são omitidas.

<a name="prompts"></a>
## Prompts

Os [Prompts](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts) permitem que o seu servidor compartilhe templates de prompt reutilizáveis que os clientes de IA podem usar para interagir com modelos de linguagem. Eles fornecem uma maneira padronizada de estruturar consultas e interações comuns.

<a name="creating-prompts"></a>
### Criando Prompts

Para criar um prompt, execute o comando Artisan `make:mcp-prompt`:

```shell
php artisan make:mcp-prompt DescribeWeatherPrompt
```

Depois de criar um prompt, registre-o na propriedade `$prompts` do seu servidor:

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Prompts\DescribeWeatherPrompt;
use Laravel\Mcp\Server;

class WeatherServer extends Server
{
    /**
     * The prompts registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Prompt>>
     */
    protected array $prompts = [
        DescribeWeatherPrompt::class,
    ];
}
```

<a name="prompt-name-title-and-description"></a>
#### Nome, Título e Descrição do Prompt

Por padrão, o nome e o título do prompt são derivados do nome da classe. Por exemplo, `DescribeWeatherPrompt` terá o nome `describe-weather-prompt` e o título `Describe Weather Prompt`. Você pode personalizar esses valores usando os atributos `Name` e `Title`:

```php
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Title;

#[Name('weather-assistant')]
#[Title('Weather Assistant Prompt')]
class DescribeWeatherPrompt extends Prompt
{
    // ...
}
```

As descrições dos prompts não são geradas automaticamente. Você deve sempre fornecer uma descrição significativa usando o atributo `Description`:

```php
use Laravel\Mcp\Server\Attributes\Description;

#[Description('Generates a natural-language explanation of the weather for a given location.')]
class DescribeWeatherPrompt extends Prompt
{
    //
}
```

> [!NOTE]
> A descrição é uma parte crítica dos metadados do prompt, pois ajuda os modelos de IA a entender quando e como aproveitar melhor o prompt.

<a name="prompt-arguments"></a>
### Argumentos do Prompt

Os prompts podem definir argumentos que permitem aos clientes de IA personalizar o template do prompt com valores específicos. Use o método `arguments` para definir quais argumentos o seu prompt aceita:

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Server\Prompt;
use Laravel\Mcp\Server\Prompts\Argument;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Get the prompt's arguments.
     *
     * @return array<int, \Laravel\Mcp\Server\Prompts\Argument>
     */
    public function arguments(): array
    {
        return [
            new Argument(
                name: 'tone',
                description: 'The tone to use in the weather description (e.g., formal, casual, humorous).',
                required: true,
            ),
        ];
    }
}
```

<a name="validating-prompt-arguments"></a>
### Validando Argumentos do Prompt

Os argumentos do prompt são validados automaticamente com base na sua definição, mas você também pode querer impor regras de validação mais complexas.

O Laravel MCP se integra perfeitamente aos [recursos de validação](/docs/{{version}}/validation) do Laravel. Você pode validar os argumentos recebidos do prompt dentro do método `handle` do seu prompt:

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Handle the prompt request.
     */
    public function handle(Request $request): Response
    {
        $validated = $request->validate([
            'tone' => 'required|string|max:50',
        ]);

        $tone = $validated['tone'];

        // Gerar a resposta do prompt usando o tom fornecido
    }
}
```

Em caso de falha na validação, os clientes de IA agirão com base nas mensagens de erro que você fornecer. Portanto, é fundamental fornecer mensagens de erro claras e acionáveis:

```php
$validated = $request->validate([
    'tone' => ['required','string','max:50'],
],[
    'tone.*' => 'You must specify a tone for the weather description. Examples include "formal", "casual", or "humorous".',
]);
```

<a name="prompt-dependency-injection"></a>
### Injeção de Dependência do Prompt

O [service container](/docs/{{version}}/container) do Laravel é usado para resolver todos os prompts. Como resultado, você pode declarar o type-hint de quaisquer dependências de que o seu prompt possa precisar no construtor. As dependências declaradas serão resolvidas e injetadas automaticamente na instância do prompt:

```php
<?php

namespace App\Mcp\Prompts;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Criar uma nova instância de prompt
     */
    public function __construct(
        protected WeatherRepository $weather,
    ) {}

    //
}
```

Além da injeção por construtor, você também pode declarar o type-hint de dependências no método `handle` do seu prompt. O service container resolverá e injetará as dependências automaticamente quando o método for chamado:

```php
<?php

namespace App\Mcp\Prompts;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Handle the prompt request.
     */
    public function handle(Request $request, WeatherRepository $weather): Response
    {
        $isAvailable = $weather->isServiceAvailable();

        // ...
    }
}
```

<a name="conditional-prompt-registration"></a>
### Registro Condicional de Prompts

Você pode registrar prompts condicionalmente em tempo de execução implementando o método `shouldRegister` na sua classe de prompt. Esse método permite determinar se um prompt deve estar disponível com base no estado da aplicação, na configuração ou em parâmetros da requisição:

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Prompt;

class CurrentWeatherPrompt extends Prompt
{
    /**
     * Determinar se o prompt deve ser registrado
     */
    public function shouldRegister(Request $request): bool
    {
        return $request?->user()?->subscribed() ?? false;
    }
}
```

Quando o método `shouldRegister` de um prompt retorna `false`, ele não aparecerá na lista de prompts disponíveis e não poderá ser invocado por clientes de IA.

<a name="prompt-responses"></a>
### Respostas do Prompt

Os prompts podem retornar uma única instância de `Laravel\Mcp\Response` ou um iterável de instâncias de `Laravel\Mcp\Response`. Essas respostas encapsulam o conteúdo que será enviado ao cliente de IA:

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Handle the prompt request.
     *
     * @return array<int, \Laravel\Mcp\Response>
     */
    public function handle(Request $request): array
    {
        $tone = $request->string('tone');

        $systemMessage = "You are a helpful weather assistant. Please provide a weather description in a {$tone} tone.";

        $userMessage = "What is the current weather like in New York City?";

        return [
            Response::text($systemMessage)->asAssistant(),
            Response::text($userMessage),
        ];
    }
}
```

Você pode usar o método `asAssistant()` para indicar que uma mensagem de resposta deve ser tratada como vinda do assistente de IA, enquanto as mensagens comuns são tratadas como entrada do usuário.

<a name="resources"></a>
## Recursos

Os [Recursos](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) permitem que o seu servidor exponha dados e conteúdo que os clientes de IA podem ler e usar como contexto ao interagir com modelos de linguagem. Eles fornecem uma maneira de compartilhar informações estáticas ou dinâmicas, como documentação, configuração ou quaisquer dados que ajudem a embasar as respostas de IA.

<a name="creating-resources"></a>
## Criando Recursos

Para criar um recurso, execute o comando Artisan `make:mcp-resource`:

```shell
php artisan make:mcp-resource WeatherGuidelinesResource
```

Depois de criar um recurso, registre-o na propriedade `$resources` do seu servidor:

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Resources\WeatherGuidelinesResource;
use Laravel\Mcp\Server;

class WeatherServer extends Server
{
    /**
     * The resources registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Resource>>
     */
    protected array $resources = [
        WeatherGuidelinesResource::class,
    ];
}
```

<a name="resource-name-title-and-description"></a>
#### Nome, Título e Descrição do Recurso

Por padrão, o nome e o título do recurso são derivados do nome da classe. Por exemplo, `WeatherGuidelinesResource` terá o nome `weather-guidelines-resource` e o título `Weather Guidelines Resource`. Você pode personalizar esses valores usando os atributos `Name` e `Title`:

```php
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Title;

#[Name('weather-api-docs')]
#[Title('Weather API Documentation')]
class WeatherGuidelinesResource extends Resource
{
    // ...
}
```

As descrições dos recursos não são geradas automaticamente. Você deve sempre fornecer uma descrição significativa usando o atributo `Description`:

```php
use Laravel\Mcp\Server\Attributes\Description;

#[Description('Comprehensive guidelines for using the Weather API.')]
class WeatherGuidelinesResource extends Resource
{
    //
}
```

> [!NOTE]
> A descrição é uma parte crítica dos metadados do recurso, pois ajuda os modelos de IA a entender quando e como usar o recurso de forma eficaz.

<a name="resource-templates"></a>
### Templates de Recursos

Os [templates de recursos](https://modelcontextprotocol.io/specification/2026-07-28/server/resources#resource-templates) permitem que o seu servidor exponha recursos dinâmicos que correspondem a padrões de URI com variáveis. Em vez de definir uma URI estática para cada recurso, você pode criar um único recurso que lida com várias URIs com base em um padrão de template.

<a name="creating-resource-templates"></a>
#### Criando Templates de Recursos

Para criar um template de recurso, implemente a interface `HasUriTemplate` na sua classe de recurso e defina um método `uriTemplate` que retorne uma instância de `UriTemplate`:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Attributes\MimeType;
use Laravel\Mcp\Server\Contracts\HasUriTemplate;
use Laravel\Mcp\Server\Resource;
use Laravel\Mcp\Support\UriTemplate;

#[Description('Access user files by ID')]
#[MimeType('text/plain')]
class UserFileResource extends Resource implements HasUriTemplate
{
    /**
     * Get the URI template for this resource.
     */
    public function uriTemplate(): UriTemplate
    {
        return new UriTemplate('file://users/{userId}/files/{fileId}');
    }

    /**
     * Manipular a requisição do recurso
     */
    public function handle(Request $request): Response
    {
        $userId = $request->get('userId');
        $fileId = $request->get('fileId');

        // Obter e retornar o conteúdo do arquivo

        return Response::text($content);
    }
}
```

Quando um recurso implementa a interface `HasUriTemplate`, ele é registrado como um template de recurso em vez de um recurso estático. Os clientes de IA podem então solicitar recursos usando URIs que correspondem ao padrão do template, e as variáveis da URI serão extraídas automaticamente e disponibilizadas no método `handle` do seu recurso.

<a name="uri-template-syntax"></a>
#### Sintaxe do Template de URI

Os templates de URI usam marcadores de posição entre chaves para definir segmentos variáveis na URI:

```php
new UriTemplate('file://users/{userId}');
new UriTemplate('file://users/{userId}/files/{fileId}');
new UriTemplate('https://api.example.com/{version}/{resource}/{id}');
```

<a name="accessing-template-variables"></a>
#### Acessando Variáveis do Template

Quando uma URI corresponde ao seu template de recurso, as variáveis extraídas são mescladas automaticamente à requisição e podem ser acessadas usando o método `get`:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Contracts\HasUriTemplate;
use Laravel\Mcp\Server\Resource;
use Laravel\Mcp\Support\UriTemplate;

class UserProfileResource extends Resource implements HasUriTemplate
{
    public function uriTemplate(): UriTemplate
    {
        return new UriTemplate('file://users/{userId}/profile');
    }

    public function handle(Request $request): Response
    {
        // Acessar a variável extraída
        $userId = $request->get('userId');

        // Access the full URI if needed
        $uri = $request->uri();

        // Obter o perfil do usuário

        return Response::text("Profile for user {$userId}");
    }
}
```

O objeto `Request` fornece tanto as variáveis extraídas quanto a URI original que foi solicitada, oferecendo contexto completo para processar a requisição do recurso.

<a name="resource-uri-and-mime-type"></a>
### URI e Tipo MIME do Recurso

Cada recurso é identificado por uma URI única e tem um tipo MIME associado que ajuda os clientes de IA a entender o formato do recurso.

Por padrão, a URI do recurso é gerada com base no nome do recurso, de modo que `WeatherGuidelinesResource` terá a URI `file://resources/weather-guidelines-resource`. O tipo MIME padrão é `text/plain`.

Você pode personalizar esses valores usando os atributos `Uri` e `MimeType`:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Server\Attributes\MimeType;
use Laravel\Mcp\Server\Attributes\Uri;
use Laravel\Mcp\Server\Resource;

#[Uri('weather://resources/guidelines')]
#[MimeType('application/pdf')]
class WeatherGuidelinesResource extends Resource
{
}
```

A URI e o tipo MIME ajudam os clientes de IA a determinar como processar e interpretar o conteúdo do recurso de forma adequada.

<a name="resource-request"></a>
### Requisição do Recurso

Ao contrário das ferramentas e dos prompts, os recursos não podem definir esquemas de entrada nem argumentos. No entanto, você ainda pode interagir com o objeto de requisição dentro do método `handle` do seu recurso:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Handle the resource request.
     */
    public function handle(Request $request): Response
    {
        // ...
    }
}
```

<a name="resource-dependency-injection"></a>
### Injeção de Dependência do Recurso

O [service container](/docs/{{version}}/container) do Laravel é usado para resolver todos os recursos. Como resultado, você pode declarar o type-hint de quaisquer dependências de que o seu recurso possa precisar no construtor. As dependências declaradas serão resolvidas e injetadas automaticamente na instância do recurso:

```php
<?php

namespace App\Mcp\Resources;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Criar uma nova instância de recurso
     */
    public function __construct(
        protected WeatherRepository $weather,
    ) {}

    // ...
}
```

Além da injeção por construtor, você também pode declarar o type-hint de dependências no método `handle` do seu recurso. O service container resolverá e injetará as dependências automaticamente quando o método for chamado:

```php
<?php

namespace App\Mcp\Resources;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Handle the resource request.
     */
    public function handle(WeatherRepository $weather): Response
    {
        $guidelines = $weather->guidelines();

        return Response::text($guidelines);
    }
}
```

<a name="resource-annotations"></a>
### Anotações do Recurso

Você pode aprimorar seus recursos com [anotações](https://modelcontextprotocol.io/specification/2026-07-28/schema#annotations) para fornecer metadados adicionais aos clientes de IA. As anotações são adicionadas aos recursos por meio de atributos:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Enums\Role;
use Laravel\Mcp\Server\Annotations\Audience;
use Laravel\Mcp\Server\Annotations\LastModified;
use Laravel\Mcp\Server\Annotations\Priority;
use Laravel\Mcp\Server\Resource;

#[Audience(Role::User)]
#[LastModified('2025-01-12T15:00:58Z')]
#[Priority(0.9)]
class UserDashboardResource extends Resource
{
    //
}
```

As anotações disponíveis incluem:

<div class="overflow-auto">

| Anotação        | Tipo          | Descrição                                                                 |
| ----------------- | ------------- | --------------------------------------------------------------------------- |
| `#[Audience]`     | Role ou array | Especifica o público pretendido (`Role::User`, `Role::Assistant` ou ambos). |
| `#[Priority]`     | float         | Uma pontuação numérica entre 0.0 e 1.0 que indica a importância do recurso.       |
| `#[LastModified]` | string        | Um timestamp ISO 8601 que mostra quando o recurso foi atualizado pela última vez.           |

</div>

<a name="conditional-resource-registration"></a>
### Registro Condicional de Recursos

Você pode registrar recursos condicionalmente em tempo de execução implementando o método `shouldRegister` na sua classe de recurso. Esse método permite determinar se um recurso deve estar disponível com base no estado da aplicação, na configuração ou em parâmetros da requisição:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Determinar se o recurso deve ser registrado
     */
    public function shouldRegister(Request $request): bool
    {
        return $request?->user()?->subscribed() ?? false;
    }
}
```

Quando o método `shouldRegister` de um recurso retorna `false`, ele não aparecerá na lista de recursos disponíveis e não poderá ser acessado por clientes de IA.

<a name="resource-responses"></a>
### Respostas do Recurso

Os recursos devem retornar uma instância de `Laravel\Mcp\Response`. A classe Response fornece vários métodos convenientes para criar diferentes tipos de respostas:

Para conteúdo de texto simples, use o método `text`:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the resource request.
 */
public function handle(Request $request): Response
{
    // ...

    return Response::text($weatherData);
}
```

<a name="resource-link-responses"></a>
#### Respostas com Link de Recurso

Para retornar um link de recurso, use o método `resourceLink`, fornecendo a URI e o nome. Ao contrário de um recurso incorporado, um link de recurso retorna um ponteiro de URI que o cliente de IA busca independentemente:

```php
return Response::resourceLink(
    uri: 'file:///data/report.json',
    name: 'monthly-report',
    mimeType: 'application/json',
);
```

Você também pode passar uma classe ou instância de recurso registrada, que herdará automaticamente a URI, o nome, o título, a descrição e o tipo MIME do recurso:

```php
return Response::resourceLink(new WeatherForecastResource);
```

<a name="resource-blob-responses"></a>
#### Respostas Blob

Para retornar conteúdo blob, use o método `blob`, fornecendo o conteúdo blob:

```php
return Response::blob(file_get_contents(storage_path('weather/radar.png')));
```

Ao retornar conteúdo blob, o tipo MIME será determinado pelo tipo MIME configurado do seu recurso:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Server\Attributes\MimeType;
use Laravel\Mcp\Server\Resource;

#[MimeType('image/png')]
class WeatherGuidelinesResource extends Resource
{
    //
}
```

<a name="resource-error-responses"></a>
#### Respostas de Erro

Para indicar que ocorreu um erro durante a obtenção do recurso, use o método `error()`:

```php
return Response::error('Unable to fetch weather data for the specified location.');
```

<a name="apps"></a>
## Apps

O Laravel MCP suporta [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview), uma extensão do Model Context Protocol que permite às ferramentas renderizar aplicações HTML interativas dentro de iframes em sandbox em hosts compatíveis. Isso permite criar painéis, formulários, visualizações e outras experiências ricas que vão além de respostas em texto simples.

Um app MCP consiste em duas partes que trabalham juntas:

- Um **recurso de app** que retorna o HTML autossuficiente da sua aplicação.
- Uma **ferramenta** vinculada ao recurso de app usando o atributo `#[RendersApp]`. Quando a ferramenta é chamada, o host busca e renderiza o recurso vinculado.

<a name="creating-app-resources"></a>
### Criando Recursos de App

Você pode criar um recurso de app usando o comando Artisan `make:mcp-app-resource`:

```shell
php artisan make:mcp-app-resource WeatherDashboardApp
```

Este comando cria dois arquivos: uma classe PHP em `app/Mcp/Resources` e uma view Blade em `resources/views/mcp`. O nome da view é inferido automaticamente a partir do nome da classe. Por exemplo, `WeatherDashboardApp` corresponde a `mcp.weather-dashboard-app`:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\AppMeta;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\AppResource;

#[Description('An interactive weather dashboard.')]
#[AppMeta]
class WeatherDashboardApp extends AppResource
{
    /**
     * Handle the app resource request.
     */
    public function handle(Request $request): Response
    {
        return Response::view('mcp.weather-dashboard-app', [
            'title' => $this->title(),
        ]);
    }
}
```

`AppResource` estende a classe base `Resource` e configura automaticamente o esquema de URI `ui://` e o tipo MIME `text/html;profile=mcp-app` exigidos pela especificação de MCP Apps. Como qualquer outro recurso, você deve registrá-lo no array `$resources` do seu servidor.

A view Blade gerada usa o componente `<x-mcp::app>`, que renderiza um documento HTML completo com o SDK MCP do lado do cliente incluído e pronto para uso:

```blade
<x-mcp::app :title="$title">
    <x-slot:head>
        <script type="module">
        createMcpApp(async (app) => {
            document.getElementById('run-btn').addEventListener('click', async () => {
                const result = await app.callServerTool('get-weather-data', {});
                document.getElementById('output').textContent = result.content[0]?.text ?? '';
            });
        });
        </script>
    </x-slot:head>

    <div id="app">
        <button id="run-btn">Refresh</button>
        <p id="output"></p>
    </div>
</x-mcp::app>
```

O global `createMcpApp` é fornecido pelo SDK incluído e lida com a conexão do iframe ao servidor, a aplicação do tema do host e a exposição de funções auxiliares como `callServerTool`, `sendMessage`, `openLink` e callbacks de eventos. Para a API completa do lado do cliente, consulte a [especificação de MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview).

<a name="rendering-apps-from-tools"></a>
### Renderizando Apps a partir de Ferramentas

Para exibir um recurso de app, vincule uma ferramenta a ele usando o atributo `#[RendersApp]`. Quando a ferramenta é chamada, o Laravel MCP inclui a URI do recurso nos metadados da ferramenta para que o host possa renderizar o app em um iframe em sandbox:

```php
<?php

namespace App\Mcp\Tools;

use App\Mcp\Resources\WeatherDashboardApp;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\RendersApp;
use Laravel\Mcp\Server\Tool;

#[RendersApp(resource: WeatherDashboardApp::class)]
class ShowWeatherDashboard extends Tool
{
    /**
     * Manipular a requisição da ferramenta
     */
    public function handle(Request $request): Response
    {
        return Response::text('Weather dashboard loaded.');
    }
}
```

O Laravel MCP anuncia automaticamente a extensão `io.modelcontextprotocol/ui` dentro da capacidade `extensions` do servidor sempre que qualquer `AppResource` é registrado, portanto nenhuma configuração adicional do servidor é necessária.

<a name="app-tool-visibility"></a>
### Visibilidade das Ferramentas do App

Cada ferramenta `#[RendersApp]` pode limitar quem pode invocá-la por meio do argumento `visibility`. Isso é útil para expor ferramentas privadas, exclusivas do app, que a UI chama para carregar ou atualizar dados sem tornar essas ferramentas visíveis para o modelo:

```php
use Laravel\Mcp\Server\Attributes\RendersApp;
use Laravel\Mcp\Server\Ui\Enums\Visibility;

#[RendersApp(resource: WeatherDashboardApp::class, visibility: [Visibility::App])]
class GetWeatherData extends Tool
{
    // ...
}
```

O enum `Visibility` tem dois casos, `Model` e `App`, e o padrão é ambos. Use `[Visibility::App]` para ações de backend que a UI chama diretamente, ou `[Visibility::Model]` para tornar uma ferramenta indisponível para a UI.

<a name="app-configuration"></a>
### Configuração do App

O atributo `#[AppMeta]` no seu recurso de app configura a Content Security Policy do iframe, as permissões do navegador e quaisquer scripts de biblioteca que devem ser incluídos no `<head>` da view:

```php
use Laravel\Mcp\Server\Attributes\AppMeta;
use Laravel\Mcp\Server\Ui\Enums\Library;
use Laravel\Mcp\Server\Ui\Enums\Permission;

#[AppMeta(
    connectDomains: ['https://api.weather.com'],
    permissions: [Permission::Geolocation],
    libraries: [Library::Tailwind, Library::Alpine],
)]
class WeatherDashboardApp extends AppResource
{
    // ...
}
```

O enum `Library` inclui scripts CDN pré-configurados para bibliotecas frontend comuns, como `Library::Tailwind` e `Library::Alpine`, e suas origens CDN são mescladas automaticamente ao CSP. O enum `Permission` abrange permissões do navegador como `Camera`, `Microphone`, `Geolocation` e `ClipboardWrite`.

Para configuração calculada ou dinâmica, sobrescreva o método `appMeta` no seu recurso usando os construtores fluentes `AppMeta`, `Csp` e `Permissions` do namespace `Laravel\Mcp\Server\Ui`.

<a name="building-apps-with-boost"></a>
### Criando Apps com o Boost

O Laravel MCP inclui uma referência de skill dedicada do [Boost](/docs/{{version}}/boost) para criar MCP Apps. Se você tiver o [Laravel Boost](/docs/{{version}}/boost) instalado, o seu agente de codificação com IA pode invocar a skill `mcp-development` e pedir para ele criar a estrutura de um recurso de app, uma view Blade e uma ferramenta vinculada para você.

Para a referência completa do protocolo, incluindo a API completa do lado do cliente e os detalhes do esquema, consulte a [documentação oficial de MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview).

<a name="skills"></a>
## Skills

O Laravel MCP suporta servir [Agent Skills](https://agentskills.io/specification) por meio da [extensão MCP Skills](https://skills.extensions.modelcontextprotocol.io/specification/beta/skills) (`io.modelcontextprotocol/skills`). Os clientes descobrem skills via `skills/list` e `skills/get` e leem seus arquivos por meio de `resources/read`.

Cada skill fica em um diretório que contém um arquivo `SKILL.md` com frontmatter YAML (`name` correspondente ao nome do diretório e `description`), além de quaisquer arquivos de suporte:

```markdown
---
name: release-checklist
description: Prepare a release using the bundled checklist.
---

# Release Checklist

Read [the checklist](references/checklist.md) before preparing a release.
```

Você pode registrar diretórios de skill diretamente no seu servidor usando a propriedade `$skills`. Os caminhos relativos são resolvidos a partir de `resource_path()`, e definir `$skills` anuncia automaticamente a extensão de skills e a capacidade `resources`:

```php
use App\Mcp\Skills\ReleaseChecklist;
use Laravel\Mcp\Server;

class ProjectServer extends Server
{
    protected array $skills = [
        'skills/house-style',
        ReleaseChecklist::class,
    ];
}
```

Quando uma skill precisa de registro condicional ou de uma URI personalizada, crie a estrutura de uma classe `Skill` e de um arquivo `SKILL.md` usando o comando Artisan `make:mcp-skill`:

```shell
php artisan make:mcp-skill ReleaseChecklist
```

Você pode definir um método `shouldRegister` (resolvido por meio do container) para ocultar a skill de todos os endpoints de skill e de recursos quando ele retornar `false`, e usar o atributo `#[Uri]` para personalizar sua URI (padrão: `skill://{name}/SKILL.md`):

```php
<?php

namespace App\Mcp\Skills;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Attributes\Uri;
use Laravel\Mcp\Server\Skill;

#[Uri('skill://engineering/release-checklist/SKILL.md')]
class ReleaseChecklist extends Skill
{
    public function path(): string
    {
        return 'skills/release-checklist';
    }

    public function shouldRegister(Request $request): bool
    {
        return $request->user()?->can('prepare-releases') ?? false;
    }
}
```

Somente `SKILL.md` aparece em `resources/list`, enquanto todos os arquivos de suporte no diretório são legíveis por meio de `resources/read`. Dotfiles e links simbólicos são ignorados, e cada skill é limitada a 512 arquivos e 16 MiB.

Se suas skills não estiverem armazenadas em disco, como skills armazenadas no seu banco de dados, você pode defini-las a partir de seu conteúdo usando o método `Skill::make`. O frontmatter do `SKILL.md` é gerado a partir do nome e da descrição informados, e as chaves do array `files` são os caminhos dos arquivos de suporte dentro da skill. Como a propriedade `$skills` é lida depois que o método `boot` do seu servidor é executado, você pode construir a lista para cada requisição:

```php
use App\Models\SkillRecord;
use Laravel\Mcp\Server;
use Laravel\Mcp\Server\Skill;

class ProjectServer extends Server
{
    /**
     * Bootstrap the server.
     */
    protected function boot(): void
    {
        $this->skills = SkillRecord::all()
            ->map(fn (SkillRecord $record) => Skill::make(
                name: $record->name,
                description: $record->description,
                instructions: $record->instructions,
                files: [
                    'references/checklist.md' => $record->checklist,
                ],
            ))
            ->all();
    }
}
```

Skills definidas usando `Skill::make` são servidas em `skill://{name}/SKILL.md` e seguem as mesmas regras de nomenclatura e limites dos diretórios de skill.

<a name="metadata"></a>
## Metadados

O Laravel MCP também suporta o campo `_meta` conforme definido na [especificação MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic#_meta), que é exigido por determinados clientes ou integrações MCP. Os metadados podem ser aplicados a todas as primitivas MCP, incluindo ferramentas, recursos e prompts, bem como às suas respostas.

Você pode anexar metadados a conteúdos individuais de resposta usando o método `withMeta`:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    return Response::text('The weather is sunny.')
        ->withMeta(['source' => 'weather-api', 'cached' => true]);
}
```

Para metadados no nível do resultado que se aplicam a todo o envelope da resposta, encapsule suas respostas com `Response::make` e chame `withMeta` na instância da fábrica de respostas retornada:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\ResponseFactory;

/**
 * Manipular a requisição da ferramenta
 */
public function handle(Request $request): ResponseFactory
{
    return Response::make(
        Response::text('The weather is sunny.')
    )->withMeta(['request_id' => '12345']);
}
```

Para anexar metadados a uma própria ferramenta, recurso ou prompt, defina uma propriedade `$meta` na classe:

```php
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Tool;

#[Description('Fetches the current weather forecast.')]
class CurrentWeatherTool extends Tool
{
    protected ?array $meta = [
        'version' => '2.0',
        'author' => 'Weather Team',
    ];

    // ...
}
```

<a name="icons"></a>
## Ícones

Os clientes MCP podem exibir ícones para o seu servidor e suas primitivas. Você pode declarar ícones em um servidor, ferramenta, recurso ou prompt usando o atributo `Icon`:

```php
use Laravel\Mcp\Enums\IconTheme;
use Laravel\Mcp\Server\Attributes\Icon;

#[Icon('mcp/server.png', mimeType: 'image/png', sizes: ['48x48'])]
#[Icon('mcp/server-dark.svg', theme: IconTheme::Dark)]
class WeatherServer extends Server
{
    // ...
}
```

O atributo `Icon` pode ser repetido, portanto você pode declarar vários ícones para fornecer tamanhos diferentes ou variantes de tema claro e escuro.

Alternativamente, você pode definir ícones programaticamente sobrescrevendo o método `icons`, o que é útil quando um ícone depende de condições em tempo de execução:

```php
use Laravel\Mcp\Schema\Icon;

class CurrentWeatherTool extends Tool
{
    /**
     * Get the tool's icons.
     *
     * @return array<int, Icon>
     */
    public function icons(): array
    {
        return [
            Icon::from('mcp/tool.png', mimeType: 'image/png'),
        ];
    }
}
```

Os ícones definidos por meio do atributo e do método `icons` são combinados automaticamente. Os caminhos dos ícones são resolvidos da seguinte forma:

<div class="content-list" markdown="1">

- Caminhos com um esquema de URI, como `https:` ou `data:`, são usados como estão.
- Caminhos relativos são resolvidos para uma URL usando a função auxiliar `asset` do Laravel.

</div>

<a name="client-capabilities"></a>
## Capacidades do Cliente

Os clientes MCP anunciam suas capacidades durante a inicialização e as incluem nas requisições. Dentro de qualquer manipulador de ferramenta, prompt ou recurso, você pode verificar se o cliente conectado declarou uma capacidade por meio do método `clientSupports` na instância de `Laravel\Mcp\Request`, usando a notação "dot" para capacidades aninhadas:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    if ($request->clientSupports('sampling.tools')) {
        // ...
    }

    return Response::text('Done.');
}
```

Objetos de capacidade declarados como arrays (incluindo objetos vazios como `['sampling' => ['tools' => []]]`) são avaliados como `true`. Flags booleanas de capacidade são retornadas como declaradas, então `['roots' => ['listChanged' => true]]` retorna `true` para `roots.listChanged`, enquanto `['sampling' => ['enabled' => false]]` retorna `false` para `sampling.enabled`.

Como identificadores de extensão como `io.modelcontextprotocol/ui` contêm pontos, você deve usar o método `clientSupportsExtension` para determinar se o cliente declarou uma extensão. Esse método aceita um caso de `Laravel\Mcp\Enums\Extension` ou uma string de identificador de extensão:

```php
use Laravel\Mcp\Enums\Extension;

if ($request->clientSupportsExtension(Extension::Ui)) {
    // ...
}

if ($request->clientSupportsExtension('io.modelcontextprotocol/tasks')) {
    // ...
}
```

<a name="authentication"></a>
## Autenticação

Assim como nas rotas, você pode autenticar servidores MCP web com middleware. Adicionar autenticação ao seu servidor MCP exigirá que um usuário se autentique antes de usar qualquer capacidade do servidor.

Esta seção abrange clientes de IA externos acessando **os servidores MCP da sua aplicação**. Para conectar sua aplicação ao servidor MCP de outro serviço usando as credenciais de um usuário, consulte [autenticação do cliente](#client-authentication) em vez disso.

Há duas maneiras de autenticar o acesso ao seu servidor MCP: autenticação simples baseada em token via [Laravel Sanctum](/docs/{{version}}/sanctum) ou qualquer token passado pelo cabeçalho HTTP `Authorization`. Ou você pode se autenticar via OAuth usando o [Laravel Passport](/docs/{{version}}/passport).

<a name="oauth"></a>
### OAuth 2.1

A maneira mais robusta de proteger seus servidores MCP baseados na web é com OAuth usando o [Laravel Passport](/docs/{{version}}/passport).

Ao autenticar seu servidor MCP via OAuth, invoque o método `Mcp::oauthRoutes` no arquivo `routes/ai.php` para registrar as rotas necessárias de descoberta OAuth2 e de registro de clientes. Em seguida, aplique o middleware `auth:api` do Passport à sua rota `Mcp::web` no arquivo `routes/ai.php`:

```php
use App\Mcp\Servers\WeatherExample;
use Laravel\Mcp\Facades\Mcp;

Mcp::oauthRoutes();

Mcp::web('/mcp/weather', WeatherExample::class)
    ->middleware('auth:api');
```

<a name="new-passport-installation"></a>
#### Nova Instalação do Passport

Se a sua aplicação ainda não estiver usando o Laravel Passport, siga o [guia de instalação e implantação do Passport](/docs/{{version}}/passport#installation) para adicionar o Passport à sua aplicação. Você deve ter um model `OAuthenticatable`, um novo guard de autenticação e as chaves do Passport antes de continuar.

Em seguida, você deve publicar a view de autorização do Passport fornecida pelo Laravel MCP:

```shell
php artisan vendor:publish --tag=mcp-views
```

Depois, instrua o Passport a usar essa view por meio do método `Passport::authorizationView`. Normalmente, esse método deve ser invocado no método `boot` do `AppServiceProvider` da sua aplicação:

```php
use Laravel\Passport\Passport;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Passport::authorizationView(function ($parameters) {
        return view('mcp.authorize', $parameters);
    });
}
```

Esta view será exibida ao usuário final durante a autenticação para rejeitar ou aprovar a tentativa de autenticação do agente de IA.

![Exemplo de tela de autorização](data:image/png;base64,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)

> [!NOTE]
> Neste cenário, estamos simplesmente usando o OAuth como uma camada de tradução para o model autenticável subjacente. Estamos ignorando muitos aspectos do OAuth, como os escopos.

#### Usando uma Instalação Existente do Passport

Se a sua aplicação já estiver usando o Laravel Passport, o Laravel MCP deve funcionar perfeitamente dentro da sua instalação existente do Passport, mas escopos personalizados ainda não são suportados, pois o OAuth é usado principalmente como uma camada de tradução para o model autenticável subjacente.

O Laravel MCP, por meio do método `Mcp::oauthRoutes` discutido acima, adiciona, anuncia e usa um único escopo `mcp:use`.

#### Passport vs. Sanctum

O OAuth2.1 é o mecanismo de autenticação documentado na especificação do Model Context Protocol e é o mais amplamente suportado entre os clientes MCP. Por esse motivo, recomendamos usar o Passport quando possível.

Se a sua aplicação já estiver usando o [Sanctum](/docs/{{version}}/sanctum), adicionar o Passport pode ser trabalhoso. Nesse caso, recomendamos usar o Sanctum sem o Passport até você ter uma necessidade clara e real de usar um cliente MCP que suporte apenas OAuth.

<a name="rate-limiting-oauth-routes"></a>
#### Limitação de Taxa das Rotas OAuth

Como esperado pela especificação MCP e pela RFC 7591, a rota de registro dinâmico de clientes registrada por `Mcp::oauthRoutes` é publicamente acessível, permitindo que qualquer cliente MCP se registre sem autenticação. Como cada registro cria um novo cliente OAuth no seu banco de dados, você deve proteger essas rotas usando limitação de taxa adequada ao tráfego da sua aplicação. Você pode fazer isso registrando as rotas dentro de um grupo de rotas que aplica o middleware `throttle` do Laravel:

```php
use Illuminate\Support\Facades\Route;
use Laravel\Mcp\Facades\Mcp;

Route::middleware('throttle:10,1')->group(function () {
    Mcp::oauthRoutes();
});
```

Se os seus clientes MCP não precisarem se registrar dinamicamente, você pode desativar completamente a rota de registro de clientes passando `false` para o argumento `registration`:

```php
Mcp::oauthRoutes(registration: false);
```

<a name="sanctum"></a>
### Sanctum

Se você quiser proteger seu servidor MCP usando o [Sanctum](/docs/{{version}}/sanctum), basta adicionar o middleware de autenticação do Sanctum ao seu servidor no arquivo `routes/ai.php`. Em seguida, certifique-se de que seus clientes MCP forneçam um cabeçalho `Authorization: Bearer <token>` para garantir uma autenticação bem-sucedida:

```php
use App\Mcp\Servers\WeatherExample;
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp/demo', WeatherExample::class)
    ->middleware('auth:sanctum');
```

<a name="custom-mcp-authentication"></a>
#### Autenticação MCP Personalizada

Se a sua aplicação emite seus próprios tokens de API personalizados, você pode autenticar seu servidor MCP atribuindo qualquer middleware que desejar às suas rotas `Mcp::web`. O seu middleware personalizado pode inspecionar o cabeçalho `Authorization` manualmente para autenticar a requisição MCP recebida.

<a name="authorization"></a>
## Autorização

Você pode acessar o usuário atualmente autenticado por meio do método `$request->user()`, permitindo realizar [verificações de autorização](/docs/{{version}}/authorization) dentro das suas ferramentas e recursos MCP:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    if (! $request->user()->can('read-weather')) {
        return Response::error('Permission denied.');
    }

    // ...
}
```

Para orientações sobre como proteger clientes e servidores MCP, consulte as [Melhores Práticas de Segurança](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) do MCP.

<a name="client"></a>
## Cliente MCP

Além de criar servidores, o Laravel MCP inclui um cliente para se conectar a outros servidores MCP, sejam first-party ou de terceiros. O cliente permite que sua aplicação descubra e chame as ferramentas expostas por um servidor MCP, o que é especialmente útil para dar aos seus [agentes de IA](/docs/{{version}}/ai-sdk#mcp-tools) acesso a capacidades fornecidas por servidores MCP externos.

Por exemplo, uma aplicação de chat pode se conectar ao servidor MCP do GitHub usando o token do GitHub de cada usuário, permitindo que o seu agente responda a perguntas sobre os repositórios desse usuário. Nesse cenário, sua aplicação é o cliente MCP; você não precisa criar um servidor MCP nem registrar rotas `Mcp::web`.

<a name="client-connecting"></a>
### Conectando-se a Servidores

Você pode se conectar a um servidor MCP acessível via HTTP usando o método `Client::web`, passando a URL do servidor:

```php
use Laravel\Mcp\Client;

$client = Client::web('https://api.githubcopilot.com/mcp/');
```

Para se conectar a um servidor MCP local que roda como um comando, use o método `Client::local`, fornecendo o comando e quaisquer argumentos necessários para iniciar o servidor:

```php
use Laravel\Mcp\Client;

$client = Client::local('php', ['artisan', 'mcp:start']);
```

O cliente se conecta de forma preguiçosa (lazy), estabelecendo a conexão automaticamente na primeira vez que você listar ou chamar ferramentas. Se precisar gerenciar a conexão manualmente, você pode usar os métodos `connect`, `connected` e `disconnect`:

```php
$client->connect();

if ($client->connected()) {
    $capabilities = $client->capabilities();
    $server = $client->serverInfo();
}

$client->disconnect();
```

Você pode personalizar o timeout da requisição usando o método `withTimeout`:

```php
$client = Client::web('https://api.githubcopilot.com/mcp/')->withTimeout(30);
```

<a name="named-clients"></a>
### Clientes Nomeados

Em vez de construir um cliente a cada vez que você precisa dele, você pode opcionalmente registrar clientes nomeados reutilizáveis. O método `registerClient` nomeia uma conexão de saída; ele não expõe um servidor MCP nem autoriza um usuário. O registro normalmente é feito no método `boot` de um service provider usando a facade `Mcp`:

```php
use Laravel\Mcp\Client;
use Laravel\Mcp\Facades\Mcp;

Mcp::registerClient('github', fn () => Client::web('https://api.githubcopilot.com/mcp/'));
```

Depois de registrado, você pode resolver o cliente em qualquer lugar da sua aplicação pelo nome:

```php
use Laravel\Mcp\Facades\Mcp;

$client = Mcp::client('github');
```

Os clientes nomeados são resolvidos uma vez por requisição e se desconectam automaticamente ao final do ciclo de vida da requisição.

<a name="client-authentication"></a>
### Autenticação do Cliente

<a name="client-bearer-tokens"></a>
#### Tokens Bearer

Para se conectar a um servidor MCP web protegido por um token bearer, use o método `withToken`. Você pode passar uma string de token ou uma closure que resolve o token de forma preguiçosa:

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Mcp\Client;

$client = Client::web('https://api.githubcopilot.com/mcp/')->withToken(
    config('services.github_mcp.token'),
);

$client = Client::web('https://api.githubcopilot.com/mcp/')->withToken(
    fn () => Auth::user()->github_mcp_token,
);
```

Se você já obteve um token adequado por meio do [Socialite](/docs/{{version}}/socialite) ou de outro fluxo de vinculação de contas, passe esse token para `withToken`; você não precisa registrar rotas OAuth do MCP.

<a name="client-oauth"></a>
#### Vinculando Contas de Usuário com OAuth

Imagine uma aplicação de chat em que os usuários conectam um serviço de gerenciamento de projetos e depois fazem perguntas a um agente como "Quais das minhas tarefas estão atrasadas?". O serviço externo de gerenciamento de projetos expõe um servidor MCP protegido por OAuth. Sua aplicação deve redirecionar cada usuário para a tela de consentimento do serviço, trocar a aprovação dele por um token e armazenar esse token para chamadas futuras de ferramentas.

O Laravel MCP lida com esse fluxo de vinculação de contas usando `withOAuth` e `Mcp::oAuthRoutesFor`. Primeiro, registre um cliente nomeado em um service provider. As credenciais do cliente OAuth identificam sua aplicação perante o serviço, enquanto `withToken` fornece o token de acesso salvo do usuário conectado ao chamar ferramentas:

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Mcp\Client;
use Laravel\Mcp\Facades\Mcp;

Mcp::registerClient('projects', fn () => Client::web('https://projects.example.com/mcp')
    ->withOAuth(
        clientId: config('services.projects.client_id'),
        clientSecret: config('services.projects.client_secret'),
    )
    ->withToken(fn () => Auth::user()->projects_token));
```

> [!NOTE]
> Os argumentos `clientId` e `clientSecret` podem ser omitidos. O Laravel usará um [Documento de Metadados do Client ID](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration#client-id-metadata-documents) quando o servidor de autorização os suportar, recorrendo ao [registro dinâmico de clientes](https://datatracker.ietf.org/doc/html/rfc7591) para servidores legados.

O servidor de autorização deve anunciar suporte ao método de desafio de código PKCE `S256` em seus metadados de servidor de autorização. O Laravel rejeitará a tentativa de autorização se o suporte ao PKCE não for anunciado.

Em seguida, registre as rotas de vinculação de contas no arquivo `routes/ai.php`. O callback recebe o nome do cliente e o `TokenSet` resultante, permitindo que você salve o token para o usuário conectado:

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Mcp\Client\OAuth\TokenSet;
use Laravel\Mcp\Facades\Mcp;

Mcp::oAuthRoutesFor('projects', function (string $client, TokenSet $token) {
    Auth::user()->update([
        'projects_token' => $token->accessToken,
    ]);

    return redirect('/chat');
}, middleware: ['web', 'auth']);
```

O método `oAuthRoutesFor` registra três rotas nomeadas: uma rota de conexão (`mcp.oauth.{client}.connect`) que redireciona o usuário para o servidor de autorização, uma rota de callback (`mcp.oauth.{client}.callback`) que troca o código de autorização e invoca o seu manipulador, e uma rota pública de Documento de Metadados do Client ID (`mcp.oauth.{client}.client-metadata`).

As rotas de conexão e de callback usam o grupo de middleware `web` por padrão; o exemplo de vinculação de contas acima adiciona `auth` para exigir um usuário conectado. A rota de metadados não usa esse middleware porque o servidor de autorização precisa poder obtê-la.

O seu botão "Connect Project Service" deve enviar o usuário para a rota de conexão:

```php
return redirect()->route('mcp.oauth.projects.connect');
```

O Laravel redireciona o usuário para o serviço para aprovar o acesso, troca o código de autorização no retorno dele e invoca o seu callback. Em requisições subsequentes de chat, o cliente nomeado usa o token salvo. Por exemplo, um [agente do AI SDK](/docs/{{version}}/ai-sdk#mcp-tools) pode expor as ferramentas do serviço:

```php
public function tools(): iterable
{
    return [
        ...Mcp::client('projects')->tools(),
    ];
}
```

Armazene tokens usando [conversões criptografadas](/docs/{{version}}/eloquent-mutators#encrypted-casting) e oculte-os da serialização do model. Se o serviço emitir tokens com expiração, persista também o token de atualização (refresh token) e as informações de expiração do `TokenSet` e cuide da renovação antes de fazer chamadas de ferramentas. Para agentes enfileirados, resolva as credenciais a partir de um usuário fornecido explicitamente em vez de `Auth::user()`.

> [!NOTE]
> `Mcp::oAuthRoutesFor` conecta seus usuários a um serviço externo. Em contraste, `Mcp::oauthRoutes` permite que clientes externos de IA se autentiquem nos seus próprios servidores MCP usando o Passport. Você não precisa do Passport nem de `Mcp::oauthRoutes` para o fluxo de vinculação de contas acima.

<a name="client-metadata"></a>
#### Metadados do Cliente

O documento de metadados descreve sua aplicação como um cliente OAuth público e usa o `APP_URL` da sua aplicação para gerar o client ID e a URL de callback. Portanto, você deve garantir que a variável de ambiente `APP_URL` esteja definida corretamente em produção. Você pode personalizar a rota de metadados e fornecer metadados adicionais usando os argumentos `clientMetadataUri` e `clientMetadata`:

```php
use Laravel\Mcp\Client\OAuth\TokenSet;
use Laravel\Mcp\Facades\Mcp;

Mcp::oAuthRoutesFor(
    'projects',
    function (string $client, TokenSet $token) {
        // Store the token...

        return redirect('/dashboard');
    },
    clientMetadataUri: 'oauth/projects/client.json',
    clientMetadata: [
        'client_name' => 'Acme Dashboard',
        'logo_uri' => 'https://acme.com/logo.png',
    ],
);
```

<a name="client-tools"></a>
### Ferramentas

Você pode obter as ferramentas expostas por um servidor MCP usando o método `tools`, que retorna uma coleção de ferramentas indexada por nome:

```php
use Laravel\Mcp\Facades\Mcp;

$tools = Mcp::client('github')->tools();

foreach ($tools as $tool) {
    $tool->name;
    $tool->title;
    $tool->description;
    $tool->inputSchema;
}
```

O cliente pagina automaticamente todas as ferramentas disponíveis. Você pode limitar o número de ferramentas retornadas usando o argumento `limit`:

```php
$tools = Mcp::client('github')->tools(limit: 10);
```

Para invocar uma ferramenta, use o método `callTool`, passando o nome da ferramenta e um array de argumentos. A instância de `ToolResult` retornada expõe a resposta da ferramenta:

```php
use Laravel\Mcp\Facades\Mcp;

$result = Mcp::client('github')->callTool('list_issues', [
    'owner' => 'laravel',
    'repo' => 'framework',
]);

$result->text(); // O conteúdo de texto da resposta
(string) $result; // Equivalente a chamar text()
$result->isError; // Whether the tool reported an error...
$result->structuredContent;  // Structured content, if any...
```

Alternativamente, você pode chamar uma ferramenta diretamente a partir de uma instância de ferramenta listada:

```php
$tools = Mcp::client('github')->tools();

$result = $tools['list_issues']->call([
    'owner' => 'laravel',
    'repo' => 'framework',
]);
```

Se você estiver criando agentes com o [Laravel AI SDK](/docs/{{version}}/ai-sdk), também pode fornecer ferramentas de um cliente MCP diretamente a um agente, permitindo que o modelo as chame ao responder a um prompt. Consulte a seção [Ferramentas MCP](/docs/{{version}}/ai-sdk#mcp-tools) da documentação do AI SDK para obter mais informações.

<a name="client-prompts"></a>
### Prompts

Você pode obter os prompts expostos por um servidor MCP usando o método `prompts`, que retorna uma coleção de prompts indexada por nome:

```php
use Laravel\Mcp\Facades\Mcp;

$prompts = Mcp::client('github')->prompts();

foreach ($prompts as $prompt) {
    $prompt->name;
    $prompt->title;
    $prompt->description;
    $prompt->arguments;
}
```

O cliente pagina automaticamente por todos os prompts disponíveis. Você pode limitar o número de prompts retornados usando o argumento `limit`:

```php
$prompts = Mcp::client('github')->prompts(limit: 10);
```

Para obter um prompt, use o método `getPrompt`, passando o nome do prompt e um array de argumentos. A instância de `PromptResult` retornada expõe as mensagens geradas:

```php
use Laravel\Mcp\Facades\Mcp;

$result = Mcp::client('github')->getPrompt('issue_to_fix_workflow', [
    'owner' => 'laravel',
    'repo' => 'framework',
    'title' => 'Fix typo in README',
    'description' => 'The installation section has a typo.',
]);

$result->text(); // O conteúdo de texto das mensagens
(string) $result; // Equivalente a chamar text()
$result->messages; // As mensagens brutas retornadas pelo prompt
$result->description; // The prompt description, if any...
```

<a name="client-resources"></a>
### Recursos

Você pode obter os recursos expostos por um servidor MCP usando o método `resources`, que retorna uma coleção de recursos indexada por URI:

```php
use Laravel\Mcp\Facades\Mcp;

$resources = Mcp::client('github')->resources();

foreach ($resources as $resource) {
    $resource->uri;
    $resource->name;
    $resource->title;
    $resource->description;
    $resource->mimeType;
    $resource->size;
}
```

O cliente pagina automaticamente por todos os recursos disponíveis. Você pode limitar o número de recursos retornados usando o argumento `limit`:

```php
$resources = Mcp::client('github')->resources(limit: 10);
```

Para ler um recurso, use o método `readResource`, passando a URI do recurso. A instância de `ResourceReadResult` retornada expõe o conteúdo do recurso:

```php
use Laravel\Mcp\Facades\Mcp;

$result = Mcp::client('github')->readResource('repo://laravel/framework/contents/README.md');

$result->content(); // O conteúdo do recurso, decodificando blobs base64 conforme necessário
(string) $result; // Equivalente a chamar content()
$result->mimeType(); // The MIME type of the resource, if any...
$result->contents; // The raw contents returned by the resource...
```

<a name="testing-servers"></a>
## Testando Servidores

Você pode testar seus servidores MCP usando o MCP Inspector integrado ou escrevendo testes unitários.

<a name="mcp-inspector"></a>
### MCP Inspector

O [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) é uma ferramenta interativa para testar e depurar seus servidores MCP. Use-o para se conectar ao seu servidor, verificar a autenticação e experimentar ferramentas, recursos e prompts.

Você pode executar o inspector para qualquer servidor registrado:

```shell
# Web server...
php artisan mcp:inspector mcp/weather

# Local server named "weather"...
php artisan mcp:inspector weather
```

Este comando inicia o MCP Inspector e fornece as configurações do cliente que você pode copiar para o seu cliente MCP para garantir que tudo esteja configurado corretamente. Se o seu servidor web estiver protegido por um middleware de autenticação, certifique-se de incluir os cabeçalhos necessários, como um token bearer `Authorization`, ao se conectar.

<a name="unit-tests"></a>
### Testes Unitários

Você pode escrever testes unitários para seus servidores, ferramentas, recursos e prompts MCP.

Para começar, crie um novo caso de teste e invoque a primitiva desejada no servidor que a registra. Por exemplo, para testar uma ferramenta no `WeatherServer`:

```php tab=Pest
test('tool', function () {
    $response = WeatherServer::tool(CurrentWeatherTool::class, [
        'location' => 'New York City',
        'units' => 'fahrenheit',
    ]);

    $response
        ->assertOk()
        ->assertSee('The current weather in New York City is 72°F and sunny.');
});
```

```php tab=PHPUnit
/**
 * Testar uma ferramenta
 */
public function test_tool(): void
{
    $response = WeatherServer::tool(CurrentWeatherTool::class, [
        'location' => 'New York City',
        'units' => 'fahrenheit',
    ]);

    $response
        ->assertOk()
        ->assertSee('The current weather in New York City is 72°F and sunny.');
}
```

Da mesma forma, você pode testar prompts e recursos:

```php
$response = WeatherServer::prompt(...);
$response = WeatherServer::resource(...);
```

Você também pode atuar como um usuário autenticado encadeando o método `actingAs` antes de invocar a primitiva:

```php
$response = WeatherServer::actingAs($user)->tool(...);
```

Para simular um cliente que anuncia [capacidades específicas do cliente](#client-capabilities), encadeie o método `withClientCapabilities` antes de invocar uma ferramenta, prompt, recurso ou completion. Por padrão, o cliente de teste não declara nenhuma capacidade:

```php
$response = WeatherServer::withClientCapabilities([
    'sampling' => ['tools' => []],
])->tool(CurrentWeatherTool::class);
```

Depois de receber a resposta, você pode usar vários métodos de asserção para verificar o conteúdo e o status da resposta.

Você pode afirmar que uma resposta foi bem-sucedida usando o método `assertOk`. Isso verifica que a resposta não tem erros:

```php
$response->assertOk();
```

Você pode afirmar que uma resposta contém um texto específico usando o método `assertSee`:

```php
$response->assertSee('The current weather in New York City is 72°F and sunny.');
```

Para ferramentas que retornam [conteúdo estruturado](#structured-responses), você pode afirmar contagens, valores em caminhos específicos e a estrutura da resposta:

```php
$response
    ->assertStructuredContentCount(2, 'data')
    ->assertStructuredContentPath('data.0.location', 'New York City')
    ->assertStructuredContentPaths([
        'data.0.temperature' => 72,
        'data.1.temperature' => 68,
    ])
    ->assertStructuredContentStructure([
        'data' => [
            '*' => ['location', 'temperature'],
        ],
    ]);
```

Os caminhos suportam a notação "dot". O método `assertStructuredContentPath` também aceita uma closure para determinar se o valor passa em um determinado teste de veracidade:

```php
$response->assertStructuredContentPath('data.0.temperature', fn (int $temperature): bool => $temperature > 70);
```

As seguintes asserções de conteúdo estruturado estão disponíveis:

| Método | Descrição |
| --- | --- |
| `assertExactStructuredContent($data)` | Afirme que o conteúdo estruturado corresponde exatamente ao array fornecido. |
| `assertSimilarStructuredContent($data)` | Afirme que o conteúdo estruturado corresponde ao array fornecido, ignorando a ordem. |
| `assertStructuredContentCount($count, $key = null)` | Afirme o número de itens, opcionalmente em uma determinada chave. |
| `assertStructuredContentPath($path, $expect)` | Afirme o valor em um determinado caminho. |
| `assertStructuredContentPaths($paths)` | Afirme vários pares caminho / valor. |
| `assertStructuredContentPathCanonicalizing($path, $expect)` | Afirme os valores em um determinado caminho, ignorando a ordem. |
| `assertStructuredContentPathsCanonicalizing($paths)` | Afirme vários pares caminho / valor, ignorando a ordem. |
| `assertStructuredContentFragment($data)` | Afirme que um fragmento aparece em qualquer lugar do conteúdo estruturado. |
| `assertStructuredContentFragments($data)` | Afirme que cada fragmento fornecido aparece no conteúdo estruturado. |
| `assertStructuredContentMissing($data)` | Afirme que um fragmento não aparece no conteúdo estruturado. |
| `assertStructuredContentMissingExact($data)` | Afirme que um fragmento exato não aparece no conteúdo estruturado. |
| `assertStructuredContentMissingPath($path)` | Afirme que um caminho não existe. |
| `assertStructuredContentMissingPaths($paths)` | Afirme que vários caminhos não existem. |
| `assertStructuredContentStructure($structure)` | Afirme que as chaves fornecidas existem, permitindo chaves adicionais. |
| `assertExactStructuredContentStructure($structure)` | Afirme que existem apenas as chaves fornecidas. |
| `assertStructuredContentIsArray($key = null)` | Afirme que o conteúdo estruturado, opcionalmente em uma determinada chave, é um array JSON. |
| `assertStructuredContentIsObject($key = null)` | Afirme que o conteúdo estruturado, opcionalmente em uma determinada chave, é um objeto JSON. |

Você pode afirmar que uma resposta contém um erro usando o método `assertHasErrors`:

```php
$response->assertHasErrors();

$response->assertHasErrors([
    'Something went wrong.',
]);
```

Você pode afirmar que uma resposta não contém um erro usando o método `assertHasNoErrors`:

```php
$response->assertHasNoErrors();
```

Para afirmar que uma resposta de erro JSON-RPC carrega um código de erro específico e, opcionalmente, dados de erro (`data`), use o método `assertErrorCode`:

```php
$response->assertErrorCode(-32602);

$response->assertErrorCode(-32021, [
    'requiredCapabilities' => ['sampling' => []],
]);
```

Você pode afirmar que uma resposta contém metadados específicos usando os métodos `assertName()`, `assertTitle()` e `assertDescription()`:

```php
$response->assertName('current-weather-tool');
$response->assertTitle('Current Weather Tool');
$response->assertDescription('Fetches the current weather forecast for a specified location.');
```

Você pode afirmar que notificações foram enviadas usando os métodos `assertSentNotification` e `assertNotificationCount`:

```php
$response->assertSentNotification('processing/progress', [
    'step' => 1,
    'total' => 5,
]);

$response->assertSentNotification('processing/progress', [
    'step' => 2,
    'total' => 5,
]);

$response->assertNotificationCount(5);
```

Para ferramentas em streaming que produzem `Response::progress`, você pode afirmar as notificações de progresso emitidas usando o método `assertSentProgress`:

```php
$response
    ->assertSentProgress(1, total: 2, message: 'Importing report.csv...')
    ->assertSentProgress(2, total: 2);
```

Por fim, se desejar inspecionar o conteúdo bruto da resposta, você pode usar os métodos `dd` ou `dump` para gerar a saída da resposta para fins de depuração:

```php
$response->dd();
$response->dump();
```
