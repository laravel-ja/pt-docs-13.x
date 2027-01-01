# Armazenamento de Arquivos

- [Introdução](#introduction)
- [Configuração](#configuration)
    - [O Driver Local](#the-local-driver)
    - [O Disco Público](#the-public-disk)
    - [Pré-requisitos do Driver](#driver-prerequisites)
    - [Filesystems com Escopo, Somente Leitura e Read-Through](#scoped-and-read-only-filesystems)
    - [Filesystems Compatíveis com Amazon S3](#amazon-s3-compatible-filesystems)
- [Obtendo Instâncias de Disco](#obtaining-disk-instances)
    - [Discos Sob Demanda](#on-demand-disks)
- [Recuperando Arquivos](#retrieving-files)
    - [Baixando Arquivos](#downloading-files)
    - [URLs de Arquivos](#file-urls)
    - [URLs Temporárias](#temporary-urls)
    - [Metadados do Arquivo](#file-metadata)
- [Armazenando Arquivos](#storing-files)
    - [Adicionando Conteúdo no Início e no Fim de Arquivos](#prepending-appending-to-files)
    - [Copiando e Movendo Arquivos](#copying-moving-files)
    - [Streaming Automático](#automatic-streaming)
    - [Uploads de Arquivos](#file-uploads)
    - [Visibilidade do Arquivo](#file-visibility)
    - [Manipulação de Imagens](#image-manipulation)
- [Excluindo Arquivos](#deleting-files)
- [Diretórios](#directories)
- [Testes](#testing)
- [Filesystems Personalizados](#custom-filesystems)

<a name="introduction"></a>
## Introdução

O Laravel fornece uma poderosa abstração de filesystem graças ao maravilhoso pacote PHP [Flysystem](https://github.com/thephpleague/flysystem) de Frank de Jonge. A integração do Laravel com o Flysystem fornece drivers simples para trabalhar com filesystems locais, SFTP e Amazon S3. Melhor ainda: é incrivelmente simples alternar entre essas opções de armazenamento entre sua máquina de desenvolvimento local e o servidor de produção, pois a API permanece a mesma para cada sistema.

<a name="configuration"></a>
## Configuração

O arquivo de configuração de filesystem do Laravel está localizado em `config/filesystems.php`. Dentro desse arquivo, você pode configurar todos os seus "discos" de filesystem. Cada disco representa um driver de armazenamento específico e um local de armazenamento. Configurações de exemplo para cada driver suportado estão incluídas no arquivo de configuração para que você possa modificar a configuração de acordo com suas preferências de armazenamento e credenciais.

O driver `local` interage com arquivos armazenados localmente no servidor que executa a aplicação Laravel, enquanto o driver de armazenamento `sftp` é usado para FTP baseado em chave SSH. O driver `s3` é usado para gravar no serviço de armazenamento em nuvem S3 da Amazon.

> [!NOTE]
> Você pode configurar quantos discos quiser e pode até mesmo ter vários discos que usam o mesmo driver.

<a name="the-local-driver"></a>
### O Driver Local

Ao usar o driver `local`, todas as operações de arquivo são relativas ao diretório `root` definido no seu arquivo de configuração `filesystems`. Por padrão, esse valor é definido como o diretório `storage/app/private`. Portanto, o método a seguir gravaria em `storage/app/private/example.txt`:

```php
use Illuminate\Support\Facades\Storage;

Storage::disk('local')->put('example.txt', 'Contents');
```

<a name="the-public-disk"></a>
### O Disco Público

O disco `public` incluído no arquivo de configuração `filesystems` da sua aplicação destina-se a arquivos que serão acessíveis publicamente. Por padrão, o disco `public` usa o driver `local` e armazena seus arquivos em `storage/app/public`.

Se o seu disco `public` usa o driver `local` e você quer tornar esses arquivos acessíveis pela web, você deve criar um link simbólico do diretório de origem `storage/app/public` para o diretório de destino `public/storage`:

Para criar o link simbólico, você pode usar o comando Artisan `storage:link`:

```shell
php artisan storage:link
```

Depois que um arquivo foi armazenado e o link simbólico foi criado, você pode criar uma URL para os arquivos usando a função auxiliar `asset`:

```php
echo asset('storage/file.txt');
```

Você pode configurar links simbólicos adicionais no seu arquivo de configuração `filesystems`. Cada um dos links configurados será criado quando você executar o comando `storage:link`:

```php
'links' => [
    public_path('storage') => storage_path('app/public'),
    public_path('images') => storage_path('app/images'),
],
```

O comando `storage:unlink` pode ser usado para remover seus links simbólicos configurados:

```shell
php artisan storage:unlink
```

<a name="driver-prerequisites"></a>
### Pré-requisitos do Driver

<a name="s3-driver-configuration"></a>
#### Configuração do Driver S3

Antes de usar o driver S3, você precisará instalar o pacote Flysystem S3 por meio do gerenciador de pacotes Composer:

```shell
composer require league/flysystem-aws-s3-v3 "^3.0" --with-all-dependencies
```

Um array de configuração de disco S3 está localizado no seu arquivo de configuração `config/filesystems.php`. Normalmente, você deve configurar suas informações e credenciais do S3 usando as seguintes variáveis de ambiente, às quais o arquivo de configuração `config/filesystems.php` faz referência:

```ini
AWS_ACCESS_KEY_ID=<your-key-id>
AWS_SECRET_ACCESS_KEY=<your-secret-access-key>
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=<your-bucket-name>
AWS_USE_PATH_STYLE_ENDPOINT=false
```

Para facilitar, essas variáveis de ambiente correspondem à convenção de nomenclatura usada pela CLI da AWS.

<a name="ftp-driver-configuration"></a>
#### Configuração do Driver FTP

Antes de usar o driver FTP, você precisará instalar o pacote Flysystem FTP por meio do gerenciador de pacotes Composer:

```shell
composer require league/flysystem-ftp "^3.0"
```

As integrações do Flysystem do Laravel funcionam muito bem com FTP; no entanto, uma configuração de exemplo não está incluída no arquivo de configuração `config/filesystems.php` padrão do framework. Se você precisar configurar um filesystem FTP, pode usar o exemplo de configuração abaixo:

```php
'ftp' => [
    'driver' => 'ftp',
    'host' => env('FTP_HOST'),
    'username' => env('FTP_USERNAME'),
    'password' => env('FTP_PASSWORD'),

    // Optional FTP Settings...
    // 'port' => env('FTP_PORT', 21),
    // 'root' => env('FTP_ROOT'),
    // 'passive' => true,
    // 'ssl' => true,
    // 'timeout' => 30,
],
```

<a name="sftp-driver-configuration"></a>
#### Configuração do Driver SFTP

Antes de usar o driver SFTP, você precisará instalar o pacote Flysystem SFTP por meio do gerenciador de pacotes Composer:

```shell
composer require league/flysystem-sftp-v3 "^3.0"
```

As integrações do Flysystem do Laravel funcionam muito bem com SFTP; no entanto, uma configuração de exemplo não está incluída no arquivo de configuração `config/filesystems.php` padrão do framework. Se você precisar configurar um filesystem SFTP, pode usar o exemplo de configuração abaixo:

```php
'sftp' => [
    'driver' => 'sftp',
    'host' => env('SFTP_HOST'),

    // Configurações para autenticação básica
    'username' => env('SFTP_USERNAME'),
    'password' => env('SFTP_PASSWORD'),

    // Settings for SSH key-based authentication with encryption password...
    'privateKey' => env('SFTP_PRIVATE_KEY'),
    'passphrase' => env('SFTP_PASSPHRASE'),

    // Configurações para permissões de arquivo / diretório
    'visibility' => 'private', // `private` = 0600, `public` = 0644
    'directory_visibility' => 'private', // `private` = 0700, `public` = 0755

    // Optional SFTP Settings...
    // 'hostFingerprint' => env('SFTP_HOST_FINGERPRINT'),
    // 'maxTries' => 4,
    // 'passphrase' => env('SFTP_PASSPHRASE'),
    // 'port' => (int) env('SFTP_PORT', 22),
    // 'root' => env('SFTP_ROOT', ''),
    // 'timeout' => 30,
    // 'useAgent' => true,
],
```

<a name="scoped-and-read-only-filesystems"></a>
### Filesystems com Escopo, Somente Leitura e Read-Through

Discos com escopo permitem definir um filesystem em que todos os caminhos são prefixados automaticamente com um determinado prefixo de caminho. Antes de criar um disco de filesystem com escopo, você precisará instalar um pacote Flysystem adicional por meio do gerenciador de pacotes Composer:

```shell
composer require league/flysystem-path-prefixing "^3.0"
```

Você pode criar uma instância com escopo de caminho de qualquer disco de filesystem existente definindo um disco que utiliza o driver `scoped`. Por exemplo, você pode criar um disco que limita o escopo do seu disco `s3` existente a um prefixo de caminho específico; então, toda operação de arquivo usando seu disco com escopo utilizará o prefixo especificado:

```php
's3-videos' => [
    'driver' => 'scoped',
    'disk' => 's3',
    'prefix' => 'path/to/videos',
],
```

"Discos somente leitura" ("read-only") permitem criar discos de filesystem que não permitem operações de escrita. Antes de usar a opção de configuração `read-only`, você precisará instalar um pacote Flysystem adicional por meio do gerenciador de pacotes Composer:

```shell
composer require league/flysystem-read-only "^3.0"
```

Em seguida, você pode incluir a opção de configuração `read-only` em um ou mais arrays de configuração dos seus discos:

```php
's3-videos' => [
    'driver' => 's3',
    // ...
    'read-only' => true,
],
```

Discos read-through permitem migrar arquivos entre discos sem tempo de inatividade. Ao ler um arquivo, o Laravel verifica primeiro o disco primário. Se o arquivo existir apenas no disco de fallback, o Laravel lê o arquivo do disco de fallback e o copia para o disco primário, para solicitações futuras:

```php
'assets' => [
    'driver' => 'read-through',
    'primary' => 's3',
    'fallback' => 'legacy-s3',
],
```

Escritas e listagens de diretório têm como destino o disco primário. Verificações de existência de arquivo e de metadados usam qualquer um dos discos, sem copiar arquivos para o disco primário. Se a cópia de um arquivo do fallback para o disco primário falhar, a leitura ainda será bem-sucedida por padrão. Para lançar uma exceção, em vez disso, defina a opção de configuração `throw_on_promotion_failure` como `true`.

<a name="amazon-s3-compatible-filesystems"></a>
### Filesystems Compatíveis com Amazon S3

Por padrão, o arquivo de configuração `filesystems` da sua aplicação contém uma configuração de disco para o disco `s3`. Além de usar esse disco para interagir com o [Amazon S3](https://aws.amazon.com/s3/), você pode usá-lo para interagir com qualquer serviço de armazenamento de arquivos compatível com S3, como [RustFS](https://github.com/rustfs/rustfs), [DigitalOcean Spaces](https://www.digitalocean.com/products/spaces/), [Vultr Object Storage](https://www.vultr.com/products/object-storage/), [Cloudflare R2](https://www.cloudflare.com/developer-platform/products/r2/) ou [Hetzner Cloud Storage](https://www.hetzner.com/storage/object-storage/).

Normalmente, depois de atualizar as credenciais do disco para corresponder às credenciais do serviço que você planeja usar, você só precisa atualizar o valor da opção de configuração `endpoint`. Esse valor é normalmente definido por meio da variável de ambiente `AWS_ENDPOINT`:

```php
'endpoint' => env('AWS_ENDPOINT', 'https://rustfs:9000'),
```

<a name="obtaining-disk-instances"></a>
## Obtendo Instâncias de Disco

A facade `Storage` pode ser usada para interagir com qualquer um dos seus discos configurados. Por exemplo, você pode usar o método `put` na facade para armazenar um avatar no disco padrão. Se você chamar métodos na facade `Storage` sem chamar primeiro o método `disk`, o método será automaticamente direcionado ao disco padrão:

```php
use Illuminate\Support\Facades\Storage;

Storage::put('avatars/1', $content);
```

Se sua aplicação interage com vários discos, você pode usar o método `disk` na facade `Storage` para trabalhar com arquivos em um disco específico:

```php
Storage::disk('s3')->put('avatars/1', $content);
```

<a name="on-demand-disks"></a>
### Discos Sob Demanda

Às vezes, você pode querer criar um disco em tempo de execução usando uma determinada configuração, sem que essa configuração esteja realmente presente no arquivo de configuração `filesystems` da sua aplicação. Para isso, você pode passar um array de configuração para o método `build` da facade `Storage`:

```php
use Illuminate\Support\Facades\Storage;

$disk = Storage::build([
    'driver' => 'local',
    'root' => '/path/to/root',
]);

$disk->put('image.jpg', $content);
```

<a name="retrieving-files"></a>
## Recuperando Arquivos

O método `get` pode ser usado para recuperar o conteúdo de um arquivo. O método retornará o conteúdo bruto do arquivo como uma string. Lembre-se: todos os caminhos de arquivo devem ser especificados em relação ao local "root" do disco:

```php
$contents = Storage::get('file.jpg');
```

Se o arquivo que você está recuperando contém JSON, você pode usar o método `json` para recuperar o arquivo e decodificar seu conteúdo:

```php
$orders = Storage::json('orders.json');
```

O método `exists` pode ser usado para determinar se um arquivo existe no disco:

```php
if (Storage::disk('s3')->exists('file.jpg')) {
    // ...
}
```

O método `missing` pode ser usado para determinar se um arquivo está ausente do disco:

```php
if (Storage::disk('s3')->missing('file.jpg')) {
    // ...
}
```

<a name="downloading-files"></a>
### Baixando Arquivos

O método `download` pode ser usado para gerar uma resposta que força o navegador do usuário a baixar o arquivo no caminho fornecido. O método `download` aceita um nome de arquivo como segundo argumento do método, o que determinará o nome de arquivo exibido ao usuário que está baixando o arquivo. Por fim, você pode passar um array de cabeçalhos HTTP como terceiro argumento do método:

```php
return Storage::download('file.jpg');

return Storage::download('file.jpg', $name, $headers);
```

<a name="file-urls"></a>
### URLs de Arquivos

Você pode usar o método `url` para obter a URL de um determinado arquivo. Se você estiver usando o driver `local`, isso normalmente apenas adicionará `/storage` ao início do caminho fornecido e retornará uma URL relativa para o arquivo. Se você estiver usando o driver `s3`, a URL remota totalmente qualificada será retornada:

```php
use Illuminate\Support\Facades\Storage;

$url = Storage::url('file.jpg');
```

Ao usar o driver `local`, todos os arquivos que devem ser acessíveis publicamente devem ser colocados no diretório `storage/app/public`. Além disso, você deve [criar um link simbólico](#the-public-disk) em `public/storage`, que aponta para o diretório `storage/app/public`.

> [!WARNING]
> Ao usar o driver `local`, o valor retornado por `url` não é codificado em URL. Por esse motivo, recomendamos sempre armazenar seus arquivos usando nomes que gerem URLs válidas.

<a name="url-host-customization"></a>
#### Personalização do Host da URL

Se você quiser modificar o host das URLs geradas usando a facade `Storage`, pode adicionar ou alterar a opção `url` no array de configuração do disco:

```php
'public' => [
    'driver' => 'local',
    'root' => storage_path('app/public'),
    'url' => env('APP_URL').'/storage',
    'visibility' => 'public',
    'throw' => false,
],
```

<a name="temporary-urls"></a>
### URLs Temporárias

Usando o método `temporaryUrl`, você pode criar URLs temporárias para arquivos armazenados usando os drivers `local` e `s3`. Esse método aceita um caminho e uma instância `DateTime` que especifica quando a URL deve expirar:

```php
use Illuminate\Support\Facades\Storage;

$url = Storage::temporaryUrl(
    'file.jpg', now()->plus(minutes: 5)
);
```

<a name="enabling-local-temporary-urls"></a>
#### Habilitando URLs Temporárias Locais

Se você começou a desenvolver sua aplicação antes que o suporte a URLs temporárias fosse introduzido no driver `local`, pode ser necessário habilitar as URLs temporárias locais. Para isso, adicione a opção `serve` ao array de configuração do seu disco `local` dentro do arquivo de configuração `config/filesystems.php`:

```php
'local' => [
    'driver' => 'local',
    'root' => storage_path('app/private'),
    'serve' => true, // [tl! add]
    'throw' => false,
],
```

<a name="s3-request-parameters"></a>
#### Parâmetros de Requisição S3

Se você precisar especificar [parâmetros de requisição S3](https://docs.aws.amazon.com/AmazonS3/latest/API/RESTObjectGET.html#RESTObjectGET-requests) adicionais, pode passar o array de parâmetros de requisição como terceiro argumento do método `temporaryUrl`:

```php
$url = Storage::temporaryUrl(
    'file.jpg',
    now()->plus(minutes: 5),
    [
        'ResponseContentType' => 'application/octet-stream',
        'ResponseContentDisposition' => 'attachment; filename=file2.jpg',
    ]
);
```

<a name="customizing-temporary-urls"></a>
#### Personalizando URLs Temporárias

Se você precisar personalizar como as URLs temporárias são criadas para um disco de armazenamento específico, pode usar o método `buildTemporaryUrlsUsing`. Por exemplo, isso pode ser útil se você tiver um controlador que permite baixar arquivos armazenados por meio de um disco que normalmente não oferece suporte a URLs temporárias. Normalmente, esse método deve ser chamado a partir do método `boot` de um service provider:

```php
<?php

namespace App\Providers;

use DateTime;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Facades\URL;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        Storage::disk('local')->buildTemporaryUrlsUsing(
            function (string $path, DateTime $expiration, array $options) {
                return URL::temporarySignedRoute(
                    'files.download',
                    $expiration,
                    array_merge($options, ['path' => $path])
                );
            }
        );
    }
}
```

<a name="temporary-upload-urls"></a>
#### URLs Temporárias de Upload

> [!WARNING]
> A capacidade de gerar URLs temporárias de upload é suportada apenas pelos drivers `s3` e `local`.

Se você precisar gerar uma URL temporária que possa ser usada para enviar um arquivo diretamente da sua aplicação do lado do cliente, pode usar o método `temporaryUploadUrl`. Esse método aceita um caminho e uma instância `DateTime` que especifica quando a URL deve expirar. O método `temporaryUploadUrl` retorna um array associativo que pode ser desestruturado na URL de upload e nos cabeçalhos que devem ser incluídos na requisição de upload:

```php
use Illuminate\Support\Facades\Storage;

['url' => $url, 'headers' => $headers] = Storage::temporaryUploadUrl(
    'file.jpg', now()->plus(minutes: 5)
);
```

Este método é útil principalmente em ambientes serverless que exigem que a aplicação do lado do cliente envie arquivos diretamente para um sistema de armazenamento em nuvem, como o Amazon S3.

<a name="file-metadata"></a>
### Metadados do Arquivo

Além de ler e gravar arquivos, o Laravel também pode fornecer informações sobre os próprios arquivos. Por exemplo, o método `size` pode ser usado para obter o tamanho de um arquivo em bytes:

```php
use Illuminate\Support\Facades\Storage;

$size = Storage::size('file.jpg');
```

O método `lastModified` retorna o timestamp UNIX da última modificação do arquivo:

```php
$time = Storage::lastModified('file.jpg');
```

O tipo MIME de um determinado arquivo pode ser obtido por meio do método `mimeType`:

```php
$mime = Storage::mimeType('file.jpg');
```

<a name="file-paths"></a>
#### Caminhos de Arquivo

Você pode usar o método `path` para obter o caminho de um determinado arquivo. Se você estiver usando o driver `local`, isso retornará o caminho absoluto para o arquivo. Se você estiver usando o driver `s3`, esse método retornará o caminho relativo para o arquivo no bucket S3:

```php
use Illuminate\Support\Facades\Storage;

$path = Storage::path('file.jpg');
```

<a name="storing-files"></a>
## Armazenando Arquivos

O método `put` pode ser usado para armazenar o conteúdo de um arquivo em um disco. Você também pode passar um `resource` PHP para o método `put`, que usará o suporte a stream subjacente do Flysystem. Lembre-se: todos os caminhos de arquivo devem ser especificados em relação ao local "root" configurado para o disco:

```php
use Illuminate\Support\Facades\Storage;

Storage::put('file.jpg', $contents);

Storage::put('file.jpg', $resource);
```

<a name="failed-writes"></a>
#### Escritas com Falha

Se o método `put` (ou outras operações de "escrita") não conseguir gravar o arquivo no disco, `false` será retornado:

```php
if (! Storage::put('file.jpg', $contents)) {
    // The file could not be written to disk...
}
```

Se desejar, você pode definir a opção `throw` dentro do array de configuração do disco de filesystem. Quando essa opção é definida como `true`, métodos de "escrita" como `put` lançarão uma instância de `League\Flysystem\UnableToWriteFile` quando operações de escrita falharem:

```php
'public' => [
    'driver' => 'local',
    // ...
    'throw' => true,
],
```

Como alternativa, você pode definir a opção `report` dentro do array de configuração do disco de filesystem. Quando essa opção é definida como `true`, o Laravel registrará a exceção subjacente usando o manipulador de exceções da sua aplicação quando uma operação de "escrita" falhar, sem lançar a exceção nem afetar o valor de retorno da operação de escrita:

```php
'public' => [
    'driver' => 'local',
    // ...
    'report' => true,
],
```

Se nenhuma das opções `throw` ou `report` estiver definida, o disco retornará silenciosamente `false` em caso de falha, e a exceção subjacente não será lançada nem registrada.

<a name="prepending-appending-to-files"></a>
### Adicionando Conteúdo no Início e no Fim de Arquivos

Os métodos `prepend` e `append` permitem gravar no início ou no fim de um arquivo:

```php
Storage::prepend('file.log', 'Prepended Text');

Storage::append('file.log', 'Appended Text');
```

<a name="copying-moving-files"></a>
### Copiando e Movendo Arquivos

O método `copy` pode ser usado para copiar um arquivo existente para um novo local no disco, enquanto o método `move` pode ser usado para renomear ou mover um arquivo existente para um novo local:

```php
Storage::copy('old/file.jpg', 'new/file.jpg');

Storage::move('old/file.jpg', 'new/file.jpg');
```

Você pode usar os métodos `copyToDisk` e `moveToDisk` para copiar ou mover um arquivo para outro disco. O caminho do arquivo de origem será usado no disco de destino, a menos que você forneça um terceiro argumento:

```php
Storage::disk('local')->copyToDisk('s3', 'reports/report.csv');

Storage::disk('local')->moveToDisk(
    's3', 'reports/report.csv', 'archive/report.csv'
);
```

Se você precisar especificar a [visibilidade](#file-visibility) ou opções específicas do driver, como o cabeçalho `CacheControl` do S3, para o arquivo no disco de destino, pode passá-las como quarto argumento. Você pode fornecer uma string para especificar apenas a visibilidade ou um array de opções:

```php
Storage::disk('local')->moveToDisk('s3', 'tmp/avatar.jpg', 'avatars/1.jpg', 'public');

Storage::disk('local')->copyToDisk('s3', 'tmp/report.pdf', 'reports/report.pdf', [
    'visibility' => 'private',
    'CacheControl' => 'max-age=31536000',
]);
```

<a name="automatic-streaming"></a>
### Streaming Automático

Fazer streaming de arquivos para o armazenamento reduz significativamente o uso de memória. Se você quiser que o Laravel gerencie automaticamente o streaming de um determinado arquivo para o seu local de armazenamento, pode usar o método `putFile` ou `putFileAs`. Esse método aceita uma instância `Illuminate\Http\File` ou `Illuminate\Http\UploadedFile` e transmitirá automaticamente o arquivo para o local desejado:

```php
use Illuminate\Http\File;
use Illuminate\Support\Facades\Storage;

// Gere automaticamente um ID exclusivo para o nome do arquivo
$path = Storage::putFile('photos', new File('/path/to/photo'));

// Especifique manualmente um nome de arquivo
$path = Storage::putFileAs('photos', new File('/path/to/photo'), 'photo.jpg');
```

Há alguns pontos importantes a observar sobre o método `putFile`. Observe que especificamos apenas um nome de diretório, e não um nome de arquivo. Por padrão, o método `putFile` gerará um ID exclusivo para servir como nome de arquivo. A extensão do arquivo será determinada examinando o tipo MIME do arquivo. O caminho para o arquivo será retornado pelo método `putFile`, para que você possa armazenar o caminho, incluindo o nome de arquivo gerado, no seu banco de dados.

Os métodos `putFile` e `putFileAs` também aceitam um argumento para especificar a "visibilidade" do arquivo armazenado. Isso é especialmente útil se você estiver armazenando o arquivo em um disco em nuvem, como o Amazon S3, e quiser que o arquivo seja acessível publicamente por meio de URLs geradas:

```php
Storage::putFile('photos', new File('/path/to/photo'), 'public');
```

<a name="file-uploads"></a>
### Uploads de Arquivos

Em aplicações web, um dos casos de uso mais comuns para armazenar arquivos é armazenar arquivos enviados pelo usuário, como fotos e documentos. O Laravel facilita muito o armazenamento de arquivos enviados usando o método `store` em uma instância de arquivo enviado. Chame o método `store` com o caminho no qual você deseja armazenar o arquivo enviado:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class UserAvatarController extends Controller
{
    /**
     * Update the avatar for the user.
     */
    public function update(Request $request): string
    {
        $path = $request->file('avatar')->store('avatars');

        return $path;
    }
}
```

Há alguns pontos importantes a observar sobre este exemplo. Observe que especificamos apenas um nome de diretório, e não um nome de arquivo. Por padrão, o método `store` gerará um ID exclusivo para servir como nome de arquivo. A extensão do arquivo será determinada examinando o tipo MIME do arquivo. O caminho para o arquivo será retornado pelo método `store`, para que você possa armazenar o caminho, incluindo o nome de arquivo gerado, no seu banco de dados.

Você também pode chamar o método `putFile` na facade `Storage` para executar a mesma operação de armazenamento de arquivo do exemplo acima:

```php
$path = Storage::putFile('avatars', $request->file('avatar'));
```

<a name="specifying-a-file-name"></a>
#### Especificando um Nome de Arquivo

Se você não quiser que um nome de arquivo seja atribuído automaticamente ao seu arquivo armazenado, pode usar o método `storeAs`, que recebe o caminho, o nome do arquivo e o disco (opcional) como argumentos:

```php
$path = $request->file('avatar')->storeAs(
    'avatars', $request->user()->id
);
```

Você também pode usar o método `putFileAs` na facade `Storage`, que executará a mesma operação de armazenamento de arquivo do exemplo acima:

```php
$path = Storage::putFileAs(
    'avatars', $request->file('avatar'), $request->user()->id
);
```

> [!WARNING]
> Nunca deduza o argumento do nome de arquivo de `storeAs` ou `putFileAs` a partir de uma entrada fornecida pelo usuário. Um invasor poderia fornecer um nome como `shell.php`, fazendo com que o arquivo armazenado fosse executado como PHP se estiver acessível pela web. Use `hashName()` ou um identificador gerado pelo sistema para o nome do arquivo armazenado e persista o nome original separadamente, se precisar exibi-lo.

> [!WARNING]
> Caracteres não imprimíveis e caracteres Unicode inválidos serão removidos automaticamente dos caminhos de arquivo. Portanto, você deve sanitizar seus caminhos de arquivo antes de passá-los para os métodos de armazenamento de arquivos do Laravel. Os caminhos de arquivo são normalizados usando o método `League\Flysystem\WhitespacePathNormalizer::normalizePath`.

<a name="specifying-a-disk"></a>
#### Especificando um Disco

Por padrão, o método `store` desse arquivo enviado usará o seu disco padrão. Se você quiser especificar outro disco, passe o nome do disco como segundo argumento do método `store`:

```php
$path = $request->file('avatar')->store(
    'avatars/'.$request->user()->id, 's3'
);
```

Se você estiver usando o método `storeAs`, pode passar o nome do disco como terceiro argumento do método:

```php
$path = $request->file('avatar')->storeAs(
    'avatars',
    $request->user()->id,
    's3'
);
```

<a name="other-uploaded-file-information"></a>
#### Outras Informações sobre Arquivos Enviados

Se você quiser obter o nome e a extensão originais do arquivo enviado, pode fazê-lo usando os métodos `getClientOriginalName` e `getClientOriginalExtension`:

```php
$file = $request->file('avatar');

$name = $file->getClientOriginalName();
$extension = $file->getClientOriginalExtension();
```

No entanto, tenha em mente que os métodos `getClientOriginalName` e `getClientOriginalExtension` são considerados inseguros, pois o nome do arquivo e a extensão podem ser adulterados por um usuário malicioso. Por esse motivo, geralmente você deve preferir os métodos `hashName` e `extension` para obter um nome e uma extensão para o upload de arquivo em questão:

```php
$file = $request->file('avatar');

$name = $file->hashName(); // Gere um nome exclusivo e aleatório
$extension = $file->extension(); // Determine a extensão do arquivo com base no tipo MIME do arquivo
```

<a name="file-visibility"></a>
### Visibilidade do Arquivo

Na integração do Flysystem do Laravel, "visibilidade" é uma abstração das permissões de arquivo em várias plataformas. Os arquivos podem ser declarados como `public` ou `private`. Quando um arquivo é declarado `public`, você está indicando que o arquivo deve, em geral, ser acessível a outras pessoas. Por exemplo, ao usar o driver S3, você pode recuperar URLs de arquivos `public`.

Você pode definir a visibilidade ao gravar o arquivo por meio do método `put`:

```php
use Illuminate\Support\Facades\Storage;

Storage::put('file.jpg', $contents, 'public');
```

Se o arquivo já tiver sido armazenado, sua visibilidade pode ser recuperada e definida por meio dos métodos `getVisibility` e `setVisibility`:

```php
$visibility = Storage::getVisibility('file.jpg');

Storage::setVisibility('file.jpg', 'public');
```

Ao interagir com arquivos enviados, você pode usar os métodos `storePublicly` e `storePubliclyAs` para armazenar o arquivo enviado com visibilidade `public`:

```php
$path = $request->file('avatar')->storePublicly('avatars', 's3');

$path = $request->file('avatar')->storePubliclyAs(
    'avatars',
    $request->user()->id,
    's3'
);
```

<a name="image-manipulation"></a>
### Manipulação de Imagens

Se você precisar redimensionar, recortar ou converter uma imagem enviada antes de armazená-la, pode usar os [recursos de manipulação de imagens](/docs/{{version}}/images) do Laravel:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->toWebp()
    ->storePublicly('avatars', 'public');
```

Você também pode criar uma instância de imagem a partir de um arquivo já armazenado em um dos seus discos de filesystem:

```php
$image = Storage::disk('public')->image('avatars/photo.jpg');
```

<a name="local-files-and-visibility"></a>
#### Arquivos Locais e Visibilidade

Ao usar o driver `local`, a [visibilidade](#file-visibility) `public` corresponde a permissões `0755` para diretórios e permissões `0644` para arquivos. Você pode modificar os mapeamentos de permissões no arquivo de configuração `filesystems` da sua aplicação:

```php
'local' => [
    'driver' => 'local',
    'root' => storage_path('app'),
    'permissions' => [
        'file' => [
            'public' => 0644,
            'private' => 0600,
        ],
        'dir' => [
            'public' => 0755,
            'private' => 0700,
        ],
    ],
    'throw' => false,
],
```

<a name="deleting-files"></a>
## Excluindo Arquivos

O método `delete` aceita um único nome de arquivo ou um array de arquivos a serem excluídos:

```php
use Illuminate\Support\Facades\Storage;

Storage::delete('file.jpg');

Storage::delete(['file.jpg', 'file2.jpg']);
```

Se necessário, você pode especificar de qual disco o arquivo deve ser excluído:

```php
use Illuminate\Support\Facades\Storage;

Storage::disk('s3')->delete('path/file.jpg');
```

<a name="directories"></a>
## Diretórios

<a name="get-all-files-within-a-directory"></a>
#### Obtendo Todos os Arquivos Dentro de um Diretório

O método `files` retorna um array de todos os arquivos dentro de um determinado diretório. Se você quiser recuperar uma lista de todos os arquivos dentro de um determinado diretório, incluindo subdiretórios, pode usar o método `allFiles`:

```php
use Illuminate\Support\Facades\Storage;

$files = Storage::files($directory);

$files = Storage::allFiles($directory);
```

<a name="get-all-directories-within-a-directory"></a>
#### Obtendo Todos os Diretórios Dentro de um Diretório

O método `directories` retorna um array de todos os diretórios dentro de um determinado diretório. Se você quiser recuperar uma lista de todos os diretórios dentro de um determinado diretório, incluindo subdiretórios, pode usar o método `allDirectories`:

```php
$directories = Storage::directories($directory);

$directories = Storage::allDirectories($directory);
```

<a name="create-a-directory"></a>
#### Criando um Diretório

O método `makeDirectory` criará o diretório informado, incluindo quaisquer subdiretórios necessários:

```php
Storage::makeDirectory($directory);
```

<a name="delete-a-directory"></a>
#### Excluindo um Diretório

Por fim, o método `deleteDirectory` pode ser usado para remover um diretório e todos os seus arquivos:

```php
Storage::deleteDirectory($directory);
```

<a name="testing"></a>
## Testes

O método `fake` da facade `Storage` permite gerar facilmente um disco simulado que, combinado com os utilitários de geração de arquivos da classe `Illuminate\Http\UploadedFile`, simplifica bastante os testes de uploads de arquivos. Por exemplo:

```php tab=Pest
<?php

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

test('albums can be uploaded', function () {
    Storage::fake('photos');

    $response = $this->json('POST', '/photos', [
        UploadedFile::fake()->image('photo1.jpg'),
        UploadedFile::fake()->image('photo2.jpg')
    ]);

    // Afirme que um ou mais arquivos foram armazenados
    Storage::disk('photos')->assertExists('photo1.jpg');
    Storage::disk('photos')->assertExists(['photo1.jpg', 'photo2.jpg']);

    // Assert one or more files were not stored...
    Storage::disk('photos')->assertMissing('missing.jpg');
    Storage::disk('photos')->assertMissing(['missing.jpg', 'non-existing.jpg']);

    // Afirme que o número de arquivos em um determinado diretório corresponde à contagem esperada
    Storage::disk('photos')->assertCount('/wallpapers', 2);

    // Assert that a given directory is empty...
    Storage::disk('photos')->assertDirectoryEmpty('/wallpapers');

    // Assert that the disk contains no files...
    Storage::disk('photos')->assertEmpty();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_albums_can_be_uploaded(): void
    {
        Storage::fake('photos');

        $response = $this->json('POST', '/photos', [
            UploadedFile::fake()->image('photo1.jpg'),
            UploadedFile::fake()->image('photo2.jpg')
        ]);

        // Afirme que um ou mais arquivos foram armazenados
        Storage::disk('photos')->assertExists('photo1.jpg');
        Storage::disk('photos')->assertExists(['photo1.jpg', 'photo2.jpg']);

        // Assert one or more files were not stored...
        Storage::disk('photos')->assertMissing('missing.jpg');
        Storage::disk('photos')->assertMissing(['missing.jpg', 'non-existing.jpg']);

        // Afirme que o número de arquivos em um determinado diretório corresponde à contagem esperada
        Storage::disk('photos')->assertCount('/wallpapers', 2);

        // Assert that a given directory is empty...
        Storage::disk('photos')->assertDirectoryEmpty('/wallpapers');

        // Assert that the disk contains no files...
        Storage::disk('photos')->assertEmpty();
    }
}
```

Por padrão, o método `fake` excluirá todos os arquivos no seu diretório temporário. Se você quiser manter esses arquivos, pode usar o método "persistentFake" em vez disso. Para mais informações sobre testes de uploads de arquivos, consulte as informações sobre uploads de arquivos na [documentação de testes HTTP](/docs/{{version}}/http-tests#testing-file-uploads).

> [!WARNING]
> O método `image` requer a [extensão GD](https://www.php.net/manual/en/book.image.php).

<a name="custom-filesystems"></a>
## Filesystems Personalizados

A integração do Flysystem do Laravel oferece suporte a vários "drivers" prontos para uso; no entanto, o Flysystem não se limita a esses e possui adaptadores para muitos outros sistemas de armazenamento. Você pode criar um driver personalizado se quiser usar um desses adaptadores adicionais na sua aplicação Laravel.

Para definir um filesystem personalizado, você precisará de um adaptador Flysystem. Vamos adicionar um adaptador Dropbox mantido pela comunidade ao nosso projeto:

```shell
composer require spatie/flysystem-dropbox
```

Em seguida, você pode registrar o driver dentro do método `boot` de um dos [service providers](/docs/{{version}}/providers) da sua aplicação. Para isso, você deve usar o método `extend` da facade `Storage`:

```php
<?php

namespace App\Providers;

use Illuminate\Contracts\Foundation\Application;
use Illuminate\Filesystem\FilesystemAdapter;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\ServiceProvider;
use League\Flysystem\Filesystem;
use Spatie\Dropbox\Client as DropboxClient;
use Spatie\FlysystemDropbox\DropboxAdapter;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Registrar quaisquer serviços da aplicação
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Inicializar quaisquer serviços da aplicação
     */
    public function boot(): void
    {
        Storage::extend('dropbox', function (Application $app, array $config) {
            $adapter = new DropboxAdapter(new DropboxClient(
                $config['authorization_token']
            ));

            return new FilesystemAdapter(
                new Filesystem($adapter, $config),
                $adapter,
                $config
            );
        });
    }
}
```

O primeiro argumento do método `extend` é o nome do driver e o segundo é uma closure que recebe as variáveis `$app` e `$config`. A closure deve retornar uma instância de `Illuminate\Filesystem\FilesystemAdapter`. A variável `$config` contém os valores definidos em `config/filesystems.php` para o disco especificado.

Depois que você tiver criado e registrado o service provider da extensão, poderá usar o driver `dropbox` no seu arquivo de configuração `config/filesystems.php`.
