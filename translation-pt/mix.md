# Laravel Mix

- [Introdução](#introduction)

<a name="introduction"></a>
## Introdução

> [!WARNING]
> O Laravel Mix é um pacote legado que não é mais mantido ativamente. O [Vite](/docs/{{version}}/vite) pode ser usado como uma alternativa moderna.

[Laravel Mix](https://github.com/laravel-mix/laravel-mix), um pacote desenvolvido por Jeffrey Way, criador do [Laracasts](https://laracasts.com), fornece uma API fluente para definir as etapas de build do [webpack](https://webpack.js.org) da sua aplicação Laravel usando vários pré-processadores comuns de CSS e JavaScript.

Em outras palavras, o Mix torna extremamente fácil compilar e minificar os arquivos CSS e JavaScript da sua aplicação. Por meio de um simples encadeamento de métodos, você pode definir fluentemente seu pipeline de assets. Por exemplo:

```js
mix.js('resources/js/app.js', 'public/js')
    .postCss('resources/css/app.css', 'public/css');
```

Se você já se sentiu confuso e sobrecarregado ao começar a usar o webpack e a compilação de assets, você vai adorar o Laravel Mix. No entanto, você não é obrigado a usá-lo ao desenvolver sua aplicação; você pode usar livremente qualquer ferramenta de pipeline de assets que desejar, ou nenhuma.

> [!NOTE]
> O Vite substituiu o Laravel Mix nas novas instalações do Laravel. Para a documentação do Mix, visite o site oficial do [Laravel Mix](https://laravel-mix.com/). Se você quiser migrar para o Vite, consulte nosso [guia de migração do Vite](https://github.com/laravel/vite-plugin/blob/main/UPGRADE.md#migrating-from-laravel-mix-to-vite).
