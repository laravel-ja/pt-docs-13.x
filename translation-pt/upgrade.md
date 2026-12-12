# Guia de Atualização

- [Atualizando da 12.x para a 13.0](#upgrade-13.0)
    - [Atualizando com IA](#upgrading-using-ai)

<a name="high-impact-changes"></a>
## Alterações de Alto Impacto

<div class="content-list" markdown="1">

- [Atualizando Dependências](#updating-dependencies)
- [Atualizando o Instalador do Laravel](#updating-the-laravel-installer)
- [Proteção contra Falsificação de Requisições](#request-forgery-protection)

</div>

<a name="medium-impact-changes"></a>
## Alterações de Impacto Médio

<div class="content-list" markdown="1">

- [Configuração de Cache `serializable_classes`](#cache-serializable_classes-configuration)
- [O `upsert` do Banco de Dados com MySQL ou MariaDB](#database-upsert-mariadb-mysql)

</div>

<a name="low-impact-changes"></a>
## Alterações de Baixo Impacto

<div class="content-list" markdown="1">

- [Prefixos de Cache e Nomes de Cookies de Sessão](#cache-prefixes-and-session-cookie-names)
- [A Serialização de Modelos de Collection Restaura Relações Carregadas Antecipadamente](#collection-model-serialization-restores-eager-loaded-relations)
- [`Container::call` e Valores Padrão Anuláveis de Classe](#containercall-and-nullable-class-defaults)
- [Precedência de Registro de Rotas por Domínio](#domain-route-registration-precedence)
- [Remoção de Escopo Global em Condições `where` Aninhadas](#global-scope-removal-in-nested-where-conditions)
- [Payload de Exceção do Evento `JobAttempted`](#jobattempted-event-exception-payload)
- [Binding de Callback do `extend` do Manager](#manager-extend-callback-binding)
- [Consultas MySQL `DELETE` com `JOIN`, `ORDER BY` e `LIMIT`](#mysql-delete-queries-with-join-order-by-and-limit)
- [Nomes de Views de Paginação Bootstrap](#pagination-bootstrap-view-names)
- [Geração de Nomes de Tabelas Pivot Polimórficas](#polymorphic-pivot-table-name-generation)
- [Renomeação de Propriedade do Evento `QueueBusy`](#queuebusy-event-property-rename)
- [Configuração `serialization` da Sessão](#session-serialization-configuration)
- [Factories `Str` Redefinidas Entre Testes](#str-factories-reset-between-tests)

</div>

<a name="upgrade-13.0"></a>
## Atualizando da 12.x para a 13.0

#### Tempo Estimado de Atualização: 10 Minutos

> [!NOTE]
> Procuramos documentar cada possível alteração incompatível. Como algumas dessas alterações incompatíveis estão em partes obscuras do framework, apenas parte delas pode afetar realmente sua aplicação. Para economizar tempo, você pode usar o [Shift](https://laravelshift.com). O Shift é um serviço mantido pela comunidade que automatiza atualizações do Laravel.

<a name="upgrading-using-ai"></a>
### Atualizando com IA

Você pode automatizar sua atualização usando o [Laravel Boost](https://github.com/laravel/boost). O Boost é um servidor MCP first-party que fornece ao seu assistente de IA prompts de atualização guiados — depois de instalado em qualquer aplicação Laravel 12, use o comando de barra `/upgrade-laravel-v13` no Claude Code, Cursor, OpenCode, Gemini ou VS Code para iniciar a atualização para o Laravel 13. Este comando requer o Laravel Boost `^2.0`.

<a name="updating-dependencies"></a>
### Atualizando Dependências

**Probabilidade de Impacto: Alta**

Você deve atualizar as seguintes dependências no arquivo `composer.json` da sua aplicação:

<div class="content-list" markdown="1">

- `laravel/framework` para `^13.0`
- `laravel/boost` para `^2.0`
- `laravel/tinker` para `^3.0`
- `phpunit/phpunit` para `^12.0`
- `pestphp/pest` para `^4.0`

</div>

<a name="updating-the-laravel-installer"></a>
### Atualizando o Instalador do Laravel

Se você estiver usando a ferramenta CLI do instalador do Laravel para criar novas aplicações Laravel, você deve atualizar sua instalação do instalador para compatibilidade com o Laravel 13.x.

Se você instalou o instalador do Laravel via `composer global require`, você pode atualizar o instalador usando `composer global update`:

```shell
composer global update laravel/installer
```

Ou, se você estiver usando a cópia do instalador do Laravel incluída no [Laravel Herd](https://herd.laravel.com), você deve atualizar sua instalação do Herd para a versão mais recente.

<a name="cache"></a>
### Cache

<a name="cache-prefixes-and-session-cookie-names"></a>
#### Prefixos de Cache e Nomes de Cookies de Sessão

**Probabilidade de Impacto: Baixa**

Os prefixos padrão de cache e Redis do Laravel agora usam sufixos com hífen.

Na maioria das aplicações, esta alteração não se aplicará porque os arquivos de configuração em nível de aplicação já definem esses valores. Isso afeta principalmente aplicações que dependem da configuração de fallback em nível de framework quando os valores de configuração correspondentes da aplicação não estão presentes.

Se sua aplicação depender desses padrões gerados, as chaves de cache e os nomes de cookies de sessão podem mudar após a atualização:

```php
// Laravel <= 12.x
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_cache_';
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_database_';
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_session';

// Laravel >= 13.x
Str::slug((string) env('APP_NAME', 'laravel')).'-cache-';
Str::slug((string) env('APP_NAME', 'laravel')).'-database-';
Str::slug((string) env('APP_NAME', 'laravel')).'-session';
```

Para manter o comportamento anterior, configure explicitamente `CACHE_PREFIX`, `REDIS_PREFIX` e `SESSION_COOKIE` no seu ambiente.

<a name="store-and-repository-contracts-touch"></a>
#### Contratos `Store` e `Repository`: `touch`

**Probabilidade de Impacto: Muito Baixa**

Os contratos de cache agora incluem um método `touch` para estender os TTLs dos itens. Se você mantém implementações personalizadas de store de cache, você deve adicionar este método:

```php
// Illuminate\Contracts\Cache\Store
public function touch($key, $seconds);
```

<a name="cache-serializable_classes-configuration"></a>
#### Configuração de Cache `serializable_classes`

**Probabilidade de Impacto: Média**

A configuração `cache` padrão da aplicação agora inclui uma opção `serializable_classes` definida como `false`. Isso fortalece o comportamento de desserialização do cache para ajudar a evitar ataques de cadeia de gadgets de desserialização do PHP se a `APP_KEY` da sua aplicação vazar. Se sua aplicação armazena intencionalmente objetos PHP no cache, você deve listar explicitamente as classes que podem ser desserializadas:

```php
'serializable_classes' => [
    App\Data\CachedDashboardStats::class,
    App\Support\CachedPricingSnapshot::class,
],
```

Se sua aplicação anteriormente dependia da desserialização de objetos em cache arbitrários, você precisará migrar esse uso para listas de classes permitidas explícitas ou para payloads de cache que não sejam objetos (como arrays).

<a name="container"></a>
### Container

<a name="containercall-and-nullable-class-defaults"></a>
#### `Container::call` e Valores Padrão Anuláveis de Classe

**Probabilidade de Impacto: Baixa**

O `Container::call` agora respeita os valores padrão anuláveis de parâmetros de classe quando não existe binding, correspondendo ao comportamento de injeção por construtor introduzido no Laravel 12:

```php
$container->call(function (?Carbon $date = null) {
    return $date;
});

// Laravel <= 12.x: Carbon instance
// Laravel >= 13.x: null
```

Se sua lógica de injeção por chamada de método dependia do comportamento anterior, talvez você precise atualizá-la.

<a name="contracts"></a>
### Contratos

<a name="dispatcher-contract-dispatchafterresponse"></a>
#### Contrato `Dispatcher`: `dispatchAfterResponse`

**Probabilidade de Impacto: Muito Baixa**

O contrato `Illuminate\Contracts\Bus\Dispatcher` agora inclui o método `dispatchAfterResponse($command, $handler = null)`.

Se você mantém uma implementação personalizada de dispatcher, adicione este método à sua classe.

<a name="responsefactory-contract-eventstream"></a>
#### Contrato `ResponseFactory`: `eventStream`

**Probabilidade de Impacto: Muito Baixa**

O contrato `Illuminate\Contracts\Routing\ResponseFactory` agora inclui uma assinatura `eventStream`.

Se você mantém uma implementação personalizada deste contrato, você deve adicionar este método.

<a name="mustverifyemail-contract-markemailasunverified"></a>
#### Contrato `MustVerifyEmail`: `markEmailAsUnverified`

**Probabilidade de Impacto: Muito Baixa**

O contrato `Illuminate\Contracts\Auth\MustVerifyEmail` agora inclui `markEmailAsUnverified()`.

Se você fornece uma implementação personalizada deste contrato, adicione este método para permanecer compatível.

<a name="database"></a>
### Banco de Dados

<a name="database-upsert-mariadb-mysql"></a>
#### O `upsert` do Banco de Dados com MySQL ou MariaDB

**Probabilidade de Impacto: Média**

O Laravel agora valida que o chamador fornece um valor não vazio para `uniqueBy` e lançará uma `InvalidArgumentException` em vez de gerar SQL inválido.

Embora os drivers de banco de dados MariaDB e MySQL ignorem o valor de `uniqueBy` e sempre usem os índices primário e único da tabela para detectar registros existentes, a validação ainda se aplica. Uma `InvalidArgumentException` será lançada se `uniqueBy` estiver vazio.

<a name="mysql-delete-queries-with-join-order-by-and-limit"></a>
#### Consultas MySQL `DELETE` com `JOIN`, `ORDER BY` e `LIMIT`

**Probabilidade de Impacto: Baixa**

O Laravel agora compila consultas completas `DELETE ... JOIN` incluindo `ORDER BY` e `LIMIT` para a gramática do MySQL.

Nas versões anteriores, as cláusulas `ORDER BY` / `LIMIT` podiam ser silenciosamente ignoradas em deletes com join. No Laravel 13, essas cláusulas são incluídas no SQL gerado. Como resultado, mecanismos de banco de dados que não suportam essa sintaxe (MySQL e MariaDB anterior à 11.8.1) podem agora lançar uma `QueryException` em vez de executar um delete sem limites.

<a name="eloquent"></a>
### Eloquent

<a name="model-booting-and-nested-instantiation"></a>
#### Inicialização do Model e Instanciação Aninhada

**Probabilidade de Impacto: Muito Baixa**

Criar uma nova instância de model enquanto esse model ainda está sendo inicializado agora não é permitido e lança uma `LogicException`.

Isso afeta o código que instancia models de dentro de métodos `boot` do model ou métodos `boot*` de traits:

```php
protected static function boot()
{
    parent::boot();

    // No longer allowed during booting...
    (new static())->getTable();
}
```

Mova essa lógica para fora do ciclo de inicialização para evitar inicialização aninhada.

<a name="polymorphic-pivot-table-name-generation"></a>
#### Geração de Nomes de Tabelas Pivot Polimórficas

**Probabilidade de Impacto: Baixa**

Quando nomes de tabela são inferidos para models pivot polimórficos usando classes de model pivot personalizadas, o Laravel agora gera nomes pluralizados.

Se sua aplicação dependia dos nomes inferidos anteriores no singular para tabelas pivot morph e usava classes pivot personalizadas, você deve definir explicitamente o nome da tabela no seu model pivot.

<a name="collection-model-serialization-restores-eager-loaded-relations"></a>
#### A Serialização de Modelos de Collection Restaura Relações Carregadas Antecipadamente

**Probabilidade de Impacto: Baixa**

Quando collections de models Eloquent são serializadas e restauradas (como em jobs enfileirados), as relações carregadas antecipadamente agora são restauradas para os models da collection.

Se seu código dependia de relações não estarem presentes após a desserialização, talvez você precise ajustar essa lógica.

<a name="http-client"></a>
### Cliente HTTP

<a name="http-client-response-throw-and-throwif-signatures"></a>
#### Assinaturas `Response::throw` e `throwIf` do Cliente HTTP

**Probabilidade de Impacto: Muito Baixa**

Os métodos de resposta do cliente HTTP agora declaram seus parâmetros de callback nas assinaturas dos métodos:

```php
public function throw($callback = null);
public function throwIf($condition, $callback = null);
```

Se você sobrescrever esses métodos em classes de resposta personalizadas, garanta que suas assinaturas de método sejam compatíveis.

<a name="notifications"></a>
### Notificações

<a name="default-password-reset-subject"></a>
#### Assunto Padrão de Redefinição de Senha

**Probabilidade de Impacto: Muito Baixa**

O assunto padrão do e-mail de redefinição de senha do Laravel mudou:

```text
// Laravel <= 12.x
Reset Password Notification

// Laravel >= 13.x
Reset your password
```

Se seus testes, asserções ou substituições de tradução dependiam da string padrão anterior, atualize-os de acordo.

<a name="queued-notifications-and-missing-models"></a>
#### Notificações Enfileiradas e Models Ausentes

**Probabilidade de Impacto: Muito Baixa**

Notificações enfileiradas agora respeitam o atributo `#[DeleteWhenMissingModels]` e a propriedade `$deleteWhenMissingModels` definidos na classe da notificação.

Nas versões anteriores, models ausentes ainda podiam fazer jobs de notificação enfileirados falharem em casos em que você esperava que eles fossem excluídos.

<a name="queue"></a>
### Fila

<a name="jobattempted-event-exception-payload"></a>
#### Payload de Exceção do Evento `JobAttempted`

**Probabilidade de Impacto: Baixa**

O evento `Illuminate\Queue\Events\JobAttempted` agora expõe o objeto de exceção (ou `null`) via `$exception`, substituindo a propriedade booleana anterior `$exceptionOccurred`:

```php
// Laravel <= 12.x
$event->exceptionOccurred;

// Laravel >= 13.x
$event->exception;
```

Se você escuta esse evento, atualize seu código de listener de acordo.

<a name="queuebusy-event-property-rename"></a>
#### Renomeação de Propriedade do Evento `QueueBusy`

**Probabilidade de Impacto: Baixa**

A propriedade `$connection` do evento `Illuminate\Queue\Events\QueueBusy` foi renomeada para `$connectionName` para consistência com outros eventos de fila.

Se seus listeners referenciam `$connection`, atualize-os para `$connectionName`.

<a name="queue-contract-method-additions"></a>
#### Adições de Métodos ao Contrato `Queue`

**Probabilidade de Impacto: Muito Baixa**

O contrato `Illuminate\Contracts\Queue\Queue` agora inclui métodos de inspeção do tamanho da fila que anteriormente eram declarados apenas em docblocks.

Se você mantém implementações personalizadas de driver de fila deste contrato, adicione implementações para:

<div class="content-list" markdown="1">

- `pendingSize`
- `delayedSize`
- `reservedSize`
- `creationTimeOfOldestPendingJob`

</div>

<a name="routing"></a>
### Roteamento

<a name="domain-route-registration-precedence"></a>
#### Precedência de Registro de Rotas por Domínio

**Probabilidade de Impacto: Baixa**

Rotas com domínio explícito agora são priorizadas antes de rotas sem domínio na correspondência de rotas.

Isso permite que rotas catch-all de subdomínio se comportem de forma consistente mesmo quando rotas sem domínio são registradas anteriormente. Se sua aplicação dependia da precedência de registro anterior entre rotas com e sem domínio, revise o comportamento de correspondência de rotas.

<a name="session"></a>
### Sessão

<a name="session-serialization-configuration"></a>
#### Configuração `serialization` da Sessão

**Probabilidade de Impacto: Baixa**

Para ajudar a evitar ataques de cadeia de gadgets de desserialização do PHP, o skeleton padrão da aplicação agora define a opção `serialization` da sessão como `json` no arquivo `config/session.php`.

Se você estiver atualizando uma aplicação existente e sincronizando seus arquivos de configuração com o skeleton do Laravel 13, atualizar este valor de `php` para `json` invalidará todas as sessões de usuário ativas.

Se você deseja manter as sessões ativas sem interrupção durante sua atualização, você deve garantir que este valor permaneça definido como `php`. No entanto, se sua aplicação não armazena objetos PHP na sessão e você se sente confortável em exigir que seus usuários se reautentiquem, recomendamos atualizar este valor para `json` para maior segurança.

<a name="scheduling"></a>
### Agendamento

<a name="withscheduling-registration-timing"></a>
#### Tempo de Registro do `withScheduling`

**Probabilidade de Impacto: Muito Baixa**

Agendamentos registrados via `ApplicationBuilder::withScheduling()` agora são adiados até que `Schedule` seja resolvido.

Se sua aplicação dependia do tempo imediato de registro de agendamento durante a inicialização, talvez você precise ajustar essa lógica.

<a name="security"></a>
### Segurança

<a name="request-forgery-protection"></a>
#### Proteção contra Falsificação de Requisições

**Probabilidade de Impacto: Alta**

O middleware CSRF do Laravel foi renomeado de `VerifyCsrfToken` para `PreventRequestForgery` e agora inclui verificação da origem da requisição usando o cabeçalho `Sec-Fetch-Site`.

`VerifyCsrfToken` e `ValidateCsrfToken` permanecem como aliases obsoletos, mas referências diretas devem ser atualizadas para `PreventRequestForgery`, especialmente ao excluir middleware em testes ou definições de rotas:

```php
use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;
use Illuminate\Foundation\Http\Middleware\VerifyCsrfToken;

// Laravel <= 12.x
->withoutMiddleware([VerifyCsrfToken::class]);

// Laravel >= 13.x
->withoutMiddleware([PreventRequestForgery::class]);
```

A API de configuração de middleware agora também fornece `preventRequestForgery(...)`.

<a name="support"></a>
### Suporte

<a name="manager-extend-callback-binding"></a>
#### Binding de Callback do `extend` do Manager

**Probabilidade de Impacto: Baixa**

Closures de drivers personalizados registrados via métodos `extend` do manager agora são vinculadas à instância do manager.

Se anteriormente você dependia de outro objeto vinculado (como uma instância de service provider) como `$this` dentro desses callbacks, você deve mover esses valores para capturas de closure usando `use (...)`.

<a name="str-factories-reset-between-tests"></a>
#### Factories `Str` Redefinidas Entre Testes

**Probabilidade de Impacto: Baixa**

O Laravel agora redefine as factories personalizadas de `Str` durante o encerramento de cada teste.

Se seus testes dependiam de factories personalizadas de UUID / ULID / string aleatória persistindo entre métodos de teste, você deve defini-las em cada teste relevante ou hook de setup.

<a name="jsfrom-uses-unescaped-unicode-by-default"></a>
#### `Js::from` Usa Unicode Sem Escape por Padrão

**Probabilidade de Impacto: Muito Baixa**

`Illuminate\Support\Js::from` agora usa `JSON_UNESCAPED_UNICODE` por padrão.

Se seus testes ou comparações de saída do frontend dependiam de sequências Unicode escapadas (por exemplo `\u00e8`), atualize suas expectativas.

<a name="utilities"></a>
### Utilitários

<a name="symfony-polyfill"></a>
#### Polyfill do Symfony para PHP 8.5 e Conflitos de Funções Globais

**Probabilidade de Impacto: Baixa**

O Laravel 13 introduz uma dependência de `symfony/polyfill-php85`. Em versões do PHP abaixo da 8.5, esse polyfill define funções globais como `array_first()` e `array_last()`, a menos que elas já tenham sido definidas anteriormente durante a inicialização.

Essas funções podem entrar em conflito com pacotes auxiliares legados como `laravel/helpers` ou helpers globais personalizados que usam os mesmos nomes. Por exemplo, o helper histórico `array_first()` aceitava um callback para retornar o primeiro elemento correspondente, enquanto a versão polyfilled retorna apenas o primeiro elemento do array.

Para evitar conflitos e garantir o comportamento consistente entre versões do PHP, você deve preferir os métodos `Illuminate\Support\Arr`:

```php
use Illuminate\Support\Arr;

Arr::first($array, function ($value) {
  return /* condition */;
});
```

<a name="views"></a>
### Views

<a name="pagination-bootstrap-view-names"></a>
#### Nomes de Views de Paginação Bootstrap

**Probabilidade de Impacto: Baixa**

Os nomes internos das views de paginação para os padrões do Bootstrap 3 agora são explícitos:

```text
// Laravel <= 12.x
pagination::default
pagination::simple-default

// Laravel >= 13.x
pagination::bootstrap-3
pagination::simple-bootstrap-3
```

Se sua aplicação referencia diretamente os nomes antigos das views de paginação, atualize essas referências.

<a name="eloquent-global-scopes"></a>
### Escopos Globais do Eloquent

<a name="global-scope-removal-in-nested-where-conditions"></a>
#### Remoção de Escopo Global em Condições `where` Aninhadas

**Probabilidade de Impacto: Baixa**

Escopos globais removidos dentro de uma closure `where` aninhada agora se aplicam a toda a consulta. Nas versões anteriores, o Laravel os ignorava silenciosamente e ainda aplicava o escopo à consulta externa. Isso afeta closures passadas para `where`, `orWhere`, `whereNot` e `orWhereNot` que chamam `withoutGlobalScope`, `withoutGlobalScopes` ou um escopo local que remove um escopo global, como `onlyTrashed`:

```php
User::where(function ($query) {
    $query->withoutGlobalScope('active');
})->get();

// Laravel <= 12.x: the "active" scope is still applied
// Laravel >= 13.x: the "active" scope is removed from the entire query
```

Como o escopo não é mais aplicado à consulta externa, essas consultas agora podem retornar registros que anteriormente excluíam. Se sua aplicação dependia do comportamento antigo, remova a remoção de escopo da closure aninhada. Se você queria remover o escopo, chame-o no builder externo, por exemplo `User::withoutGlobalScope('active')->where(...)`.

<a name="miscellaneous"></a>
### Diversos

Também incentivamos você a ver as alterações no repositório `laravel/laravel` no [GitHub](https://github.com/laravel/laravel). Embora muitas dessas alterações não sejam obrigatórias, talvez você queira manter esses arquivos em sincronia com sua aplicação. Algumas dessas alterações serão abordadas neste guia de atualização, mas outras, como alterações em arquivos de configuração ou comentários, não serão. Você pode ver facilmente as alterações com a [ferramenta de comparação do GitHub](https://github.com/laravel/laravel/compare/12.x...13.x) e escolher quais atualizações são importantes para você.
