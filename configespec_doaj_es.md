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

### Instalando los pré-requisitos

La instalación considera la utilización de la distribuición de Linux (CentOS)

***Python 2.6***

No existe un paquete nativo del Python 2.6 en el CentOS. Para instalalo es necesario utilizar un repositorio EPEL.

Obs.: La instalación fue hecha y probada en el CentOS 5.5

```
#> cd /usr/src
#> wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/x86_64/epel-release-1-1.ius.el5.noarch.rpm
#> wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/x86_64/ius-release-1.0-6.ius.el5.noarch.rpm
#> yum localinstall epel-release-1-1.ius.el5.noarch.rpm ius-release-1.0-6.ius.el5.noarch.rpm --nogpgcheck
#> yum clean all
#> yum install python26 rpm -ql python26 | grep '/usr/bin' 
```

***System Python Library***

```
#> cd /tmp
#> wget http://python-distribute.org/distribute_setup.py
#> python distribute_setup.py
```

***Virtual Environment***

```
#> easy_install virtualenv
```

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
