# Configurando SCIMAGO
[[português|Configespec_scimago_pt]] | [[español|Configespec_scimago_es]]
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
