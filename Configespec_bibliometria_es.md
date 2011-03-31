# Bibliometria
[[português|Configespec_access_pt]] | [[español|Configespec_access_es]]
## Guia

Los pasos seguintes son ejecutados a partir del directório htdocs.

* Editar el archivo de configuración de SciELO.

```
    #> vi scielo.def.php
```

* Solicitar al equipo SciELO el contenido que deberá ser añadido en el parametro "APP_NAME".

```
[SITE_INFO]
APP_NAME=scielo
```

* Garantizar que el domínio del servidore de Bibliometria esta correcto. 

```
[SCIELO]
STAT_SERVER_CITATION=http://statbiblio.scielo.org/
STAT_SERVER_COAUTH=http://statbiblio.scielo.org/
```

* Cambiar el parametro "app=scielo" para app=\<mismo que APP_NAME\>
* Cambiar el contenido de los parametros abajo denjandolos como el ejempo.

``` 
[LOG]
ENABLE_STATISTICS_LINK=1
ENABLE_CITATION_REPORTS_LINK=1
SERVER_LOG=scielo-log.bireme.br
SERVER_LOG_PROC=scielo-log.scielo.br/
SERVER_LOG_PROC_PATH=scielolog
SCRIPT_LOG_NAME=scielolog/updateLog02.php
SCRIPT_LOG_RUN=scielo-log.bireme.br/scielolog/scielolog03B2.php
SCRIPT_TOP_TEN="http://scielo-log.bireme.br/scielolog/ofigraph20.php?app=\<mismo que APP_NAME\>"
SCRIPT_ARTICLES_PER_MONTH="http://scielo-log.bireme.br/scielolog/ofigraph21.php?app=\<mismo que APP_NAME\>"
```

## Probando la configuración
