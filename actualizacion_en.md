# Updating SciELO Web (traduzir)
[[español|actualizacion_es]] | [[português|actualizacion_pt]]
## Update Guide

### Download the last version available in a temporary directory

**Collections List** "All collection packet is up to date with the final version"

<table>
    <tr><th>Collection Packet</th><th>Code</th></tr>
    <tr><th>SciELO Padrón</th><td>master</td></tr>
    <tr><th>SciELO Argentina</th><td>scielo_arg</td></tr>
    <tr><th>SciELO Chile</th><td>scielo_chl</td></tr>
    <tr><th>SciELO Colombia</th><td>scielo_col</td></tr>
    <tr><th>SciELO Costa Rica</th><td>scielo_cri</td></tr>
    <tr><th>SciELO Cuba</th><td>scielo_cub</td></tr>
    <tr><th>SciELO España</th><td>scielo_esp</td></tr>
    <tr><th>SciELO Mexico</th><td>scielo_mex</td></tr>
    <tr><th>SciELO Brasil</th><td>scielo_scl</td></tr>
    <tr><th>SciELO Africa do Sul</th><td>scielo_sza</td></tr>
</table>

**Switch the "master" in the syntax bellow with the corresponding code of your collection.**

```
#> cd /tmp
#> wget https://github.com/scieloorg/Web/tarball/master --no-check-certificate
```

### expand the downloaded file, the file will be named like (scieloorg-Web-v5.14-12-gd37aad4.tar.gz).
The file name will be different for each version.

```
#> tar xvfzp scieloorg-Web-v5.14-12-gd37aad4.tar.gz
```

The created file structure will be like:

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

### Compressing only the necessary folders for the update.

```
#> tar cvfzp scielo_tmp.tgz htdocs/ cgi-bin/ proc/
```

### Accessing the SciELO Web folder.

```
#> cd /var/www/scielo
```

### Moving the tgz temporary file to the SciELO Web folder.

```
#> mv /tmp/scielo_tmp.tgz .
```

### expanding the file.

```
#> tar xvfzp scielo_tmp.tgz
```

### removing the tgz file

```
#> rm scielo_tmp.tgz
```

## Notes


Mirar el archivo versionOverview.txt para sabe si es necesario hacer nuevas configuraciones para la versión instalada accediendo la dirección electronica del sitio SciELO: http://www.scielo.br/versionOverview.txt

