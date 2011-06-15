# Envio de bases para SciELO
[[english|configespec_senddatabasesscielo_en]] | [[español|configespec_senddatabasesscielo_es]]
## Guia

***No servidor de processamentos***

* Acessar o diretório de processamento

``` 
#>cd /var/www/scielo/proc 
```

* Copiar o arquivo de configuração da conta FTP

``` 
#> cp transf/Envia2MedlineLogOn-exemplo.txt transf/Envia2MedlinePadrao.txt
```

* Editar o arquivo de configuração da conta FTP

```
#> vi transf/Envia2MedlineLogOn.txt
```

* Ajustar os parâmetros do FTP

de

``` 
open ftp.scielo.br
user user_id user_passwd
```

para

``` 
open ftp.scielo.br
user scielo.code clave de accesos
```

## Executar

``` 
#>./Envia2MedlinePadrao.bat 
```

## Notas

* Solicitar a equipe SciELO o "code" e a chave de acesso para a conta FTP.
* Configurar um ***cron*** para executar o procedimento periodicamente. (Semanalmente)
* O arquivo de log para consultas em casos de problemas esta em:
 * /var/www/proc/log/envia2medlineFTP.log
 * /var/www/proc/log/envia2medline.log