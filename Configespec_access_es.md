# Configurando Estadísticas de Accesos
[[português|Configespec_access_pt]] | [[español|Configespec_access_es]]
## Guia

Los pasos seguintes son ejecutados a partir del directório htdocs.

* Editar el archivo de configuración de SciELO.

```
    #> vi scielo.def.php
```

* Editar el archivo de configuración y cambiar los siguintes parametros.
  * Solicitar al equipo SciELO el contenido que deberá ser añadido en el parametro "APP_NAME".
  * Cambiar "SCRIPT_TOP_TEN" y "SCRIPT_ARTICLES_PER_MONTH" sustituindo app=scielo por app= al mismo contenido de APP_NAME.

``` 
    [SITE_INFO]
    APP_NAME=scielo 

    [LOG]
    ACTIVATE_LOG=1
    ENABLE_STATISTICS_LINK=1
    ACCESSSTAT_LOG_DIRECTORY=/var/www/scielo/bases/accesstat
    SERVER_LOG=scielo-log.scielo.br
    SERVER_LOG_PROC=scielo-log.scielo.br/scielolog/
    SERVER_LOG_PROC_PATH=scielolog
    SCRIPT_LOG_NAME=scielolog/updateLog02.php
    SCRIPT_LOG_RUN=scielo-log.scielo.br/scielolog/scielolog03B2.php
    SCRIPT_TOP_TEN="http://scielo-log.scielo.br/scielolog/ofigraph20.php?app=scielo"
    SCRIPT_ARTICLES_PER_MONTH="http://scielo-log.scielo.br/scielolog/ofigraph21.php?app=scielo"
    ENABLE_ARTICLE_LANG_LINK=1
```
### Gráficas de accesos (Página del Articulo)

#### Para habilitar las gráficas de accesos en la página del artículo.

* Editar el archivo de configuración de SciELO.

```
    #> vi applications/scielo-org/scielo.def.php
```

* Editar el archivo de configuración y cambiar el siguiente parametro.
  * En el grupo "requests_server" cambiar el parametro "url"

```
[requests_server]
url="http://scielo-log.scielo.br/"
```

#### Habilitar enlace en la caja de servícios del artículos

* Editar el archivo de configuración y cambiar el siguiente parametro.
  * En el grupo "services" cambiar el parametro "show_requests"

```
[services]
...
show_requests=1
...
```

## Notas

 * Solicitar al equipo SciELO el contenido que deberá ser añadido en el parametro "APP_NAME".
 * Para ver si la configuración fue hecha con succeso mirar el codigo fuente de cualquier página del sitio SciELO. Localizar la linea: 

```
    <img src="http://scielo-log.scielo.br/scielolog/updateLog02.php?app=scielo&amp;page=sci_home&amp;lang=en&amp;norm=iso&amp;doctopic=&amp;doctype=&amp;tlng=" border="0" height="1" width="1">
```

 * Tener en cuenta que el parametro app sea el mismo de parametro "APP_NAME" configurado en el archivo scielo.def.php
