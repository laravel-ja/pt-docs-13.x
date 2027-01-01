# Manipulação de Imagens

- [Introdução](#introduction)
- [Instalação](#installation)
    - [Configuração](#configuration)
- [Lendo Imagens](#reading-images)
    - [Arquivos Enviados](#uploaded-files)
    - [Arquivos de Armazenamento](#storage-files)
    - [Outras Fontes](#other-sources)
- [Manipulando Imagens](#manipulating-images)
    - [Redimensionando Imagens](#resizing-images)
    - [Outras Transformações](#other-transformations)
- [Codificando Imagens](#encoding-images)
- [Armazenando Imagens](#storing-images)
- [Inspecionando Imagens](#inspecting-images)
- [Drivers de Imagem](#image-drivers)
    - [Drivers de Imagem Personalizados](#custom-image-drivers)
    - [Transformações Personalizadas](#custom-transformations)

<a name="introduction"></a>
## Introdução

O Laravel fornece uma API fluente de manipulação de imagens que permite redimensionar, recortar, codificar e armazenar imagens usando as mesmas convenções expressivas encontradas em todo o framework. Os recursos de imagem do Laravel funcionam com base no [Intervention Image](https://image.intervention.io/) e suportam as extensões PHP GD e Imagick.

A API de imagens é útil ao trabalhar com arquivos enviados, arquivos armazenados em [discos de filesystem](/docs/{{version}}/filesystem) do Laravel, arquivos locais, URLs remotas ou bytes brutos de imagens:

```php
use Illuminate\Support\Facades\Image;

$path = Image::fromStorage('avatars/photo.jpg', 'public')
    ->cover(400, 400)
    ->toWebp()
    ->quality(80)
    ->storePublicly('avatars', 'public');
```

> [!NOTE]
> A manipulação de imagens pode ser intensiva em CPU e memória. Considere executar grandes cargas de processamento de imagens em um [job enfileirado](/docs/{{version}}/queues) em vez de durante a requisição HTTP que recebe o upload.

<a name="installation"></a>
## Instalação

Antes de usar os recursos de manipulação de imagens do Laravel, instale o pacote Intervention Image via Composer:

```shell
composer require intervention/image:^4.0
```

Você também deve garantir que sua instalação do PHP tenha instalada a extensão GD ou Imagick, dependendo de qual driver sua aplicação usará.

<a name="configuration"></a>
### Configuração

O arquivo de configuração de imagens do Laravel está localizado em `config/images.php`. Se sua aplicação não tiver um arquivo de configuração `images`, você pode publicá-lo usando o comando Artisan `config:publish`:

```shell
php artisan config:publish images
```

O arquivo de configuração de imagens permite especificar o driver de imagem padrão da sua aplicação. Você também pode especificar o driver padrão usando a variável de ambiente `IMAGE_DRIVER`. Os drivers suportados são `gd` e `imagick`:

```ini
IMAGE_DRIVER=imagick
```

<a name="reading-images"></a>
## Lendo Imagens

A facade `Image` fornece vários métodos para ler imagens de fontes comuns. O conteúdo da imagem é carregado sob demanda, então a fonte normalmente não é lida até que a imagem seja processada ou seus bytes sejam solicitados.

<a name="uploaded-files"></a>
### Arquivos Enviados

Você pode recuperar uma imagem enviada a partir de uma requisição de entrada usando o método `image`. Esse método retorna uma instância de `Illuminate\Image\Image` para o arquivo enviado, ou `null` se o arquivo não estiver presente:

```php
use Illuminate\Http\Request;

Route::post('/avatar', function (Request $request) {
    $request->validate(['avatar' => ['required', 'image']]);

    $path = $request->image('avatar')
        ->cover(400, 400)
        ->toWebp()
        ->storePublicly('avatars', 'public');

    // ...
});
```

Como alternativa, você pode criar uma instância de imagem a partir de uma instância de `Illuminate\Http\UploadedFile` usando o método `fromUpload`:

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromUpload($request->file('avatar'));
```

Quando uma imagem é criada a partir de um arquivo enviado, você pode recuperar o arquivo enviado subjacente usando o método `file`:

```php
$file = $image->file();
```

<a name="storage-files"></a>
### Arquivos de Armazenamento

Você pode criar uma instância de imagem a partir de um arquivo armazenado em um dos [discos de filesystem](/docs/{{version}}/filesystem) da sua aplicação usando o método `fromStorage`. O primeiro argumento é o caminho para o arquivo, enquanto o segundo argumento é o nome do disco:

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromStorage('avatars/photo.jpg', disk: 'public');
```

Você também pode criar instâncias de imagem diretamente a partir de uma instância de disco de filesystem usando o método `image`:

```php
use Illuminate\Support\Facades\Storage;

$image = Storage::disk('public')->image('avatars/photo.jpg');
```

<a name="other-sources"></a>
### Outras Fontes

A facade `Image` também inclui métodos para criar instâncias de imagem a partir de bytes brutos, caminhos de arquivos locais, URLs remotas e strings codificadas em Base64:

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromBytes($contents);
$image = Image::fromBase64($base64);
$image = Image::fromPath(storage_path('app/avatars/photo.jpg'));
$image = Image::fromUrl('https://example.com/photo.jpg');
```

<a name="manipulating-images"></a>
## Manipulando Imagens

As instâncias de imagem são imutáveis. Cada método de manipulação retorna uma nova instância de imagem com a transformação anexada ao seu pipeline de processamento, permitindo que os métodos sejam encadeados fluentemente:

```php
$image = $request->image('avatar')
    ->orient()
    ->cover(400, 400)
    ->sharpen(10);
```

As transformações são processadas na ordem em que são adicionadas ao pipeline da imagem e a imagem é codificada apenas uma vez no final.

<a name="resizing-images"></a>
### Redimensionando Imagens

O método `resize` redimensiona uma imagem para as dimensões fornecidas. Você pode fornecer largura e altura, ou fornecer apenas uma dimensão usando argumentos nomeados:

```php
$image = $image->resize(800, 600);
$image = $image->resize(width: 800);
$image = $image->resize(height: 600);
```

O método `scale` escala uma imagem proporcionalmente para baixo, de modo que ela caiba nas dimensões fornecidas. Esse método nunca aumentará o tamanho de uma imagem:

```php
$image = $image->scale(800, 600);
$image = $image->scale(width: 800);
$image = $image->scale(height: 600);
```

O método `cover` redimensiona e recorta uma imagem para cobrir completamente as dimensões fornecidas:

```php
$image = $image->cover(400, 400);
```

O método `contain` redimensiona uma imagem para caber nas dimensões fornecidas preservando a imagem inteira. Se necessário, o espaço vazio será preenchido usando a cor de fundo opcional:

```php
$image = $image->contain(400, 400);
$image = $image->contain(400, 400, '#ffffff');
$image = $image->contain(400, 400, 'dominant');
```

Você pode especificar `dominant` como a cor de fundo para preencher o espaço vazio usando a cor dominante da imagem.

Você pode recortar uma imagem usando o método `crop`. Os dois primeiros argumentos são a largura e a altura desejadas, e os terceiro e quarto argumentos opcionais especificam as coordenadas `x` e `y` do recorte:

```php
$image = $image->crop(300, 200);
$image = $image->crop(300, 200, x: 50, y: 25);
```

<a name="other-transformations"></a>
### Outras Transformações

O Laravel também fornece uma variedade de métodos adicionais de transformação de imagem:

```php
$image = $image->orient();
$image = $image->rotate(90);
$image = $image->rotate(90, '#ffffff');
$image = $image->rotate(90, 'dominant');
$image = $image->blur(5);
$image = $image->grayscale();
$image = $image->sharpen(10);
$image = $image->flipVertically();
$image = $image->flipHorizontally();
```

O método `orient` gira a imagem de acordo com seus dados de orientação EXIF. O método `rotate` gira a imagem no sentido horário pelo ângulo fornecido e aceita uma cor de fundo opcional. Os métodos `blur` e `sharpen` aceitam valores entre `0` e `100`.

<a name="conditional-transformations"></a>
#### Transformações Condicionais

As instâncias de imagem suportam a trait `Conditionable` do Laravel, permitindo aplicar transformações condicionalmente usando os métodos `when` e `unless`:

```php
$image = $request->image('avatar')
    ->when($request->boolean('crop'), fn ($image) => $image->cover(400, 400))
    ->unless($request->boolean('preserve_format'), fn ($image) => $image->toWebp());
```

<a name="encoding-images"></a>
## Codificando Imagens

Por padrão, as imagens processadas são codificadas usando seu formato original. No entanto, você pode converter a imagem para outro formato suportado antes de recuperá-la ou armazená-la:

```php
$image = $image->toWebp();
$image = $image->toJpg();
$image = $image->toJpeg();
$image = $image->toPng();
$image = $image->toGif();
$image = $image->toAvif();
$image = $image->toBmp();
```

Você pode usar o método `quality` para definir a qualidade de saída. A qualidade será limitada ao intervalo entre `1` e `100`:

```php
$image = $image->toWebp()->quality(80);
```

O método `optimize` é um atalho conveniente para converter a imagem para um determinado formato e definir sua qualidade. Por padrão, as imagens são otimizadas como imagens WebP com qualidade de `70`:

```php
$image = $image->optimize();

$image = $image->optimize(format: 'jpg', quality: 85);
```

Você pode recuperar o conteúdo da imagem processada como uma string de bytes, uma string codificada em base64 ou um data URI:

```php
$bytes = $image->toBytes();
$base64 = $image->toBase64();
$dataUri = $image->toDataUri();
```

Uma instância de imagem também pode ser convertida em uma string para recuperar um data URI:

```php
$dataUri = (string) $image;
```

<a name="storing-images"></a>
## Armazenando Imagens

O método `store` armazena a imagem processada em um dos discos de filesystem da sua aplicação. Assim como os arquivos enviados, o Laravel gerará um nome de arquivo único e retornará o caminho armazenado. O segundo argumento pode ser usado para especificar o disco:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->store(path: 'avatars');

$path = $request->image('avatar')
    ->cover(400, 400)
    ->store(path: 'avatars', disk: 's3');
```

Você pode usar o método `storeAs` para especificar o nome do arquivo armazenado:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->storeAs(path: 'avatars', name: 'avatar.jpg', disk: 'public');
```

Os métodos `storePublicly` e `storePubliclyAs` armazenam a imagem com visibilidade `public`:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->storePublicly(path: 'avatars', disk: 'public');

$path = $request->image('avatar')
    ->cover(400, 400)
    ->storePubliclyAs(path: 'avatars', name: 'avatar.webp', disk: 'public');
```

Se a imagem não puder ser armazenada, os métodos de armazenamento retornarão `false`.

<a name="inspecting-images"></a>
## Inspecionando Imagens

Você pode recuperar o tipo MIME, a extensão, as dimensões, a largura, a altura e a cor dominante da imagem usando os seguintes métodos:

```php
$mimeType = $image->mimeType();
$extension = $image->extension();

[$width, $height] = $image->dimensions();
$width = $image->width();
$height = $image->height();

$dominantColor = $image->dominantColor();
```

Esses métodos operam sobre a imagem processada. Por exemplo, chamar `width` após `cover(400, 400)` retornará `400`.

<a name="image-drivers"></a>
## Drivers de Imagem

<a name="custom-image-drivers"></a>
### Drivers de Imagem Personalizados

O gerenciador de imagens do Laravel estende a classe base `Illuminate\Support\Manager` do Laravel. Isso significa que você pode registrar drivers de imagem personalizados usando o método `extend` disponível no gerenciador de imagens e na facade `Image`.

Os drivers de imagem personalizados devem implementar a interface `Illuminate\Contracts\Image\Driver`. O método `process` recebe o conteúdo original da imagem e o `Illuminate\Image\ImagePipeline` ordenado que deve ser aplicado à imagem, e deve retornar os bytes da imagem processada. O método `dimensions` deve retornar a largura e a altura da imagem, enquanto o método `dominantColor` deve retornar a cor média da imagem como uma string hexadecimal:

```php
<?php

namespace App\Images;

use Illuminate\Contracts\Image\Driver;
use Illuminate\Image\ImagePipeline;

class VipsDriver implements Driver
{
    /**
     * Process the given image contents with the specified pipeline.
     */
    public function process(string $contents, ImagePipeline $pipeline): string
    {
        // Aplicar as transformações e opções de saída do pipeline

        return $contents;
    }

    /**
     * Obter as dimensões do conteúdo da imagem fornecido
     */
    public function dimensions(string $contents): array
    {
        // Ler a largura e a altura da imagem

        return [0, 0];
    }

    /**
     * Obter a cor dominante (média) da imagem como uma string hexadecimal
     */
    public function dominantColor(string $contents): string
    {
        // Calculate the image's average color...

        return '#000000';
    }

    /**
     * Registrar um manipulador de transformação
     */
    public function transformUsing(string $transformation, callable $callback): static
    {
        // Armazenar o manipulador para que possa ser aplicado durante o processamento do pipeline

        return $this;
    }
}
```

Depois de implementar seu driver personalizado, você pode registrá-lo usando o método `extend` da facade `Image`. Normalmente, isso deve ser feito no método `boot` de um service provider. Se sua aplicação usa workers de fila, registre drivers personalizados com `Image::resolved()` para que eles sejam reaplicados depois que instâncias com escopo forem liberadas entre jobs:


```php
use App\Images\VipsDriver;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Image;
use Illuminate\Image\ImageManager;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Image::resolved(function (ImageManager $images) {
        $images->extend('vips', function (Application $app) {
            return new VipsDriver;
        });
    });
}
```

Após registrar o driver, você pode usá-lo para uma imagem específica usando o método `using`:

```php
$image = $request->image('avatar')
    ->using('vips')
    ->cover(400, 400);
```

Você também pode configurar um driver personalizado como driver de imagem padrão da sua aplicação usando a opção `default` no arquivo de configuração `config/images.php` da sua aplicação ou a variável de ambiente `IMAGE_DRIVER`:

```ini
IMAGE_DRIVER=vips
```

<a name="custom-transformations"></a>
### Transformações Personalizadas

Aplicações e pacotes podem definir transformações personalizadas criando uma classe que implementa o contrato `Illuminate\Contracts\Image\Transformation`. As transformações personalizadas podem então ser adicionadas a um pipeline de imagem usando o método `transform`:

```php
<?php

namespace App\Images\Transformations;

use Illuminate\Contracts\Image\Transformation;

class Pixelate implements Transformation
{
    public function __construct(
        public readonly int $size,
    ) {
        //
    }
}
```

Em seguida, registre um manipulador para a transformação e o driver usando o método `transformUsing` da facade `Image`. Normalmente, isso deve ser feito no método `boot` de um service provider. Se sua aplicação usa workers de fila, registre manipuladores de transformação com `Image::resolved()` para que eles sejam reaplicados depois que instâncias com escopo forem liberadas entre jobs:

```php
use App\Images\Transformations\Pixelate;
use Illuminate\Image\ImageManager;
use Illuminate\Support\Facades\Image;
use Intervention\Image\Interfaces\ImageInterface;

Image::resolved(function (ImageManager $images) {
    $images->transformUsing('gd', Pixelate::class, function (ImageInterface $image, Pixelate $transformation) {
        return $image->pixelate($transformation->size);
    });
});
```

Depois que o manipulador da transformação for registrado, você pode aplicar a transformação a uma imagem:

```php
use App\Images\Transformations\Pixelate;

$image = $request->image('avatar')
    ->transform(new Pixelate(12))
    ->store('avatars');
```
