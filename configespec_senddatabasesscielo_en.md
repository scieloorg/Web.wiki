# Send Database to SciELO
[[español|configespec_senddatabasesscielo_es]] | [[português|configespec_senddatabasesscielo_pt]]

## Guide

***On the processing server***

* Access to the proc directory

``` 
#>cd /var/www/scielo/proc 
```

* Copy the FTP configuration file

``` 
#> cp transf/Envia2MedlineLogOn-exemplo.txt transf/Envia2MedlinePadrao.txt
```

* Edit the FTP configuration file

```
#> vi transf/Envia2MedlineLogOn.txt
```

* Change the FTP parameters

from

``` 
open ftp.scielo.br
user user_id user_passwd
```

to

``` 
open ftp.scielo.br
user scielo.code clave de accesos
```

## Run

``` 
#>./Envia2MedlinePadrao.bat 
```

## Notes

* Ask for the SciELO Team for you "code" and ftp password.
* Configure a ***cron*** to run this process periodicaly. (Weekly)