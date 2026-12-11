# Repositório de tradução para português da documentação oficial do Laravel 13.x

Este repositório traduz para o português a documentação oficial em inglês do Laravel 13.x. A documentação também está prevista para ser publicada em readouble.com.

This is a Portuguese translation repository for the Laravel 13.x official documentation.

> Observação: Taylor Otwell, desenvolvedor do Laravel, é falante nativo de inglês e só entende inglês.
> Como ele afirma não poder se responsabilizar pelo que não entende,
> a documentação oficial existe apenas em inglês. Por isso, **não chame a tradução para português de “documentação oficial”**.
> Use termos adequados, como “documentação em português” ou “tradução para o português”.

## Notas de operação (relação com a versão em japonês)

- O texto original é atualizado **no mesmo momento** que na versão em japonês (`laravel-ja/ja-docs-13.x`). Para evitar divergências de versão do original, ao copiar para o repositório de geração (readouble2027) é verificada a igualdade do hash de `original-en/` entre os dois repositórios.
- A grafia é padronizada para o **português do Brasil (pt-BR)**.
- É mantida a correspondência linha a linha (1 linha = 1 linha) entre `original-en/` e `translation-pt/` (mesmo número de linhas e mesma estrutura). Linhas de código, entre outras, permanecem em inglês.
- Para atualizações do original (menores), use `do-version-up translation-pt`; para migração entre versões principais, use `scripts/generate-en-pt-translate-sed` → `scripts/apply-sed-for-same-name` (os detalhes dos procedimentos estão em `FEATURE_PLAN.md` §F2.4-1〜3 do readouble2027).

## Pedido de patrocínio

Em janeiro de 2022, foi detectado um agravamento da minha doença cardíaca — sou Kawase, responsável pessoalmente por este projeto de tradução. Até então, conseguia me manter com a receita de publicidade do readouble.com, mas, com as despesas médicas decorrentes das consultas constantes, não conseguirei mais continuar a tradução somente com isso. Por essa razão, procuro pessoas dispostas a apoiar financeiramente o projeto, seja como indivíduos ou como empresas.

Você pode apoiar como pessoa física pelo GitHub Sponsors ou pelo PayPal:

* Apoio pelo GitHub Sponsors

<https://github.com/sponsors/HiroKws>

Interface em inglês. Há duas formas de apoio: mensal ou pagamento único. Escolha o valor que puder, sem compromisso.

É uma plataforma do GitHub para apoiar colaboradores de código aberto. A tela mostra a quais projetos você está apoiando e o valor, mas não é possível saber se o apoio foi feito por um patrocinador ou de forma avulsa.

* Apoio pelo PayPal

<https://paypal.me/hirokws>

Apresentar somente o GitHub, cuja interface é em inglês, seria incoerente já que o objetivo deste projeto é oferecer tradução para quem não domina o inglês. Por isso, procurei uma forma de doação em japonês. Segundo o PayPal, a interface exibida é decidida com base nas configurações do navegador do usuário; portanto, se você quiser doar pela interface em japonês, acesse pelo link acima. O antigo botão “Donate” não está mais disponível, então a doação deve ser feita como “envio de dinheiro entre pessoas”.

> Até a versão 11 deste README, estava previsto publicar os nomes dos apoiadores no README, mas, como o GitHub Sponsors deixou de exibir detalhes completos, incluindo encerramento do suporte de segurança, e o PayPal também não informa quem fez a doação de forma avulsa, não é possível distinguir essas doações. Por isso, essa publicação foi abandonada. Pedimos desculpas.

### Para relatar erros de tradução, typos etc.

> Por gentileza, não faça relatos enquanto a tradução não estiver concluída.

* Ao relatar erros de tradução, typos, partes não traduzidas etc., inclua as seguintes informações:
    * A página (capítulo): URL do GitHub ou do readouble.com, título da página (“Filas”, “Autenticação”) etc. O formato não importa, desde que a página seja identificável. (Não é necessário colar um link com número de linha, pois isso dá mais trabalho para o relato.)
    * O texto em português incorreto e, se possível, sua sugestão de texto correto (encontre o trecho por meio de busca no editor.)
* Para inconsistências de terminologia técnica, a busca é feita em todo o projeto, então não é necessário indicar a página. Para outras variações de grafia, indique a página correspondente. (Variações de expressão não podem ser corrigidas de uma só vez; serão ajustadas aos poucos, conforme forem percebidas.)
* Este repositório gerencia apenas a tradução para português da versão 13.x. Informações sobre a versão em português publicada no readouble.com serão divulgadas posteriormente.

#### Para relatar por issue

Relatar por Issue é a forma mais simples.

Clique em “New issue” na página <https://github.com/laravel-ja/pt-docs-13.x/issues> e envie seu relato.

> A documentação de pacotes de terceiros incorporados, como o Cashier-mollie, não está incluída nem no original em inglês nem neste repositório de tradução. Como o número de usuários dessa documentação é pequeno, em princípio não traduzimos documentação de pacotes de terceiros, como a do mollie.

#### Para relatar por pull request

* Altere somente os arquivos Markdown de tradução em português na pasta translation-pt. Não altere outros arquivos.
* O original da versão traduzida está na pasta original-en. Observe que ele não é a versão mais recente do repositório de documentação do Laravel.
* Não altere a estrutura de pastas/arquivos.
* Mantenha a estrutura do texto idêntica à do original. Original e tradução mantêm exatamente a mesma estrutura linha a linha (linhas em branco, títulos etc.). Isso facilita encontrar a qual parte do original cada trecho traduzido corresponde e também ajuda a automatizar a aplicação das alterações do original à tradução.
