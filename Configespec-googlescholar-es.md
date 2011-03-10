# Configurando XML's para Google Scholar

El directório base de los archivos para el procesamiento de los XML's de Google Scholar es **proc/scielo_gsc**

Los pasos a seguir son ejecutados desde la carpeta proc/scielo_gsc.

* Copiar el archivo de configuración.

```
    #> cp shs\googleSchoolar_config.sh.template shs\googleSchoolar_config.sh
```

* Editar el archivo de configuración.

```
    #> vi shs/googleSchoolar_config.sh
```

``` 
    ##################
    # variáveis com caminho para bases de dados utilizadas no processmento.
    ##################
    export database_title="/home/scielo/www/bases/title/title"
    export database_article="/home/scielo/www/bases/artigo/artigo"
    export database_issue="/home/scielo/www/bases/issue/issue"
    export cisis_dir="/home/scielo/www/proc/cisis"
```

* jhj


