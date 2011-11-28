# Actualización del SciELO Web
[[english|actualizacion_en]] | [[português|actualizacion_pt]]
## Guia de actualización

### Bajar el paquete de la última versión disponible en una carpeta temporária.

**Lista de Paquetes** "Todos siguén la última versión del paquete padrón"

<table>
    <tr><th>Paquete</th><th>Code</th></tr>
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
    <tr><th>SciELO Uruguai</th><td>scielo_ury</td></tr>
</table>

**Cambiar en el comando abajo la palavra "master" por el code correspondiente a la colección SciELO**

```
#> cd /tmp
#> wget https://github.com/scieloorg/Web/tarball/master --no-check-certificate
```

### Descomprimir el archivo que se llamará como (scieloorg-Web-v5.14-12-gd37aad4.tar.gz), donde los datos pueden cambiarse de acuerdo con la versión actual del paquete SciELO y de acuerdo con el code elijido.

```
#> tar xvfzp scieloorg-Web-v5.14-12-gd37aad4.tar.gz
```

La estructura de carpetas creada es:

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

### Comprimir solamente las carpetas necesarias para la actualización

```
#> tar cvfzp scielo_tmp.tgz htdocs/ cgi-bin/ proc/
```

### Acceder la carpeta del sitio SciELO.

```
#> cd /var/www/scielo
```

### Mover el archivo tgz generado para la carpeta del sitio SciELO.

```
#> mv /tmp/scielo_tmp.tgz .
```

### Descomprimir el archivo

```
#> tar xvfzp scielo_tmp.tgz
```

### bojar el archivo tgz

```
#> rm scielo_tmp.tgz
```

## Notas

Mirar el archivo versionOverview.txt para sepas sera necesario hacer nuevas configuraciones para la versión instalada accediendo la dirección electronica del sitio SciELO: http://www.scielo.br/versionOverview.txt

