# Configurando DOAJ

[[português|configespec_doaj_pt]] | [[english|configespec_doaj_en]]

## Objetivo

El procesamiento de generación de XML's para envío de metadatos para el DOAJ tiene como objetivo generar archivos XML válidos por la DTD del DOAJ con el metadado de los artículos incluyedos en la base de datos. 

Sin embargo el envío de los archivos XML debe ser hecho manualmente, considerando que el DOAJ no dispone de un servício automático de envío de metadados.

Para realizar el envío de los XML's, la colección SciELO deberá crear una cuenta de publisher en el sítio del DOAJ. Chequearse manualmente al sitio con la cuenta y utilizar el servício de envio de archivos XML.

## Prerequisitos

<table>
<tr>
  <th>software</th>
  <th>product URL</th>
</tr>
<tr>
  <th>Python 2.5 or 2.6</th>
  <td>http://www.python.org/</td>
</tr>
<tr>
  <th>python2.x-dev 2.5 or 2.6</th>
  <td>http://www.python.org/</td>
</tr>
<tr>
  <th>GNU compiler and tools</th>
  <td>http://www.python.org/</td>
</tr>
<tr>
  <th>System Python Library</th>
  <td>http://pypi.python.org/pypi/distribute</td>
</tr>
<tr>
  <th>Virtual Environment</th>
  <td>http://pypi.python.org/pypi/virtualenv</td>
</tr>
</table>


## Guia

El diretório raiz de los archivos del procesamiento de SCIMAGO es **proc/scielo_sjr**

Los pasos seguintes son ejecutados a partir del directório proc/scielo_sjr.

* Copiar el archivo de configuración.

```
    #> cp shs\config.sh.template shs\config.sh
```

* Editar el archivo de configuración y cambiar los paths de las variables si necesario.

```
    #> vi shs/config.sh
```

**Ejemplo del archivo de configuración**
``` 
    #!/bin/bash
    # ------------------------------------------------------------------------- #
    # variaveis com caminho para bases de dados utilizadas no processmento.
    # ------------------------------------------------------------------------- #
    export scielo_dir="/var/www/scielo"
    export scielo_proc="/var/www/scielo/proc"
    export database_dir="$scielo_dir/bases"
    export cisis_dir="$scielo_dir/proc/cisis"
    # ------------------------------------------------------------------------- #
```

**Fuera de uso**

```
    #JAVA RUNTIME ENVIRONMENT VARS
    export JAVA_HOME=/usr/local/jdk1.5.0_06
```

* Ejecutar el script para recolectar las graficas de SCIMAGO.

```
    #> cd shs/
    #> ./sjr_run.sh
```

## Notas
