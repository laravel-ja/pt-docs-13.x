# MongoDB

- [Introdução](#introduction)
- [Instalação](#installation)
    - [Driver do MongoDB](#mongodb-driver)
    - [Iniciando um Servidor MongoDB](#starting-a-mongodb-server)
    - [Instalando o Pacote Laravel MongoDB](#install-the-laravel-mongodb-package)
- [Configuração](#configuration)
- [Recursos](#features)

<a name="introduction"></a>
## Introdução

[MongoDB](https://www.mongodb.com/resources/products/fundamentals/why-use-mongodb) é um dos bancos de dados NoSQL orientados a documentos mais populares, utilizado por sua alta carga de escrita (útil para análises ou IoT) e alta disponibilidade (fácil de configurar replica sets com failover automático). Também é possível fazer shard do banco de dados com facilidade para escalabilidade horizontal e possui uma linguagem de consulta poderosa para realizar agregação, busca de texto ou consultas geoespaciais.

Em vez de armazenar dados em tabelas de linhas ou colunas, como nos bancos de dados SQL, cada registro em um banco de dados MongoDB é um documento descrito em BSON, uma representação binária dos dados. As aplicações podem então recuperar essas informações em formato JSON. Ele suporta uma ampla variedade de tipos de dados, incluindo documentos, arrays, documentos incorporados e dados binários.

Antes de usar o MongoDB com o Laravel, recomendamos instalar e usar o pacote `mongodb/laravel-mongodb` via Composer. O pacote `laravel-mongodb` é mantido oficialmente pelo MongoDB e, embora o MongoDB seja suportado nativamente pelo PHP por meio do driver do MongoDB, o pacote [Laravel MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/) oferece uma integração mais rica com o Eloquent e outros recursos do Laravel:

```shell
composer require mongodb/laravel-mongodb
```

<a name="installation"></a>
## Instalação

<a name="mongodb-driver"></a>
### Driver do MongoDB

Para se conectar a um banco de dados MongoDB, é necessária a extensão `mongodb` do PHP. Se você estiver desenvolvendo localmente usando o [Laravel Herd](https://herd.laravel.com) ou se tiver instalado o PHP via `php.new`, você já tem essa extensão instalada no seu sistema. No entanto, se precisar instalar a extensão manualmente, você pode fazê-lo via PECL:

```shell
pecl install mongodb
```

Como alternativa, você pode instalar a extensão usando o [PIE](https://github.com/php/pie), o instalador oficial de extensões do PHP:

```shell
pie install mongodb/mongodb-extension
```

Para mais informações sobre como instalar a extensão do MongoDB para PHP, consulte as [instruções de instalação da extensão do MongoDB para PHP](https://www.php.net/manual/en/mongodb.installation.php).

<a name="starting-a-mongodb-server"></a>
### Iniciando um Servidor MongoDB

O MongoDB Community Server pode ser usado para executar o MongoDB localmente e está disponível para instalação no Windows, macOS, Linux ou como um contêiner Docker. Para saber como instalar o MongoDB, consulte o [guia oficial de instalação do MongoDB Community](https://docs.mongodb.com/manual/administration/install-community/).

A string de conexão com o servidor MongoDB pode ser definida no seu arquivo `.env`:

```ini
MONGODB_URI="mongodb://localhost:27017"
MONGODB_DATABASE="laravel_app"
```

Para hospedar o MongoDB na nuvem, considere usar o [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
Para acessar um cluster do MongoDB Atlas localmente a partir da sua aplicação, você precisará adicionar seu próprio endereço IP à IP Access List do projeto, [nas configurações de rede do cluster](https://www.mongodb.com/docs/atlas/security/add-ip-address-to-list/).

A string de conexão com o MongoDB Atlas também pode ser definida no seu arquivo `.env`:

```ini
MONGODB_URI="mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>?retryWrites=true&w=majority"
MONGODB_DATABASE="laravel_app"
```

<a name="install-the-laravel-mongodb-package"></a>
### Instalando o Pacote Laravel MongoDB

Por fim, use o Composer para instalar o pacote Laravel MongoDB:

```shell
composer require mongodb/laravel-mongodb
```

> [!NOTE]
> A instalação desse pacote falhará se a extensão `mongodb` do PHP não estiver instalada. A configuração do PHP pode diferir entre a CLI e o servidor web, portanto, certifique-se de que a extensão esteja ativada em ambas as configurações.

<a name="configuration"></a>
## Configuração

Você pode configurar sua conexão com o MongoDB por meio do arquivo de configuração `config/database.php` da sua aplicação. Nesse arquivo, adicione uma conexão `mongodb` que utilize o driver `mongodb`:

```php
'connections' => [
    'mongodb' => [
        'driver' => 'mongodb',
        'dsn' => env('MONGODB_URI', 'mongodb://localhost:27017'),
        'database' => env('MONGODB_DATABASE', 'laravel_app'),
    ],
],
```

<a name="features"></a>
## Recursos

Depois que sua configuração estiver concluída, você pode usar o pacote `mongodb` e a conexão com o banco de dados na sua aplicação para aproveitar uma variedade de recursos poderosos:

- [Usando o Eloquent](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/eloquent-models/), os modelos podem ser armazenados em coleções do MongoDB. Além dos recursos padrão do Eloquent, o pacote Laravel MongoDB oferece recursos adicionais, como relacionamentos incorporados. O pacote também oferece acesso direto ao driver do MongoDB, que pode ser usado para executar operações como consultas raw e pipelines de agregação.
- [Escrevendo consultas complexas](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/query-builder/) usando o construtor de consultas.
- [Busca por similaridade / vetorial](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/fundamentals/vector-search/) usando embeddings vetoriais e o método Eloquent `vectorSearch`.
- O [driver de cache](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/cache/) `mongodb` é otimizado para usar recursos do MongoDB, como índices TTL, para limpar automaticamente entradas de cache expiradas.
- [Despachando e processando jobs enfileirados](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/queues/) com o driver de fila `mongodb`.
- [Armazenando arquivos no GridFS](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/filesystems/), por meio do [Adaptador GridFS para Flysystem](https://flysystem.thephpleague.com/docs/adapter/gridfs/).
- [Busca de Texto Completo](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/scout/) usando o motor Scout `mongodb`.
- A maioria dos pacotes de terceiros que usam uma conexão com o banco de dados ou o Eloquent pode ser usada com o MongoDB.

Para continuar aprendendo como usar o MongoDB e o Laravel, consulte o [Guia de Início Rápido](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/quick-start/) do MongoDB.
