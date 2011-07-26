# Configurando Estatísticas de Acessos
[[english|Configespec_access_en]] | [[español|Configespec_access_es]]
## Guia

Os passos seguintes são executados a partir do diretório htdocs.

* Editar o arquivo de configuração da SciELO.

```
    #> vi scielo.def.php
```

* Ajustar os seguintes parâmetros.
  * Solicitar a equipe SciELO o conteudo que deverá ser incluido no parâmetro "APP_NAME".
  * Ajustar os parâmetros "SCRIPT_TOP_TEN" y "SCRIPT_ARTICLES_PER_MONTH" substituindo app=scielo por app= o mesmo conteúdo de "APP_NAME".

``` 
    [SITE_INFO]
    APP_NAME=scielo 

    [LOG]
    ACTIVATE_LOG=1
    ENABLE_STATISTICS_LINK=1
    ACCESSSTAT_LOG_DIRECTORY=/var/www/scielo/bases/accesstat
    SERVER_LOG=scielo-log.scielo.br
    SERVER_LOG_PROC=scielo-log.scielo.br/
    SERVER_LOG_PROC_PATH=scielolog
    SCRIPT_LOG_NAME=scielolog/updateLog02.php
    SCRIPT_LOG_RUN=scielo-log.scielo.br/scielolog/scielolog03B2.php
    SCRIPT_TOP_TEN="http://scielo-log.scielo.br/scielolog/ofigraph20.php?app=scielo"
    SCRIPT_ARTICLES_PER_MONTH="http://scielo-log.scielo.br/scielolog/ofigraph21.php?app=scielo"
    ENABLE_ARTICLE_LANG_LINK=1
```

### Gráficos de acessos (Página do artigo)

#### Para habilitar os gráficos de acessos na página do artigo.

* Editar o arquivo de configuração do SciELO.

```
    #> vi applications/scielo-org/scielo.def.php
```

* Editar o arquivo de configuração e ajustar o seguinte parâmetro.
  * No grupo "requests_server" trocar o parâmetro "url"

```
[requests_server]
url="http://scielo-log.scielo.br/"
```

#### Habilitar link na caixa de serviços do artigo

* Editar o arquivo de configuração e ajustar o seguinte parâmetro.
  * No grupo "services" ajustar o parâmetro "show_requests"

```
[services]
...
show_requests=1
...
```

## Notas

* Solicitar a equipe SciELO o conteúdo que deverá ser incluído no parâmetro "APP_NAME".
* Para ver se a configuração foi feita com sucesso, olhar o código fonte de qualquer página do site ScIELO e localizar a linha: 

```
    <img src="http://scielo-log.bireme.br/scielolog/updateLog02.php?app=scielo&amp;page=sci_home&amp;lang=en&amp;norm=iso&amp;doctopic=&amp;doctype=&amp;tlng=" border="0" height="1" width="1">
```

* Ter em conta que o valor parametro app da url acima deve ser o mesmo que o parâmetro "APP_NAME configurado no arquivo scielo.def.php
