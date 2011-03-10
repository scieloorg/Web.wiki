# Configurando XML's para Google Scholar
[[english|Configespec_googlescholar_en]] | [[español|Configespec_googlescholar_es]]
## Guia

O diretório raiz dos arquivo para processamento dos XML's do Google Scholar é **proc/scielo_gsc**

Os passos a seguir são executados a partir do diretório proc/scielo_gsc.

* Copiar o arquivo de configuração.

```
    #> cp shs\googleSchoolar_config.sh.template shs\googleSchoolar_config.sh
```

* Editar o arquivo de configuração e trocar os paths das variáveis se necessário.

```
    #> vi shs/googleSchoolar_config.sh
```

**Exemplo do arquivo de configuração**
``` 
    ##################
    # variáveis com caminho para bases de dados utilizadas no processmento.
    ##################
    export database_title="/var/www/scielo/bases/title/title"
    export database_article="/var/www/scielo/bases/artigo/artigo"
    export database_issue="/var/www/scielo/bases/issue/issue"
    export cisis_dir="/var/www/scielo/proc/cisis"
```

* Executar o script para gerar os arquivos XML que serão coletados pelo Google.

```
    #> cd shs/
    #> ./googleSchoolar_run.sh
```

## Notas
* O resultado deste processamento será gerado no diretório /var/www/scielo/proc/scielo_gsc/output/
* Criar uma rotina cron para executar periodicamente o processamento que gera os XML's.
* Publicar os arquivos do diretório /var/www/scielo/proc/scielo_gsc/output em uma url. Ex: artigos.scielo.br, artigos.scielo.cl, artigos.scielo.org.ar