# Laravel Valet

- [Introdução](#introduction)
- [Instalação](#installation)
    - [Atualizando o Valet](#upgrading-valet)
- [Servindo Sites](#serving-sites)
    - [O Comando "Park"](#the-park-command)
    - [O Comando "Link"](#the-link-command)
    - [Protegendo Sites com TLS](#securing-sites)
    - [Servindo um Site Padrão](#serving-a-default-site)
    - [Versões do PHP por Site](#per-site-php-versions)
- [Compartilhando Sites](#sharing-sites)
    - [Compartilhando Sites na Sua Rede Local](#sharing-sites-on-your-local-network)
- [Variáveis de Ambiente Específicas do Site](#site-specific-environment-variables)
- [Serviços de Proxy](#proxying-services)
- [Drivers Personalizados do Valet](#custom-valet-drivers)
    - [Drivers Locais](#local-drivers)
- [Outros Comandos do Valet](#other-valet-commands)
- [Diretórios e Arquivos do Valet](#valet-directories-and-files)
    - [Acesso ao Disco](#disk-access)

<a name="introduction"></a>
## Introdução

> [!NOTE]
> Procurando uma maneira ainda mais fácil de desenvolver aplicações Laravel no macOS ou no Windows? Conheça o [Laravel Herd](https://herd.laravel.com). O Herd inclui tudo o que você precisa para começar a desenvolver com o Laravel, incluindo o Valet, o PHP e o Composer.

[Laravel Valet](https://github.com/laravel/valet) é um ambiente de desenvolvimento para minimalistas do macOS. O Laravel Valet configura seu Mac para sempre executar o [Nginx](https://www.nginx.com/) em segundo plano quando sua máquina é iniciada. Então, usando o [DnsMasq](https://en.wikipedia.org/wiki/Dnsmasq), o Valet faz proxy de todas as requisições no domínio `*.test` para apontar para sites instalados na sua máquina local.

Em outras palavras, o Valet é um ambiente de desenvolvimento Laravel extremamente rápido que usa aproximadamente 7 MB de RAM. O Valet não é um substituto completo do [Sail](/docs/{{version}}/sail) ou do [Homestead](/docs/{{version}}/homestead), mas oferece uma ótima alternativa se você deseja o básico de forma flexível, prefere velocidade extrema ou está trabalhando em uma máquina com quantidade limitada de RAM.

Pronto para uso, o suporte do Valet inclui, mas não se limita a:

<style>
    #valet-support > ul {
        column-count: 3; -moz-column-count: 3; -webkit-column-count: 3;
        line-height: 1.9;
    }
</style>

<div id="valet-support" markdown="1">

- [Laravel](https://laravel.com)
- [Bedrock](https://roots.io/bedrock/)
- [CakePHP 3](https://cakephp.org)
- [ConcreteCMS](https://www.concretecms.com/)
- [Contao](https://contao.org/en/)
- [Craft](https://craftcms.com)
- [Drupal](https://www.drupal.org/)
- [ExpressionEngine](https://www.expressionengine.com/)
- [Jigsaw](https://jigsaw.tighten.co)
- [Joomla](https://www.joomla.org/)
- [Katana](https://github.com/themsaid/katana)
- [Kirby](https://getkirby.com/)
- [Magento](https://magento.com/)
- [OctoberCMS](https://octobercms.com/)
- [Sculpin](https://sculpin.io/)
- [Slim](https://www.slimframework.com)
- [Statamic](https://statamic.com)
- HTML Estático
- [Symfony](https://symfony.com)
- [WordPress](https://wordpress.org)
- [Zend](https://framework.zend.com)

</div>

No entanto, você pode estender o Valet com seus próprios [drivers personalizados](#custom-valet-drivers).

<a name="installation"></a>
## Instalação

> [!WARNING]
> O Valet requer macOS e [Homebrew](https://brew.sh/). Antes da instalação, você deve garantir que nenhum outro programa, como Apache ou Nginx, esteja vinculado à porta 80 da sua máquina local.

Para começar, primeiro você precisa garantir que o Homebrew esteja atualizado usando o comando `update`:

```shell
brew update
```

Em seguida, você deve usar o Homebrew para instalar o PHP:

```shell
brew install php
```

Depois de instalar o PHP, você está pronto para instalar o [gerenciador de pacotes Composer](https://getcomposer.org). Além disso, você deve garantir que o diretório `$HOME/.composer/vendor/bin` esteja no "PATH" do seu sistema. Após a instalação do Composer, você pode instalar o Laravel Valet como um pacote global do Composer:

```shell
composer global require laravel/valet
```

Finalmente, você pode executar o comando `install` do Valet. Isso configurará e instalará o Valet e o DnsMasq. Além disso, os daemons dos quais o Valet depende serão configurados para serem iniciados quando o seu sistema for iniciado:

```shell
valet install
```

Depois que o Valet estiver instalado, tente fazer ping em qualquer domínio `*.test` no seu terminal usando um comando como `ping foobar.test`. Se o Valet estiver instalado corretamente, você deverá ver esse domínio respondendo em `127.0.0.1`.

O Valet iniciará automaticamente seus serviços necessários cada vez que sua máquina for inicializada.

<a name="php-versions"></a>
#### Versões do PHP

> [!NOTE]
> Em vez de modificar a versão global do PHP, você pode instruir o Valet a usar versões do PHP por site usando o [comando](#per-site-php-versions) `isolate`.

O Valet permite que você alterne as versões do PHP usando o comando `valet use php@version`. O Valet instalará a versão do PHP especificada por meio do Homebrew se ela ainda não estiver instalada:

```shell
valet use php@8.2

valet use php
```

Você também pode criar um arquivo `.valetrc` na raiz do seu projeto. O arquivo `.valetrc` deve conter a versão do PHP que o site deve usar:

```shell
php=php@8.2
```

Depois que esse arquivo for criado, basta executar o comando `valet use` e o comando determinará a versão preferida do PHP do site lendo o arquivo.

> [!WARNING]
> O Valet serve apenas uma versão do PHP por vez, mesmo que você tenha várias versões do PHP instaladas.

<a name="database"></a>
#### Banco de Dados

Se a sua aplicação precisar de um banco de dados, conheça o [DBngin](https://dbngin.com), que oferece uma ferramenta gratuita e completa de gerenciamento de bancos de dados que inclui MySQL, PostgreSQL e Redis. Depois que o DBngin for instalado, você pode se conectar ao seu banco de dados em `127.0.0.1` usando o nome de usuário `root` e uma string vazia para a senha.

<a name="resetting-your-installation"></a>
#### Redefinindo Sua Instalação

Se você estiver tendo problemas para fazer sua instalação do Valet funcionar corretamente, executar o comando `composer global require laravel/valet` seguido de `valet install` redefinirá sua instalação e poderá resolver diversos problemas. Em casos raros, pode ser necessário "redefinir completamente" o Valet executando `valet uninstall --force` seguido de `valet install`.

<a name="upgrading-valet"></a>
### Atualizando o Valet

Você pode atualizar sua instalação do Valet executando o comando `composer global require laravel/valet` no seu terminal. Após a atualização, é uma boa prática executar o comando `valet install` para que o Valet possa fazer atualizações adicionais nos seus arquivos de configuração, se necessário.

<a name="upgrading-to-valet-4"></a>
#### Atualizando para o Valet 4

Se você estiver atualizando do Valet 3 para o Valet 4, siga as etapas a seguir para atualizar corretamente sua instalação do Valet:

<div class="content-list" markdown="1">

- Se você adicionou arquivos `.valetphprc` para personalizar a versão do PHP do seu site, renomeie cada arquivo `.valetphprc` para `.valetrc`. Em seguida, adicione `php=` ao início do conteúdo existente do arquivo `.valetrc`.
- Atualize todos os drivers personalizados para corresponder ao namespace, à extensão, aos type-hints e aos type-hints de retorno do novo sistema de drivers. Você pode consultar o [SampleValetDriver](https://github.com/laravel/valet/blob/d7787c025e60abc24a5195dc7d4c5c6f2d984339/cli/stubs/SampleValetDriver.php) do Valet como exemplo.
- Se você usa o PHP 7.1 - 7.4 para servir seus sites, certifique-se de ainda usar o Homebrew para instalar uma versão do PHP 8.0 ou superior, pois o Valet usará essa versão, mesmo que não seja a sua versão vinculada principal, para executar alguns de seus scripts.

</div>

<a name="serving-sites"></a>
## Servindo Sites

Depois que o Valet estiver instalado, você está pronto para começar a servir suas aplicações Laravel. O Valet oferece dois comandos para ajudar você a servir suas aplicações: `park` e `link`.

<a name="the-park-command"></a>
### O Comando `park`

O comando `park` registra um diretório na sua máquina que contém suas aplicações. Depois que o diretório tiver sido "parked" com o Valet, todos os diretórios dentro desse diretório ficarão acessíveis no seu navegador web em `http://<directory-name>.test`:

```shell
cd ~/Sites

valet park
```

Isso é tudo. Agora, qualquer aplicação que você criar dentro do seu diretório "parked" será servida automaticamente usando a convenção `http://<directory-name>.test`. Assim, se o seu diretório parked contiver um diretório chamado "laravel", a aplicação dentro desse diretório ficará acessível em `http://laravel.test`. Além disso, o Valet permite automaticamente que você acesse o site usando subdomínios curinga (`http://foo.laravel.test`).

<a name="the-link-command"></a>
### O Comando `link`

O comando `link` também pode ser usado para servir suas aplicações Laravel. Esse comando é útil se você deseja servir um único site em um diretório e não o diretório inteiro:

```shell
cd ~/Sites/laravel

valet link
```

Depois que uma aplicação tiver sido vinculada ao Valet usando o comando `link`, você pode acessar a aplicação usando o nome do seu diretório. Assim, o site vinculado no exemplo acima pode ser acessado em `http://laravel.test`. Além disso, o Valet permite automaticamente que você acesse o site usando subdomínios curinga (`http://foo.laravel.test`).

Se você quiser servir a aplicação em um hostname diferente, pode passar o hostname para o comando `link`. Por exemplo, você pode executar o comando a seguir para disponibilizar uma aplicação em `http://application.test`:

```shell
cd ~/Sites/laravel

valet link application
```

Claro, você também pode servir aplicações em subdomínios usando o comando `link`:

```shell
valet link api.application
```

Você pode executar o comando `links` para exibir uma lista de todos os seus diretórios vinculados:

```shell
valet links
```

O comando `unlink` pode ser usado para destruir o link simbólico de um site:

```shell
cd ~/Sites/laravel

valet unlink
```

<a name="securing-sites"></a>
### Protegendo Sites com TLS

Por padrão, o Valet serve sites por HTTP. No entanto, se você quiser servir um site por TLS criptografado usando HTTP/2, pode usar o comando `secure`. Por exemplo, se o seu site estiver sendo servido pelo Valet no domínio `laravel.test`, você deve executar o comando a seguir para protegê-lo:

```shell
valet secure laravel
```

Para "desproteger" um site e voltar a servir seu tráfego por HTTP puro, use o comando `unsecure`. Como o comando `secure`, esse comando aceita o hostname que você deseja desproteger:

```shell
valet unsecure laravel
```

<a name="serving-a-default-site"></a>
### Servindo um Site Padrão

Às vezes, você pode desejar configurar o Valet para servir um site "padrão" em vez de um `404` quando visitar um domínio `test` desconhecido. Para fazer isso, você pode adicionar uma opção `default` ao seu arquivo de configuração `~/.config/valet/config.json` contendo o caminho para o site que deve servir como seu site padrão:

    "default": "/Users/Sally/Sites/example-site",

<a name="per-site-php-versions"></a>
### Versões do PHP por Site

Por padrão, o Valet usa sua instalação global do PHP para servir seus sites. No entanto, se você precisar oferecer suporte a várias versões do PHP em diversos sites, pode usar o comando `isolate` para especificar qual versão do PHP um determinado site deve usar. O comando `isolate` configura o Valet para usar a versão do PHP especificada para o site localizado no seu diretório de trabalho atual:

```shell
cd ~/Sites/example-site

valet isolate php@8.0
```

Se o nome do seu site não corresponder ao nome do diretório que o contém, você pode especificar o nome do site usando a opção `--site`:

```shell
valet isolate php@8.0 --site="site-name"
```

Para sua conveniência, você pode usar os comandos `valet php`, `composer` e `which-php` para fazer proxy de chamadas para o CLI ou a ferramenta do PHP apropriada com base na versão do PHP configurada do site:

```shell
valet php
valet composer
valet which-php
```

Você pode executar o comando `isolated` para exibir uma lista de todos os seus sites isolados e suas versões do PHP:

```shell
valet isolated
```

Para reverter um site de volta à versão do PHP instalada globalmente pelo Valet, você pode invocar o comando `unisolate` a partir do diretório raiz do site:

```shell
valet unisolate
```

<a name="sharing-sites"></a>
## Compartilhando Sites

O Valet inclui um comando para compartilhar seus sites locais com o mundo, oferecendo uma maneira fácil de testar seu site em dispositivos móveis ou compartilhá-lo com membros da equipe e clientes.

Pronto para uso, o Valet oferece suporte ao compartilhamento dos seus sites via ngrok ou Expose. Antes de compartilhar um site, você deve atualizar sua configuração do Valet usando o comando `share-tool`, especificando `ngrok`, `expose` ou `cloudflared`:

```shell
valet share-tool ngrok
```

Se você escolher uma ferramenta e não a tiver instalada via Homebrew (para ngrok e cloudflared) ou Composer (para Expose), o Valet solicitará automaticamente que você a instale. Claro, ambas as ferramentas exigem que você autentique sua conta do ngrok ou do Expose antes de poder começar a compartilhar sites.

Para compartilhar um site, navegue até o diretório do site no seu terminal e execute o comando `share` do Valet. Uma URL publicamente acessível será colocada na sua área de transferência e estará pronta para ser colada diretamente no seu navegador ou compartilhada com sua equipe:

```shell
cd ~/Sites/laravel

valet share
```

Para parar de compartilhar seu site, você pode pressionar `Control + C`.

> [!WARNING]
> Se você estiver usando um servidor DNS personalizado (como `1.1.1.1`), o compartilhamento via ngrok pode não funcionar corretamente. Se esse for o caso na sua máquina, abra as configurações do sistema do seu Mac, vá para as configurações de Rede, abra as configurações Avançadas, depois vá para a guia DNS e adicione `127.0.0.1` como seu primeiro servidor DNS.

<a name="sharing-sites-via-ngrok"></a>
#### Compartilhando Sites via Ngrok

Compartilhar seu site usando o ngrok exige que você [crie uma conta no ngrok](https://dashboard.ngrok.com/signup) e [configure um token de autenticação](https://dashboard.ngrok.com/get-started/your-authtoken). Depois de ter um token de autenticação, você pode atualizar sua configuração do Valet com esse token:

```shell
valet set-ngrok-token YOUR_TOKEN_HERE
```

> [!NOTE]
> Você pode passar parâmetros adicionais do ngrok para o comando share, como `valet share --region=eu`. Para obter mais informações, consulte a [documentação do ngrok](https://ngrok.com/docs).

<a name="sharing-sites-via-expose"></a>
#### Compartilhando Sites via Expose

Compartilhar seu site usando o Expose exige que você [crie uma conta no Expose](https://expose.dev/register) e [se autentique no Expose por meio do seu token de autenticação](https://expose.dev/docs/getting-started/getting-your-token).

Você pode consultar a [documentação do Expose](https://expose.dev/docs) para obter informações sobre os parâmetros adicionais de linha de comando que ela oferece suporte.

<a name="sharing-sites-on-your-local-network"></a>
### Compartilhando Sites na Sua Rede Local

O Valet restringe o tráfego de entrada à interface interna `127.0.0.1` por padrão para que sua máquina de desenvolvimento não fique exposta a riscos de segurança da Internet.

Se você deseja permitir que outros dispositivos na sua rede local acessem os sites do Valet na sua máquina por meio do endereço IP dela (por exemplo: `192.168.1.10/application.test`), será necessário editar manualmente o arquivo de configuração do Nginx apropriado para aquele site para remover a restrição na diretiva `listen`. Você deve remover o prefixo `127.0.0.1:` na diretiva `listen` para as portas 80 e 443.

Se você não executou `valet secure` no projeto, pode abrir o acesso de rede para todos os sites não HTTPS editando o arquivo `/usr/local/etc/nginx/valet/valet.conf`. No entanto, se você estiver servindo o site do projeto por HTTPS (você executou `valet secure` para o site), deverá editar o arquivo `~/.config/valet/Nginx/app-name.test`.

Depois de atualizar sua configuração do Nginx, execute o comando `valet restart` para aplicar as alterações de configuração.

<a name="site-specific-environment-variables"></a>
## Variáveis de Ambiente Específicas do Site

Algumas aplicações que usam outros frameworks podem depender de variáveis de ambiente do servidor, mas não oferecem uma maneira de essas variáveis serem configuradas dentro do seu projeto. O Valet permite que você configure variáveis de ambiente específicas do site adicionando um arquivo `.valet-env.php` na raiz do seu projeto. Esse arquivo deve retornar um array de pares site / variável de ambiente que serão adicionados ao array global `$_SERVER` para cada site especificado no array:

```php
<?php

return [
    // Set $_SERVER['key'] to "value" for the laravel.test site...
    'laravel' => [
        'key' => 'value',
    ],

    // Set $_SERVER['key'] to "value" for all sites...
    '*' => [
        'key' => 'value',
    ],
];
```

<a name="proxying-services"></a>
## Serviços de Proxy

Às vezes, você pode desejar fazer proxy de um domínio do Valet para outro serviço na sua máquina local. Por exemplo, você pode ocasionalmente precisar executar o Valet enquanto também executa um site separado no Docker; no entanto, o Valet e o Docker não podem ambos se vincular à porta 80 ao mesmo tempo.

Para resolver isso, você pode usar o comando `proxy` para gerar um proxy. Por exemplo, você pode fazer proxy de todo o tráfego de `http://elasticsearch.test` para `http://127.0.0.1:9200`:

```shell
# Proxy over HTTP...
valet proxy elasticsearch http://127.0.0.1:9200

# Proxy over TLS + HTTP/2...
valet proxy elasticsearch http://127.0.0.1:9200 --secure
```

Você pode remover um proxy usando o comando `unproxy`:

```shell
valet unproxy elasticsearch
```

Você pode usar o comando `proxies` para listar todas as configurações de sites que estão com proxy:

```shell
valet proxies
```

<a name="custom-valet-drivers"></a>
## Drivers Personalizados do Valet

Você pode escrever seu próprio "driver" do Valet para servir aplicações PHP executadas em um framework ou CMS que não é suportado nativamente pelo Valet. Quando você instala o Valet, um diretório `~/.config/valet/Drivers` é criado, contendo um arquivo `SampleValetDriver.php`. Esse arquivo contém uma implementação de driver de exemplo para demonstrar como escrever um driver personalizado. Escrever um driver exige apenas que você implemente três métodos: `serves`, `isStaticFile` e `frontControllerPath`.

Todos os três métodos recebem os valores `$sitePath`, `$siteName` e `$uri` como argumentos. O `$sitePath` é o caminho totalmente qualificado para o site sendo servido na sua máquina, como `/Users/Lisa/Sites/my-project`. O `$siteName` é a parte "host" / "nome do site" do domínio (`my-project`). O `$uri` é a URI da requisição de entrada (`/foo/bar`).

Depois de concluir seu driver personalizado do Valet, coloque-o no diretório `~/.config/valet/Drivers` usando a convenção de nomenclatura `FrameworkValetDriver.php`. Por exemplo, se você estiver escrevendo um driver personalizado do Valet para o WordPress, o nome do arquivo deve ser `WordPressValetDriver.php`.

Vamos dar uma olhada em uma implementação de exemplo de cada método que seu driver personalizado do Valet deve implementar.

<a name="the-serves-method"></a>
#### O Método `serves`

O método `serves` deve retornar `true` se o seu driver deve lidar com a requisição de entrada. Caso contrário, o método deve retornar `false`. Portanto, dentro desse método, você deve tentar determinar se o `$sitePath` fornecido contém um projeto do tipo que você está tentando servir.

Por exemplo, vamos imaginar que estamos escrevendo um `WordPressValetDriver`. Nosso método `serves` pode ser algo como isto:

```php
/**
 * Determine if the driver serves the request.
 */
public function serves(string $sitePath, string $siteName, string $uri): bool
{
    return is_dir($sitePath.'/wp-admin');
}
```

<a name="the-isstaticfile-method"></a>
#### O Método `isStaticFile`

O `isStaticFile` deve determinar se a requisição de entrada é para um arquivo "estático", como uma imagem ou uma folha de estilo. Se o arquivo for estático, o método deve retornar o caminho totalmente qualificado para o arquivo estático em disco. Se a requisição de entrada não for para um arquivo estático, o método deve retornar `false`:

```php
/**
 * Determine if the incoming request is for a static file.
 *
 * @return string|false
 */
public function isStaticFile(string $sitePath, string $siteName, string $uri)
{
    if (file_exists($staticFilePath = $sitePath.'/public/'.$uri)) {
        return $staticFilePath;
    }

    return false;
}
```

> [!WARNING]
> O método `isStaticFile` só será chamado se o método `serves` retornar `true` para a requisição de entrada e a URI da requisição não for `/`.

<a name="the-frontcontrollerpath-method"></a>
#### O Método `frontControllerPath`

O método `frontControllerPath` deve retornar o caminho totalmente qualificado para o "front controller" da sua aplicação, que normalmente é um arquivo "index.php" ou equivalente:

```php
/**
 * Get the fully resolved path to the application's front controller.
 */
public function frontControllerPath(string $sitePath, string $siteName, string $uri): string
{
    return $sitePath.'/public/index.php';
}
```

<a name="local-drivers"></a>
### Drivers Locais

Se você deseja definir um driver personalizado do Valet para uma única aplicação, crie um arquivo `LocalValetDriver.php` no diretório raiz da aplicação. Seu driver personalizado pode estender a classe base `ValetDriver` ou estender um driver específico de aplicação existente, como o `LaravelValetDriver`:

```php
use Valet\Drivers\LaravelValetDriver;

class LocalValetDriver extends LaravelValetDriver
{
    /**
     * Determine if the driver serves the request.
     */
    public function serves(string $sitePath, string $siteName, string $uri): bool
    {
        return true;
    }

    /**
     * Get the fully resolved path to the application's front controller.
     */
    public function frontControllerPath(string $sitePath, string $siteName, string $uri): string
    {
        return $sitePath.'/public_html/index.php';
    }
}
```

<a name="other-valet-commands"></a>
## Outros Comandos do Valet

<div class="overflow-auto">

| Comando | Descrição |
| --- | --- |
| `valet list` | Exibe uma lista de todos os comandos do Valet. |
| `valet diagnose` | Produz diagnósticos para ajudar na depuração do Valet. |
| `valet directory-listing` | Determina o comportamento da listagem de diretórios. O padrão é "off", que renderiza uma página 404 para diretórios. |
| `valet forget` | Execute este comando a partir de um diretório "parked" para removê-lo da lista de diretórios parked. |
| `valet log` | Exibe uma lista de logs gravados pelos serviços do Valet. |
| `valet paths` | Exibe todos os seus caminhos "parked". |
| `valet restart` | Reinicia os daemons do Valet. |
| `valet start` | Inicia os daemons do Valet. |
| `valet stop` | Para os daemons do Valet. |
| `valet trust` | Adiciona arquivos sudoers para o Brew e o Valet para permitir que os comandos do Valet sejam executados sem solicitar sua senha. |
| `valet uninstall` | Desinstala o Valet: mostra instruções para desinstalação manual. Passe a opção `--force` para excluir agressivamente todos os recursos do Valet. |

</div>

<a name="valet-directories-and-files"></a>
## Diretórios e Arquivos do Valet

Você pode achar as informações a seguir sobre diretórios e arquivos úteis ao solucionar problemas no seu ambiente Valet:

#### `~/.config/valet`

Contém toda a configuração do Valet. Talvez você deseje manter um backup desse diretório.

#### `~/.config/valet/dnsmasq.d/`

Este diretório contém a configuração do DNSMasq.

#### `~/.config/valet/Drivers/`

Este diretório contém os drivers do Valet. Os drivers determinam como um determinado framework / CMS é servido.

#### `~/.config/valet/Nginx/`

Este diretório contém todas as configurações de sites do Nginx do Valet. Esses arquivos são reconstruídos ao executar os comandos `install` e `secure`.

#### `~/.config/valet/Sites/`

Este diretório contém todos os links simbólicos dos seus [projetos vinculados](#the-link-command).

#### `~/.config/valet/config.json`

Este arquivo é o arquivo de configuração principal do Valet.

#### `~/.config/valet/valet.sock`

Este arquivo é o socket do PHP-FPM usado pela instalação do Nginx do Valet. Ele só existirá se o PHP estiver em execução corretamente.

#### `~/.config/valet/Log/fpm-php.www.log`

Este arquivo é o log do usuário para erros do PHP.

#### `~/.config/valet/Log/nginx-error.log`

Este arquivo é o log do usuário para erros do Nginx.

#### `/usr/local/var/log/php-fpm.log`

Este arquivo é o log do sistema para erros do PHP-FPM.

#### `/usr/local/var/log/nginx`

Este diretório contém os logs de acesso e de erro do Nginx.

#### `/usr/local/etc/php/X.X/conf.d`

Este diretório contém os arquivos `*.ini` para diversas configurações do PHP.

#### `/usr/local/etc/php/X.X/php-fpm.d/valet-fpm.conf`

Este arquivo é o arquivo de configuração do pool do PHP-FPM.

#### `~/.composer/vendor/laravel/valet/cli/stubs/secure.valet.conf`

Este arquivo é a configuração padrão do Nginx usada para construir certificados SSL para seus sites.

<a name="disk-access"></a>
### Acesso ao Disco

Desde o macOS 10.14, [o acesso a alguns arquivos e diretórios é restrito por padrão](https://manuals.info.apple.com/MANUALS/1000/MA1902/en_US/apple-platform-security-guide.pdf). Essas restrições incluem os diretórios Desktop, Documents e Downloads. Além disso, o acesso a volumes de rede e volumes removíveis é restrito. Portanto, o Valet recomenda que as pastas dos seus sites estejam localizadas fora desses locais protegidos.

No entanto, se você deseja servir sites a partir de um desses locais, será necessário conceder ao Nginx o "Acesso Total ao Disco". Caso contrário, você pode encontrar erros do servidor ou outro comportamento imprevisível do Nginx, especialmente ao servir assets estáticos. Normalmente, o macOS solicitará automaticamente que você conceda ao Nginx acesso total a esses locais. Ou você pode fazer isso manualmente via `System Preferences` > `Security & Privacy` > `Privacy` e selecionando `Full Disk Access`. Em seguida, habilite quaisquer entradas `nginx` no painel da janela principal.
