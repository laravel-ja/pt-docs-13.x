# Laravel Scout

- [Introdução](#introduction)
- [Instalação](#installation)
    - [Enfileiramento](#queueing)
- [Pré-requisitos dos Drivers](#driver-prerequisites)
    - [Algolia](#algolia)
    - [Meilisearch](#meilisearch)
    - [Typesense](#typesense)
    - [Turbopuffer](#turbopuffer)
- [Configuração](#configuration)
    - [Configurando Dados Pesquisáveis](#configuring-searchable-data)
- [Motores de Banco de Dados / Coleção](#database-and-collection-engines)
    - [Motor de Banco de Dados](#database-engine)
    - [Motor de Coleção](#collection-engine)
- [Configuração de Motores de Terceiros](#third-party-engine-configuration)
    - [Configurando Índices de Modelos](#configuring-model-indexes)
    - [Algolia](#algolia-configuration)
    - [Meilisearch](#meilisearch-configuration)
    - [Typesense](#typesense-configuration)
    - [Turbopuffer](#turbopuffer-configuration)
- [Indexação com Motores de Terceiros](#indexing)
    - [Importação em Lote](#batch-import)
    - [Adicionando Registros](#adding-records)
    - [Atualizando Registros](#updating-records)
    - [Removendo Registros](#removing-records)
    - [Pausando a Indexação](#pausing-indexing)
    - [Instâncias de Modelo Pesquisáveis Condicionalmente](#conditionally-searchable-model-instances)
- [Buscando](#searching)
    - [Cláusulas Where](#where-clauses)
    - [Busca Semântica](#semantic-search)
    - [Paginação](#pagination)
    - [Soft Deleting](#soft-deleting)
    - [Personalizando Buscas do Motor](#customizing-engine-searches)
- [Motores Personalizados](#custom-engines)

<a name="introduction"></a>
## Introdução

[Laravel Scout](https://github.com/laravel/scout) fornece uma solução simples, baseada em drivers, para adicionar busca de texto completo aos seus [modelos Eloquent](/docs/{{version}}/eloquent). Utilizando observers de modelos, o Scout manterá automaticamente seus índices de busca sincronizados com seus registros Eloquent.

O Scout inclui um motor `database` integrado que usa índices de texto completo do MySQL / PostgreSQL e cláusulas `LIKE` para buscar no seu banco de dados existente — nenhum serviço externo é necessário. Para a maioria das aplicações, é tudo o que você precisa. Para uma visão geral de todas as opções de busca disponíveis no Laravel, consulte a [documentação de busca](/docs/{{version}}/search).

O Scout também inclui drivers para [Algolia](https://www.algolia.com/), [Meilisearch](https://www.meilisearch.com), [Typesense](https://typesense.org) e [Turbopuffer](https://turbopuffer.com) quando você precisa de recursos como tolerância a erros de digitação, filtragem facetada, busca vetorial ou busca geográfica em escala massiva. Um driver "collection" também está disponível para desenvolvimento local, e você também pode escrever [motores personalizados](#custom-engines).

<a name="installation"></a>
## Instalação

Primeiro, instale o Scout via o gerenciador de pacotes Composer:

```shell
composer require laravel/scout
```

Após instalar o Scout, você deve publicar o arquivo de configuração do Scout usando o comando Artisan `vendor:publish`. Este comando publicará o arquivo de configuração `scout.php` no diretório `config` da sua aplicação:

```shell
php artisan vendor:publish --provider="Laravel\Scout\ScoutServiceProvider"
```

Por fim, adicione a trait `Laravel\Scout\Searchable` ao modelo que você deseja tornar pesquisável. Esta trait registrará um observer de modelo que manterá automaticamente o modelo sincronizado com seu driver de busca:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;
}
```

<a name="queueing"></a>
### Enfileiramento

Ao usar um motor que não seja o motor `database` ou `collection`, você deve considerar fortemente configurar um [driver de fila](/docs/{{version}}/queues) antes de usar a biblioteca. Executar um worker de fila permitirá que o Scout enfileire todas as operações que sincronizam as informações do seu modelo com seus índices de busca, proporcionando tempos de resposta muito melhores para a interface web da sua aplicação.

Depois de configurar um driver de fila, defina o valor da opção `queue` no arquivo de configuração `config/scout.php` como `true`:

```php
'queue' => true,
```

Mesmo quando a opção `queue` está definida como `false`, é importante lembrar que alguns drivers do Scout, como Algolia e Meilisearch, sempre indexam os registros de forma assíncrona. Em outras palavras, mesmo que a operação de indexação tenha sido concluída dentro da sua aplicação Laravel, o próprio motor de busca pode não refletir imediatamente os registros novos e atualizados.

Para especificar a conexão e a fila que seus jobs do Scout utilizam, você pode definir a opção de configuração `queue` como um array:

```php
'queue' => [
    'connection' => 'redis',
    'queue' => 'scout'
],
```

É claro que, se você personalizar a conexão e a fila que os jobs do Scout utilizam, você deve executar um worker de fila para processar jobs nessa conexão e fila:

```shell
php artisan queue:work redis --queue=scout
```

<a name="unique-jobs"></a>
#### Jobs Únicos

Em aplicações com alto volume de escrita, você pode querer impedir que o Scout enfileire jobs duplicados para os mesmos registros de modelo. Você pode optar por jobs de indexação únicos registrando as classes de job `MakeSearchableUniquely` e `RemoveFromSearchUniquely`, normalmente dentro do método `boot` de um service provider:

```php
use Laravel\Scout\Jobs\MakeSearchableUniquely;
use Laravel\Scout\Jobs\RemoveFromSearchUniquely;
use Laravel\Scout\Scout;

Scout::makeSearchableUsing(MakeSearchableUniquely::class);
Scout::removeFromSearchUsing(RemoveFromSearchUniquely::class);
```

Esses jobs usam os [locks de jobs únicos](/docs/{{version}}/queues#unique-jobs) do Laravel para evitar despachar operações de indexação enfileiradas duplicadas para os mesmos registros de modelo pesquisáveis enquanto um job correspondente já está enfileirado.

<a name="job-attempts-and-backoff"></a>
#### Tentativas de Job e Backoff

Alguns motores de busca podem ocasionalmente ficar indisponíveis ou lentos para responder, fazendo com que os jobs de indexação do Scout falhem. Para dar tempo ao seu motor de busca de se recuperar, você pode configurar as [tentativas máximas](/docs/{{version}}/queues#max-attempts), o [backoff](/docs/{{version}}/queues#dealing-with-failed-jobs) e as [exceções máximas](/docs/{{version}}/queues#max-exceptions) dos jobs `MakeSearchable` e `RemoveFromSearch` adicionando uma opção `jobs` ao seu arquivo de configuração `config/scout.php`:

```php
'jobs' => [
    'tries' => 3,
    'backoff' => [1, 5, 10],
    'max_exceptions' => 2,
],
```

Se você registrou classes de job personalizadas usando os métodos `Scout::makeSearchableUsing` ou `Scout::removeFromSearchUsing`, quaisquer valores `tries`, `backoff` ou `maxExceptions` definidos por essas classes terão precedência sobre estas opções.

<a name="driver-prerequisites"></a>
## Pré-requisitos dos Drivers

<a name="algolia"></a>
### Algolia

Ao usar o driver Algolia, você deve configurar suas credenciais `id` e `secret` do Algolia no arquivo de configuração `config/scout.php`. Depois que suas credenciais estiverem configuradas, você também precisará instalar o SDK PHP do Algolia via o gerenciador de pacotes Composer:

```shell
composer require algolia/algoliasearch-client-php
```

<a name="meilisearch"></a>
### Meilisearch

[Meilisearch](https://www.meilisearch.com) é um motor de busca rápido e de código aberto que suporta busca de texto completo, semântica e híbrida. Se você não tiver certeza de como instalar o Meilisearch na sua máquina local, pode usar o [Laravel Sail](/docs/{{version}}/sail#meilisearch), o ambiente de desenvolvimento Docker oficialmente suportado pelo Laravel. Para produção, você pode [hospedar por conta própria](https://www.meilisearch.com/docs/learn/self_hosted/getting_started_with_self_hosted_meilisearch) o Meilisearch ou usar o [Meilisearch Cloud](https://www.meilisearch.com/cloud).

Ao usar o driver Meilisearch, você precisará instalar o SDK PHP do Meilisearch via o gerenciador de pacotes Composer:

```shell
composer require meilisearch/meilisearch-php http-interop/http-factory-guzzle
```

Em seguida, defina a variável de ambiente `SCOUT_DRIVER`, bem como suas credenciais `host` e `key` do Meilisearch dentro do arquivo `.env` da sua aplicação:

```ini
SCOUT_DRIVER=meilisearch
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=masterKey
```

Para mais informações sobre o Meilisearch, consulte a [documentação do Meilisearch](https://www.meilisearch.com/docs/getting_started/overview).

<a name="typesense"></a>
### Typesense

[Typesense](https://typesense.org) é um mecanismo de busca de código aberto extremamente rápido e suporta busca por palavras-chave, busca semântica, busca geográfica e busca vetorial.

Você pode [hospedar por conta própria](https://typesense.org/docs/guide/install-typesense.html#option-2-local-machine-self-hosting) o Typesense ou usar o [Typesense Cloud](https://cloud.typesense.org).

Para começar a usar o Typesense com o Scout, instale o SDK PHP do Typesense via o gerenciador de pacotes Composer:

```shell
composer require typesense/typesense-php
```

Em seguida, defina a variável de ambiente `SCOUT_DRIVER`, bem como suas credenciais de host e chave de API do Typesense dentro do arquivo .env da sua aplicação:

```ini
SCOUT_DRIVER=typesense
TYPESENSE_API_KEY=masterKey
TYPESENSE_HOST=localhost
```

Se você estiver usando o [Laravel Sail](/docs/{{version}}/sail), talvez precise ajustar a variável de ambiente `TYPESENSE_HOST` para corresponder ao nome do contêiner Docker. Você também pode especificar opcionalmente a porta, o caminho e o protocolo da sua instalação:

```ini
TYPESENSE_PORT=8108
TYPESENSE_PATH=
TYPESENSE_PROTOCOL=http
```

Configurações adicionais e definições de schema para suas coleções do Typesense podem ser encontradas dentro do arquivo de configuração `config/scout.php` da sua aplicação. Para mais informações sobre o Typesense, consulte a [documentação do Typesense](https://typesense.org/docs/guide/#quick-start).

<a name="turbopuffer"></a>
### Turbopuffer

[Turbopuffer](https://turbopuffer.com) é um mecanismo de busca que suporta busca de texto completo, semântica e híbrida. Para usar o driver Turbopuffer, defina a variável de ambiente `SCOUT_DRIVER` e forneça sua chave de API do Turbopuffer:

```ini
SCOUT_DRIVER=turbopuffer
TURBOPUFFER_API_KEY=tpuf_...
TURBOPUFFER_REGION=gcp-us-central1
```

A variável de ambiente `TURBOPUFFER_REGION` é opcional e o padrão é `gcp-us-central1`.

<a name="configuration"></a>
## Configuração

<a name="configuring-searchable-data"></a>
### Configurando Dados Pesquisáveis

Por padrão, toda a forma `toArray` de um determinado modelo será persistida no seu índice de busca. Se você quiser personalizar os dados que são sincronizados com o índice de busca, pode substituir o método `toSearchableArray` no modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;

    /**
     * Obter o array de dados indexável do modelo
     *
     * @return array<string, mixed>
     */
    public function toSearchableArray(): array
    {
        $array = $this->toArray();

        // Personalizar o array de dados

        return $array;
    }
}
```

Alternativamente, você pode listar os campos pesquisáveis do modelo usando o atributo `SearchUsing`. O Scout construirá o array pesquisável do modelo a partir desses campos, de modo que você não precisa definir um método `toSearchableArray`. Você pode incluir os atributos de modelos relacionados usando notação de ponto, e valores dentro de colunas JSON usando o operador `->`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchUsing;
use Laravel\Scout\Searchable;

#[SearchUsing(['title', 'body', 'meta->subtitle', 'author.name', 'tags.name'])]
class Post extends Model
{
    use Searchable;
}
```

O array pesquisável deste modelo conterá o `title` e o `body` do post, o `subtitle` dentro de sua coluna JSON `meta`, o nome de seu autor e uma lista dos nomes de suas tags. O Scout fará o carregamento antecipado dos relacionamentos `author` e `tags` antes de os modelos serem indexados. Ao usar o [motor de banco de dados](#database-engine), os campos relacionados são pesquisados usando uma consulta "where exists" na tabela do modelo relacionado.

O atributo `SearchUsing` é herdado, portanto modelos que estendem `Post` serão pesquisados usando os mesmos campos.

Campos relacionados e JSON são indexados como objetos aninhados, portanto o array pesquisável acima contém um objeto `author` com uma chave `name`. Se você preferir indexar um campo com um nome plano, atribua a ele um alias usando uma chave de string:

```php
#[SearchUsing(['title', 'body', 'subtitle' => 'meta->subtitle', 'author' => 'author.name', 'tags' => 'tags.name'])]
class Post extends Model
{
    use Searchable;
}
```

Um campo com alias é indexado com esse alias, portanto o array pesquisável deste modelo contém as chaves `subtitle`, `author` e `tags`. Você pode usar o alias em [cláusulas where](#where-clauses) em todos os motores e em qualquer lugar em que o caminho do campo seja aceito, como o atributo `SearchUsingPrefix`. Ao usar os motores de banco de dados ou de coleção, o Scout traduz uma cláusula where sobre um alias em uma consulta ao modelo relacionado ou à coluna JSON:

```php
$posts = Post::search('Laravel')->where('author', 'Taylor Otwell')->get();
```

> [!NOTE]
> Motores de terceiros só podem filtrar pelos campos no array pesquisável de um modelo, portanto qualquer campo usado como filtro deve estar listado no atributo `SearchUsing`.

<a name="configuring-search-engines-per-model"></a>
#### Configurando Motores de Modelos

Ao buscar, o Scout normalmente usará o motor de busca padrão especificado no arquivo de configuração `scout` da sua aplicação. No entanto, o motor de busca de um determinado modelo pode ser alterado substituindo o método `searchableUsing` no modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Engines\Engine;
use Laravel\Scout\Scout;
use Laravel\Scout\Searchable;

class User extends Model
{
    use Searchable;

    /**
     * Obter o motor usado para indexar o modelo
     */
    public function searchableUsing(): Engine
    {
        return Scout::engine('meilisearch');
    }
}
```

<a name="database-and-collection-engines"></a>
## Motores de Banco de Dados / Coleção

<a name="database-engine"></a>
### Motor de Banco de Dados

> [!WARNING]
> O motor de banco de dados atualmente suporta MySQL e PostgreSQL, que oferecem suporte à indexação rápida de texto completo em colunas.

O motor `database` usa índices de texto completo do MySQL / PostgreSQL e cláusulas `LIKE` para buscar diretamente no seu banco de dados existente. Para muitas aplicações, essa é a maneira mais simples e prática de adicionar busca — nenhum serviço externo ou infraestrutura adicional é necessário.

Para usar o motor de banco de dados, defina a variável de ambiente `SCOUT_DRIVER` como `database`:

```ini
SCOUT_DRIVER=database
```

Depois de configurado, você pode [definir seus dados pesquisáveis](#configuring-searchable-data) e começar a [executar consultas de busca](#searching) nos seus modelos. Diferentemente de motores de terceiros, o motor de banco de dados não requer nenhuma etapa de indexação separada — ele busca diretamente nas tabelas do seu banco de dados.

<a name="database-semantic-and-hybrid-search"></a>
#### Busca Semântica e Híbrida

O motor de banco de dados suporta busca semântica e híbrida ao usar o PostgreSQL com a extensão `pgvector`. Para começar, adicione uma coluna vetorial anulável e um índice de texto completo à tabela do seu modelo. A coluna vetorial deve ser anulável porque o Scout armazena o embedding após o modelo ter sido persistido:

```php
Schema::ensureVectorExtensionExists();

Schema::table('articles', function (Blueprint $table) {
    // ...

    $table->vector('embedding', dimensions: 1536)->nullable();
    $table->vectorIndex('embedding');
    $table->fullText(['title', 'body']);
});
```

Em seguida, defina um método `toSearchableEmbedding` no modelo. Este método pode retornar o texto de origem cujo embedding o Scout deve gerar ou um array de embedding pré-calculado. O Scout armazena embeddings na coluna `embedding` por padrão; para usar outra coluna, defina um método `searchableEmbeddingColumn` no modelo.

#### Personalizando Estratégias de Busca no Banco de Dados

Por padrão, o motor de banco de dados executará uma consulta `LIKE` em cada atributo do modelo que você [configurou como pesquisável](#configuring-searchable-data). No entanto, você pode atribuir estratégias de busca mais eficientes a colunas específicas. O atributo `SearchUsingFullText` usará o índice de texto completo do seu banco de dados para essa coluna, enquanto `SearchUsingPrefix` corresponderá apenas ao início das strings (`example%`) em vez de buscar dentro de toda a string (`%example%`).

Para definir esse comportamento, atribua atributos PHP ao método `toSearchableArray` do seu modelo. Quaisquer colunas sem um atributo continuarão usando a estratégia `LIKE` padrão:

```php
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;

/**
 * Get the indexable data array for the model.
 *
 * @return array<string, mixed>
 */
#[SearchUsingPrefix(['id', 'email'])]
#[SearchUsingFullText(['bio'])]
public function toSearchableArray(): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'bio' => $this->bio,
    ];
}
```

Esses atributos também podem ser atribuídos à classe do modelo, junto com o atributo [SearchUsing](#configuring-searchable-data). Quando o mesmo atributo é atribuído ao método `toSearchableArray`, o atributo no método tem precedência:

```php
use Laravel\Scout\Attributes\SearchUsing;
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;

#[SearchUsing(['id', 'name', 'email', 'bio', 'company.name'])]
#[SearchUsingPrefix(['id', 'email', 'company.name'])]
#[SearchUsingFullText(['bio'])]
class User extends Model
{
    use Searchable;
}
```

Ao pesquisar um campo relacionado, como `company.name`, o Scout usa as estratégias de busca do modelo relacionado. Por exemplo, se o modelo `Company` atribuir o atributo `SearchUsingFullText` à coluna `name`, o campo `company.name` será pesquisado usando o índice de texto completo. Você também pode atribuir o atributo `SearchUsingPrefix` diretamente a um campo relacionado.

> [!WARNING]
> Antes de especificar que uma coluna deve usar restrições de consulta de texto completo, certifique-se de que a coluna tenha sido atribuída a um [índice de texto completo](/docs/{{version}}/migrations#available-index-types).

<a name="postgresql-full-text-search"></a>
#### Busca de Texto Completo no PostgreSQL

Ao usar o PostgreSQL, o Scout pode buscar em colunas `tsvector` armazenadas para uma busca de texto completo indexada e ponderada. Para começar, use o método `searchable` em uma migração para adicionar uma coluna gerada `search_vector` e seu índice GIN:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('posts', function (Blueprint $table) {
    $table->searchable(['title' => 'A', 'body' => 'D']);
});
```

Os pesos das colunas variam de `A` (maior) a `D` (menor). Você também pode passar uma lista de nomes de colunas sem pesos, como `['title', 'body']`, para atribuir a cada coluna o peso padrão `D`. O PostgreSQL atualiza automaticamente a coluna gerada quando as colunas de origem mudam.

Em seguida, aplique o atributo `SearchUsingFullText` ao método `toSearchableArray` do seu modelo, definindo a opção `vector` como `true`:

```php
use Laravel\Scout\Attributes\SearchUsingFullText;

/**
 * Obter o array de dados indexável do modelo
 *
 * @return array<string, mixed>
 */
#[SearchUsingFullText(['search_vector'], ['vector' => true])]
public function toSearchableArray(): array
{
    return ['search_vector' => null];
}
```

Apenas o nome da coluna é necessário; o Scout busca diretamente no valor armazenado. Retorne apenas a coluna vetorial para evitar adicionar cláusulas `LIKE` para outros atributos, o que pode impedir o PostgreSQL de usar o índice GIN.

O método `searchable` também aceita uma configuração de busca textual, colunas para índices de trigrama e um nome de coluna vetorial personalizado:

```php
$table->searchable(
    columns: ['title' => 'A', 'body' => 'D'],
    language: 'english',
    trigram: ['title'],
    tsvector: 'search_vector',
);
```

Para remover a coluna gerada e seus índices ao reverter uma migração, use o método `dropSearchable`, passando as mesmas colunas de trigrama e o mesmo nome de coluna vetorial:

```php
Schema::table('posts', function (Blueprint $table) {
    $table->dropSearchable(trigram: ['title'], tsvector: 'search_vector');
});
```

#### Opções de Busca no PostgreSQL

Você pode personalizar a busca de texto completo no PostgreSQL usando o segundo argumento do atributo `SearchUsingFullText`:

| Opção | Descrição | Padrão |
| --- | --- | --- |
| `vector` | Se as colunas de texto completo são colunas `tsvector` armazenadas. | `false` |
| `language` | A configuração de busca textual, como `english` ou `public.english_unaccent`. | `english` |
| `mode` | A sintaxe da consulta: `plain`, `phrase`, `websearch` ou `raw`. | `plain` |
| `rank` | A função de classificação: `ts_rank` ou `ts_rank_cd`. | `ts_rank` |
| `trigram` | Um nome de coluna ou array de colunas para correspondência tolerante a erros de digitação. | Nenhum |
| `trigram_mode` | Se a correspondência por trigrama é usada como `fallback` ou mesclada com correspondências de texto completo usando `blend`. | `fallback` |

O modo `plain` busca todos os termos da consulta, enquanto `phrase` corresponde aos termos em ordem. O modo `websearch` suporta a sintaxe de busca web, como frases entre aspas e termos excluídos, e `raw` aceita a sintaxe `tsquery` do PostgreSQL. Ao buscar em uma coluna vetorial armazenada, o `language` deve corresponder à configuração de busca textual usada para gerar a coluna.

Para habilitar a tolerância a erros de digitação, especifique colunas de trigrama tanto na migração quanto nas opções do atributo:

```php
#[SearchUsingFullText(['search_vector'], ['vector' => true, 'trigram' => ['title']])]
public function toSearchableArray(): array
{
    return ['search_vector' => null];
}
```

Por padrão, o Scout repete as buscas usando correspondência por trigrama apenas quando a busca inicial não retorna resultados. Defina `trigram_mode` como `blend` para incluir correspondências por trigrama ao lado de correspondências de texto completo e incorporar a similaridade de trigrama na classificação por relevância.

> [!WARNING]
> A correspondência por trigrama requer que a extensão `pg_trgm` esteja disponível no search_path da conexão. Quando colunas de trigrama são fornecidas, o método de migração `searchable` cria a extensão, então o usuário do banco de dados que executa as migrações deve ter permissão para criá-la.

Você pode substituir as opções `mode`, `language`, `rank`, `trigram` e `trigram_mode` para uma busca individual usando o método `options`:

```php
$posts = Post::search('"laravel scout"')->options(['mode' => 'websearch'])->get();
```

<a name="collection-engine"></a>
### Motor de Coleção

O motor "collection" é destinado a protótipos rápidos, conjuntos de dados extremamente pequenos (algumas centenas de registros) ou execução de testes. Ele recupera todos os registros do seu banco de dados e usa a função auxiliar `Str::is` do Laravel para filtrá-los em PHP, portanto não requer indexação nem recursos específicos do banco de dados. Para usos além dos casos triviais, você deve usar o [motor de banco de dados](#database-engine) em vez dele.

Para usar o motor de coleção, você pode simplesmente definir o valor da variável de ambiente `SCOUT_DRIVER` como `collection`, ou especificar o driver `collection` diretamente no arquivo de configuração `scout` da sua aplicação:

```ini
SCOUT_DRIVER=collection
```

Depois de especificar o driver de coleção como seu driver preferido, você pode começar a [executar consultas de busca](#searching) nos seus modelos. A indexação do motor de busca, como a indexação necessária para popular índices do Algolia, Meilisearch ou Typesense, é desnecessária ao usar o motor de coleção.

#### Diferenças do Motor de Banco de Dados

Enquanto o motor de banco de dados usa índices de texto completo e cláusulas `LIKE` para encontrar registros correspondentes com eficiência, o motor de coleção busca todos os registros e os filtra em PHP. O motor de coleção é a opção mais portátil, pois funciona em todos os bancos de dados relacionais suportados pelo Laravel (incluindo SQLite e SQL Server); no entanto, é significativamente menos eficiente que o motor de banco de dados e não deve ser usado com conjuntos de dados grandes.

<a name="third-party-engine-configuration"></a>
## Configuração de Motores de Terceiros

As seguintes opções de configuração são relevantes apenas ao usar um motor de busca de terceiros como Algolia, Meilisearch ou Typesense. Se você estiver usando o [motor de banco de dados](#database-engine), pode pular esta seção.

<a name="configuring-model-indexes"></a>
### Configurando Índices de Modelos

Ao usar um motor de terceiros, cada modelo Eloquent é sincronizado com um determinado "índice" de busca, que contém todos os registros pesquisáveis daquele modelo. Por padrão, cada modelo será persistido em um índice que corresponde ao nome típico de "tabela" do modelo. Normalmente, essa é a forma plural do nome do modelo; no entanto, você pode personalizar o índice do modelo substituindo o método `searchableAs` no modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;

    /**
     * Obter o nome do índice associado ao modelo
     */
    public function searchableAs(): string
    {
        return 'posts_index';
    }
}
```

Alternativamente, você pode especificar o índice do modelo usando o atributo `SearchableAs`. Ao usar este atributo, o `prefix` definido no arquivo de configuração `scout` da sua aplicação ainda será adicionado como prefixo ao nome do índice:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchableAs;
use Laravel\Scout\Searchable;

#[SearchableAs('posts_index')]
class Post extends Model
{
    use Searchable;
}
```

> [!NOTE]
> O método `searchableAs` e o atributo `SearchableAs` não têm efeito ao usar o motor de banco de dados, que sempre busca diretamente na tabela do banco de dados do modelo.

<a name="configuring-the-model-id"></a>
#### Configurando o ID do Modelo

Por padrão, o Scout usará a chave primária do modelo como o ID / chave único do modelo que é armazenado no índice de busca. Se você precisar personalizar esse comportamento ao usar um motor de terceiros, pode substituir os métodos `getScoutKey`, `getScoutKeyName` e `getScoutKeyType` no modelo. O método `getScoutKeyType` informa ao Scout como consultar os modelos que correspondem aos seus resultados de busca, então ele deve retornar `string` quando sua chave personalizada não for um inteiro:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class User extends Model
{
    use Searchable;

    /**
     * Obter o valor usado para indexar o modelo
     */
    public function getScoutKey(): mixed
    {
        return $this->email;
    }

    /**
     * Obter o nome da chave usado para indexar o modelo
     */
    public function getScoutKeyName(): mixed
    {
        return 'email';
    }

    /**
     * Obter o tipo de chave usado para consultar o modelo
     */
    public function getScoutKeyType(): string
    {
        return 'string';
    }
}
```

<a name="algolia-configuration"></a>
### Algolia

<a name="algolia-index-settings"></a>
#### Configurações do Índice

Às vezes você pode querer definir configurações adicionais nos seus índices do Algolia. Embora você possa gerenciar essas configurações pela interface do Algolia, às vezes é mais eficiente gerenciar o estado desejado da configuração do seu índice diretamente a partir do arquivo de configuração `config/scout.php` da sua aplicação.

Essa abordagem permite implantar essas configurações através do pipeline de implantação automatizado da sua aplicação, evitando a configuração manual e garantindo consistência em vários ambientes. Você pode configurar atributos filtráveis, classificação, faceting ou [quaisquer outras configurações suportadas](https://www.algolia.com/doc/rest-api/search/#tag/Indices/operation/setSettings).

Para começar, adicione configurações para cada índice no arquivo de configuração `config/scout.php` da sua aplicação:

```php
use App\Models\User;
use App\Models\Flight;

'algolia' => [
    'id' => env('ALGOLIA_APP_ID', ''),
    'secret' => env('ALGOLIA_SECRET', ''),
    'index-settings' => [
        User::class => [
            'searchableAttributes' => ['id', 'name', 'email'],
            'attributesForFaceting'=> ['filterOnly(email)'],
            // Other settings fields...
        ],
        Flight::class => [
            'searchableAttributes'=> ['id', 'destination'],
        ],
    ],
],
```

Se o modelo subjacente a um determinado índice for excluível temporariamente e estiver incluído no array `index-settings`, o Scout incluirá automaticamente suporte para faceting em modelos excluídos temporariamente nesse índice. Se você não tiver outros atributos de faceting para definir para um índice de modelo excluível temporariamente, pode simplesmente adicionar uma entrada vazia ao array `index-settings` para aquele modelo:

```php
'index-settings' => [
    Flight::class => []
],
```

Depois de configurar as configurações de índice da sua aplicação, você deve invocar o comando Artisan `scout:sync-index-settings`. Este comando informará ao Algolia sobre suas configurações de índice atualmente configuradas. Por conveniência, você pode querer tornar este comando parte do seu processo de implantação:

```shell
php artisan scout:sync-index-settings
```

<a name="algolia-identifying-users"></a>
#### Identificando Usuários

O Scout permite identificar automaticamente os usuários ao usar o Algolia. Associar o usuário autenticado às operações de busca pode ser útil ao visualizar as métricas de busca no painel do Algolia. Você pode habilitar a identificação de usuários definindo uma variável de ambiente `SCOUT_IDENTIFY` como `true` no arquivo `.env` da sua aplicação:

```ini
SCOUT_IDENTIFY=true
```

Habilitar esse recurso também passará o endereço IP da requisição e o identificador principal do seu usuário autenticado ao Algolia, para que esses dados sejam associados a qualquer requisição de busca feita pelo usuário.

<a name="meilisearch-configuration"></a>
### Meilisearch

<a name="meilisearch-index-settings"></a>
#### Configurações do Índice

O Meilisearch requer que você predefina configurações de busca do índice, como atributos filtráveis, atributos ordenáveis e [outros campos de configuração suportados](https://docs.meilisearch.com/reference/api/settings.html).

Atributos filtráveis são quaisquer atributos pelos quais você planeja filtrar ao invocar o método `where` do Scout, enquanto atributos ordenáveis são quaisquer atributos pelos quais você planeja ordenar ao invocar o método `orderBy` do Scout. Para definir suas configurações de índice, ajuste a parte `index-settings` da entrada de configuração `meilisearch` no arquivo de configuração `scout` da sua aplicação:

```php
use App\Models\User;
use App\Models\Flight;

'meilisearch' => [
    'host' => env('MEILISEARCH_HOST', 'http://localhost:7700'),
    'key' => env('MEILISEARCH_KEY', null),
    'index-settings' => [
        User::class => [
            'filterableAttributes'=> ['id', 'name', 'email'],
            'sortableAttributes' => ['created_at'],
            // Other settings fields...
        ],
        Flight::class => [
            'filterableAttributes'=> ['id', 'destination'],
            'sortableAttributes' => ['updated_at'],
        ],
    ],
],
```

Se o modelo subjacente a um determinado índice for excluível temporariamente e estiver incluído no array `index-settings`, o Scout incluirá automaticamente suporte para filtragem em modelos excluídos temporariamente nesse índice. Se você não tiver outros atributos filtráveis ou ordenáveis para definir para um índice de modelo excluível temporariamente, pode simplesmente adicionar uma entrada vazia ao array `index-settings` para aquele modelo:

```php
'index-settings' => [
    Flight::class => []
],
```

Depois de configurar as configurações de índice da sua aplicação, você deve invocar o comando Artisan `scout:sync-index-settings`. Este comando informará ao Meilisearch sobre suas configurações de índice atualmente configuradas. Por conveniência, você pode querer tornar este comando parte do seu processo de implantação:

```shell
php artisan scout:sync-index-settings
```

<a name="meilisearch-semantic-and-hybrid-search"></a>
#### Busca Semântica e Híbrida

Para usar busca semântica ou híbrida com o Meilisearch, configure um embedder nas configurações de índice e configurações de embedding para cada modelo pesquisável:

```php
'meilisearch' => [
    // ...
    'index-settings' => [
        Article::class => [
            'embedders' => [
                'default' => [
                    'source' => 'userProvided',
                    'dimensions' => 1536,
                ],
            ],
        ],
    ],
    'model-settings' => [
        Article::class => [
            'embedding' => [
                'embedder' => 'default',
                'dimensions' => 1536,
            ],
        ],
    ],
],
```

O método `toSearchableEmbedding` do modelo pode retornar o texto de origem, cujo embedding o Scout gera usando o [Laravel AI SDK](/docs/{{version}}/ai-sdk), ou um array de embedding pré-calculado. Após atualizar a configuração, execute o comando `scout:sync-index-settings`.

Alternativamente, você pode usar os embeddings nativos do Meilisearch definindo o `driver` de embedding como `meilisearch`. Neste modo, o Meilisearch gera embeddings de documentos e de consulta usando o embedder configurado, então a opção `dimensions` e o método `toSearchableEmbedding` não são necessários:

```php
'meilisearch' => [
    'index-settings' => [
        Article::class => [
            'embedders' => [
                'default' => [
                    'source' => 'openAi',
                    'apiKey' => env('OPENAI_API_KEY'),
                    'model' => 'text-embedding-3-small',
                    'documentTemplate' => 'An article titled {{ doc.title }}: {{ doc.body }}',
                ],
            ],
        ],
    ],
    'model-settings' => [
        Article::class => [
            'embedding' => [
                'embedder' => 'default',
                'driver' => 'meilisearch',
            ],
        ],
    ],
],
```

Ao usar embeddings nativos, o Scout não gerará nem adicionará vetores aos documentos indexados. Você ainda pode fornecer um vetor de consulta pré-calculado usando a opção de busca `vector`. Como nas demais configurações de índice, execute o comando `scout:sync-index-settings` após atualizar a configuração do embedder.

Para mais informações sobre as fontes de embedder disponíveis e suas opções, consulte a [documentação de busca híbrida do Meilisearch](https://www.meilisearch.com/docs/capabilities/hybrid_search/getting_started).

<a name="meilisearch-data-types"></a>
#### Tipos de Dados Pesquisáveis

O Meilisearch só executará operações de filtro (`>`, `<`, etc.) em dados do tipo correto. Ao personalizar seus dados pesquisáveis, você deve garantir que valores numéricos sejam convertidos para seu tipo correto:

```php
public function toSearchableArray()
{
    return [
        'id' => (int) $this->id,
        'name' => $this->name,
        'price' => (float) $this->price,
    ];
}
```

<a name="typesense-configuration"></a>
### Typesense

<a name="typesense-searchable-data"></a>
#### Preparando Dados Pesquisáveis

Ao utilizar o Typesense, seus modelos pesquisáveis devem definir um método `toSearchableArray` que converte a chave primária do seu modelo para uma string e a data de criação para um timestamp UNIX:

```php
/**
 * Get the indexable data array for the model.
 *
 * @return array<string, mixed>
 */
public function toSearchableArray(): array
{
    return array_merge($this->toArray(),[
        'id' => (string) $this->id,
        'created_at' => $this->created_at->timestamp,
    ]);
}
```

Você também deve definir os esquemas de coleção do Typesense no arquivo `config/scout.php` da sua aplicação. Um esquema de coleção descreve os tipos de dados de cada campo que é pesquisável via Typesense. Para mais informações sobre todas as opções de esquema disponíveis, consulte a [documentação do Typesense](https://typesense.org/docs/latest/api/collections.html#schema-parameters).

Se você precisar alterar o schema da coleção do Typesense após ele ter sido definido, pode executar `scout:flush` e `scout:import`, que excluirão todos os dados indexados existentes e recriarão o schema. Ou pode usar a API do Typesense para modificar o schema da coleção sem remover nenhum dado indexado.

Se o seu modelo pesquisável usar exclusão temporária, você deve definir um campo `__soft_deleted` no esquema do Typesense correspondente ao modelo dentro do arquivo de configuração `config/scout.php` da sua aplicação:

```php
User::class => [
    'collection-schema' => [
        'fields' => [
            // ...
            [
                'name' => '__soft_deleted',
                'type' => 'int32',
                'optional' => true,
            ],
        ],
    ],
],
```

<a name="typesense-embeddings"></a>
#### Embeddings

Para habilitar a busca semântica e híbrida, defina uma configuração `embedding` e um campo vetorial na configuração Typesense do modelo. Por padrão, o Scout usa o [Laravel AI SDK](/docs/{{version}}/ai-sdk) para gerar embeddings:

```php
use App\Models\Article;

'model-settings' => [
    Article::class => [
        'collection-schema' => [
            'fields' => [
                ['name' => 'title', 'type' => 'string'],
                ['name' => 'embedding', 'type' => 'float[]', 'num_dim' => 1536],
            ],
        ],
        'search-parameters' => ['query_by' => 'title'],
        'embedding' => [
            'attribute' => 'embedding',
            'dimensions' => 1536,
        ],
    ],
],
```

O método `toSearchableEmbedding` do seu modelo deve retornar o texto de origem cujo embedding o Scout deve gerar ou um array de embedding pré-calculado:

```php
public function toSearchableEmbedding(): string|array
{
    return $this->title.' '.$this->body;
}
```

<a name="typesense-dynamic-search-parameters"></a>
#### Parâmetros de Busca Dinâmicos

O Typesense permite modificar seus [parâmetros de busca](https://typesense.org/docs/latest/api/search.html#search-parameters) dinamicamente ao executar uma operação de busca via o método `options`:

```php
use App\Models\Todo;

Todo::search('Groceries')->options([
    'query_by' => 'title, description'
])->get();
```

<a name="turbopuffer-configuration"></a>
### Turbopuffer

O Turbopuffer requer um schema e atributos pesquisáveis para cada modelo. Defina-os no array `model-settings` da sua configuração `turbopuffer` dentro do arquivo de configuração `scout`:

```php
use App\Models\Article;

'turbopuffer' => [
    // ...
    'model-settings' => [
        Article::class => [
            'searchable-attributes' => [
                'title' => 3,
                'body' => 1,
            ],
            'schema' => [
                'title' => ['type' => 'string', 'full_text_search' => true],
                'body' => ['type' => 'string', 'full_text_search' => true],
                'status' => ['type' => 'string'],
            ],
        ],
    ],
],
```

Os valores numéricos atribuídos a `searchable-attributes` são pesos BM25 relativos. No exemplo acima, correspondências no título do artigo contribuem com três vezes a pontuação das correspondências no corpo.

Para habilitar a busca semântica e híbrida, adicione uma configuração `embedding` e um schema vetorial à configuração do modelo:

```php
'turbopuffer' => [
    // ...
    'model-settings' => [
        Article::class => [
            'searchable-attributes' => [
                'title' => 3,
                'body' => 1,
            ],
            'embedding' => [
                'attribute' => 'embedding',
                'dimensions' => 1536,
            ],
            'schema' => [
                'title' => ['type' => 'string', 'full_text_search' => true],
                'body' => ['type' => 'string', 'full_text_search' => true],
                'embedding' => ['type' => '[1536]f32', 'ann' => true],
            ],
        ],
    ],
],
```

O método `toSearchableEmbedding` do seu modelo deve retornar o texto de origem cujo embedding o Scout deve gerar ou um array de embedding pré-calculado. O Scout gera embeddings do texto de origem usando o [Laravel AI SDK](/docs/{{version}}/ai-sdk).

Alternativamente, você pode usar os embeddings nativos do Turbopuffer sem instalar o Laravel AI SDK ou definir um método `toSearchableEmbedding`. Defina o driver de embedding como `turbopuffer` e configure um schema `embed` no atributo de origem pesquisável:

```php
'embedding' => [
    'driver' => 'turbopuffer',
    'attribute' => 'embedding_text',
],

'schema' => [
    // ...
    'embedding_text' => [
        'type' => 'string',
        'embed' => [
            'model' => 'voyage/voyage-4',
            'dimensions' => 1024,
            'attribute' => 'embedding',
        ],
    ],
],
```

O atributo de origem deve ser incluído na saída de `toSearchableArray` do modelo.

<a name="indexing"></a>
## Indexação com Motores de Terceiros

> [!NOTE]
> Os recursos de indexação descritos nesta seção são relevantes principalmente ao usar um motor de terceiros (Algolia, Meilisearch, Typesense ou Turbopuffer). O motor de banco de dados busca diretamente nas tabelas do seu banco de dados, então não requer gerenciamento manual de índices.

<a name="batch-import"></a>
### Importação em Lote

Se você estiver instalando o Scout em um projeto existente, talvez já tenha registros no banco de dados que precisa importar para seus índices. O Scout fornece um comando Artisan `scout:import` que você pode usar para importar todos os seus registros existentes para seus índices de busca:

```shell
php artisan scout:import "App\Models\Post"
```

O comando `scout:queue-import` pode ser usado para importar todos os seus registros existentes usando [jobs enfileirados](/docs/{{version}}/queues):

```shell
php artisan scout:queue-import "App\Models\Post" --chunk=500
```

O comando `flush` pode ser usado para remover todos os registros de um modelo dos seus índices de busca:

```shell
php artisan scout:flush "App\Models\Post"
```

<a name="modifying-the-import-query"></a>
#### Modificando a Consulta de Importação

Se você quiser modificar a consulta usada para recuperar todos os seus modelos para importação em lote, pode definir um método `makeAllSearchableUsing` no seu modelo. Este é um ótimo lugar para adicionar qualquer carregamento antecipado de relacionamentos que possa ser necessário antes de importar seus modelos:

```php
use Illuminate\Database\Eloquent\Builder;

/**
 * Modify the query used to retrieve models when making all of the models searchable.
 */
protected function makeAllSearchableUsing(Builder $query): Builder
{
    return $query->with('author');
}
```

> [!WARNING]
> Ao usar uma fila para importar modelos em lote, os relacionamentos carregados antecipadamente pelo método `makeAllSearchableUsing` são [recuperados novamente em sua totalidade](/docs/{{version}}/queues#handling-relationships) quando o job é processado, então quaisquer restrições aplicadas a eles são perdidas. Se você precisar restringir um relacionamento, carregue-o antecipadamente no método [`makeSearchableUsing`](#modifying-records-before-importing) em vez disso, que é executado dentro do job.

<a name="adding-records"></a>
### Adicionando Registros

Depois de adicionar a trait `Laravel\Scout\Searchable` a um modelo, tudo o que você precisa fazer é `save` ou `create` uma instância de modelo e ela será adicionada automaticamente ao seu índice de busca. Se você configurou o Scout para [usar filas](#queueing), essa operação será realizada em segundo plano pelo seu worker de fila:

```php
use App\Models\Order;

$order = new Order;

// ...

$order->save();
```

<a name="adding-records-via-query"></a>
#### Adicionando Registros via Consulta

Se você quiser adicionar uma coleção de modelos ao seu índice de busca via uma consulta Eloquent, pode encadear o método `searchable` na consulta Eloquent. O método `searchable` [processará os resultados em blocos](/docs/{{version}}/eloquent#chunking-results) da consulta e adicionará os registros ao seu índice de busca. Novamente, se você configurou o Scout para usar filas, todos os blocos serão importados em segundo plano pelos seus workers de fila:

```php
use App\Models\Order;

Order::where('price', '>', 100)->searchable();
```

Você também pode chamar o método `searchable` em uma instância de relacionamento Eloquent:

```php
$user->orders()->searchable();
```

Ou, se você já tiver uma coleção de modelos Eloquent em memória, pode chamar o método `searchable` na instância de coleção para adicionar as instâncias de modelo ao seu índice correspondente:

```php
$orders->searchable();
```

> [!NOTE]
> O método `searchable` pode ser considerado uma operação "upsert". Em outras palavras, se o registro do modelo já estiver no seu índice, ele será atualizado. Se ele não existir no índice de busca, será adicionado ao índice.

<a name="updating-records"></a>
### Atualizando Registros

Para atualizar um modelo pesquisável, você só precisa atualizar as propriedades da instância do modelo e `save` o modelo no seu banco de dados. O Scout persistirá automaticamente as alterações no seu índice de busca:

```php
use App\Models\Order;

$order = Order::find(1);

// Update the order...

$order->save();
```

Você também pode invocar o método `searchable` em uma instância de consulta Eloquent para atualizar uma coleção de modelos. Se os modelos não existirem no seu índice de busca, eles serão criados:

```php
Order::where('price', '>', 100)->searchable();
```

Se você quiser atualizar os registros do índice de busca para todos os modelos em um relacionamento, pode invocar o `searchable` na instância de relacionamento:

```php
$user->orders()->searchable();
```

Ou, se você já tiver uma coleção de modelos Eloquent em memória, pode chamar o método `searchable` na instância de coleção para atualizar as instâncias de modelo no seu índice correspondente:

```php
$orders->searchable();
```

<a name="modifying-records-before-importing"></a>
#### Modificando Registros Antes da Importação

Às vezes você pode precisar preparar a coleção de modelos antes que eles se tornem pesquisáveis. Por exemplo, você pode querer carregar antecipadamente um relacionamento para que os dados do relacionamento possam ser adicionados com eficiência ao seu índice de busca. Para isso, defina um método `makeSearchableUsing` no modelo correspondente:

```php
use Illuminate\Database\Eloquent\Collection;

/**
 * Modify the collection of models being made searchable.
 */
public function makeSearchableUsing(Collection $models): Collection
{
    return $models->load('author');
}
```

<a name="conditionally-updating-the-search-index"></a>
#### Atualizando Condicionalmente o Índice de Busca

Por padrão, o Scout reindexará um modelo atualizado independentemente de quais atributos foram modificados. Se você quiser personalizar esse comportamento, pode definir um método `searchIndexShouldBeUpdated` no seu modelo:

```php
/**
 * Determine if the search index should be updated.
 */
public function searchIndexShouldBeUpdated(): bool
{
    return $this->wasRecentlyCreated || $this->wasChanged(['title', 'body']);
}
```

<a name="removing-records"></a>
### Removendo Registros

Para remover um registro do seu índice, você pode simplesmente `delete` o modelo do banco de dados. Isso pode ser feito mesmo se você estiver usando modelos [excluídos temporariamente (Soft Deleted)](/docs/{{version}}/eloquent#soft-deleting):

```php
use App\Models\Order;

$order = Order::find(1);

$order->delete();
```

Se você não quiser recuperar o modelo antes de excluir o registro, pode usar o método `unsearchable` em uma instância de consulta Eloquent:

```php
Order::where('price', '>', 100)->unsearchable();
```

Se você quiser remover os registros do índice de busca para todos os modelos em um relacionamento, pode invocar o `unsearchable` na instância de relacionamento:

```php
$user->orders()->unsearchable();
```

Ou, se você já tiver uma coleção de modelos Eloquent em memória, pode chamar o método `unsearchable` na instância de coleção para remover as instâncias de modelo do seu índice correspondente:

```php
$orders->unsearchable();
```

Para remover todos os registros do modelo do seu índice correspondente, você pode invocar o método `removeAllFromSearch`:

```php
Order::removeAllFromSearch();
```

<a name="pausing-indexing"></a>
### Pausando a Indexação

Às vezes você pode precisar realizar um lote de operações Eloquent em um modelo sem sincronizar os dados do modelo com seu índice de busca. Você pode fazer isso usando o método `withoutSyncingToSearch`. Este método aceita uma única closure que será executada imediatamente. Quaisquer operações de modelo que ocorram dentro da closure não serão sincronizadas com o índice do modelo:

```php
use App\Models\Order;

Order::withoutSyncingToSearch(function () {
    // Perform model actions...
});
```

<a name="conditionally-searchable-model-instances"></a>
### Instâncias de Modelo Pesquisáveis Condicionalmente

Às vezes você pode precisar tornar um modelo pesquisável apenas sob certas condições. Por exemplo, imagine que você tenha um modelo `App\Models\Post` que pode estar em um de dois estados: "rascunho" e "publicado". Você pode querer permitir apenas que posts "publicados" sejam pesquisáveis. Para isso, você pode definir um método `shouldBeSearchable` no seu modelo:

```php
/**
 * Determine if the model should be searchable.
 */
public function shouldBeSearchable(): bool
{
    return $this->isPublished();
}
```

O método `shouldBeSearchable` só é aplicado ao manipular modelos através dos métodos `save` e `create`, consultas ou relacionamentos. Tornar modelos ou coleções pesquisáveis diretamente usando o método `searchable` substituirá o resultado do método `shouldBeSearchable`.

> [!WARNING]
> O método `shouldBeSearchable` não é aplicável ao usar o motor "database" do Scout, pois todos os dados pesquisáveis são sempre armazenados no banco de dados. Para alcançar um comportamento semelhante ao usar o motor de banco de dados, você deve usar [cláusulas where](#where-clauses) em vez disso.

<a name="searching"></a>
## Buscando

Você pode começar a buscar um modelo usando o método `search`. O método de busca aceita uma única string que será usada para buscar seus modelos. Em seguida, você deve encadear o método `get` na consulta de busca para recuperar os modelos Eloquent que correspondem à consulta de busca fornecida:

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->get();
```

Como as buscas do Scout retornam uma coleção de modelos Eloquent, você pode até retornar os resultados diretamente de uma rota ou controlador e eles serão convertidos automaticamente para JSON:

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/search', function (Request $request) {
    return Order::search($request->search)->get();
});
```

Se você quiser obter os resultados de busca brutos antes que sejam convertidos em modelos Eloquent, pode usar o método `raw`:

```php
$orders = Order::search('Star Trek')->raw();
```

<a name="semantic-search"></a>
### Busca Semântica

Os motores de banco de dados, Meilisearch, Typesense e Turbopuffer suportam busca semântica, que corresponde registros com base no significado de uma consulta. Quando o Scout gera embeddings, buscas semânticas e híbridas requerem o [Laravel AI SDK](/docs/{{version}}/ai-sdk). Os [embeddings nativos do Typesense](#typesense-embeddings), os [embeddings nativos do Turbopuffer](#turbopuffer-configuration) e vetores de consulta pré-calculados não requerem o Laravel AI SDK.

Depois de configurar os embeddings para o motor selecionado, invoque o método `semantic` em uma consulta de busca:

```php
$articles = Article::search('staying cool in the summer')
    ->semantic()
    ->get();
```

Você pode fornecer um limiar mínimo de similaridade quando suportado pelo motor selecionado:

```php
$articles = Article::search('renewable energy storage')
    ->semantic(minSimilarity: 0.6)
    ->get();
```

Para combinar busca de texto completo e semântica, use o método `hybrid`. Seus dois primeiros argumentos controlam os pesos relativos dos resultados de texto e semânticos:

```php
$articles = Article::search('renewable energy storage')
    ->hybrid(textWeight: 1, semanticWeight: 2)
    ->get();
```

<a name="custom-indexes"></a>
#### Índices Personalizados

Ao buscar usando motores de terceiros, as consultas de busca normalmente serão realizadas no índice especificado pelo método [searchableAs](#configuring-model-indexes) do modelo. No entanto, você pode usar o método `within` para especificar um índice personalizado que deve ser buscado em seu lugar:

```php
$orders = Order::search('Star Trek')
    ->within('tv_shows_popularity_desc')
    ->get();
```

<a name="where-clauses"></a>
### Cláusulas Where

O Scout permite adicionar cláusulas "where" às suas consultas de busca. Por exemplo, verificações básicas de igualdade são úteis para restringir o escopo de consultas de busca por um ID de proprietário:

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->where('user_id', 1)->get();
```

Você também pode usar os operadores de comparação `=`, `!=`, `<`, `>`, `>=`, `<=` para construir consultas mais avançadas:

```php
Order::search('Star Trek')
  ->where('status', '=', 'completed')
  ->where('is_refunded', '!=', true)
  ->where('total_price', '>', 100)
  ->where('shipping_cost', '<', 20)
  ->where('discount_percent', '>=', 10)
  ->where('item_count', '<=', 5)
  ->get();
```

Além disso, o método `whereIn` pode ser usado para verificar se o valor de uma determinada coluna está contido no array fornecido:

```php
$orders = Order::search('Star Trek')->whereIn(
    'status', ['open', 'paid']
)->get();
```

O método `whereNotIn` verifica se o valor de uma determinada coluna não está contido no array fornecido:

```php
$orders = Order::search('Star Trek')->whereNotIn(
    'status', ['closed']
)->get();
```

> [!WARNING]
> Se sua aplicação estiver usando o Meilisearch, você deve configurar os [atributos filtráveis](#meilisearch-index-settings) da sua aplicação antes de utilizar as cláusulas "where" do Scout.

<a name="customizing-the-eloquent-results-query"></a>
#### Personalizando a Consulta de Resultados do Eloquent

Depois que o Scout recupera uma lista de modelos Eloquent correspondentes do motor de busca da sua aplicação, o Eloquent é usado para recuperar todos os modelos correspondentes por suas chaves primárias. Você pode personalizar essa consulta invocando o método `query`. O método `query` aceita uma closure que receberá a instância do construtor de consultas Eloquent como argumento:

```php
use App\Models\Order;
use Illuminate\Database\Eloquent\Builder;

$orders = Order::search('Star Trek')
    ->query(fn (Builder $query) => $query->with('invoices'))
    ->get();
```

Ao usar um motor de terceiros, esse callback é invocado depois que os modelos relevantes já foram recuperados do motor de busca, então ele não deve ser usado para "filtrar" resultados — use [cláusulas where do Scout](#where-clauses) em vez disso. No entanto, ao usar o motor de banco de dados, as restrições do método `query` são aplicadas diretamente à consulta ao banco de dados, então você também pode usá-lo para filtragem.

<a name="pagination"></a>
### Paginação

Além de recuperar uma coleção de modelos, você pode paginar seus resultados de busca usando o método `paginate`. Este método retornará uma instância de `Illuminate\Pagination\LengthAwarePaginator` exatamente como se você tivesse [paginado uma consulta Eloquent tradicional](/docs/{{version}}/pagination):

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->paginate();
```

Você pode especificar quantos modelos recuperar por página passando a quantidade como o primeiro argumento do método `paginate`:

```php
$orders = Order::search('Star Trek')->paginate(15);
```

Ao usar o motor de banco de dados, você também pode usar o método `simplePaginate`. Diferentemente de `paginate`, que recupera o número total de registros correspondentes para poder exibir números de página, `simplePaginate` apenas determina se há mais resultados além da página atual — tornando-o mais eficiente para conjuntos de dados grandes em que você só precisa de links "anterior" e "próxima".

```php
$orders = Order::search('Star Trek')->simplePaginate(15);
```

Depois de recuperar os resultados, você pode exibir os resultados e renderizar os links de página usando [Blade](/docs/{{version}}/blade) exatamente como se você tivesse paginado uma consulta Eloquent tradicional:

```html
<div class="container">
    @foreach ($orders as $order)
        {{ $order->price }}
    @endforeach
</div>

{{ $orders->links() }}
```

É claro que, se você quiser recuperar os resultados de paginação como JSON, pode retornar a instância do paginador diretamente de uma rota ou controlador:

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/orders', function (Request $request) {
    return Order::search($request->input('query'))->paginate(15);
});
```

> [!WARNING]
> Como os motores de busca não conhecem as definições de escopo global do seu modelo Eloquent, você não deve utilizar escopos globais em aplicações que utilizam a paginação do Scout. Ou você deve recriar as restrições do escopo global ao buscar via Scout.

<a name="soft-deleting"></a>
### Exclusão Temporária

Se seus modelos indexados estiverem usando [exclusão temporária](/docs/{{version}}/eloquent#soft-deleting) e você precisar buscar seus modelos excluídos temporariamente, defina a opção `soft_delete` do arquivo de configuração `config/scout.php` como `true`:

```php
'soft_delete' => true,
```

Quando essa opção de configuração é `true`, o Scout não removerá modelos excluídos temporariamente do índice de busca. Em vez disso, ele definirá um atributo oculto `__soft_deleted` no registro indexado. Em seguida, você pode usar os métodos `withTrashed` ou `onlyTrashed` para recuperar os registros excluídos temporariamente ao buscar:

```php
use App\Models\Order;

// Include trashed records when retrieving results...
$orders = Order::search('Star Trek')->withTrashed()->get();

// Only include trashed records when retrieving results...
$orders = Order::search('Star Trek')->onlyTrashed()->get();
```

> [!NOTE]
> Quando um modelo excluído temporariamente é permanentemente excluído usando `forceDelete`, o Scout o removerá do índice de busca automaticamente.

<a name="customizing-engine-searches"></a>
### Personalizando Buscas do Motor

Se você precisar realizar uma personalização avançada do comportamento de busca de um motor, pode passar uma closure como o segundo argumento do método `search`. Por exemplo, você poderia usar esse callback para adicionar dados de geolocalização às suas opções de busca antes que a consulta de busca seja passada ao Algolia:

```php
use Algolia\AlgoliaSearch\SearchIndex;
use App\Models\Order;

Order::search(
    'Star Trek',
    function (SearchIndex $algolia, string $query, array $options) {
        $options['body']['query']['bool']['filter']['geo_distance'] = [
            'distance' => '1000km',
            'location' => ['lat' => 36, 'lon' => 111],
        ];

        return $algolia->search($query, $options);
    }
)->get();
```

<a name="custom-engines"></a>
## Motores Personalizados

<a name="writing-the-engine"></a>
#### Escrevendo o Motor

Se um dos motores de busca integrados do Scout não atender às suas necessidades, você pode escrever seu próprio motor personalizado e registrá-lo no Scout. Seu motor deve estender a classe abstrata `Laravel\Scout\Engines\Engine`. Esta classe abstrata contém oito métodos que seu motor personalizado deve implementar:

```php
use Laravel\Scout\Builder;

abstract public function update($models);
abstract public function delete($models);
abstract public function search(Builder $builder);
abstract public function paginate(Builder $builder, $perPage, $page);
abstract public function mapIds($results);
abstract public function map(Builder $builder, $results, $model);
abstract public function getTotalCount($results);
abstract public function flush($model);
```

Você pode achar útil revisar as implementações desses métodos na classe `Laravel\Scout\Engines\AlgoliaEngine`. Esta classe fornecerá um bom ponto de partida para aprender como implementar cada um desses métodos no seu próprio motor.

<a name="registering-the-engine"></a>
#### Registrando o Motor

Depois de escrever seu motor personalizado, você pode registrá-lo no Scout usando o método `extend` do gerenciador de motores do Scout. O gerenciador de motores do Scout pode ser resolvido a partir do service container do Laravel. Você deve chamar o método `extend` a partir do método `boot` da sua classe `App\Providers\AppServiceProvider` ou de qualquer outro service provider usado pela sua aplicação:

```php
use App\ScoutExtensions\MySqlSearchEngine;
use Laravel\Scout\EngineManager;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    resolve(EngineManager::class)->extend('mysql', function () {
        return new MySqlSearchEngine;
    });
}
```

Depois que seu motor for registrado, você pode especificá-lo como o `driver` padrão do Scout no arquivo de configuração `config/scout.php` da sua aplicação:

```php
'driver' => 'mysql',
```
