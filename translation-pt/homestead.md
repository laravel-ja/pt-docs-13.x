# Laravel Homestead

- [Introdução](#introduction)
- [Instalação e Configuração](#installation-and-setup)
    - [Primeiros Passos](#first-steps)
    - [Configurando o Homestead](#configuring-homestead)
    - [Configurando Sites Nginx](#configuring-nginx-sites)
    - [Configurando Serviços](#configuring-services)
    - [Iniciando a Vagrant Box](#launching-the-vagrant-box)
    - [Instalação por Projeto](#per-project-installation)
    - [Instalando Recursos Opcionais](#installing-optional-features)
    - [Aliases](#aliases)
- [Atualizando o Homestead](#updating-homestead)
- [Uso Diário](#daily-usage)
    - [Conectando via SSH](#connecting-via-ssh)
    - [Adicionando Sites Adicionais](#adding-additional-sites)
    - [Variáveis de Ambiente](#environment-variables)
    - [Portas](#ports)
    - [Versões do PHP](#php-versions)
    - [Conectando a Bancos de Dados](#connecting-to-databases)
    - [Backups de Banco de Dados](#database-backups)
    - [Configurando Agendamentos Cron](#configuring-cron-schedules)
    - [Configurando o Mailpit](#configuring-mailpit)
    - [Configurando o Minio](#configuring-minio)
    - [Laravel Dusk](#laravel-dusk)
    - [Compartilhando Seu Ambiente](#sharing-your-environment)
- [Depuração e Profiling](#debugging-and-profiling)
    - [Depurando Requisições Web com Xdebug](#debugging-web-requests)
    - [Depurando Aplicações CLI](#debugging-cli-applications)
    - [Profiling de Aplicações com Blackfire](#profiling-applications-with-blackfire)
- [Interfaces de Rede](#network-interfaces)
- [Estendendo o Homestead](#extending-homestead)
- [Configurações Específicas do Provider](#provider-specific-settings)
    - [VirtualBox](#provider-specific-virtualbox)

<a name="introduction"></a>
## Introdução

> [!WARNING]
> O Laravel Homestead é um pacote legado que não recebe mais manutenção ativa. O [Laravel Sail](/docs/{{version}}/sail) pode ser usado como alternativa moderna.

O Laravel se esforça para tornar toda a experiência de desenvolvimento em PHP prazerosa, incluindo o seu ambiente de desenvolvimento local. O [Laravel Homestead](https://github.com/laravel/homestead) é uma Vagrant box oficial e pré-empacotada que oferece um excelente ambiente de desenvolvimento sem exigir que você instale PHP, um servidor web ou qualquer outro software de servidor na sua máquina local.

O [Vagrant](https://www.vagrantup.com) oferece uma forma simples e elegante de gerenciar e provisionar Máquinas Virtuais. As Vagrant boxes são completamente descartáveis. Se algo der errado, você pode destruir e recriar a box em minutos!

O Homestead roda em qualquer sistema Windows, macOS ou Linux e inclui Nginx, PHP, MySQL, PostgreSQL, Redis, Memcached, Node e todos os outros softwares de que você precisa para desenvolver aplicações Laravel incríveis.

> [!WARNING]
> Se você estiver usando o Windows, pode ser necessário habilitar a virtualização por hardware (VT-x). Normalmente, isso pode ser habilitado na BIOS. Se você estiver usando Hyper-V em um sistema UEFI, pode também ser necessário desativar o Hyper-V para acessar o VT-x.

<a name="included-software"></a>
### Software Incluído

<style>
    #software-list > ul {
        column-count: 2; -moz-column-count: 2; -webkit-column-count: 2;
        column-gap: 5em; -moz-column-gap: 5em; -webkit-column-gap: 5em;
        line-height: 1.9;
    }
</style>

<div id="software-list" markdown="1">

- Ubuntu 22.04
- Git
- PHP 8.3
- PHP 8.2
- PHP 8.1
- PHP 8.0
- PHP 7.4
- PHP 7.3
- PHP 7.2
- PHP 7.1
- PHP 7.0
- PHP 5.6
- Nginx
- MySQL 8.0
- lmm
- Sqlite3
- PostgreSQL 15
- Composer
- Docker
- Node (Com Yarn, Bower, Grunt e Gulp)
- Redis
- Memcached
- Beanstalkd
- Mailpit
- avahi
- ngrok
- Xdebug
- XHProf / Tideways / XHGui
- wp-cli

</div>

<a name="optional-software"></a>
### Software Opcional

<style>
    #software-list > ul {
        column-count: 2; -moz-column-count: 2; -webkit-column-count: 2;
        column-gap: 5em; -moz-column-gap: 5em; -webkit-column-gap: 5em;
        line-height: 1.9;
    }
</style>

<div id="software-list" markdown="1">

- Apache
- Blackfire
- Cassandra
- Chronograf
- CouchDB
- Crystal & Lucky Framework
- Elasticsearch
- EventStoreDB
- Flyway
- Gearman
- Go
- Grafana
- InfluxDB
- Logstash
- MariaDB
- Meilisearch
- MinIO
- MongoDB
- Neo4j
- Oh My Zsh
- Open Resty
- PM2
- Python
- R
- RabbitMQ
- Rust
- RVM (Ruby Version Manager)
- Solr
- TimescaleDB
- Trader <small>(extensão PHP)</small>
- Webdriver & Laravel Dusk Utilities

</div>

<a name="installation-and-setup"></a>
## Instalação e Configuração

<a name="first-steps"></a>
### Primeiros Passos

Antes de iniciar seu ambiente Homestead, você deve instalar o [Vagrant](https://developer.hashicorp.com/vagrant/downloads) e um dos seguintes providers suportados:

- [VirtualBox 6.1.x](https://www.virtualbox.org/wiki/Download_Old_Builds_6_1)
- [Parallels](https://www.parallels.com/products/desktop/)

Todos esses pacotes de software oferecem instaladores visuais fáceis de usar para os principais sistemas operacionais.

Para usar o provider Parallels, você precisará instalar o [plug-in do Parallels para o Vagrant](https://github.com/Parallels/vagrant-parallels). Ele é gratuito.

<a name="installing-homestead"></a>
#### Instalando o Homestead

Você pode instalar o Homestead clonando o repositório do Homestead na sua máquina host. Considere clonar o repositório em uma pasta `Homestead` dentro do diretório "home", já que a máquina virtual do Homestead servirá como host para todas as suas aplicações Laravel. Ao longo desta documentação, referiremos esse diretório como seu "diretório do Homestead":

```shell
git clone https://github.com/laravel/homestead.git ~/Homestead
```

Após clonar o repositório do Laravel Homestead, você deve fazer checkout da branch `release`. Essa branch sempre contém a versão estável mais recente do Homestead:

```shell
cd ~/Homestead

git checkout release
```

Em seguida, execute o comando `bash init.sh` a partir do diretório do Homestead para criar o arquivo de configuração `Homestead.yaml`. É no arquivo `Homestead.yaml` que você configurará todas as definições da sua instalação do Homestead. Esse arquivo será colocado no diretório do Homestead:

```shell
# macOS / Linux...
bash init.sh

# Windows...
init.bat
```

<a name="configuring-homestead"></a>
### Configurando o Homestead

<a name="setting-your-provider"></a>
#### Definindo Seu Provider

A chave `provider` no seu arquivo `Homestead.yaml` indica qual provider do Vagrant deve ser usado: `virtualbox` ou `parallels`:

    provider: virtualbox

> [!WARNING]
> Se você estiver usando Apple Silicon, o provider Parallels é obrigatório.

<a name="configuring-shared-folders"></a>
#### Configurando Pastas Compartilhadas

A propriedade `folders` do arquivo `Homestead.yaml` lista todas as pastas que você deseja compartilhar com seu ambiente Homestead. Conforme os arquivos dentro dessas pastas forem alterados, eles serão mantidos em sincronia entre sua máquina local e o ambiente virtual do Homestead. Você pode configurar quantas pastas compartilhadas forem necessárias:

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
```

> [!WARNING]
> Usuários do Windows não devem usar a sintaxe de caminho `~/` e, em vez disso, devem usar o caminho completo do projeto, como `C:\\Users\\user\\Code\\project1`.

Você deve sempre mapear aplicações individuais para seu próprio mapeamento de pasta, em vez de mapear um único diretório grande que contém todas as suas aplicações. Ao mapear uma pasta, a máquina virtual precisa acompanhar toda a E/S de disco de *cada* arquivo da pasta. Você pode perceber desempenho reduzido se houver um grande número de arquivos em uma pasta:

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
    - map: ~/code/project2
      to: /home/vagrant/project2
```

> [!WARNING]
> Você nunca deve montar `.` (o diretório atual) ao usar o Homestead. Isso faz com que o Vagrant não mapeie a pasta atual para `/vagrant` e quebrará recursos opcionais e causará resultados inesperados durante o provisionamento.

Para habilitar o [NFS](https://developer.hashicorp.com/vagrant/docs/synced-folders/nfs), você pode adicionar uma opção `type` ao mapeamento da pasta:

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
      type: "nfs"
```

> [!WARNING]
> Ao usar NFS no Windows, considere instalar o plug-in [vagrant-winnfsd](https://github.com/winnfsd/vagrant-winnfsd). Esse plug-in manterá as permissões corretas de usuário / grupo para os arquivos e diretórios dentro da máquina virtual do Homestead.

Você também pode passar qualquer opção suportada pelas [Pastas Sincronizadas](https://developer.hashicorp.com/vagrant/docs/synced-folders/basic_usage) do Vagrant listando-as sob a chave `options`:

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
      type: "rsync"
      options:
          rsync__args: ["--verbose", "--archive", "--delete", "-zz"]
          rsync__exclude: ["node_modules"]
```

<a name="configuring-nginx-sites"></a>
### Configurando Sites Nginx

Não está familiarizado com o Nginx? Sem problemas. A propriedade `sites` do seu arquivo `Homestead.yaml` permite mapear facilmente um "domínio" para uma pasta no seu ambiente Homestead. Uma configuração de site de exemplo está incluída no arquivo `Homestead.yaml`. Novamente, você pode adicionar quantos sites forem necessários ao seu ambiente Homestead. O Homestead pode servir como um ambiente conveniente e virtualizado para cada aplicação Laravel em que você estiver trabalhando:

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
```

Se você alterar a propriedade `sites` após provisionar a máquina virtual do Homestead, execute o comando `vagrant reload --provision` no terminal para atualizar a configuração do Nginx na máquina virtual.

> [!WARNING]
> Os scripts do Homestead foram construídos para serem tão idempotentes quanto possível. No entanto, se você estiver enfrentando problemas durante o provisionamento, destrua e reconstrua a máquina executando o comando `vagrant destroy && vagrant up`.

<a name="hostname-resolution"></a>
#### Resolução de Nome de Host

O Homestead publica nomes de host usando `mDNS` para resolução automática de host. Se você definir `hostname: homestead` no seu arquivo `Homestead.yaml`, o host ficará disponível em `homestead.local`. Distribuições desktop macOS, iOS e Linux incluem suporte a `mDNS` por padrão. Se você estiver usando o Windows, precisa instalar o [Bonjour Print Services for Windows](https://support.apple.com/kb/DL999?viewlocale=en_US&locale=en_US).

Usar nomes de host automáticos funciona melhor para [instalações por projeto](#per-project-installation) do Homestead. Se você hospedar vários sites em uma única instância do Homestead, pode adicionar os "domínios" dos seus sites web ao arquivo `hosts` da sua máquina. O arquivo `hosts` redirecionará as requisições dos seus sites do Homestead para a sua máquina virtual do Homestead. No macOS e no Linux, esse arquivo fica em `/etc/hosts`. No Windows, ele fica em `C:\\Windows\\System32\\drivers\\etc\\hosts`. As linhas que você adicionar a esse arquivo serão parecidas com as seguintes:

```text
192.168.56.56  homestead.test
```

Certifique-se de que o endereço IP listado seja o definido no seu arquivo `Homestead.yaml`. Depois de adicionar o domínio ao arquivo `hosts` e iniciar a Vagrant box, você poderá acessar o site pelo navegador web:

```shell
http://homestead.test
```

<a name="configuring-services"></a>
### Configurando Serviços

O Homestead inicia vários serviços por padrão; no entanto, você pode personalizar quais serviços serão habilitados ou desabilitados durante o provisionamento. Por exemplo, você pode habilitar o PostgreSQL e desabilitar o MySQL modificando a opção `services` no seu arquivo `Homestead.yaml`:

```yaml
services:
    - enabled:
        - "postgresql"
    - disabled:
        - "mysql"
```

Os serviços especificados serão iniciados ou interrompidos de acordo com sua ordem nas diretivas `enabled` e `disabled`.

<a name="launching-the-vagrant-box"></a>
### Iniciando a Vagrant Box

Assim que você editar o `Homestead.yaml` do seu jeito, execute o comando `vagrant up` a partir do seu diretório do Homestead. O Vagrant inicializará a máquina virtual e configurará automaticamente suas pastas compartilhadas e sites Nginx.

Para destruir a máquina, você pode usar o comando `vagrant destroy`.

<a name="per-project-installation"></a>
### Instalação por Projeto

Em vez de instalar o Homestead globalmente e compartilhar a mesma máquina virtual do Homestead entre todos os projetos, você pode configurar uma instância do Homestead para cada projeto gerenciado. Instalar o Homestead por projeto pode ser benéfico se você quiser incluir um `Vagrantfile` no seu projeto, permitindo que outros que trabalham no projeto executem `vagrant up` imediatamente após clonar o repositório do projeto.

Você pode instalar o Homestead no seu projeto usando o gerenciador de pacotes Composer:

```shell
composer require laravel/homestead --dev
```

Depois que o Homestead for instalado, invoque o comando `make` do Homestead para gerar o `Vagrantfile` e o arquivo `Homestead.yaml` do seu projeto. Esses arquivos serão colocados na raiz do seu projeto. O comando `make` configurará automaticamente as diretivas `sites` e `folders` no arquivo `Homestead.yaml`:

```shell
# macOS / Linux...
php vendor/bin/homestead make

# Windows...
vendor\\bin\\homestead make
```

Em seguida, execute o comando `vagrant up` no seu terminal e acesse seu projeto em `http://homestead.test` no navegador. Lembre-se de que ainda será necessário adicionar uma entrada no arquivo `/etc/hosts` para `homestead.test` ou para o domínio de sua escolha, caso não esteja usando a [resolução automática de nome de host](#hostname-resolution).

<a name="installing-optional-features"></a>
### Instalando Recursos Opcionais

Softwares opcionais são instalados usando a opção `features` no seu arquivo `Homestead.yaml`. A maioria dos recursos pode ser habilitada ou desabilitada com um valor booleano, enquanto alguns recursos permitem várias opções de configuração:

```yaml
features:
    - blackfire:
        server_id: "server_id"
        server_token: "server_value"
        client_id: "client_id"
        client_token: "client_value"
    - cassandra: true
    - chronograf: true
    - couchdb: true
    - crystal: true
    - dragonflydb: true
    - elasticsearch:
        version: 7.9.0
    - eventstore: true
        version: 21.2.0
    - flyway: true
    - gearman: true
    - golang: true
    - grafana: true
    - influxdb: true
    - logstash: true
    - mariadb: true
    - meilisearch: true
    - minio: true
    - mongodb: true
    - neo4j: true
    - ohmyzsh: true
    - openresty: true
    - pm2: true
    - python: true
    - r-base: true
    - rabbitmq: true
    - rustc: true
    - rvm: true
    - solr: true
    - timescaledb: true
    - trader: true
    - webdriver: true
```

<a name="elasticsearch"></a>
#### Elasticsearch

Você pode especificar uma versão suportada do Elasticsearch, que deve ser um número de versão exato (major.minor.patch). A instalação padrão criará um cluster chamado 'homestead'. Você nunca deve dar ao Elasticsearch mais da metade da memória do sistema operacional; portanto, certifique-se de que sua máquina virtual do Homestead tenha pelo menos o dobro da alocação do Elasticsearch.

> [!NOTE]
> Confira a [documentação do Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current) para saber como personalizar sua configuração.

<a name="mariadb"></a>
#### MariaDB

Ativar o MariaDB removerá o MySQL e instalará o MariaDB. Sua aplicação deve usar o driver de banco de dados `mariadb` em vez de `mysql`: ambos se conectarão, mas somente o driver `mariadb` emite SQL específico do MariaDB, como consultas de distância vetorial.

<a name="mongodb"></a>
#### MongoDB

A instalação padrão do MongoDB definirá o nome de usuário do banco de dados como `homestead` e a senha correspondente como `secret`.

<a name="neo4j"></a>
#### Neo4j

A instalação padrão do Neo4j definirá o nome de usuário do banco de dados como `homestead` e a senha correspondente como `secret`. Para acessar o navegador do Neo4j, visite `http://homestead.test:7474` pelo seu navegador web. As portas `7687` (Bolt), `7474` (HTTP) e `7473` (HTTPS) estão prontas para atender requisições do cliente Neo4j.

<a name="aliases"></a>
### Aliases

Você pode adicionar aliases do Bash à sua máquina virtual do Homestead modificando o arquivo `aliases` dentro do seu diretório do Homestead:

```shell
alias c='clear'
alias ..='cd ..'
```

Depois de atualizar o arquivo `aliases`, você deve reprovisionar a máquina virtual do Homestead usando o comando `vagrant reload --provision`. Isso garantirá que seus novos aliases estejam disponíveis na máquina.

<a name="updating-homestead"></a>
## Atualizando o Homestead

Antes de começar a atualizar o Homestead, você deve garantir que removeu sua máquina virtual atual executando o seguinte comando no seu diretório do Homestead:

```shell
vagrant destroy
```

Em seguida, você precisa atualizar o código-fonte do Homestead. Se você clonou o repositório, pode executar os seguintes comandos no local onde originalmente clonou o repositório:

```shell
git fetch

git pull origin release
```

Esses comandos obtêm o código mais recente do Homestead do repositório do GitHub, buscam as tags mais recentes e, em seguida, fazem checkout da release com tag mais recente. Você pode encontrar a versão da release estável mais recente na [página de releases do Homestead no GitHub](https://github.com/laravel/homestead/releases).

Se você instalou o Homestead pelo arquivo `composer.json` do seu projeto, deve garantir que seu arquivo `composer.json` contenha `"laravel/homestead": "^12"` e atualizar suas dependências:

```shell
composer update
```

Em seguida, você deve atualizar a Vagrant box usando o comando `vagrant box update`:

```shell
vagrant box update
```

Após atualizar a Vagrant box, execute o comando `bash init.sh` a partir do diretório do Homestead para atualizar os arquivos de configuração adicionais do Homestead. Será perguntado se você deseja sobrescrever seus arquivos existentes `Homestead.yaml`, `after.sh` e `aliases`:

```shell
# macOS / Linux...
bash init.sh

# Windows...
init.bat
```

Por fim, você precisará regenerar sua máquina virtual do Homestead para utilizar a instalação mais recente do Vagrant:

```shell
vagrant up
```

<a name="daily-usage"></a>
## Uso Diário

<a name="connecting-via-ssh"></a>
### Conectando via SSH

Você pode entrar na sua máquina virtual via SSH executando o comando de terminal `vagrant ssh` a partir do seu diretório do Homestead.

<a name="adding-additional-sites"></a>
### Adicionando Sites Adicionais

Depois que seu ambiente Homestead estiver provisionado e em execução, você pode querer adicionar sites Nginx adicionais para seus outros projetos Laravel. Você pode executar quantos projetos Laravel desejar em um único ambiente Homestead. Para adicionar um site adicional, adicione o site ao seu arquivo `Homestead.yaml`.

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
    - map: another.test
      to: /home/vagrant/project2/public
```

> [!WARNING]
> Você deve garantir que configurou um [mapeamento de pasta](#configuring-shared-folders) para o diretório do projeto antes de adicionar o site.

Se o Vagrant não estiver gerenciando automaticamente seu arquivo "hosts", talvez seja necessário adicionar o novo site a esse arquivo também. No macOS e no Linux, esse arquivo fica em `/etc/hosts`. No Windows, ele fica em `C:\\Windows\\System32\\drivers\\etc\\hosts`:

```text
192.168.56.56  homestead.test
192.168.56.56  another.test
```

Depois que o site for adicionado, execute o comando de terminal `vagrant reload --provision` a partir do seu diretório do Homestead.

<a name="site-types"></a>
#### Tipos de Site

O Homestead suporta vários "tipos" de sites que permitem executar facilmente projetos que não são baseados no Laravel. Por exemplo, podemos adicionar facilmente uma aplicação Statamic ao Homestead usando o tipo de site `statamic`:

```yaml
sites:
    - map: statamic.test
      to: /home/vagrant/my-symfony-project/web
      type: "statamic"
```

Os tipos de site disponíveis são: `apache`, `apache-proxy`, `apigility`, `expressive`, `laravel` (o padrão), `proxy` (para nginx), `silverstripe`, `statamic`, `symfony2`, `symfony4` e `zf`.

<a name="site-parameters"></a>
#### Parâmetros do Site

Você pode adicionar valores `fastcgi_param` adicionais do Nginx ao seu site pela diretiva de site `params`:

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      params:
          - key: FOO
            value: BAR
```

<a name="environment-variables"></a>
### Variáveis de Ambiente

Você pode definir variáveis de ambiente globais adicionando-as ao seu arquivo `Homestead.yaml`:

```yaml
variables:
    - key: APP_ENV
      value: local
    - key: FOO
      value: bar
```

Depois de atualizar o arquivo `Homestead.yaml`, não se esqueça de reprovisionar a máquina executando o comando `vagrant reload --provision`. Isso atualizará a configuração do PHP-FPM para todas as versões instaladas do PHP e também atualizará o ambiente do usuário `vagrant`.

<a name="ports"></a>
### Portas

Por padrão, as seguintes portas são encaminhadas para o seu ambiente Homestead:

<div class="content-list" markdown="1">

- **HTTP:** 8000 &rarr; Encaminha Para 80
- **HTTPS:** 44300 &rarr; Encaminha Para 443

</div>

<a name="forwarding-additional-ports"></a>
#### Encaminhando Portas Adicionais

Se desejar, você pode encaminhar portas adicionais para a Vagrant box definindo uma entrada de configuração `ports` no seu arquivo `Homestead.yaml`. Depois de atualizar o arquivo `Homestead.yaml`, não se esqueça de reprovisionar a máquina executando o comando `vagrant reload --provision`:

```yaml
ports:
    - send: 50000
      to: 5000
    - send: 7777
      to: 777
      protocol: udp
```

Abaixo está uma lista de portas adicionais de serviços do Homestead que você pode mapear da sua máquina host para a sua Vagrant box:

<div class="content-list" markdown="1">

- **SSH:** 2222 &rarr; Para 22
- **ngrok UI:** 4040 &rarr; Para 4040
- **MySQL:** 33060 &rarr; Para 3306
- **PostgreSQL:** 54320 &rarr; Para 5432
- **MongoDB:** 27017 &rarr; Para 27017
- **Mailpit:** 8025 &rarr; Para 8025
- **Minio:** 9600 &rarr; Para 9600

</div>

<a name="php-versions"></a>
### Versões do PHP

O Homestead suporta executar várias versões do PHP na mesma máquina virtual. Você pode especificar qual versão do PHP usar para um determinado site no seu arquivo `Homestead.yaml`. As versões disponíveis do PHP são: "5.6", "7.0", "7.1", "7.2", "7.3", "7.4", "8.0", "8.1", "8.2" e "8.3" (a padrão):

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      php: "7.1"
```

[Dentro da sua máquina virtual do Homestead](#connecting-via-ssh), você pode usar qualquer uma das versões suportadas do PHP pela CLI:

```shell
php5.6 artisan list
php7.0 artisan list
php7.1 artisan list
php7.2 artisan list
php7.3 artisan list
php7.4 artisan list
php8.0 artisan list
php8.1 artisan list
php8.2 artisan list
php8.3 artisan list
```

Você pode alterar a versão padrão do PHP usada pela CLI emitindo os seguintes comandos dentro da sua máquina virtual do Homestead:

```shell
php56
php70
php71
php72
php73
php74
php80
php81
php82
php83
```

<a name="connecting-to-databases"></a>
### Conectando a Bancos de Dados

Um banco de dados `homestead` é configurado para MySQL e PostgreSQL logo de saída. Para conectar ao seu banco de dados MySQL ou PostgreSQL a partir do cliente de banco de dados da sua máquina host, você deve conectar a `127.0.0.1` na porta `33060` (MySQL) ou `54320` (PostgreSQL). O nome de usuário e a senha de ambos os bancos de dados são `homestead` / `secret`.

> [!WARNING]
> Você deve usar essas portas não padrão somente ao conectar aos bancos de dados a partir da sua máquina host. Você usará as portas padrão 3306 e 5432 no arquivo de configuração `database` da sua aplicação Laravel, já que o Laravel está rodando _dentro_ da máquina virtual.

<a name="database-backups"></a>
### Backups de Banco de Dados

O Homestead pode fazer backup automático do seu banco de dados quando sua máquina virtual do Homestead for destruída. Para utilizar esse recurso, você deve estar usando o Vagrant 2.1.0 ou superior. Ou, se estiver usando uma versão mais antiga do Vagrant, deve instalar o plug-in `vagrant-triggers`. Para habilitar backups automáticos de banco de dados, adicione a seguinte linha ao seu arquivo `Homestead.yaml`:

```yaml
backup: true
```

Depois de configurado, o Homestead exportará seus bancos de dados para os diretórios `.backup/mysql_backup` e `.backup/postgres_backup` quando o comando `vagrant destroy` for executado. Esses diretórios podem ser encontrados na pasta onde você instalou o Homestead ou na raiz do projeto, se você estiver usando o método de [instalação por projeto](#per-project-installation).

<a name="configuring-cron-schedules"></a>
### Configurando Agendamentos Cron

O Laravel oferece uma forma conveniente de [agendar tarefas cron](/docs/{{version}}/scheduling) agendando um único comando Artisan `schedule:run` para ser executado a cada minuto. O comando `schedule:run` examinará o agendamento de tarefas definido no seu arquivo `routes/console.php` para determinar quais tarefas agendadas devem ser executadas.

Se você gostaria que o comando `schedule:run` fosse executado para um site do Homestead, pode definir a opção `schedule` como `true` ao definir o site:

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      schedule: true
```

A tarefa cron do site será definida no diretório `/etc/cron.d` da máquina virtual do Homestead.

<a name="configuring-mailpit"></a>
### Configurando o Mailpit

[O Mailpit](https://github.com/axllent/mailpit) permite interceptar seu e-mail de saída e examiná-lo sem realmente enviar a correspondência aos destinatários. Para começar, atualize o arquivo `.env` da sua aplicação para usar as seguintes configurações de e-mail:

```ini
MAIL_MAILER=smtp
MAIL_HOST=localhost
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
```

Depois que o Mailpit estiver configurado, você pode acessar o painel do Mailpit em `http://localhost:8025`.

<a name="configuring-minio"></a>
### Configurando o Minio

[O Minio](https://github.com/minio/minio) é um servidor de armazenamento de objetos de código aberto com uma API compatível com o Amazon S3. Para instalar o Minio, atualize seu arquivo `Homestead.yaml` com a seguinte opção de configuração na seção [recursos](#installing-optional-features):

    minio: true

Por padrão, o Minio fica disponível na porta 9600. Você pode acessar o painel de controle do Minio visitando `http://localhost:9600`. A chave de acesso padrão é `homestead`, enquanto a chave secreta padrão é `secretkey`. Ao acessar o Minio, você deve sempre usar a região `us-east-1`.

Para usar o Minio, certifique-se de que seu arquivo `.env` tenha as seguintes opções:

```ini
AWS_USE_PATH_STYLE_ENDPOINT=true
AWS_ENDPOINT=http://localhost:9600
AWS_ACCESS_KEY_ID=homestead
AWS_SECRET_ACCESS_KEY=secretkey
AWS_DEFAULT_REGION=us-east-1
```

Para provisionar buckets "S3" alimentados pelo Minio, adicione uma diretiva `buckets` ao seu arquivo `Homestead.yaml`. Depois de definir seus buckets, execute o comando `vagrant reload --provision` no seu terminal:

```yaml
buckets:
    - name: your-bucket
      policy: public
    - name: your-private-bucket
      policy: none
```

Os valores de `policy` suportados incluem: `none`, `download`, `upload` e `public`.

<a name="laravel-dusk"></a>
### Laravel Dusk

Para executar testes do [Laravel Dusk](/docs/{{version}}/dusk) dentro do Homestead, você deve habilitar o [recurso webdriver](#installing-optional-features) na sua configuração do Homestead:

```yaml
features:
    - webdriver: true
```

Depois de habilitar o recurso `webdriver`, execute o comando `vagrant reload --provision` no seu terminal.

<a name="sharing-your-environment"></a>
### Compartilhando Seu Ambiente

Às vezes, você pode querer compartilhar o que está trabalhando com colegas de trabalho ou com um cliente. O Vagrant tem suporte integrado para isso pelo comando `vagrant share`; no entanto, isso não funcionará se você tiver vários sites configurados no seu arquivo `Homestead.yaml`.

Para resolver esse problema, o Homestead inclui seu próprio comando `share`. Para começar, [entre na sua máquina virtual do Homestead via SSH](#connecting-via-ssh) com `vagrant ssh` e execute o comando `share homestead.test`. Esse comando compartilhará o site `homestead.test` a partir do seu arquivo de configuração `Homestead.yaml`. Você pode substituir `homestead.test` por qualquer outro dos seus sites configurados:

```shell
share homestead.test
```

Após executar o comando, você verá uma tela do Ngrok aparecer, contendo o log de atividades e as URLs publicamente acessíveis do site compartilhado. Se você gostaria de especificar uma região, subdomínio ou outra opção de tempo de execução do Ngrok personalizada, pode adicioná-las ao comando `share`:

```shell
share homestead.test -region=eu -subdomain=laravel
```

Se você precisar compartilhar conteúdo via HTTPS em vez de HTTP, usar o comando `sshare` em vez de `share` permitirá fazê-lo.

> [!WARNING]
> Lembre-se: o Vagrant é inerentemente inseguro e você está expondo sua máquina virtual à Internet ao executar o comando `share`.

<a name="debugging-and-profiling"></a>
## Depuração e Profiling

<a name="debugging-web-requests"></a>
### Depurando Requisições Web com Xdebug

O Homestead inclui suporte para depuração passo a passo usando o [Xdebug](https://xdebug.org). Por exemplo, você pode acessar uma página no navegador e o PHP se conectará ao seu IDE para permitir a inspeção e a modificação do código em execução.

Por padrão, o Xdebug já está em execução e pronto para aceitar conexões. Se você precisar habilitar o Xdebug na CLI, execute o comando `sudo phpenmod xdebug` dentro da sua máquina virtual do Homestead. Em seguida, siga as instruções do seu IDE para habilitar a depuração. Por fim, configure seu navegador para disparar o Xdebug com uma extensão ou [bookmarklet](https://www.jetbrains.com/phpstorm/marklets/).

> [!WARNING]
> O Xdebug faz o PHP rodar significativamente mais lento. Para desativar o Xdebug, execute `sudo phpdismod xdebug` dentro da sua máquina virtual do Homestead e reinicie o serviço FPM.

<a name="autostarting-xdebug"></a>
#### Inicialização Automática do Xdebug

Ao depurar testes funcionais que fazem requisições ao servidor web, é mais fácil autostartar a depuração em vez de modificar os testes para passar por um cabeçalho (header) ou cookie personalizado para disparar a depuração. Para forçar o Xdebug a iniciar automaticamente, modifique o arquivo `/etc/php/7.x/fpm/conf.d/20-xdebug.ini` dentro da sua máquina virtual do Homestead e adicione a seguinte configuração:

```ini
; If Homestead.yaml contains a different subnet for the IP address, this address may be different...
xdebug.client_host = 192.168.10.1
xdebug.mode = debug
xdebug.start_with_request = yes
```

<a name="debugging-cli-applications"></a>
### Depurando Aplicações CLI

Para depurar uma aplicação PHP CLI, use o alias de shell `xphp` dentro da sua máquina virtual do Homestead:

```shell
xphp /path/to/script
```

<a name="profiling-applications-with-blackfire"></a>
### Profiling de Aplicações com Blackfire

O [Blackfire](https://blackfire.io/docs/introduction) é um serviço para fazer profiling de requisições web e aplicações CLI. Ele oferece uma interface de usuário interativa que exibe dados de perfil em gráficos de chamadas (call-graphs) e linhas do tempo. Ele foi criado para uso em desenvolvimento, staging e produção, sem sobrecarga para os usuários finais. Além disso, o Blackfire fornece verificações de desempenho, qualidade e segurança no código e nas definições de configuração do `php.ini`.

O [Blackfire Player](https://blackfire.io/docs/player/index) é uma aplicação de código aberto de Web Crawling, Web Testing e Web Scraping que pode funcionar em conjunto com o Blackfire para automatizar cenários de profiling.

Para habilitar o Blackfire, use a configuração "features" no seu arquivo de configuração do Homestead:

```yaml
features:
    - blackfire:
        server_id: "server_id"
        server_token: "server_value"
        client_id: "client_id"
        client_token: "client_value"
```

As credenciais do servidor e do cliente do Blackfire [exigem uma conta do Blackfire](https://blackfire.io/signup). O Blackfire oferece várias opções para fazer profiling de uma aplicação, incluindo uma ferramenta de CLI e uma extensão de navegador. [Consulte a documentação do Blackfire para mais detalhes](https://blackfire.io/docs/php/integrations/laravel/index).

<a name="network-interfaces"></a>
## Interfaces de Rede

A propriedade `networks` do arquivo `Homestead.yaml` configura as interfaces de rede da sua máquina virtual do Homestead. Você pode configurar quantas interfaces forem necessárias:

```yaml
networks:
    - type: "private_network"
      ip: "192.168.10.20"
```

Para habilitar uma interface [bridged](https://developer.hashicorp.com/vagrant/docs/networking/public_network), configure uma definição `bridge` para a rede e altere o tipo de rede para `public_network`:

```yaml
networks:
    - type: "public_network"
      ip: "192.168.10.20"
      bridge: "en1: Wi-Fi (AirPort)"
```

Para habilitar o [DHCP](https://developer.hashicorp.com/vagrant/docs/networking/public_network#dhcp), basta remover a opção `ip` da sua configuração:

```yaml
networks:
    - type: "public_network"
      bridge: "en1: Wi-Fi (AirPort)"
```

Para atualizar qual dispositivo a rede está usando, você pode adicionar uma opção `dev` à configuração da rede. O valor padrão de `dev` é `eth0`:

```yaml
networks:
    - type: "public_network"
      ip: "192.168.10.20"
      bridge: "en1: Wi-Fi (AirPort)"
      dev: "enp2s0"
```

<a name="extending-homestead"></a>
## Estendendo o Homestead

Você pode estender o Homestead usando o script `after.sh` na raiz do seu diretório do Homestead. Dentro desse arquivo, você pode adicionar qualquer comando de shell necessário para configurar e personalizar adequadamente sua máquina virtual.

Ao personalizar o Homestead, o Ubuntu pode perguntar se você gostaria de manter a configuração original de um pacote ou sobrescrevê-la com um novo arquivo de configuração. Para evitar isso, você deve usar o seguinte comando ao instalar pacotes para evitar sobrescrever qualquer configuração previamente escrita pelo Homestead:

```shell
sudo apt-get -y \
    -o Dpkg::Options::="--force-confdef" \
    -o Dpkg::Options::="--force-confold" \
    install package-name
```

<a name="user-customizations"></a>
### Personalizações do Usuário

Ao usar o Homestead com sua equipe, você pode querer ajustar o Homestead para se adequar melhor ao seu estilo pessoal de desenvolvimento. Para isso, você pode criar um arquivo `user-customizations.sh` na raiz do seu diretório do Homestead (o mesmo diretório que contém seu arquivo `Homestead.yaml`). Dentro desse arquivo, você pode fazer qualquer personalização que desejar; no entanto, o `user-customizations.sh` não deve ser controlado por versão.

<a name="provider-specific-settings"></a>
## Configurações Específicas do Provider

<a name="provider-specific-virtualbox"></a>
### VirtualBox

<a name="natdnshostresolver"></a>
#### `natdnshostresolver`

Por padrão, o Homestead configura a definição `natdnshostresolver` como `on`. Isso permite que o Homestead use as configurações de DNS do sistema operacional do seu host. Se você gostaria de substituir esse comportamento, adicione as seguintes opções de configuração ao seu arquivo `Homestead.yaml`:

```yaml
provider: virtualbox
natdnshostresolver: 'off'
```
