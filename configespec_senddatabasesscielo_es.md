# Envio de bases para SciELO
[[english|configespec_senddatabasesscielo_en]] | [[português|configespec_senddatabasesscielo_pt]]
## Guia

***En el servidor de processamiento***

* Acceder a la carpeta de procesamiento

``` 
#>cd /var/www/scielo/proc 
```

* Copiar el archivo de configuración de la cuenta de FTP

``` 
#> cp transf/Envia2MedlineLogOn-exemplo.txt transf/Envia2MedlineLogOn.txt
```

* Editar el archivo de configuración de la cuenta de FTP

```
#> vi transf/Envia2MedlineLogOn.txt
```

* Cambiar los parametros del ftp

de

``` 
open ftp.scielo.br
user user_id user_passwd
```

para

``` 
open ftp.scielo.br
user <scielo.code> <clave de accesos>
```

## Ejecutar

``` 
#>./Envia2MedlinePadrao.bat 
```

## Notas

* Solicitar al equipo SciELO el "code" y clave de acceso para la cuenta FTP.
* Configura un ***cron*** para ejecutar el procedimiento periodicamente. (Semanualmente)
* El archivo de log para consultas en casos de problemas esta en:
 * /var/www/proc/log/envia2medlineFTP.log
 * /var/www/proc/log/envia2medline.log