# Atualização do SciELO Web
[[english|actualizacion_en]] | [[español|actualizacion_es]]
## Guia de atualização

### Fazer download do pacote da última versão disponível em um diretório temporário

**Lista de Pacotes** "Todos seguem a última versão do pacote padrão"

<table>
    <tr><th>Pacote</th><th>Código</th></tr>
    <tr><th>SciELO Padrón</th><td>master</td></tr>
    <tr><th>SciELO Argentina</th><td>scielo_arg</td></tr>
    <tr><th>SciELO Chile</th><td>scielo_clr</td></tr>
    <tr><th>SciELO Colombia</th><td>scielo_col</td></tr>
    <tr><th>SciELO Costa Rica</th><td>scielo_cri</td></tr>
    <tr><th>SciELO Cuba</th><td>scielo_cub</td></tr>
    <tr><th>SciELO España</th><td>scielo_esp</td></tr>
    <tr><th>SciELO Mexico</th><td>scielo_mex</td></tr>
    <tr><th>SciELO Brasil</th><td>scielo_scl</td></tr>
    <tr><th>SciELO Africa do Sul</th><td>scielo_sza</td></tr>
</table>

**Substituir o código "master" do comando abaixo para o código da coleção correspondente**

```
#> cd /tmp
#> wget https://github.com/scieloorg/Web/tarball/master --no-check-certificate
```

### Descompactar o arquivo (scieloorg-Web-v5.14-12-gd37aad4.tar.gz). 

O nome do arquivo pode mudar de acordo com a versão atual do pacote SciELO Web e de acordo com o código selecionado.

```
#> tar xvfzp scieloorg-Web-v5.14-12-gd37aad4.tar.gz
```

A estrutura de diretórios criado será:

```
scieloorg-Web-XXXXXXXX-XXXXXXXX/
    bases/
    bases_modelo/
    bases-work/
    bases-work_modelo/
    cgi-bin/
    htdocs/
    logs/
    proc/
    serial/
    serial_modelo/ 
```

### Compactar somente os diretórios necessários para a atualização

```
#> tar cvfzp scielo_tmp.tgz htdocs/ cgi-bin/ proc/
```

### Acessar o diretório onde o site SciELO esta instalado.

```
#> cd /var/www/scielo
```

### Mover o arquivo tgz gerado para o diretório do site SciELO.

```
#> mv /tmp/scielo_tmp.tgz .
```

### Descompactar o arquivo

```
#> tar xvfzp scielo_tmp.tgz
```

### Apagar o arquivo tgz

```
#> rm scielo_tmp.tgz
```

## Notas

Olhar o arquivo versionOverview.txt para saber se será necessário realizar novas configurações para a nova versão. Para ver o arquivo acessar a URL do site SciELO: http://www.scielo.br/versionOverview.txt
