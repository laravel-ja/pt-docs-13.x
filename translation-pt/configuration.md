# Configuração

- [Introdução](#introduction)
- [Configuração de Ambiente](#environment-configuration)
    - [Tipos de Variáveis de Ambiente](#environment-variable-types)
    - [Recuperando a Configuração de Ambiente](#retrieving-environment-configuration)
    - [Determinando o Ambiente Atual](#determining-the-current-environment)
    - [Criptografando Arquivos de Ambiente](#encrypting-environment-files)
- [Acessando Valores de Configuração](#accessing-configuration-values)
- [Cache de Configuração](#configuration-caching)
- [Publicação de Configuração](#configuration-publishing)
- [Modo de Depuração](#debug-mode)
- [Modo de Manutenção](#maintenance-mode)

<a name="introduction"></a>
## Introdução

Todos os arquivos de configuração do framework Laravel ficam armazenados no diretório `config`. Cada opção está documentada, então sinta-se à vontade para revisar os arquivos e se familiarizar com as opções disponíveis para você.

Esses arquivos de configuração permitem configurar coisas como as informações de conexão com o banco de dados, as informações do servidor de e-mail, além de vários outros valores de configuração principais, como a URL da sua aplicação e a chave de criptografia.

<a name="the-about-command"></a>
#### O Comando `about`

O Laravel pode exibir uma visão geral da configuração, dos drivers e do ambiente da sua aplicação por meio do comando Artisan `about`.

```shell
php artisan about
```

Se você estiver interessado apenas em uma seção específica da saída da visão geral da aplicação, poderá filtrar essa seção usando a opção `--only`:

```shell
php artisan about --only=environment
```

Ou, para explorar em detalhes os valores de um arquivo de configuração específico, você pode usar o comando Artisan `config:show`:

```shell
php artisan config:show database
```

<a name="environment-configuration"></a>
## Configuração de Ambiente

Muitas vezes é útil ter valores de configuração diferentes com base no ambiente em que a aplicação está em execução. Por exemplo, você pode querer usar um driver de cache diferente localmente do que usa no seu servidor de produção.

Para facilitar isso, o Laravel utiliza a biblioteca PHP [DotEnv](https://github.com/vlucas/phpdotenv). Em uma instalação nova do Laravel, o diretório raiz da sua aplicação conterá um arquivo `.env.example` que define muitas variáveis de ambiente comuns. Durante o processo de instalação do Laravel, esse arquivo será copiado automaticamente para `.env`.

O arquivo `.env` padrão do Laravel contém alguns valores de configuração comuns que podem diferir dependendo de a sua aplicação estar sendo executada localmente ou em um servidor web de produção. Esses valores são então lidos pelos arquivos de configuração dentro do diretório `config` usando a função `env` do Laravel.

Se você estiver desenvolvendo com uma equipe, talvez queira continuar incluindo e atualizando o arquivo `.env.example` junto com a sua aplicação. Ao colocar valores fictícios no arquivo de configuração de exemplo, outros desenvolvedores da sua equipe conseguem ver claramente quais variáveis de ambiente são necessárias para executar a sua aplicação.

> [!NOTE]
> Qualquer variável no seu arquivo `.env` pode ser substituída por variáveis de ambiente externas, como variáveis de ambiente em nível de servidor ou em nível de sistema.

<a name="environment-file-security"></a>
#### Segurança do Arquivo de Ambiente

Seu arquivo `.env` não deve ser confirmado no controle de versão da sua aplicação, já que cada desenvolvedor / servidor que usa a sua aplicação pode precisar de uma configuração de ambiente diferente. Além disso, isso seria um risco de segurança caso um invasor consiga acesso ao seu repositório de controle de versão, pois quaisquer credenciais sensíveis seriam expostas.

No entanto, é possível criptografar o seu arquivo de ambiente usando a [criptografia de ambiente](#encrypting-environment-files) integrada do Laravel. Arquivos de ambiente criptografados podem ser colocados com segurança no controle de versão.

<a name="additional-environment-files"></a>
#### Arquivos de Ambiente Adicionais

Antes de carregar as variáveis de ambiente da sua aplicação, o Laravel determina se uma variável de ambiente `APP_ENV` foi fornecida externamente ou se o argumento de CLI `--env` foi especificado. Se isso acontecer, o Laravel tentará carregar um arquivo `.env.[APP_ENV]` se ele existir. Se não existir, o arquivo `.env` padrão será carregado.

<a name="environment-variable-types"></a>
### Tipos de Variáveis de Ambiente

Todas as variáveis nos seus arquivos `.env` normalmente são interpretadas como strings, então alguns valores reservados foram criados para permitir que você retorne uma gama mais ampla de tipos a partir da função `env()`:

<div class="overflow-auto">

| `.env` Valor | `env()` Valor |
| ------------ | ------------- |
| true         | (bool) true   |
| (true)       | (bool) true   |
| false        | (bool) false  |
| (false)      | (bool) false  |
| empty        | (string) ''   |
| (empty)      | (string) ''   |
| null         | (null) null   |
| (null)       | (null) null   |

</div>

Se você precisar definir uma variável de ambiente com um valor que contém espaços, poderá fazê-lo envolvendo o valor em aspas duplas:

```ini
APP_NAME="My Application"
```

<a name="retrieving-environment-configuration"></a>
### Recuperando a Configuração de Ambiente

Todas as variáveis listadas no arquivo `.env` serão carregadas na super-global do PHP `$_ENV` quando a sua aplicação receber uma requisição. No entanto, você pode usar a função `env` para recuperar valores dessas variáveis nos seus arquivos de configuração. Na verdade, se você revisar os arquivos de configuração do Laravel, perceberá que muitas das opções já estão usando essa função:

```php
'debug' => (bool) env('APP_DEBUG', false),
```

O segundo valor passado para a função `env` é o "valor padrão". Esse valor será retornado se não existir uma variável de ambiente para a chave fornecida.

<a name="determining-the-current-environment"></a>
### Determinando o Ambiente Atual

O ambiente atual da aplicação é determinado por meio da variável `APP_ENV` do seu arquivo `.env`. Você pode acessar esse valor por meio do método `environment` na facade `App` [facade](/docs/{{version}}/facades):

```php
use Illuminate\Support\Facades\App;

$environment = App::environment();
```

Você também pode passar argumentos para o método `environment` para determinar se o ambiente corresponde a um determinado valor. O método retornará `true` se o ambiente corresponder a qualquer um dos valores fornecidos:

```php
if (App::environment('local')) {
    // The environment is local
}

if (App::environment(['local', 'staging'])) {
    // The environment is either local OR staging...
}
```

> [!NOTE]
> A detecção do ambiente atual da aplicação pode ser substituída ao definir uma variável de ambiente `APP_ENV` em nível de servidor.

<a name="encrypting-environment-files"></a>
### Criptografando Arquivos de Ambiente

Arquivos de ambiente não criptografados nunca devem ser armazenados no controle de versão. No entanto, o Laravel permite criptografar os seus arquivos de ambiente para que possam ser adicionados com segurança ao controle de versão junto com o restante da sua aplicação.

<a name="encryption"></a>
#### Criptografia

Para criptografar um arquivo de ambiente, você pode usar o comando `env:encrypt`:

```shell
php artisan env:encrypt
```

Executar o comando `env:encrypt` criptografará o seu arquivo `.env` e colocará o conteúdo criptografado em um arquivo `.env.encrypted`. A chave de descriptografia é apresentada na saída do comando e deve ser armazenada em um gerenciador de senhas seguro. Se você quiser fornecer sua própria chave de criptografia, poderá usar a opção `--key` ao invocar o comando:

```shell
php artisan env:encrypt --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

> [!NOTE]
> O comprimento da chave fornecida deve corresponder ao comprimento de chave exigido pela cifra de criptografia que está sendo usada. Por padrão, o Laravel usará a cifra `AES-256-CBC`, que exige uma chave de 32 caracteres. Você pode usar livremente qualquer cifra suportada pelo [encrypter](/docs/{{version}}/encryption) do Laravel passando a opção `--cipher` ao invocar o comando.

Se a sua aplicação tiver vários arquivos de ambiente, como `.env` e `.env.staging`, você pode especificar o arquivo de ambiente que deve ser criptografado fornecendo o nome do ambiente por meio da opção `--env`:

```shell
php artisan env:encrypt --env=staging
```

<a name="readable-variable-names"></a>
#### Nomes de Variáveis Legíveis

Ao criptografar o seu arquivo de ambiente, você pode usar a opção `--readable` para manter os nomes das variáveis visíveis enquanto criptografa seus valores:

```shell
php artisan env:encrypt --readable
```

Isso produzirá um arquivo criptografado com o seguinte formato:

```ini
APP_NAME=eyJpdiI6...
APP_ENV=eyJpdiI6...
APP_KEY=eyJpdiI6...
APP_DEBUG=eyJpdiI6...
APP_URL=eyJpdiI6...
```

Usar o formato legível permite ver quais variáveis de ambiente existem sem expor dados sensíveis. Também torna a revisão de pull requests muito mais fácil, já que você pode ver quais variáveis foram adicionadas, removidas ou renomeadas sem precisar descriptografar o arquivo.

Ao descriptografar arquivos de ambiente, o Laravel detecta automaticamente qual formato foi usado, portanto nenhuma opção adicional é necessária para o comando `env:decrypt`.

> [!NOTE]
> Ao usar a opção `--readable`, comentários e linhas em branco do arquivo de ambiente original não são incluídos na saída criptografada.

<a name="updating-readable-environment-files"></a>
#### Atualizando Arquivos de Ambiente Legíveis

Ao atualizar um arquivo de ambiente criptografado legível, o Laravel preserva os valores inalterados e remove as variáveis que não existem mais no arquivo de ambiente de origem:

```shell
php artisan env:encrypt --readable --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

O arquivo criptografado será criado se não existir. Ao atualizar um arquivo existente, forneça a mesma chave de criptografia e cifra usadas para criá-lo. Se o arquivo não puder ser descriptografado, o comando falhará sem sobrescrevê-lo.

Para criptografar todos os valores novamente, use a opção `--force`. Isso permite alterar a chave de criptografia ou substituir um arquivo criptografado inválido:

```shell
php artisan env:encrypt --readable --force --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

<a name="decryption"></a>
#### Descriptografia

Para descriptografar um arquivo de ambiente, você pode usar o comando `env:decrypt`. Esse comando exige uma chave de descriptografia, que o Laravel recuperará da variável de ambiente `LARAVEL_ENV_ENCRYPTION_KEY`:

```shell
php artisan env:decrypt
```

Ou, a chave pode ser fornecida diretamente ao comando por meio da opção `--key`:

```shell
php artisan env:decrypt --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

Quando o comando `env:decrypt` é invocado, o Laravel descriptografará o conteúdo do arquivo `.env.encrypted` e colocará o conteúdo descriptografado no arquivo `.env`.

A opção `--cipher` pode ser fornecida ao comando `env:decrypt` para usar uma cifra de criptografia personalizada:

```shell
php artisan env:decrypt --key=qUWuNRdfuImXcKxZ --cipher=AES-128-CBC
```

Se a sua aplicação tiver vários arquivos de ambiente, como `.env` e `.env.staging`, você pode especificar o arquivo de ambiente que deve ser descriptografado fornecendo o nome do ambiente por meio da opção `--env`:

```shell
php artisan env:decrypt --env=staging
```

Para sobrescrever um arquivo de ambiente existente, você pode fornecer a opção `--force` ao comando `env:decrypt`:

```shell
php artisan env:decrypt --force
```

<a name="accessing-configuration-values"></a>
## Acessando Valores de Configuração

Você pode acessar facilmente os seus valores de configuração usando a facade `Config` ou a função global `config` de qualquer lugar da sua aplicação. Os valores de configuração podem ser acessados usando a sintaxe de "ponto", que inclui o nome do arquivo e a opção que você deseja acessar. Um valor padrão também pode ser especificado e será retornado se a opção de configuração não existir:

```php
use Illuminate\Support\Facades\Config;

$value = Config::get('app.timezone');

$value = config('app.timezone');

// Retrieve a default value if the configuration value does not exist...
$value = config('app.timezone', 'Asia/Seoul');
```

Para definir valores de configuração em tempo de execução, você pode invocar o método `set` da facade `Config` ou passar um array para a função `config`:

```php
Config::set('app.timezone', 'America/Chicago');

config(['app.timezone' => 'America/Chicago']);
```

Para auxiliar na análise estática, a facade `Config` também fornece métodos de recuperação de configuração tipados. Se o valor de configuração recuperado não corresponder ao tipo esperado, uma exceção será lançada:

```php
Config::string('config-key');
Config::integer('config-key');
Config::float('config-key');
Config::boolean('config-key');
Config::array('config-key');
Config::collection('config-key');
```

<a name="configuration-caching"></a>
## Cache de Configuração

Para dar um impulso de velocidade à sua aplicação, você deve armazenar em cache todos os seus arquivos de configuração em um único arquivo usando o comando Artisan `config:cache`. Isso combinará todas as opções de configuração da sua aplicação em um único arquivo que pode ser carregado rapidamente pelo framework.

Normalmente, você deve executar o comando `php artisan config:cache` como parte do processo de implantação em produção. O comando não deve ser executado durante o desenvolvimento local, pois as opções de configuração precisarão ser alteradas frequentemente durante o desenvolvimento da sua aplicação.

Depois que a configuração for armazenada em cache, o seu arquivo `.env` não será carregado pelo framework durante requisições ou comandos Artisan; portanto, a função `env` retornará apenas variáveis de ambiente externas, em nível de sistema.

Por esse motivo, você deve garantir que está chamando a função `env` apenas dentro dos arquivos de configuração (`config`) da sua aplicação. Você pode ver muitos exemplos disso examinando os arquivos de configuração padrão do Laravel. Os valores de configuração podem ser acessados de qualquer lugar da sua aplicação usando a função `config` [descrita acima](#accessing-configuration-values).

O comando `config:clear` pode ser usado para limpar a configuração armazenada em cache:

```shell
php artisan config:clear
```

> [!WARNING]
> Se você executar o comando `config:cache` durante o processo de implantação, certifique-se de estar chamando a função `env` apenas dentro dos seus arquivos de configuração. Depois que a configuração for armazenada em cache, o arquivo `.env` não será carregado; portanto, a função `env` retornará apenas variáveis de ambiente externas, em nível de sistema.

<a name="configuration-publishing"></a>
## Publicação de Configuração

A maioria dos arquivos de configuração do Laravel já está publicada no diretório `config` da sua aplicação; no entanto, certos arquivos de configuração, como `cors.php` e `view.php`, não são publicados por padrão, pois a maioria das aplicações nunca precisará modificá-los.

No entanto, você pode usar o comando Artisan `config:publish` para publicar qualquer arquivo de configuração que não seja publicado por padrão:

```shell
php artisan config:publish

php artisan config:publish --all
```

<a name="debug-mode"></a>
## Modo de Depuração

A opção `debug` no seu arquivo de configuração `config/app.php` determina quanta informação sobre um erro é realmente exibida ao usuário. Por padrão, essa opção é definida para respeitar o valor da variável de ambiente `APP_DEBUG`, que está armazenada no seu arquivo `.env`.

> [!WARNING]
> Para o desenvolvimento local, você deve definir a variável de ambiente `APP_DEBUG` como `true`. **No seu ambiente de produção, esse valor deve ser sempre `false`. Se a variável estiver definida como `true` em produção, você corre o risco de expor valores de configuração sensíveis aos usuários finais da sua aplicação.**

<a name="maintenance-mode"></a>
## Modo de Manutenção

Quando a sua aplicação está em modo de manutenção, uma view personalizada será exibida para todas as requisições à sua aplicação. Isso facilita "desativar" a sua aplicação enquanto ela está sendo atualizada ou quando você está realizando manutenção. Uma verificação do modo de manutenção está incluída na pilha de middleware padrão da sua aplicação. Se a aplicação estiver em modo de manutenção, uma instância de `Symfony\Component\HttpKernel\Exception\HttpException` será lançada com um código de status 503.

Para ativar o modo de manutenção, execute o comando Artisan `down`:

```shell
php artisan down
```

Se você quiser que o cabeçalho HTTP `Refresh` seja enviado com todas as respostas do modo de manutenção, poderá fornecer a opção `refresh` ao invocar o comando `down`. O cabeçalho `Refresh` instruirá o navegador a atualizar a página automaticamente após o número especificado de segundos:

```shell
php artisan down --refresh=15
```

Você também pode fornecer uma opção `retry` ao comando `down`, que será definida como o valor do cabeçalho HTTP `Retry-After`, embora os navegadores geralmente ignorem esse cabeçalho:

```shell
php artisan down --retry=60
```

<a name="bypassing-maintenance-mode"></a>
#### Contornando o Modo de Manutenção

Para permitir que o modo de manutenção seja contornado usando um token secreto, você pode usar a opção `secret` para especificar um token de contorno do modo de manutenção:

```shell
php artisan down --secret="1630542a-246b-4b66-afa1-dd72a4c43515"
```

Depois de colocar a aplicação em modo de manutenção, você pode navegar até a URL da aplicação correspondente a esse token e o Laravel emitirá um cookie de contorno do modo de manutenção para o seu navegador:

```shell
https://example.com/1630542a-246b-4b66-afa1-dd72a4c43515
```

Se você quiser que o Laravel gere o token secreto para você, poderá usar a opção `with-secret`. O segredo será exibido para você assim que a aplicação estiver em modo de manutenção:

```shell
php artisan down --with-secret
```

Ao acessar essa rota oculta, você será redirecionado para a rota `/` da aplicação. Depois que o cookie for emitido para o seu navegador, você poderá navegar pela aplicação normalmente, como se ela não estivesse em modo de manutenção.

> [!NOTE]
> Seu segredo do modo de manutenção deve consistir tipicamente em caracteres alfanuméricos e, opcionalmente, hífens. Você deve evitar usar caracteres que tenham significado especial em URLs, como `?` ou `&`.

<a name="maintenance-mode-on-multiple-servers"></a>
#### Modo de Manutenção em Vários Servidores

Por padrão, o Laravel determina se a sua aplicação está em modo de manutenção usando um sistema baseado em arquivo. Isso significa que, para ativar o modo de manutenção, o comando `php artisan down` precisa ser executado em cada servidor que hospeda a sua aplicação.

Como alternativa, o Laravel oferece um método baseado em cache para lidar com o modo de manutenção. Esse método exige executar o comando `php artisan down` em apenas um servidor. Para usar essa abordagem, modifique as variáveis do modo de manutenção no arquivo `.env` da sua aplicação. Você deve selecionar um `store` de cache acessível a todos os seus servidores. Isso garante que o status do modo de manutenção seja mantido de forma consistente em todos os servidores:

```ini
APP_MAINTENANCE_DRIVER=cache
APP_MAINTENANCE_STORE=database
```

<a name="pre-rendering-the-maintenance-mode-view"></a>
#### Pré-renderizando a View do Modo de Manutenção

Se você utilizar o comando `php artisan down` durante a implantação, seus usuários ainda poderão ocasionalmente encontrar erros se acessarem a aplicação enquanto suas dependências do Composer ou outros componentes de infraestrutura estiverem sendo atualizados. Isso ocorre porque uma parte significativa do framework Laravel precisa ser inicializada para determinar se a sua aplicação está em modo de manutenção e renderizar a view do modo de manutenção usando o mecanismo de templates.

Por esse motivo, o Laravel permite pré-renderizar uma view do modo de manutenção que será retornada logo no início do ciclo da requisição. Essa view é renderizada antes que qualquer dependência da sua aplicação tenha sido carregada. Você pode pré-renderizar um template de sua escolha usando a opção `render` do comando `down`:

```shell
php artisan down --render="errors::503"
```

<a name="redirecting-maintenance-mode-requests"></a>
#### Redirecionando Requisições do Modo de Manutenção

Enquanto está em modo de manutenção, o Laravel exibirá a view do modo de manutenção para todas as URLs da aplicação que o usuário tentar acessar. Se quiser, você pode instruir o Laravel a redirecionar todas as requisições para uma URL específica. Isso pode ser feito usando a opção `redirect`. Por exemplo, você pode querer redirecionar todas as requisições para o URI `/`:

```shell
php artisan down --redirect=/
```

<a name="disabling-maintenance-mode"></a>
#### Desativando o Modo de Manutenção

Para desativar o modo de manutenção, use o comando `up`:

```shell
php artisan up
```

> [!NOTE]
> Você pode personalizar o template padrão do modo de manutenção definindo seu próprio template em `resources/views/errors/503.blade.php`.

<a name="maintenance-mode-queues"></a>
#### Modo de Manutenção e Filas

Enquanto a sua aplicação está em modo de manutenção, nenhum [job enfileirado](/docs/{{version}}/queues) será tratado. Os jobs continuarão a ser tratados normalmente assim que a aplicação sair do modo de manutenção.

<a name="alternatives-to-maintenance-mode"></a>
#### Alternativas ao Modo de Manutenção

Como o modo de manutenção exige que a sua aplicação fique indisponível por vários segundos, considere executar as suas aplicações em uma plataforma totalmente gerenciada como o [Laravel Cloud](https://cloud.laravel.com) para realizar implantação sem tempo de inatividade com o Laravel.
