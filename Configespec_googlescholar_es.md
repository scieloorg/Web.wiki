# Configurando XML's para Google Scholar
[[english|Configespec_googlescholar_en]] | [[português|Configespec_googlescholar_pt]]
## Guia
El directório base de los archivos para el procesamiento de los XML's de Google Scholar es **proc/scielo_gsc**

Los pasos a seguir son ejecutados desde la carpeta proc/scielo_gsc.

* Copiar el archivo de configuración.

```
    #> cp shs\googleSchoolar_config.sh.template shs\googleSchoolar_config.sh
```

* Editar el archivo de configuración y cambiar los paths de las variables si necesario.

```
    #> vi shs/googleSchoolar_config.sh
```

**Ejemplo del archivo de configuración **

``` 
    ##################
    # variáveis com caminho para bases de dados utilizadas no processmento.
    ##################
    export database_title="/var/www/scielo/bases/title/title"
    export database_article="/var/www/scielo/bases/artigo/artigo"
    export database_issue="/var/www/scielo/bases/issue/issue"
    export cisis_dir="/var/www/scielo/proc/cisis"
```

* Ejecutar el script para generar los archivos XML que serán recolectador por Google.

```
    #> cd shs/
    #> ./googleSchoolar_run.sh
```

## Notas
* El resultado de ese procesamiento será generado en la carpete /var/www/scielo/proc/scielo_gsc/output/
* Crear una rutina cron para ejecuta periodicamente el procesamiento.
* publicar los de la carpeta
 /var/www/scielo/proc/scielo_gsc/output en una dirección electronica. Ex: artigos.scielo.br, artigos.scielo.cl, artigos.scielo.org.ar





