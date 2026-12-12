# Busca

- [Introdução](#introduction)
    - [Busca de Texto Completo](#introduction-full-text-search)
    - [Busca Semântica / Vetorial](#introduction-semantic-vector-search)
    - [Reordenação](#introduction-reranking)
    - [Motores de Busca do Scout](#introduction-scout-search-engines)
- [Busca de Texto Completo](#full-text-search)
    - [Adicionando Índices de Texto Completo](#adding-full-text-indexes)
    - [Executando Consultas de Texto Completo](#running-full-text-queries)
- [Busca Semântica / Vetorial](#semantic-vector-search)
    - [Gerando Embeddings](#generating-embeddings)
    - [Armazenando e Indexando Vetores](#storing-and-indexing-vectors)
    - [Consultando por Similaridade](#querying-by-similarity)
- [Reordenando Resultados](#reranking-results)
- [Laravel Scout](#laravel-scout)
    - [Motor de Banco de Dados](#database-engine)
    - [Motores de Terceiros](#third-party-engines)
- [Combinando Técnicas](#combining-techniques)

<a name="introduction"></a>
## Introdução

Quase toda aplicação precisa de busca. Seja quando seus usuários estão buscando artigos relevantes em uma base de conhecimento, explorando um catálogo de produtos ou fazendo perguntas em linguagem natural sobre um conjunto de documentos, o Laravel oferece ferramentas integradas para lidar com cada um desses cenários — e você geralmente não precisa de nenhum serviço externo para isso.

A maioria das aplicações perceberá que as opções integradas baseadas no banco de dados fornecidas pelo Laravel são mais do que suficientes — serviços externos de busca só são necessários quando você precisa de recursos como filtragem por facetas ou busca geográfica em escala massiva.

<a name="introduction-full-text-search"></a>
#### Busca de Texto Completo

Quando você precisa de classificação por relevância de palavras-chave — em que o banco de dados pontua e ordena os resultados com base no quão bem eles correspondem aos termos de busca — o método do construtor de consultas `whereFullText` do Laravel aproveita índices de texto completo nativos no MariaDB, no MySQL e no PostgreSQL. A busca de texto completo entende limites de palavra e stemming, de modo que uma busca por "running" pode corresponder a registros que contêm "run". Nenhum serviço externo é necessário.

<a name="introduction-semantic-vector-search"></a>
#### Busca Semântica / Vetorial

Para uma busca semântica com tecnologia de IA que corresponde a resultados pelo *significado* em vez de palavras-chave exatas, o método do construtor de consultas `whereVectorSimilarTo` usa embeddings vetoriais armazenados no PostgreSQL com a extensão `pgvector` ou no MariaDB. Por exemplo, uma busca por "melhores vinícolas do Vale de Napa" pode exibir um artigo intitulado "Principais Vinhedos para Visitar" — mesmo que as palavras não se sobreponham. A busca vetorial requer o PostgreSQL com a extensão `pgvector` ou o MariaDB 11.7 ou posterior, bem como o [Laravel AI SDK](/docs/{{version}}/ai-sdk).

<a name="introduction-reranking"></a>
#### Reordenação

O [AI SDK](/docs/{{version}}/ai-sdk) do Laravel oferece recursos de reordenação que usam modelos de IA para reordenar qualquer conjunto de resultados pela relevância semântica em relação a uma consulta. A reordenação é especialmente poderosa como uma segunda etapa após uma etapa inicial rápida de recuperação, como a busca de texto completo — oferecendo rapidez e precisão semântica ao mesmo tempo.

<a name="introduction-scout-search-engines"></a>
#### Busca do Laravel Scout

Para aplicações que desejam uma trait `Searchable` que mantém automaticamente os índices de busca sincronizados com os modelos Eloquent, o [Laravel Scout](/docs/{{version}}/scout) oferece tanto um motor de banco de dados integrado quanto drivers para serviços de terceiros como Algolia, Meilisearch, Typesense e Turbopuffer.

<a name="full-text-search"></a>
## Busca de Texto Completo

Embora as consultas `LIKE` funcionem bem para correspondência simples de substring, elas não entendem linguagem. Uma busca `LIKE` por "running" não encontrará um registro que contém "run", e os resultados não são classificados por relevância — eles são simplesmente retornados na ordem em que o banco de dados os encontra. A busca de texto completo resolve esses dois problemas usando índices especializados que entendem limites de palavra, stemming e pontuação de relevância, permitindo que o banco de dados retorne primeiro os resultados mais relevantes.

Uma busca de texto completo rápida está integrada ao MariaDB, ao MySQL e ao PostgreSQL — nenhum serviço externo de busca é necessário. Você só precisa adicionar um índice de texto completo às colunas que deseja buscar e, em seguida, usar o método do construtor de consultas `whereFullText` para buscar nelas.

> [!WARNING]
> A busca de texto completo atualmente é compatível com MariaDB, MySQL e PostgreSQL.

<a name="adding-full-text-indexes"></a>
### Adicionando Índices de Texto Completo

Para usar a busca de texto completo, primeiro adicione um índice de texto completo às colunas que você deseja buscar. Você pode adicionar o índice a uma única coluna ou passar um array de colunas para criar um índice composto que busca em vários campos ao mesmo tempo:

```php
Schema::create('articles', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('body');
    $table->timestamps();

    $table->fullText(['title', 'body']);
});
```

No PostgreSQL, você pode especificar uma configuração de idioma para o índice, que controla como as palavras são submetidas a stemming:

```php
$table->fullText('body')->language('english');
```

Para mais informações sobre a criação de índices, consulte a [documentação de migrações](/docs/{{version}}/migrations#available-index-types).

<a name="running-full-text-queries"></a>
### Executando Consultas de Texto Completo

Depois que o índice estiver no lugar, use o método do construtor de consultas `whereFullText` para buscar nele. O Laravel gerará o SQL apropriado para o driver do seu banco de dados — por exemplo, `MATCH(...) AGAINST(...)` no MariaDB e no MySQL, e `to_tsvector(...) @@ plainto_tsquery(...)` no PostgreSQL:

```php
$articles = Article::whereFullText('body', 'web developer')->get();
```

Ao usar MariaDB e MySQL, os resultados são ordenados automaticamente pela pontuação de relevância. No PostgreSQL, `whereFullText` filtra os registros correspondentes, mas não os ordena por relevância — se você precisar de ordenação automática por relevância no PostgreSQL, considere usar o [motor de banco de dados do Scout](#database-engine), que faz isso por você.

Se você criou um índice composto de texto completo em várias colunas, pode buscar em todas elas passando o mesmo array de colunas para `whereFullText`:

```php
$articles = Article::whereFullText(
    ['title', 'body'], 'web developer'
)->get();
```

O método `orWhereFullText` pode ser usado para adicionar uma cláusula de busca de texto completo como uma condição "ou". Para detalhes completos, consulte a [documentação do construtor de consultas](/docs/{{version}}/queries#full-text-where-clauses).

<a name="semantic-vector-search"></a>
## Busca Semântica / Vetorial

A busca de texto completo depende da correspondência de palavras-chave — as palavras da consulta precisam aparecer (em alguma forma) nos dados. A busca semântica adota uma abordagem fundamentalmente diferente: ela usa embeddings vetoriais gerados por IA para representar o *significado* do texto como arrays de números e, em seguida, encontra resultados cujo significado é mais semelhante ao da consulta. Por exemplo, uma busca por "melhores vinícolas do Vale de Napa" pode exibir um artigo intitulado "Principais Vinhedos para Visitar" — mesmo que as palavras não se sobreponham de forma alguma.

O fluxo de trabalho básico da busca vetorial é: gerar um embedding (um array numérico) para cada conteúdo e armazená-lo junto com seus dados; em seguida, no momento da busca, gerar um embedding para a consulta do usuário e encontrar os embeddings armazenados mais próximos dele no espaço vetorial.

> [!NOTE]
> A busca vetorial requer o [Laravel AI SDK](/docs/{{version}}/ai-sdk) e é compatível com o PostgreSQL (requer a extensão `pgvector`), o MariaDB 11.7 ou posterior e o MongoDB (requer o [pacote Laravel MongoDB](https://laravel.com/docs/13.x/mongodb)). Todos os bancos de dados PostgreSQL no [Laravel Cloud](https://laravel.com/cloud) já têm o `pgvector` instalado.

<a name="generating-embeddings"></a>
### Gerando Embeddings

Um embedding é um array numérico de alta dimensão (normalmente centenas ou milhares de números) que representa o significado semântico de um trecho de texto. Você pode gerar embeddings para uma string usando o método `toEmbeddings` disponível na classe `Stringable` do Laravel:

```php
use Illuminate\Support\Str;

$embedding = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

Para gerar embeddings para várias entradas de uma vez — o que é mais eficiente do que gerá-los um por um, pois requer apenas uma única chamada de API ao provedor de embeddings — use a classe `Embeddings`:

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for([
    'Napa Valley has great wine.',
    'Laravel is a PHP framework.',
])->generate();

$response->embeddings; // [[0.123, 0.456, ...], [0.789, 0.012, ...]]
```

Para mais detalhes sobre como configurar provedores de embeddings, personalizar dimensões e usar cache, consulte a [documentação do AI SDK](/docs/{{version}}/ai-sdk#embeddings).

<a name="storing-and-indexing-vectors"></a>
### Armazenando e Indexando Vetores

Para armazenar embeddings vetoriais, defina uma coluna `vector` na sua migração, especificando o número de dimensões correspondente à saída do seu provedor de embeddings (por exemplo, 1536 para o modelo `text-embedding-3-small` da OpenAI). Você também deve chamar `index` na coluna para criar um índice HNSW (Hierarchical Navigable Small World), que acelera drasticamente as buscas por similaridade em grandes conjuntos de dados:

```php
Schema::ensureVectorExtensionExists();

Schema::create('documents', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('content');
    $table->vector('embedding', dimensions: 1536)->index();
    $table->timestamps();
});
```

O método `Schema::ensureVectorExtensionExists` garante que a extensão `pgvector` esteja habilitada no seu banco de dados PostgreSQL antes de criar a tabela.

No seu modelo Eloquent, use a conversão `AsVector` para que o Laravel cuide automaticamente da conversão entre arrays PHP e o formato vetorial do banco de dados:

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

Para mais detalhes sobre colunas vetoriais e índices, consulte a [documentação de migrações](/docs/{{version}}/migrations#available-column-types).

<a name="querying-by-similarity"></a>
### Consultando por Similaridade

Depois de armazenar os embeddings do seu conteúdo, você pode buscar registros semelhantes usando o método `whereVectorSimilarTo`. Este método compara o embedding fornecido com os vetores armazenados usando a similaridade de cosseno, filtra resultados abaixo do limite `minSimilarity` e ordena automaticamente os resultados por relevância — com os registros mais semelhantes primeiro. O limite deve ser um valor entre `0.0` e `1.0`, em que `1.0` significa que os vetores são idênticos:

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

Por conveniência, quando uma string simples é fornecida em vez de um array de embedding, o Laravel gerará automaticamente o embedding para você usando seu provedor de embeddings configurado. Isso significa que você pode passar a consulta de busca do usuário diretamente, sem convertê-la manualmente em um embedding antes:

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', 'best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

Para controle de nível mais baixo sobre consultas vetoriais, os métodos `whereVectorDistanceLessThan`, `selectVectorDistance` e `orderByVectorDistance` também estão disponíveis. Esses métodos permitem trabalhar diretamente com valores de distância em vez de pontuações de similaridade, selecionar a distância calculada como uma coluna nos resultados ou controlar manualmente a ordenação. Para detalhes completos, consulte a [documentação do construtor de consultas](/docs/{{version}}/queries#vector-similarity-clauses) e a [documentação do AI SDK](/docs/{{version}}/ai-sdk#querying-embeddings).

<a name="reranking-results"></a>
## Reordenando Resultados

A reordenação é uma técnica em que um modelo de IA reordena um conjunto de resultados com base na relevância semântica de cada resultado em relação a uma consulta. Ao contrário da busca vetorial, que requer que você pré-calcule e armazene embeddings, a reordenação funciona em qualquer coleção de texto — ela recebe o conteúdo bruto e a consulta como entrada e retorna os itens ordenados por relevância.

A reordenação é especialmente poderosa como uma segunda etapa após uma etapa inicial rápida de recuperação. Por exemplo, você pode usar a busca de texto completo para reduzir rapidamente milhares de registros aos 50 principais candidatos e, em seguida, usar a reordenação para colocar os resultados mais relevantes no topo. Esse padrão de "recuperar e depois reordenar" oferece rapidez e precisão semântica ao mesmo tempo.

Você pode reordenar um array de strings usando a classe `Reranking`:

```php
use Laravel\Ai\Reranking;

$response = Reranking::of([
    'Django is a Python web framework.',
    'Laravel is a PHP web application framework.',
    'React is a JavaScript library for building user interfaces.',
])->rerank('PHP frameworks');

$response->first()->document; // "Laravel is a PHP web application framework."
```

As coleções do Laravel também têm uma macro `rerank` que aceita um nome de campo (ou uma closure) e uma consulta, facilitando a reordenação de resultados do Eloquent:

```php
$articles = Article::all()
    ->rerank('body', 'Laravel tutorials');
```

Para detalhes completos sobre como configurar provedores de reordenação e as opções disponíveis, consulte a [documentação do AI SDK](/docs/{{version}}/ai-sdk#reranking).

<a name="laravel-scout"></a>
## Laravel Scout

As técnicas de busca descritas acima são todos métodos do construtor de consultas que você chama diretamente no seu código. O [Laravel Scout](/docs/{{version}}/scout) adota uma abordagem diferente: ele fornece uma trait `Searchable` que você adiciona aos seus modelos Eloquent, e o Scout mantém automaticamente seus índices de busca sincronizados à medida que os registros são criados, atualizados e excluídos. Isso é particularmente conveniente quando você deseja que seus modelos estejam sempre pesquisáveis sem gerenciar manualmente as atualizações dos índices.

<a name="database-engine"></a>
### Motor de Banco de Dados

O motor de banco de dados integrado do Scout executa buscas de texto completo e `LIKE` no seu banco de dados existente — nenhum serviço externo ou infraestrutura extra é necessário. Basta adicionar a trait `Searchable` ao seu modelo e definir um método `toSearchableArray` que retorna as colunas que você deseja que sejam pesquisáveis.

Você pode usar atributos PHP para controlar a estratégia de busca de cada coluna. `SearchUsingFullText` usará o índice de texto completo do seu banco de dados, `SearchUsingPrefix` corresponderá apenas a partir do início da string (`example%`), e qualquer coluna sem um atributo usa uma estratégia `LIKE` padrão com curingas em ambos os lados (`%example%`):

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;
use Laravel\Scout\Searchable;

class Article extends Model
{
    use Searchable;

    #[SearchUsingPrefix(['id'])]
    #[SearchUsingFullText(['title', 'body'])]
    public function toSearchableArray(): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'body' => $this->body,
        ];
    }
}
```

> [!WARNING]
> Antes de especificar que uma coluna deve usar restrições de consulta de texto completo, certifique-se de que a coluna tenha sido associada a um [índice de texto completo](/docs/{{version}}/migrations#available-index-types).

Depois que a trait for adicionada, você pode buscar no seu modelo usando o método `search` do Scout. O motor de banco de dados do Scout ordenará automaticamente os resultados por relevância, mesmo no PostgreSQL:

```php
$articles = Article::search('Laravel')->get();
```

O motor de banco de dados é uma ótima escolha quando suas necessidades de busca são moderadas e você deseja a conveniência da sincronização automática de índices do Scout sem implantar um serviço externo. Ele atende bem aos casos de uso de busca mais comuns, incluindo filtragem, paginação e tratamento de registros excluídos temporariamente. Para detalhes completos, consulte a [documentação do Scout](/docs/{{version}}/scout#database-engine).

No PostgreSQL, o Scout também é compatível com [busca de texto completo ponderada e tolerância a erros de digitação](/docs/{{version}}/scout#postgresql-full-text-search) usando colunas `tsvector` armazenadas e a extensão `pg_trgm`.

<a name="third-party-engines"></a>
### Motores de Terceiros

O Scout também é compatível com motores de busca de terceiros, como [Algolia](https://www.algolia.com/), [Meilisearch](https://www.meilisearch.com) e [Typesense](https://typesense.org). Esses serviços dedicados de busca oferecem recursos avançados como tolerância a erros de digitação, filtragem por facetas, busca geográfica e regras de classificação personalizadas — recursos que se tornam importantes em escala muito grande ou quando você precisa de uma experiência altamente refinada de busca conforme você digita.

Como o Scout fornece uma API unificada em todos os seus drivers, mudar do motor de banco de dados para um motor de terceiros posteriormente requer alterações mínimas no código. Você pode começar com o motor de banco de dados e migrar para um serviço de terceiros somente se as necessidades da sua aplicação superarem o que o banco de dados pode oferecer.

Para detalhes completos sobre como configurar motores de terceiros, consulte a [documentação do Scout](/docs/{{version}}/scout).

> [!NOTE]
> Muitas aplicações nunca precisam de um mecanismo de busca externo. As técnicas integradas descritas nesta página cobrem a grande maioria dos casos de uso.

<a name="combining-techniques"></a>
## Combinando Técnicas

As técnicas de busca descritas nesta página não são mutuamente exclusivas — combiná-las geralmente produz os melhores resultados. Aqui estão dois padrões comuns que demonstram como essas ferramentas funcionam juntas.

**Recuperação de Texto Completo + Reordenação**

Use a busca de texto completo para reduzir rapidamente um grande conjunto de dados a um conjunto de candidatos e, em seguida, aplique a reordenação para ordenar esses candidatos por relevância semântica. Isso oferece a rapidez da busca de texto completo nativa do banco de dados com a precisão da pontuação de relevância com tecnologia de IA:

```php
$articles = Article::query()
    ->whereFullText('body', $request->input('query'))
    ->limit(50)
    ->get()
    ->rerank('body', $request->input('query'), limit: 10);
```

**Busca Vetorial + Filtros Tradicionais**

Combine a similaridade vetorial com cláusulas `where` padrão para restringir a busca semântica a um subconjunto de registros. Isso é útil quando você deseja uma busca baseada em significado, mas precisa restringir os resultados por proprietário, categoria ou qualquer outro atributo:

```php
$documents = Document::query()
    ->where('team_id', $user->team_id)
    ->whereVectorSimilarTo('embedding', $request->input('query'))
    ->limit(10)
    ->get();
```
