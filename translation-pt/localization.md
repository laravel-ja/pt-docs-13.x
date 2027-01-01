# Localização

- [Introdução](#introduction)
    - [Publicando os Arquivos de Idioma](#publishing-the-language-files)
    - [Configurando o Locale](#configuring-the-locale)
    - [Idioma da Pluralização](#pluralization-language)
- [Definindo Strings de Tradução](#defining-translation-strings)
    - [Usando Chaves Curtas](#using-short-keys)
    - [Usando Strings de Tradução como Chaves](#using-translation-strings-as-keys)
- [Recuperando Strings de Tradução](#retrieving-translation-strings)
    - [Substituindo Parâmetros em Strings de Tradução](#replacing-parameters-in-translation-strings)
    - [Pluralização](#pluralization)
- [Substituindo Arquivos de Idioma de Pacotes](#overriding-package-language-files)

<a name="introduction"></a>
## Introdução

> [!NOTE]
> Por padrão, o esqueleto da aplicação Laravel não inclui o diretório `lang`. Se você quiser personalizar os arquivos de idioma do Laravel, pode publicá-los por meio do comando Artisan `lang:publish`.

Os recursos de localização do Laravel oferecem uma maneira conveniente de recuperar strings em vários idiomas, permitindo que você suporte facilmente vários idiomas em sua aplicação.

O Laravel oferece duas maneiras de gerenciar strings de tradução. Primeiro, as strings de idioma podem ser armazenadas em arquivos dentro do diretório `lang` da aplicação. Nesse diretório, pode haver subdiretórios para cada idioma suportado pela aplicação. Esta é a abordagem que o Laravel usa para gerenciar strings de tradução para recursos integrados do Laravel, como mensagens de erro de validação:

```text
/lang
    /en
        messages.php
    /es
        messages.php
```

Ou então, as strings de tradução podem ser definidas em arquivos JSON colocados dentro do diretório `lang`. Ao adotar essa abordagem, cada idioma suportado pela sua aplicação teria um arquivo JSON correspondente nesse diretório. Essa abordagem é recomendada para aplicações que têm um grande número de strings traduzíveis:

```text
/lang
    en.json
    es.json
```

Discutiremos cada abordagem para gerenciar strings de tradução nesta documentação.

<a name="publishing-the-language-files"></a>
### Publicando os Arquivos de Idioma

Por padrão, o esqueleto da aplicação Laravel não inclui o diretório `lang`. Se você quiser personalizar os arquivos de idioma do Laravel ou criar os seus próprios, deve criar a estrutura do diretório `lang` por meio do comando Artisan `lang:publish`. O comando `lang:publish` criará o diretório `lang` em sua aplicação e publicará o conjunto padrão de arquivos de idioma usados pelo Laravel:

```shell
php artisan lang:publish
```

<a name="configuring-the-locale"></a>
### Configurando o Locale

O idioma padrão da sua aplicação é armazenado na opção de configuração `locale` do arquivo de configuração `config/app.php`, que geralmente é definida usando a variável de ambiente `APP_LOCALE`. Você pode modificar esse valor livremente para atender às necessidades da sua aplicação.

Você também pode configurar um "idioma de fallback", que será usado quando o idioma padrão não contiver uma determinada string de tradução. Como o idioma padrão, o idioma de fallback também é configurado no arquivo de configuração `config/app.php`, e seu valor geralmente é definido usando a variável de ambiente `APP_FALLBACK_LOCALE`.

Você pode modificar o idioma padrão de uma única requisição HTTP em tempo de execução usando o método `setLocale` fornecido pela facade `App`:

```php
use Illuminate\Support\Facades\App;

Route::get('/greeting/{locale}', function (string $locale) {
    if (! in_array($locale, ['en', 'es', 'fr'])) {
        abort(400);
    }

    App::setLocale($locale);

    // ...
});
```

<a name="determining-the-current-locale"></a>
#### Determinando o Locale Atual

Você pode usar os métodos `currentLocale` e `isLocale` na facade `App` para determinar o locale atual ou verificar se o locale é um determinado valor:

```php
use Illuminate\Support\Facades\App;

$locale = App::currentLocale();

if (App::isLocale('en')) {
    // ...
}
```

<a name="pluralization-language"></a>
### Idioma da Pluralização

<style>
.code-list-no-flex-break code {
    display: contents !important;
}
</style>

<div class="code-list-no-flex-break">

Você pode instruir o "pluralizador" do Laravel, que é usado pelo Eloquent e outras partes do framework para converter strings no singular em strings no plural, a usar um idioma diferente do inglês. Isso pode ser feito invocando o método `useLanguage` dentro do método `boot` de um dos service providers da sua aplicação. Os idiomas atualmente suportados pelo pluralizador são: `french`, `norwegian-bokmal`, `portuguese`, `spanish` e `turkish`:

</div>

```php
use Illuminate\Support\Pluralizer;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Pluralizer::useLanguage('spanish');

    // ...
}
```

> [!WARNING]
> Se você personalizar o idioma do pluralizador, deve definir explicitamente os [nomes de tabela](/docs/{{version}}/eloquent#table-names) do seu model Eloquent.

<a name="defining-translation-strings"></a>
## Definindo Strings de Tradução

<a name="using-short-keys"></a>
### Usando Chaves Curtas

Normalmente, as strings de tradução são armazenadas em arquivos dentro do diretório `lang`. Nesse diretório, deve haver um subdiretório para cada idioma suportado pela sua aplicação. Esta é a abordagem que o Laravel usa para gerenciar strings de tradução para recursos integrados do Laravel, como mensagens de erro de validação:

```text
/lang
    /en
        messages.php
    /es
        messages.php
```

Todos os arquivos de idioma retornam um array de strings com chaves. Por exemplo:

```php
<?php

// lang/en/messages.php

return [
    'welcome' => 'Welcome to our application!',
];
```

> [!WARNING]
> Para idiomas que diferem por território, você deve nomear os diretórios de idioma de acordo com a ISO 15897. Por exemplo, "en_GB" deve ser usado para inglês britânico, em vez de "en-gb".

<a name="using-translation-strings-as-keys"></a>
### Usando Strings de Tradução como Chaves

Para aplicações com um grande número de strings traduzíveis, definir cada string com uma "chave curta" pode se tornar confuso ao referenciar as chaves em suas views, e é trabalhoso inventar chaves continuamente para cada string de tradução suportada pela sua aplicação.

Por esse motivo, o Laravel também oferece suporte para definir strings de tradução usando a tradução "padrão" da string como chave. Os arquivos de idioma que usam strings de tradução como chaves são armazenados como arquivos JSON no diretório `lang`. Por exemplo, se a sua aplicação tiver uma tradução para espanhol, você deve criar um arquivo `lang/es.json`:

```json
{
    "I love programming.": "Me encanta programar."
}
```

#### Conflitos entre Chaves e Arquivos

Você não deve definir chaves de strings de tradução que conflitem com outros nomes de arquivos de tradução. Por exemplo, ao traduzir `__('Action')` para o locale "NL" enquanto existe um arquivo `nl/action.php`, mas não existe um arquivo `nl.json`, o tradutor retornará todo o conteúdo de `nl/action.php`.

<a name="retrieving-translation-strings"></a>
## Recuperando Strings de Tradução

Você pode recuperar strings de tradução dos seus arquivos de idioma usando a função auxiliar `__`. Se você estiver usando "chaves curtas" para definir suas strings de tradução, deve passar o arquivo que contém a chave e a própria chave para a função `__` usando a sintaxe "dot". Por exemplo, vamos recuperar a string de tradução `welcome` do arquivo de idioma `lang/en/messages.php`:

```php
echo __('messages.welcome');
```

Se a string de tradução especificada não existir, a função `__` retornará a chave da string de tradução. Portanto, usando o exemplo acima, a função `__` retornaria `messages.welcome` se a string de tradução não existisse.

Se você estiver usando suas [strings de tradução padrão como suas chaves de tradução](#using-translation-strings-as-keys), deve passar a tradução padrão da sua string para a função `__`;

```php
echo __('I love programming.');
```

Novamente, se a string de tradução não existir, a função `__` retornará a chave da string de tradução que recebeu.

Se você estiver usando o [mecanismo de template Blade](/docs/{{version}}/blade), pode usar a sintaxe de echo `{{ }}` para exibir a string de tradução:

```blade
{{ __('messages.welcome') }}
```

<a name="replacing-parameters-in-translation-strings"></a>
### Substituindo Parâmetros em Strings de Tradução

Se desejar, você pode definir marcadores de posição em suas strings de tradução. Todos os marcadores de posição são prefixados com um `:`. Por exemplo, você pode definir uma mensagem de boas-vindas com um marcador de posição para o nome:

```php
'welcome' => 'Welcome, :name',
```

Para substituir os placeholders ao recuperar uma string de tradução, você pode passar um array de substituições como segundo argumento para a função `__`:

```php
echo __('messages.welcome', ['name' => 'dayle']);
```

Se o seu placeholder contiver apenas letras maiúsculas, ou tiver apenas a primeira letra em maiúscula, o valor traduzido será capitalizado da mesma forma:

```php
'welcome' => 'Welcome, :NAME', // Welcome, DAYLE
'goodbye' => 'Goodbye, :Name', // Goodbye, Dayle
```

> [!WARNING]
> A função `__` não escapa a string de tradução nem seus valores de substituição. Ao exibir uma string de tradução em um template Blade, você deve usar a sintaxe de eco `{{ }}` para que a saída seja escapada. As diretivas Blade `@lang` e `@choice` exibem a string de tradução sem escapá-la, assim como a sintaxe `{!! !!}`, portanto você mesmo deve escapar quaisquer valores de substituição fornecidos pelo usuário: `@lang('messages.welcome', ['name' => e($user->name)])`.

<a name="object-replacement-formatting"></a>
#### Formatação da Substituição de Objetos

Se você tentar fornecer um objeto como placeholder de tradução, o método `__toString` do objeto será invocado. O método [__toString](https://www.php.net/manual/en/language.oop5.magic.php#object.tostring) é um dos "métodos mágicos" integrados do PHP. No entanto, às vezes você pode não ter controle sobre o método `__toString` de uma determinada classe, como quando a classe com a qual você está interagindo pertence a uma biblioteca de terceiros.

Nesses casos, o Laravel permite registrar um manipulador de formatação personalizado para esse tipo específico de objeto. Para conseguir isso, você deve invocar o método `stringable` do tradutor. O método `stringable` aceita um closure, que deve declarar o type-hint do tipo de objeto que ele é responsável por formatar. Normalmente, o método `stringable` deve ser invocado dentro do método `boot` da classe `AppServiceProvider` da sua aplicação:

```php
use Illuminate\Support\Facades\Lang;
use Money\Money;

/**
 * Inicializar quaisquer serviços da aplicação
 */
public function boot(): void
{
    Lang::stringable(function (Money $money) {
        return $money->formatTo('en_GB');
    });
}
```

<a name="pluralization"></a>
### Pluralização

A pluralização é um problema complexo, pois diferentes idiomas têm uma variedade de regras complexas de pluralização; no entanto, o Laravel pode ajudar você a traduzir strings de maneira diferente com base nas regras de pluralização que você definir. Usando um caractere `|`, você pode distinguir as formas no singular e no plural de uma string:

```php
'apples' => 'There is one apple|There are many apples',
```

É claro que a pluralização também é suportada ao usar [strings de tradução como chaves](#using-translation-strings-as-keys):

```json
{
    "There is one apple|There are many apples": "Hay una manzana|Hay muchas manzanas"
}
```

Você pode até criar regras de pluralização mais complexas que especificam strings de tradução para vários intervalos de valores:

```php
'apples' => '{0} There are none|[1,19] There are some|[20,*] There are many',
```

Depois de definir uma string de tradução com opções de pluralização, você pode usar a função `trans_choice` para recuperar a linha para um determinado "count". Neste exemplo, como a contagem é maior que um, a forma no plural da string de tradução é retornada:

```php
echo trans_choice('messages.apples', 10);
```

Você também pode definir atributos placeholder em strings de pluralização. Esses placeholders podem ser substituídos passando um array como terceiro argumento para a função `trans_choice`:

```php
'minutes_ago' => '{1} :value minute ago|[2,*] :value minutes ago',

echo trans_choice('time.minutes_ago', 5, ['value' => 5]);
```

Se você quiser exibir o valor inteiro passado para a função `trans_choice`, pode usar o placeholder integrado `:count`:

```php
'apples' => '{0} There are none|{1} There is one|[2,*] There are :count',
```

<a name="overriding-package-language-files"></a>
## Substituindo Arquivos de Idioma de Pacotes

Alguns pacotes podem incluir seus próprios arquivos de idioma. Em vez de alterar os arquivos principais do pacote para ajustar essas linhas, você pode substituí-los colocando arquivos no diretório `lang/vendor/{package}/{locale}`.

Portanto, por exemplo, se você precisar substituir as strings de tradução em inglês em `messages.php` para um pacote chamado `skyrim/hearthfire`, deve colocar um arquivo de idioma em: `lang/vendor/hearthfire/en/messages.php`. Nesse arquivo, você deve definir apenas as strings de tradução que deseja substituir. Quaisquer strings de tradução que você não substituir ainda serão carregadas dos arquivos de idioma originais do pacote.
