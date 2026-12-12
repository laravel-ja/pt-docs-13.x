# E-mail

- [Introdução](#introduction)
    - [Configuração](#configuration)
    - [Pré-requisitos de Driver](#driver-prerequisites)
    - [Configuração de Failover](#failover-configuration)
    - [Configuração Round Robin](#round-robin-configuration)
- [Gerando Mailables](#generating-mailables)
- [Escrevendo Mailables](#writing-mailables)
    - [Configurando o Remetente](#configuring-the-sender)
    - [Configurando a View](#configuring-the-view)
    - [Dados da View](#view-data)
    - [Anexos](#attachments)
    - [Anexos Inline](#inline-attachments)
    - [Objetos Anexáveis](#attachable-objects)
    - [Cabeçalhos](#headers)
    - [Tags e Metadados](#tags-and-metadata)
    - [Personalizando a Mensagem do Symfony](#customizing-the-symfony-message)
- [Mailables em Markdown](#markdown-mailables)
    - [Gerando Mailables em Markdown](#generating-markdown-mailables)
    - [Escrevendo Mensagens em Markdown](#writing-markdown-messages)
    - [Personalizando os Componentes](#customizing-the-components)
- [Enviando E-mail](#sending-mail)
    - [Colocando o E-mail na Fila](#queueing-mail)
- [Renderizando Mailables](#rendering-mailables)
    - [Visualizando Mailables no Navegador](#previewing-mailables-in-the-browser)
- [Localizando Mailables](#localizing-mailables)
- [Testes](#testing-mailables)
    - [Testando o Conteúdo do Mailable](#testing-mailable-content)
    - [Testando o Envio do Mailable](#testing-mailable-sending)
- [E-mail e Desenvolvimento Local](#mail-and-local-development)
- [Eventos](#events)
- [Transportes Personalizados](#custom-transports)
    - [Transportes Adicionais do Symfony](#additional-symfony-transports)

<a name="introduction"></a>
## Introdução

Enviar e-mails não precisa ser complicado. O Laravel fornece uma API de e-mail simples e limpa, impulsionada pelo popular componente [Symfony Mailer](https://symfony.com/doc/current/mailer.html). Laravel e Symfony Mailer fornecem drivers para enviar e-mails via SMTP, Cloudflare, Mailgun, Postmark, Resend, Amazon SES e `sendmail`, permitindo que você comece rapidamente a enviar e-mails por um serviço local ou baseado em nuvem de sua escolha.

<a name="configuration"></a>
### Configuração

Os serviços de e-mail do Laravel podem ser configurados por meio do arquivo de configuração `config/mail.php` da sua aplicação. Cada mailer configurado dentro desse arquivo pode ter sua própria configuração exclusiva e até mesmo seu próprio "transporte" exclusivo, permitindo que sua aplicação use diferentes serviços de e-mail para enviar determinadas mensagens de e-mail. Por exemplo, sua aplicação pode usar o Postmark para enviar e-mails transacionais enquanto usa o Amazon SES para enviar e-mails em massa.

Dentro do seu arquivo de configuração `mail`, você encontrará um array de configuração `mailers`. Esse array contém uma entrada de configuração de exemplo para cada um dos principais drivers / transportes de e-mail com suporte do Laravel, enquanto o valor de configuração `default` determina qual mailer será usado por padrão quando sua aplicação precisar enviar uma mensagem de e-mail.

<a name="driver-prerequisites"></a>
### Pré-requisitos de Driver / Transporte

Os drivers baseados em API, como Mailgun, Postmark e Resend, geralmente são mais simples e rápidos do que enviar e-mails via servidores SMTP. Sempre que possível, recomendamos que você use um desses drivers.

<a name="cloudflare-driver"></a>
#### Driver do Cloudflare

Para usar o driver do Cloudflare, instale o HTTP Client do Symfony via Composer:

```shell
composer require symfony/http-client
```

Em seguida, você precisará fazer duas alterações no arquivo de configuração `config/mail.php` da sua aplicação. Primeiro, defina seu mailer padrão como `cloudflare`:

```php
'default' => env('MAIL_MAILER', 'cloudflare'),
```

Segundo, adicione o seguinte array de configuração ao seu array de `mailers`:

```php
'cloudflare' => [
    'transport' => 'cloudflare',
],
```

Depois de configurar o mailer padrão da sua aplicação, adicione as seguintes opções ao arquivo de configuração `config/services.php`:

```php
'cloudflare' => [
    'account_id' => env('CLOUDFLARE_ACCOUNT_ID'),
    'key' => env('CLOUDFLARE_KEY'),
],
```

<a name="mailgun-driver"></a>
#### Driver do Mailgun

Para usar o driver do Mailgun, instale o transporte Mailgun Mailer do Symfony via Composer:

```shell
composer require symfony/mailgun-mailer symfony/http-client
```

Em seguida, você precisará fazer duas alterações no arquivo de configuração `config/mail.php` da sua aplicação. Primeiro, defina seu mailer padrão como `mailgun`:

```php
'default' => env('MAIL_MAILER', 'mailgun'),
```

Segundo, adicione o seguinte array de configuração ao seu array de `mailers`:

```php
'mailgun' => [
    'transport' => 'mailgun',
    // 'client' => [
    //     'timeout' => 5,
    // ],
],
```

Depois de configurar o mailer padrão da sua aplicação, adicione as seguintes opções ao arquivo de configuração `config/services.php`:

```php
'mailgun' => [
    'domain' => env('MAILGUN_DOMAIN'),
    'secret' => env('MAILGUN_SECRET'),
    'endpoint' => env('MAILGUN_ENDPOINT', 'api.mailgun.net'),
    'scheme' => 'https',
],
```

Se você não estiver usando a [região do Mailgun](https://documentation.mailgun.com/docs/mailgun/api-reference/api-overview#mailgun-regions) dos Estados Unidos, poderá definir o endpoint da sua região no arquivo de configuração `services`:

```php
'mailgun' => [
    'domain' => env('MAILGUN_DOMAIN'),
    'secret' => env('MAILGUN_SECRET'),
    'endpoint' => env('MAILGUN_ENDPOINT', 'api.eu.mailgun.net'),
    'scheme' => 'https',
],
```

<a name="postmark-driver"></a>
#### Driver do Postmark

Para usar o driver do [Postmark](https://postmarkapp.com/), instale o transporte Postmark Mailer do Symfony via Composer:

```shell
composer require symfony/postmark-mailer symfony/http-client
```

Em seguida, defina a opção `default` no arquivo de configuração `config/mail.php` da sua aplicação como `postmark`. Depois de configurar o mailer padrão da sua aplicação, certifique-se de que seu arquivo de configuração `config/services.php` contém as seguintes opções:

```php
'postmark' => [
    'key' => env('POSTMARK_API_KEY'),
],
```

Se você quiser especificar o stream de mensagens do Postmark que deve ser usado por um determinado mailer, poderá adicionar a opção de configuração `message_stream_id` ao array de configuração do mailer. Esse array de configuração pode ser encontrado no arquivo de configuração `config/mail.php` da sua aplicação:

```php
'postmark' => [
    'transport' => 'postmark',
    'message_stream_id' => env('POSTMARK_MESSAGE_STREAM_ID'),
    // 'client' => [
    //     'timeout' => 5,
    // ],
],
```

Dessa forma, você também pode configurar vários mailers do Postmark com diferentes streams de mensagens.

<a name="resend-driver"></a>
#### Driver do Resend

Para usar o driver do [Resend](https://resend.com/), instale o PHP SDK do Resend via Composer:

```shell
composer require resend/resend-php
```

Em seguida, defina a opção `default` no arquivo de configuração `config/mail.php` da sua aplicação como `resend`. Depois de configurar o mailer padrão da sua aplicação, certifique-se de que seu arquivo de configuração `config/services.php` contém as seguintes opções:

```php
'resend' => [
    'key' => env('RESEND_API_KEY'),
],
```

<a name="ses-driver"></a>
#### Driver do SES

Para usar o driver do Amazon SES, primeiro você deve instalar o Amazon AWS SDK para PHP. Você pode instalar essa biblioteca por meio do gerenciador de pacotes Composer:

```shell
composer require aws/aws-sdk-php
```

Em seguida, defina a opção `default` no arquivo `config/mail.php` como `ses` e verifique se seu arquivo `config/services.php` contém as seguintes opções:

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
],
```

Para utilizar [credenciais temporárias](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html) da AWS por meio de um token de sessão, você pode adicionar uma chave `token` à configuração do SES da sua aplicação:

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'token' => env('AWS_SESSION_TOKEN'),
],
```

Para interagir com os [recursos de gerenciamento de assinatura](https://docs.aws.amazon.com/ses/latest/dg/sending-email-subscription-management.html) do SES, você pode retornar o cabeçalho `X-Ses-List-Management-Options` no array retornado pelo método [headers](#headers) de uma mensagem de e-mail:

```php
/**
 * Get the message headers.
 */
public function headers(): Headers
{
    return new Headers(
        text: [
            'X-Ses-List-Management-Options' => 'contactListName=MyContactList;topicName=MyTopic',
        ],
    );
}
```

Para enviar um e-mail por meio de um [tenant](https://docs.aws.amazon.com/ses/latest/dg/tenants.html) do SES, você pode retornar o cabeçalho `X-Ses-Tenant-Name` do método `headers`. O Laravel passará o valor do cabeçalho como a opção `TenantName` para o SES ao enviar a mensagem:

```php
public function headers(): Headers
{
    return new Headers(
        text: [
            'X-Ses-Tenant-Name' => 'tenant-id',
        ],
    );
}
```

Se você quiser definir [opções adicionais](https://docs.aws.amazon.com/aws-sdk-php/v3/api/api-sesv2-2019-09-27.html#sendemail) que o Laravel deve passar para o método `SendEmail` do AWS SDK ao enviar um e-mail, você pode definir um array `options` dentro da sua configuração `ses`:

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'options' => [
        'ConfigurationSetName' => 'MyConfigurationSet',
        'EmailTags' => [
            ['Name' => 'foo', 'Value' => 'bar'],
        ],
    ],
],
```

<a name="failover-configuration"></a>
### Configuração de Failover

Às vezes, um serviço externo que você configurou para enviar os e-mails da sua aplicação pode estar fora do ar. Nesses casos, pode ser útil definir uma ou mais configurações de entrega de e-mail de backup que serão usadas caso seu driver de entrega principal esteja fora do ar.

Para isso, você deve definir um mailer dentro do arquivo de configuração `mail` da sua aplicação que use o transporte `failover`. O array de configuração do mailer `failover` da sua aplicação deve conter um array de `mailers` que referencie a ordem em que os mailers configurados devem ser escolhidos para entrega:

```php
'mailers' => [
    'failover' => [
        'transport' => 'failover',
        'mailers' => [
            'postmark',
            'mailgun',
            'sendmail',
        ],
        'retry_after' => 60,
    ],

    // ...
],
```

Depois de configurar um mailer que usa o transporte `failover`, você precisará definir o mailer de failover como seu mailer padrão no arquivo `.env` da sua aplicação para usar a funcionalidade de failover:

```ini
MAIL_MAILER=failover
```

<a name="round-robin-configuration"></a>
### Configuração Round Robin

O transporte `roundrobin` permite distribuir sua carga de trabalho de envio de e-mails entre vários mailers. Para começar, defina um mailer dentro do arquivo de configuração `mail` da sua aplicação que use o transporte `roundrobin`. O array de configuração do mailer `roundrobin` da sua aplicação deve conter um array de `mailers` que referencie quais mailers configurados devem ser usados para entrega:

```php
'mailers' => [
    'roundrobin' => [
        'transport' => 'roundrobin',
        'mailers' => [
            'ses',
            'postmark',
        ],
        'retry_after' => 60,
    ],

    // ...
],
```

Depois que seu mailer round robin for definido, você deve definir esse mailer como o mailer padrão usado pela sua aplicação especificando seu nome como valor da chave de configuração `default` dentro do arquivo de configuração `mail` da sua aplicação:

```php
'default' => env('MAIL_MAILER', 'roundrobin'),
```

O transporte round robin seleciona um mailer aleatório da lista de mailers configurados e depois muda para o próximo mailer disponível para cada e-mail subsequente. Em contraste com o transporte `failover`, que ajuda a alcançar *[alta disponibilidade](https://en.wikipedia.org/wiki/High_availability)*, o transporte `roundrobin` fornece *[balanceamento de carga](https://en.wikipedia.org/wiki/Load_balancing_(computing))*.

<a name="generating-mailables"></a>
## Gerando Mailables

Ao criar aplicações Laravel, cada tipo de e-mail enviado pela sua aplicação é representado como uma classe "mailable". Essas classes são armazenadas no diretório `app/Mail`. Não se preocupe se você não vir esse diretório na sua aplicação, pois ele será gerado para você quando você criar sua primeira classe mailable usando o comando Artisan `make:mail`:

```shell
php artisan make:mail OrderShipped
```

<a name="writing-mailables"></a>
## Escrevendo Mailables

Depois de gerar uma classe mailable, abra-a para explorarmos seu conteúdo. A configuração da classe mailable é feita em vários métodos, incluindo os métodos `envelope`, `content` e `attachments`.

O método `envelope` retorna um objeto `Illuminate\Mail\Mailables\Envelope` que define o assunto e, às vezes, os destinatários da mensagem. O método `content` retorna um objeto `Illuminate\Mail\Mailables\Content` que define o [template Blade](/docs/{{version}}/blade) que será usado para gerar o conteúdo da mensagem.

<a name="configuring-the-sender"></a>
### Configurando o Remetente

<a name="using-the-envelope"></a>
#### Usando o Envelope

Primeiro, vamos explorar como configurar o remetente do e-mail. Ou, em outras palavras, quem é o e-mail "de". Existem duas maneiras de configurar o remetente. Primeiro, você pode especificar o endereço "from" no envelope da sua mensagem:

```php
use Illuminate\Mail\Mailables\Address;
use Illuminate\Mail\Mailables\Envelope;

/**
 * Get the message envelope.
 */
public function envelope(): Envelope
{
    return new Envelope(
        from: new Address('jeffrey@example.com', 'Jeffrey Way'),
        subject: 'Order Shipped',
    );
}
```

Se quiser, você também pode especificar um endereço `replyTo`:

```php
return new Envelope(
    from: new Address('jeffrey@example.com', 'Jeffrey Way'),
    replyTo: [
        new Address('taylor@example.com', 'Taylor Otwell'),
    ],
    subject: 'Order Shipped',
);
```

<a name="using-a-global-from-address"></a>
#### Usando um Endereço `from` Global

No entanto, se sua aplicação usa o mesmo endereço "from" para todos os seus e-mails, adicionar esse endereço a cada classe mailable gerada pode se tornar trabalhoso. Em vez disso, você pode especificar um endereço "from" global no seu arquivo de configuração `config/mail.php`. Esse endereço será usado se nenhum outro endereço "from" for especificado dentro da classe mailable:

```php
'from' => [
    'address' => env('MAIL_FROM_ADDRESS', 'hello@example.com'),
    'name' => env('MAIL_FROM_NAME', 'Example'),
],
```

Além disso, você pode definir um endereço global "reply_to" dentro do seu arquivo de configuração `config/mail.php`:

```php
'reply_to' => [
    'address' => 'example@example.com',
    'name' => 'App Name',
],
```

<a name="configuring-the-view"></a>
### Configurando a View

Dentro do método `content` de uma classe mailable, você pode definir a `view`, ou qual template deve ser usado ao renderizar o conteúdo do e-mail. Como cada e-mail normalmente usa um [template Blade](/docs/{{version}}/blade) para renderizar seu conteúdo, você tem todo o poder e a conveniência do mecanismo de templates do Blade ao criar o HTML do seu e-mail:

```php
/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        view: 'mail.orders.shipped',
    );
}
```

> [!NOTE]
> Você pode querer criar um diretório `resources/views/mail` para abrigar todos os seus templates de e-mail; no entanto, você pode colocá-los onde quiser dentro do seu diretório `resources/views`.

<a name="plain-text-emails"></a>
#### E-mails em Texto Simples

Se você quiser definir uma versão em texto simples do seu e-mail, poderá especificar o template em texto simples ao criar a definição `Content` da mensagem. Assim como o parâmetro `view`, o parâmetro `text` deve ser um nome de template que será usado para renderizar o conteúdo do e-mail. Você pode definir tanto uma versão em HTML quanto em texto simples da sua mensagem:

```php
/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        view: 'mail.orders.shipped',
        text: 'mail.orders.shipped-text'
    );
}
```

Para maior clareza, o parâmetro `html` pode ser usado como um alias do parâmetro `view`:

```php
return new Content(
    html: 'mail.orders.shipped',
    text: 'mail.orders.shipped-text'
);
```

<a name="view-data"></a>
### Dados da View

<a name="via-public-properties"></a>
#### Via Propriedades Públicas

Normalmente, você vai querer passar alguns dados para sua view que possa utilizar ao renderizar o HTML do e-mail. Existem duas maneiras de disponibilizar dados para sua view. Primeiro, qualquer propriedade pública definida na sua classe mailable ficará automaticamente disponível para a view. Por exemplo, você pode passar dados para o construtor da sua classe mailable e definir esses dados em propriedades públicas definidas na classe:

```php
<?php

namespace App\Mail;

use App\Models\Order;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct(
        public Order $order,
    ) {}

    /**
     * Get the message content definition.
     */
    public function content(): Content
    {
        return new Content(
            view: 'mail.orders.shipped',
        );
    }
}
```

Depois que os dados forem definidos em uma propriedade pública, eles ficarão automaticamente disponíveis na sua view, então você pode acessá-los como acessaria quaisquer outros dados nos seus templates Blade:

```blade
<div>
    Price: {{ $order->price }}
</div>
```

<a name="via-the-with-parameter"></a>
#### Via o Parâmetro `with`:

Se você quiser personalizar o formato dos dados do seu e-mail antes de eles serem enviados para o template, poderá passar manualmente seus dados para a view por meio do parâmetro `with` da definição `Content`. Normalmente, você ainda passará dados pelo construtor da classe mailable; no entanto, você deve definir esses dados em propriedades `protected` ou `private` para que os dados não fiquem automaticamente disponíveis para o template:

```php
<?php

namespace App\Mail;

use App\Models\Order;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct(
        protected Order $order,
    ) {}

    /**
     * Get the message content definition.
     */
    public function content(): Content
    {
        return new Content(
            view: 'mail.orders.shipped',
            with: [
                'orderName' => $this->order->name,
                'orderPrice' => $this->order->price,
            ],
        );
    }
}
```

Depois que os dados forem passados pelo parâmetro `with`, eles ficarão automaticamente disponíveis na sua view, então você pode acessá-los como acessaria quaisquer outros dados nos seus templates Blade:

```blade
<div>
    Price: {{ $orderPrice }}
</div>
```

<a name="attachments"></a>
### Anexos

Para adicionar anexos a um e-mail, você adicionará anexos ao array retornado pelo método `attachments` da mensagem. Primeiro, você pode adicionar um anexo fornecendo um caminho de arquivo para o método `fromPath` fornecido pela classe `Attachment`:

```php
use Illuminate\Mail\Mailables\Attachment;

/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromPath('/path/to/file'),
    ];
}
```

Ao anexar arquivos a uma mensagem, você também pode especificar o nome de exibição e/ou o tipo MIME do anexo usando os métodos `as` e `withMime`:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromPath('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="attaching-files-from-disk"></a>
#### Anexando Arquivos do Disco

Se você armazenou um arquivo em um dos seus [discos do filesystem](/docs/{{version}}/filesystem), poderá anexá-lo ao e-mail usando o método de anexo `fromStorage`:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file'),
    ];
}
```

É claro que você também pode especificar o nome e o tipo MIME do anexo:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

O método `fromStorageDisk` pode ser usado se você precisar especificar um disco de armazenamento diferente do seu disco padrão:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorageDisk('s3', '/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="raw-data-attachments"></a>
#### Anexos de Dados Brutos

O método de anexo `fromData` pode ser usado para anexar uma string bruta de bytes como um anexo. Por exemplo, você pode usar esse método se tiver gerado um PDF em memória e quiser anexá-lo ao e-mail sem gravá-lo em disco. O método `fromData` aceita um closure que resolve os bytes de dados brutos, bem como o nome que deve ser atribuído ao anexo:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromData(fn () => $this->pdf, 'Report.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="inline-attachments"></a>
### Anexos Inline

Incorporar imagens inline nos seus e-mails geralmente é trabalhoso; no entanto, o Laravel fornece uma maneira conveniente de anexar imagens aos seus e-mails. Para incorporar uma imagem inline, use o método `embed` na variável `$message` dentro do seu template de e-mail. O Laravel disponibiliza automaticamente a variável `$message` para todos os seus templates de e-mail, então você não precisa se preocupar em passá-la manualmente:

```blade
<body>
    Here is an image:

    <img src="{{ $message->embed($pathToImage) }}">
</body>
```

> [!WARNING]
> A variável `$message` não está disponível em templates de mensagens em texto simples, pois mensagens em texto simples não utilizam anexos inline.

<a name="embedding-raw-data-attachments"></a>
#### Incorporando Anexos de Dados Brutos

Se você já tiver uma string de dados de imagem brutos que deseja incorporar a um template de e-mail, poderá chamar o método `embedData` na variável `$message`. Ao chamar o método `embedData`, você precisará fornecer um nome de arquivo que deve ser atribuído à imagem incorporada:

```blade
<body>
    Here is an image from raw data:

    <img src="{{ $message->embedData($data, 'example-image.jpg') }}">
</body>
```

<a name="attachable-objects"></a>
### Objetos Anexáveis

Embora anexar arquivos a mensagens por meio de caminhos de string simples geralmente seja suficiente, em muitos casos as entidades anexáveis dentro da sua aplicação são representadas por classes. Por exemplo, se sua aplicação estiver anexando uma foto a uma mensagem, sua aplicação também pode ter um modelo `Photo` que representa essa foto. Nesse caso, não seria conveniente simplesmente passar o modelo `Photo` para o método `attach`? Os objetos anexáveis permitem que você faça exatamente isso.

Para começar, implemente a interface `Illuminate\Contracts\Mail\Attachable` no objeto que será anexável a mensagens. Essa interface determina que sua classe define um método `toMailAttachment` que retorna uma instância de `Illuminate\Mail\Attachment`:

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Mail\Attachable;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Mail\Attachment;

class Photo extends Model implements Attachable
{
    /**
     * Get the attachable representation of the model.
     */
    public function toMailAttachment(): Attachment
    {
        return Attachment::fromPath('/path/to/file');
    }
}
```

Depois de definir seu objeto anexável, você pode retornar uma instância desse objeto do método `attachments` ao criar uma mensagem de e-mail:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [$this->photo];
}
```

É claro que os dados do anexo podem ser armazenados em um serviço remoto de armazenamento de arquivos, como o Amazon S3. Portanto, o Laravel também permite gerar instâncias de anexo a partir de dados armazenados em um dos [discos do filesystem](/docs/{{version}}/filesystem) da sua aplicação:

```php
// Create an attachment from a file on your default disk...
return Attachment::fromStorage($this->path);

// Create an attachment from a file on a specific disk...
return Attachment::fromStorageDisk('backblaze', $this->path);
```

Além disso, você pode criar instâncias de anexo por meio de dados que você tem em memória. Para isso, forneça um closure ao método `fromData`. O closure deve retornar os dados brutos que representam o anexo:

```php
return Attachment::fromData(fn () => $this->content, 'Photo Name');
```

O Laravel também fornece métodos adicionais que você pode usar para personalizar seus anexos. Por exemplo, você pode usar os métodos `as` e `withMime` para personalizar o nome do arquivo e o tipo MIME:

```php
return Attachment::fromPath('/path/to/file')
    ->as('Photo Name')
    ->withMime('image/jpeg');
```

<a name="headers"></a>
### Cabeçalhos

Às vezes você pode precisar anexar cabeçalhos adicionais à mensagem de saída. Por exemplo, você pode precisar definir um `Message-Id` personalizado ou outros cabeçalhos de texto arbitrários.

Para isso, defina um método `headers` no seu mailable. O método `headers` deve retornar uma instância de `Illuminate\Mail\Mailables\Headers`. Essa classe aceita os parâmetros `messageId`, `references` e `text`. É claro que você pode fornecer apenas os parâmetros de que precisa para sua mensagem específica:

```php
use Illuminate\Mail\Mailables\Headers;

/**
 * Get the message headers.
 */
public function headers(): Headers
{
    return new Headers(
        messageId: 'custom-message-id@example.com',
        references: ['previous-message@example.com'],
        text: [
            'X-Custom-Header' => 'Custom Value',
        ],
    );
}
```

<a name="tags-and-metadata"></a>
### Tags e Metadados

Alguns provedores de e-mail de terceiros, como Mailgun e Postmark, suportam "tags" e "metadados" de mensagens, que podem ser usados para agrupar e rastrear e-mails enviados pela sua aplicação. Você pode adicionar tags e metadados a uma mensagem de e-mail por meio da sua definição `Envelope`:

```php
use Illuminate\Mail\Mailables\Envelope;

/**
 * Get the message envelope.
 *
 * @return \Illuminate\Mail\Mailables\Envelope
 */
public function envelope(): Envelope
{
    return new Envelope(
        subject: 'Order Shipped',
        tags: ['shipment'],
        metadata: [
            'order_id' => $this->order->id,
        ],
    );
}
```

Se sua aplicação estiver usando o driver do Mailgun, consulte a documentação do Mailgun para obter mais informações sobre [tags](https://documentation.mailgun.com/docs/mailgun/user-manual/tracking-messages/#tags) e [metadados](https://documentation.mailgun.com/docs/mailgun/user-manual/sending-messages/#attaching-metadata-to-messages). Da mesma forma, a documentação do Postmark também pode ser consultada para obter mais informações sobre o suporte deles a [tags](https://postmarkapp.com/blog/tags-support-for-smtp) e [metadados](https://postmarkapp.com/support/article/1125-custom-metadata-faq).

Se sua aplicação estiver usando o Amazon SES para enviar e-mails, você deve usar o método `metadata` para anexar [tags do SES](https://docs.aws.amazon.com/ses/latest/APIReference/API_MessageTag.html) à mensagem.

<a name="customizing-the-symfony-message"></a>
### Personalizando a Mensagem do Symfony

Os recursos de e-mail do Laravel são impulsionados pelo Symfony Mailer. O Laravel permite registrar callbacks personalizados que serão invocados com a instância da Mensagem do Symfony antes do envio da mensagem. Isso lhe dá a oportunidade de personalizar profundamente a mensagem antes de ela ser enviada. Para isso, defina um parâmetro `using` na sua definição `Envelope`:

```php
use Illuminate\Mail\Mailables\Envelope;
use Symfony\Component\Mime\Email;

/**
 * Get the message envelope.
 */
public function envelope(): Envelope
{
    return new Envelope(
        subject: 'Order Shipped',
        using: [
            function (Email $message) {
                // ...
            },
        ]
    );
}
```

<a name="markdown-mailables"></a>
## Mailables em Markdown

Mensagens mailable em Markdown permitem aproveitar os templates e componentes pré-construídos das [notificações de e-mail](/docs/{{version}}/notifications#mail-notifications) nos seus mailables. Como as mensagens são escritas em Markdown, o Laravel consegue renderizar templates HTML bonitos e responsivos para as mensagens, além de gerar automaticamente uma versão equivalente em texto simples.

<a name="generating-markdown-mailables"></a>
### Gerando Mailables em Markdown

Para gerar um mailable com um template Markdown correspondente, você pode usar a opção `--markdown` do comando Artisan `make:mail`:

```shell
php artisan make:mail OrderShipped --markdown=mail.orders.shipped
```

Então, ao configurar a definição `Content` do mailable dentro do seu método `content`, use o parâmetro `markdown` em vez do parâmetro `view`:

```php
use Illuminate\Mail\Mailables\Content;

/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        markdown: 'mail.orders.shipped',
        with: [
            'url' => $this->orderUrl,
        ],
    );
}
```

<a name="writing-markdown-messages"></a>
### Escrevendo Mensagens em Markdown

Mailables em Markdown usam uma combinação de componentes Blade e sintaxe Markdown que permitem construir mensagens de e-mail facilmente, aproveitando os componentes de UI de e-mail pré-construídos do Laravel:

```blade
<x-mail::message>
# Order Shipped

Your order has been shipped!

<x-mail::button :url="$url">
View Order
</x-mail::button>

Thanks,<br>
{{ config('app.name') }}
</x-mail::message>
```

> [!NOTE]
> Não use indentação excessiva ao escrever e-mails em Markdown. De acordo com os padrões do Markdown, os analisadores de Markdown renderizarão o conteúdo indentado como blocos de código.

> [!WARNING]
> As declarações echo `{{ }}` do Blade escapam HTML, mas não Markdown, então a sintaxe Markdown dentro de dados fornecidos pelo usuário, como links e imagens, será renderizada no e-mail. Para escapar a sintaxe de links e imagens, invoque `Illuminate\Mail\Markdown::withSecuredEncoding()` no método `boot` do seu `AppServiceProvider`.

<a name="button-component"></a>
#### Componente de Botão

O componente de botão renderiza um link de botão centralizado. O componente aceita dois argumentos, uma `url` e uma `color` opcional. As cores suportadas são `primary`, `success` e `error`. Você pode adicionar quantos componentes de botão quiser a uma mensagem:

```blade
<x-mail::button :url="$url" color="success">
View Order
</x-mail::button>
```

<a name="panel-component"></a>
#### Componente de Painel

O componente de painel renderiza o bloco de texto fornecido em um painel que tem uma cor de fundo ligeiramente diferente do restante da mensagem. Isso permite chamar a atenção para um determinado bloco de texto:

```blade
<x-mail::panel>
This is the panel content.
</x-mail::panel>
```

<a name="table-component"></a>
#### Componente de Tabela

O componente de tabela permite transformar uma tabela Markdown em uma tabela HTML. O componente aceita a tabela Markdown como seu conteúdo. O alinhamento das colunas da tabela é suportado usando a sintaxe padrão de alinhamento de tabelas do Markdown:

```blade
<x-mail::table>
| Laravel       | Table         | Example       |
| ------------- | :-----------: | ------------: |
| Col 2 is      | Centered      | $10           |
| Col 3 is      | Right-Aligned | $20           |
</x-mail::table>
```

<a name="customizing-the-components"></a>
### Personalizando os Componentes

Você pode exportar todos os componentes de e-mail em Markdown para sua própria aplicação para personalização. Para exportar os componentes, use o comando Artisan `vendor:publish` para publicar a tag de asset `laravel-mail`:

```shell
php artisan vendor:publish --tag=laravel-mail
```

Esse comando publicará os componentes de e-mail em Markdown no diretório `resources/views/vendor/mail`. O diretório `mail` conterá um diretório `html` e um diretório `text`, cada um contendo suas respectivas representações de cada componente disponível. Você pode personalizar esses componentes como quiser.

<a name="customizing-the-css"></a>
#### Personalizando o CSS

Depois de exportar os componentes, o diretório `resources/views/vendor/mail/html/themes` conterá um arquivo `default.css`. Você pode personalizar o CSS nesse arquivo e seus estilos serão convertidos automaticamente em estilos CSS inline dentro das representações HTML das suas mensagens de e-mail em Markdown.

Se você quiser criar um tema totalmente novo para os componentes Markdown do Laravel, poderá colocar um arquivo CSS dentro do diretório `html/themes`. Depois de nomear e salvar seu arquivo CSS, atualize a opção `theme` do arquivo de configuração `config/mail.php` da sua aplicação para corresponder ao nome do seu novo tema.

Para personalizar o tema de um mailable individual, você pode definir a propriedade `$theme` da classe mailable com o nome do tema que deve ser usado ao enviar esse mailable.

<a name="sending-mail"></a>
## Enviando E-mail

Para enviar uma mensagem, use o método `to` na [facade](/docs/{{version}}/facades) `Mail`. O método `to` aceita um endereço de e-mail, uma instância de usuário ou uma coleção de usuários. Se você passar um objeto ou uma coleção de objetos, o mailer usará automaticamente suas propriedades `email` e `name` ao determinar os destinatários do e-mail, então certifique-se de que esses atributos estejam disponíveis nos seus objetos. Depois de especificar seus destinatários, você pode passar uma instância da sua classe mailable para o método `send`:

```php
<?php

namespace App\Http\Controllers;

use App\Mail\OrderShipped;
use App\Models\Order;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Mail;

class OrderShipmentController extends Controller
{
    /**
     * Ship the given order.
     */
    public function store(Request $request): RedirectResponse
    {
        $order = Order::findOrFail($request->order_id);

        // Ship the order...

        Mail::to($request->user())->send(new OrderShipped($order));

        return redirect('/orders');
    }
}
```

Você não está limitado apenas a especificar os destinatários "to" ao enviar uma mensagem. Você pode definir destinatários "to", "cc" e "bcc" encadeando seus respectivos métodos:

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->send(new OrderShipped($order));
```

<a name="looping-over-recipients"></a>
#### Iterando sobre os Destinatários

Ocasionalmente, você pode precisar enviar um mailable para uma lista de destinatários iterando sobre um array de destinatários / endereços de e-mail. No entanto, como o método `to` adiciona endereços de e-mail à lista de destinatários do mailable, cada iteração pelo loop enviará outro e-mail para cada destinatário anterior. Portanto, você deve sempre recriar a instância do mailable para cada destinatário:

```php
foreach (['taylor@example.com', 'dries@example.com'] as $recipient) {
    Mail::to($recipient)->send(new OrderShipped($order));
}
```

<a name="sending-mail-via-a-specific-mailer"></a>
#### Enviando E-mail via um Mailer Específico

Por padrão, o Laravel enviará e-mails usando o mailer configurado como mailer `default` no arquivo de configuração `mail` da sua aplicação. No entanto, você pode usar o método `mailer` para enviar uma mensagem usando uma configuração específica de mailer:

```php
Mail::mailer('postmark')
    ->to($request->user())
    ->send(new OrderShipped($order));
```

<a name="queueing-mail"></a>
### Colocando o E-mail na Fila

<a name="queueing-a-mail-message"></a>
#### Colocando uma Mensagem de E-mail na Fila

Como enviar mensagens de e-mail pode impactar negativamente o tempo de resposta da sua aplicação, muitos desenvolvedores optam por colocar mensagens de e-mail na fila para envio em segundo plano. O Laravel torna isso fácil usando sua [API de fila unificada](/docs/{{version}}/queues) integrada. Para colocar uma mensagem de e-mail na fila, use o método `queue` na facade `Mail` depois de especificar os destinatários da mensagem:

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->queue(new OrderShipped($order));
```

Esse método cuidará automaticamente de enviar um job para a fila para que a mensagem seja enviada em segundo plano. Você precisará [configurar suas filas](/docs/{{version}}/queues) antes de usar esse recurso.

<a name="delayed-message-queueing"></a>
#### Enfileirando Mensagens com Atraso

Se você quiser atrasar a entrega de uma mensagem de e-mail enfileirada, poderá usar o método `later`. Como seu primeiro argumento, o método `later` aceita uma instância `DateTime` indicando quando a mensagem deve ser enviada:

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->later(now()->plus(minutes: 10), new OrderShipped($order));
```

<a name="pushing-to-specific-queues"></a>
#### Enviando para Filas Específicas

Como todas as classes mailable geradas usando o comando `make:mail` usam o trait `Illuminate\Bus\Queueable`, você pode chamar os métodos `onQueue` e `onConnection` em qualquer instância de classe mailable, permitindo especificar a conexão e o nome da fila da mensagem:

```php
$message = (new OrderShipped($order))
    ->onConnection('sqs')
    ->onQueue('emails');

Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->queue($message);
```

Alternativamente, você pode especificar a conexão e a fila usando os atributos `Connection` e `Queue` na classe mailable:

```php
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Queue;

#[Connection('sqs')]
#[Queue('emails')]
class OrderShipped extends Mailable
{
    // ...
}
```

<a name="queueing-by-default"></a>
#### Enfileirando por Padrão

Se você tiver classes mailable que deseja que estejam sempre enfileiradas, poderá implementar o contrato `ShouldQueue` na classe. Agora, mesmo que você chame o método `send` ao enviar e-mail, o mailable ainda estará enfileirado, pois implementa o contrato:

```php
use Illuminate\Contracts\Queue\ShouldQueue;

class OrderShipped extends Mailable implements ShouldQueue
{
    // ...
}
```

<a name="queued-mailables-and-database-transactions"></a>
#### Mailables Enfileirados e Transações do Banco de Dados

Quando mailables enfileirados são despachados dentro de transações do banco de dados, eles podem ser processados pela fila antes que a transação do banco de dados seja confirmada. Quando isso acontece, quaisquer atualizações que você tenha feito em modelos ou registros do banco de dados durante a transação do banco de dados podem ainda não estar refletidas no banco de dados. Além disso, quaisquer modelos ou registros do banco de dados criados dentro da transação podem não existir no banco de dados. Se seu mailable depender desses modelos, erros inesperados poderão ocorrer quando o job que envia o mailable enfileirado for processado.

Se a opção de configuração `after_commit` da sua conexão de fila estiver definida como `false`, você ainda pode indicar que um determinado mailable enfileirado deve ser despachado depois que todas as transações abertas do banco de dados forem confirmadas, chamando o método `afterCommit` ao enviar a mensagem de e-mail:

```php
Mail::to($request->user())->send(
    (new OrderShipped($order))->afterCommit()
);
```

Alternativamente, você pode chamar o método `afterCommit` a partir do construtor do seu mailable:

```php
<?php

namespace App\Mail;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable implements ShouldQueue
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct()
    {
        $this->afterCommit();
    }
}
```

> [!NOTE]
> Para saber mais sobre como contornar esses problemas, consulte a documentação sobre [jobs enfileirados e transações do banco de dados](/docs/{{version}}/queues#jobs-and-database-transactions).

<a name="queued-email-failures"></a>
#### Falhas em E-mails Enfileirados

Quando um e-mail enfileirado falha, o método `failed` da classe mailable enfileirada será invocado, se tiver sido definido. A instância `Throwable` que causou a falha do e-mail enfileirado será passada para o método `failed`:

```php
<?php

namespace App\Mail;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;
use Throwable;

class OrderDelayed extends Mailable implements ShouldQueue
{
    use SerializesModels;

    /**
     * Handle a queued email's failure.
     */
    public function failed(Throwable $exception): void
    {
        // ...
    }
}
```

<a name="rendering-mailables"></a>
## Renderizando Mailables

Às vezes você pode querer capturar o conteúdo HTML de um mailable sem enviá-lo. Para isso, você pode chamar o método `render` do mailable. Esse método retornará o conteúdo HTML avaliado do mailable como uma string:

```php
use App\Mail\InvoicePaid;
use App\Models\Invoice;

$invoice = Invoice::find(1);

return (new InvoicePaid($invoice))->render();
```

<a name="previewing-mailables-in-the-browser"></a>
### Visualizando Mailables no Navegador

Ao projetar o template de um mailable, é conveniente visualizar rapidamente o mailable renderizado no seu navegador, como um template Blade típico. Por esse motivo, o Laravel permite retornar qualquer mailable diretamente de um closure de rota ou controlador. Quando um mailable é retornado, ele será renderizado e exibido no navegador, permitindo que você visualize rapidamente seu design sem precisar enviá-lo para um endereço de e-mail real:

```php
Route::get('/mailable', function () {
    $invoice = App\Models\Invoice::find(1);

    return new App\Mail\InvoicePaid($invoice);
});
```

<a name="localizing-mailables"></a>
## Localizando Mailables

O Laravel permite enviar mailables em um locale diferente do locale atual da requisição, e até mesmo lembrará esse locale se o e-mail for colocado na fila.

Para isso, a facade `Mail` oferece um método `locale` para definir o idioma desejado. A aplicação mudará para esse locale quando o template do mailable estiver sendo avaliado e depois voltará ao locale anterior quando a avaliação for concluída:

```php
Mail::to($request->user())->locale('es')->send(
    new OrderShipped($order)
);
```

<a name="user-preferred-locales"></a>
#### Locales Preferidos do Usuário

Às vezes, as aplicações armazenam o locale preferido de cada usuário. Ao implementar o contrato `HasLocalePreference` em um ou mais dos seus modelos, você pode instruir o Laravel a usar esse locale armazenado ao enviar e-mails:

```php
use Illuminate\Contracts\Translation\HasLocalePreference;

class User extends Model implements HasLocalePreference
{
    /**
     * Get the user's preferred locale.
     */
    public function preferredLocale(): string
    {
        return $this->locale;
    }
}
```

Depois de implementar a interface, o Laravel usará automaticamente o locale preferido ao enviar mailables e notificações para o modelo. Portanto, não há necessidade de chamar o método `locale` ao usar essa interface:

```php
Mail::to($request->user())->send(new OrderShipped($order));
```

<a name="testing-mailables"></a>
## Testes

<a name="testing-mailable-content"></a>
### Testando o Conteúdo do Mailable

O Laravel fornece vários métodos para inspecionar a estrutura do seu mailable. Além disso, o Laravel fornece vários métodos convenientes para testar se seu mailable contém o conteúdo que você espera:

```php tab=Pest
use App\Mail\InvoicePaid;
use App\Models\User;

test('mailable content', function () {
    $user = User::factory()->create();

    $mailable = new InvoicePaid($user);

    $mailable->assertFrom('jeffrey@example.com');
    $mailable->assertTo('taylor@example.com');
    $mailable->assertHasCc('abigail@example.com');
    $mailable->assertHasBcc('victoria@example.com');
    $mailable->assertHasReplyTo('tyler@example.com');
    $mailable->assertHasSubject('Invoice Paid');
    $mailable->assertHasTag('example-tag');
    $mailable->assertHasMetadata('key', 'value');

    $mailable->assertSeeInHtml($user->email);
    $mailable->assertDontSeeInHtml('Invoice Not Paid');
    $mailable->assertSeeInOrderInHtml(['Invoice Paid', 'Thanks']);

    $mailable->assertSeeInText($user->email);
    $mailable->assertDontSeeInText('Invoice Not Paid');
    $mailable->assertSeeInOrderInText(['Invoice Paid', 'Thanks']);

    $mailable->assertHasAttachment('/path/to/file');
    $mailable->assertHasAttachment(Attachment::fromPath('/path/to/file'));
    $mailable->assertHasAttachedData($pdfData, 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorage('/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorageDisk('s3', '/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
});
```

```php tab=PHPUnit
use App\Mail\InvoicePaid;
use App\Models\User;

public function test_mailable_content(): void
{
    $user = User::factory()->create();

    $mailable = new InvoicePaid($user);

    $mailable->assertFrom('jeffrey@example.com');
    $mailable->assertTo('taylor@example.com');
    $mailable->assertHasCc('abigail@example.com');
    $mailable->assertHasBcc('victoria@example.com');
    $mailable->assertHasReplyTo('tyler@example.com');
    $mailable->assertHasSubject('Invoice Paid');
    $mailable->assertHasTag('example-tag');
    $mailable->assertHasMetadata('key', 'value');

    $mailable->assertSeeInHtml($user->email);
    $mailable->assertDontSeeInHtml('Invoice Not Paid');
    $mailable->assertSeeInOrderInHtml(['Invoice Paid', 'Thanks']);

    $mailable->assertSeeInText($user->email);
    $mailable->assertDontSeeInText('Invoice Not Paid');
    $mailable->assertSeeInOrderInText(['Invoice Paid', 'Thanks']);

    $mailable->assertHasAttachment('/path/to/file');
    $mailable->assertHasAttachment(Attachment::fromPath('/path/to/file'));
    $mailable->assertHasAttachedData($pdfData, 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorage('/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorageDisk('s3', '/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
}
```

Como você pode imaginar, as asserções "HTML" afirmam que a versão HTML do seu mailable contém uma determinada string, enquanto as asserções "text" afirmam que a versão em texto simples do seu mailable contém uma determinada string.

<a name="testing-mailable-sending"></a>
### Testando o Envio do Mailable

Sugerimos testar o conteúdo dos seus mailables separadamente dos seus testes que afirmam que um determinado mailable foi "enviado" para um usuário específico. Normalmente, o conteúdo dos mailables não é relevante para o código que você está testando, e é suficiente simplesmente afirmar que o Laravel foi instruído a enviar um determinado mailable.

Você pode usar o método `fake` da facade `Mail` para impedir que e-mails sejam enviados. Depois de chamar o método `fake` da facade `Mail`, você pode então afirmar que mailables foram instruídos a serem enviados para usuários e até mesmo inspecionar os dados que os mailables receberam:

```php tab=Pest
<?php

use App\Mail\OrderShipped;
use Illuminate\Support\Facades\Mail;

test('orders can be shipped', function () {
    Mail::fake();

    // Perform order shipping...

    // Assert that no mailables were sent...
    Mail::assertNothingSent();

    // Assert that a mailable was sent...
    Mail::assertSent(OrderShipped::class);

    // Assert a mailable was sent twice...
    Mail::assertSent(OrderShipped::class, 2);

    // Assert a mailable was sent to an email address...
    Mail::assertSent(OrderShipped::class, 'example@laravel.com');

    // Assert a mailable was sent to multiple email addresses...
    Mail::assertSent(OrderShipped::class, ['example@laravel.com', '...']);

    // Assert a mailable was not sent...
    Mail::assertNotSent(AnotherMailable::class);

    // Assert a mailable was sent twice...
    Mail::assertSentTimes(OrderShipped::class, 2);

    // Assert that a mailable was sent exactly once...
    Mail::assertSentOnce(OrderShipped::class);

    // Assert 3 total mailables were sent...
    Mail::assertSentCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Mail\OrderShipped;
use Illuminate\Support\Facades\Mail;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Mail::fake();

        // Perform order shipping...

        // Assert that no mailables were sent...
        Mail::assertNothingSent();

        // Assert that a mailable was sent...
        Mail::assertSent(OrderShipped::class);

        // Assert a mailable was sent twice...
        Mail::assertSent(OrderShipped::class, 2);

        // Assert a mailable was sent to an email address...
        Mail::assertSent(OrderShipped::class, 'example@laravel.com');

        // Assert a mailable was sent to multiple email addresses...
        Mail::assertSent(OrderShipped::class, ['example@laravel.com', '...']);

        // Assert a mailable was not sent...
        Mail::assertNotSent(AnotherMailable::class);

        // Assert a mailable was sent twice...
        Mail::assertSentTimes(OrderShipped::class, 2);

        // Assert that a mailable was sent exactly once...
        Mail::assertSentOnce(OrderShipped::class);

        // Assert 3 total mailables were sent...
        Mail::assertSentCount(3);
    }
}
```

Se você estiver colocando mailables na fila para entrega em segundo plano, deverá usar o método `assertQueued` em vez de `assertSent`:

```php
Mail::assertQueued(OrderShipped::class);
Mail::assertQueuedOnce(OrderShipped::class);
Mail::assertNotQueued(OrderShipped::class);
Mail::assertNothingQueued();
Mail::assertQueuedCount(3);
```

Você também pode afirmar o número total de mailables que foram enviados ou colocados na fila usando o método `assertOutgoingCount`:

```php
Mail::assertOutgoingCount(3);
```

Você pode passar um closure para os métodos `assertSent`, `assertNotSent`, `assertQueued` ou `assertNotQueued` para afirmar que um mailable foi enviado e passa em um determinado "teste de veracidade". Se pelo menos um mailable foi enviado que passa no teste de veracidade fornecido, então a asserção será bem-sucedida:

```php
Mail::assertSent(function (OrderShipped $mail) use ($order) {
    return $mail->order->id === $order->id;
});
```

Ao chamar os métodos de asserção da facade `Mail`, a instância do mailable aceita pelo closure fornecido expõe métodos úteis para examinar o mailable:

```php
Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) use ($user) {
    return $mail->hasTo($user->email) &&
           $mail->hasCc('...') &&
           $mail->hasBcc('...') &&
           $mail->hasReplyTo('...') &&
           $mail->hasFrom('...') &&
           $mail->hasSubject('...') &&
           $mail->hasMetadata('order_id', $mail->order->id) &&
           $mail->usesMailer('ses');
});
```

A instância do mailable também inclui vários métodos úteis para examinar os anexos em um mailable:

```php
use Illuminate\Mail\Mailables\Attachment;

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) {
    return $mail->hasAttachment(
        Attachment::fromPath('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf')
    );
});

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) {
    return $mail->hasAttachment(
        Attachment::fromStorageDisk('s3', '/path/to/file')
    );
});

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) use ($pdfData) {
    return $mail->hasAttachment(
        Attachment::fromData(fn () => $pdfData, 'name.pdf')
    );
});
```

Você pode ter notado que existem dois métodos para afirmar que um e-mail não foi enviado: `assertNotSent` e `assertNotQueued`. Às vezes você pode querer afirmar que nenhum e-mail foi enviado **nem** colocado na fila. Para isso, você pode usar os métodos `assertNothingOutgoing` e `assertNotOutgoing`:

```php
Mail::assertNothingOutgoing();

Mail::assertNotOutgoing(function (OrderShipped $mail) use ($order) {
    return $mail->order->id === $order->id;
});
```

<a name="mail-and-local-development"></a>
## E-mail e Desenvolvimento Local

Ao desenvolver uma aplicação que envia e-mails, você provavelmente não quer realmente enviar e-mails para endereços de e-mail reais. O Laravel fornece várias maneiras de "desativar" o envio real de e-mails durante o desenvolvimento local.

<a name="log-driver"></a>
#### Driver de Log

Em vez de enviar seus e-mails, o driver de e-mail `log` gravará todas as mensagens de e-mail nos seus arquivos de log para inspeção. Normalmente, esse driver seria usado apenas durante o desenvolvimento local. Para obter mais informações sobre como configurar sua aplicação por ambiente, consulte a [documentação de configuração](/docs/{{version}}/configuration#environment-configuration).

<a name="mailtrap"></a>
#### HELO / Mailtrap Email Sandbox / Mailpit

Alternativamente, você pode usar um serviço como [HELO](https://usehelo.com) ou [Mailtrap Email Sandbox](https://mailtrap.io/email-sandbox/) e o driver `smtp` para enviar suas mensagens de e-mail para uma caixa de correio "simulada" onde você pode visualizá-las em um cliente de e-mail real. Essa abordagem tem o benefício de permitir que você realmente inspecione os e-mails finais no visualizador de mensagens do Mailtrap Email Sandbox.

Se você estiver usando o [Laravel Sail](/docs/{{version}}/sail), poderá visualizar suas mensagens usando o [Mailpit](https://github.com/axllent/mailpit). Quando o Sail estiver em execução, você pode acessar a interface do Mailpit em: `http://localhost:8025`.

<a name="using-a-global-to-address"></a>
#### Usando um Endereço `to` Global

Por fim, você pode especificar um endereço "to" global invocando o método `alwaysTo` oferecido pela facade `Mail`. Normalmente, esse método deve ser chamado a partir do método `boot` de um dos service providers da sua aplicação:

```php
use Illuminate\Support\Facades\Mail;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    if ($this->app->environment('local')) {
        Mail::alwaysTo('taylor@example.com');
    }
}
```

Ao usar o método `alwaysTo`, quaisquer endereços adicionais "cc" ou "bcc" nas mensagens de e-mail serão removidos.

<a name="events"></a>
## Eventos

O Laravel despacha dois eventos ao enviar mensagens de e-mail. O evento `MessageSending` é despachado antes de uma mensagem ser enviada, enquanto o evento `MessageSent` é despachado depois que uma mensagem foi enviada. Lembre-se, esses eventos são despachados quando o e-mail está sendo *enviado*, não quando é colocado na fila. Você pode criar [listeners de eventos](/docs/{{version}}/events) para esses eventos dentro da sua aplicação:

```php
use Illuminate\Mail\Events\MessageSending;
// use Illuminate\Mail\Events\MessageSent;

class LogMessage
{
    /**
     * Handle the event.
     */
    public function handle(MessageSending $event): void
    {
        // ...
    }
}
```

<a name="custom-transports"></a>
## Transportes Personalizados

O Laravel inclui vários transportes de e-mail; no entanto, você pode querer escrever seus próprios transportes para entregar e-mails por meio de outros serviços que o Laravel não suporta por padrão. Para começar, defina uma classe que estenda a classe `Symfony\Component\Mailer\Transport\AbstractTransport`. Em seguida, implemente os métodos `doSend` e `__toString` no seu transporte:

```php
<?php

namespace App\Mail;

use MailchimpTransactional\ApiClient;
use Symfony\Component\Mailer\SentMessage;
use Symfony\Component\Mailer\Transport\AbstractTransport;
use Symfony\Component\Mime\Address;
use Symfony\Component\Mime\MessageConverter;

class MailchimpTransport extends AbstractTransport
{
    /**
     * Create a new Mailchimp transport instance.
     */
    public function __construct(
        protected ApiClient $client,
    ) {
        parent::__construct();
    }

    /**
     * {@inheritDoc}
     */
    protected function doSend(SentMessage $message): void
    {
        $email = MessageConverter::toEmail($message->getOriginalMessage());

        $this->client->messages->send(['message' => [
            'from_email' => $email->getFrom(),
            'to' => collect($email->getTo())->map(function (Address $email) {
                return ['email' => $email->getAddress(), 'type' => 'to'];
            })->all(),
            'subject' => $email->getSubject(),
            'text' => $email->getTextBody(),
        ]]);
    }

    /**
     * Get the string representation of the transport.
     */
    public function __toString(): string
    {
        return 'mailchimp';
    }
}
```

Depois de definir seu transporte personalizado, você pode registrá-lo por meio do método `extend` fornecido pela facade `Mail`. Normalmente, isso deve ser feito dentro do método `boot` do `AppServiceProvider` da sua aplicação. Um argumento `$config` será passado para o closure fornecido ao método `extend`. Esse argumento conterá o array de configuração definido para o mailer no arquivo de configuração `config/mail.php` da sua aplicação:

```php
use App\Mail\MailchimpTransport;
use Illuminate\Support\Facades\Mail;
use MailchimpTransactional\ApiClient;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Mail::extend('mailchimp', function (array $config = []) {
        $client = new ApiClient;

        $client->setApiKey($config['key']);

        return new MailchimpTransport($client);
    });
}
```

Depois que seu transporte personalizado for definido e registrado, você pode criar uma definição de mailer dentro do arquivo de configuração `config/mail.php` da sua aplicação que utilize o novo transporte:

```php
'mailchimp' => [
    'transport' => 'mailchimp',
    'key' => env('MAILCHIMP_API_KEY'),
    // ...
],
```

<a name="additional-symfony-transports"></a>
### Transportes Adicionais do Symfony

O Laravel inclui suporte para alguns transportes de e-mail existentes mantidos pelo Symfony, como Mailgun e Postmark. No entanto, você pode querer estender o Laravel com suporte para transportes adicionais mantidos pelo Symfony. Você pode fazer isso exigindo o mailer do Symfony necessário via Composer e registrando o transporte no Laravel. Por exemplo, você pode instalar e registrar o mailer do Symfony "Brevo" (anteriormente "Sendinblue"):

```shell
composer require symfony/brevo-mailer symfony/http-client
```

Depois que o pacote mailer do Brevo for instalado, você pode adicionar uma entrada para suas credenciais da API do Brevo ao arquivo de configuração `services` da sua aplicação:

```php
'brevo' => [
    'key' => env('BREVO_API_KEY'),
],
```

Em seguida, você pode usar o método `extend` da facade `Mail` para registrar o transporte no Laravel. Normalmente, isso deve ser feito dentro do método `boot` de um service provider:

```php
use Illuminate\Support\Facades\Mail;
use Symfony\Component\Mailer\Bridge\Brevo\Transport\BrevoTransportFactory;
use Symfony\Component\Mailer\Transport\Dsn;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Mail::extend('brevo', function () {
        return (new BrevoTransportFactory)->create(
            new Dsn(
                'brevo+api',
                'default',
                config('services.brevo.key')
            )
        );
    });
}
```

Depois que seu transporte for registrado, você pode criar uma definição de mailer dentro do arquivo de configuração `config/mail.php` da sua aplicação que utilize o novo transporte:

```php
'brevo' => [
    'transport' => 'brevo',
    // ...
],
```
