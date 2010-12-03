# Instalación y Configuración
[[english|instalacion_en]] | [[português|instalacion_pt]]
# 1 - Definiciones de Prerrequisitos

## 1.1 - Servidor Linux

* Una distribución nueva de Linux.
* PHP 5.2.X
* Apache 2.2.X
* Modulos del PHP
* libpng
* zlib
* XSL
* XML
* MYSQL
* Subversion 

# 2 - Preparación del ambiente y instalación

## 2.1 - Crear la estructura de carpetas de la aplicación SciELO 

Ejemplo: `mkdir -f /home/scielo`


## 2.2 - Instalando através de Subversion

### 2.2.1 - Haciendo el export de la última versión del repositorio

Listar las versiones de SciELO en el repositorio.

`svn list http://svn.reddes.bvsalud.org/scielo-metodologia/tags/`

Exportar el contenido de la ultima versión.

**cd /home/scielo**
**svn export http://svn.reddes.bvsalud.org/scielo-metodologia/tags/v5.8/www/**

La estructura creada abajo la carpeta /home/scielo/www es:

**/home/scielo/www/bases/**
**/home/scielo/www/bases_modelo/**
**/home/scielo/www/bases-work/**
**/home/scielo/www/bases-work_modelo/**
**/home/scielo/www/cgi-bin/**
**/home/scielo/www/htdocs/**
**/home/scielo/www/logs/**
**/home/scielo/www/proc/**
**/home/scielo/www/serial/**
**/home/scielo/www/serial_modelo/**

## 2.4 - Cambiar la versión de mx.exe e wxis.exe 

### En la carpeta /home/scielo/www/proc/cisis

Bajar el paquete CISIS en la versión compatible con las bases de datos (Claves grandes (16/60) o LIND (16/60)) en el sitio de Bireme:[[BR]]
http://bvsmodelo.bvsalud.org/php/level.php?lang=es&component=28&item=1

Para comprobar la versión de mx.exe: 

**/home/scielo/www/proc/cisis#>./mx what**

`
CISIS Interface v5.2b/GC/W/L/M/32767/16/60/I - Utility MX[[BR]]
CISIS Interface v5.2b/.iy0/Z/4GB/GIZ/DEC/ISI/UTL/INVX/B7/FAT/CIP/CGI/MX/W[[BR]]
Copyright (c)BIREME/PAHO 2006. [!http://www.bireme.br/products/cisis]
`


'''En la carpeta /home/scielo/www/cgi-bin'''[[BR]]

Bajar el aplicativo Wxis.exe en la versión compatible con las bases de datos (Claves grandes (16/60) o LIND (16/60)) en el sitio de Bireme:[[BR]]
http://bvsmodelo.bvsalud.org/php/level.php?lang=pt&component=28&item=2 

Para saber la versión de wxis.exe y también saber si Apache se configuró para ejecutar scripts CGI es por URL:

{{{
http://vm.scielo.br/cgi-bin/wxis.exe?hello
}}}

CISIS Interface v5.4.02_p5/GC/512G/W/L4/M/32767/16/60/I - XML !IsisScript WWWISIS 7.1d[[BR]]
CISIS Interface v5.4.02_p5/.iy0/Z/GIZ/DEC/ISI/UTL/INVX/B7/FAT/CIP/CGI/MX/W[[BR]]
Copyright (c)BIREME/PAHO 2008. [!http://www.bireme.br/products/cisis] [[BR]]
Copyright (c)BIREME/PAHO 2008. [!http://bvsmodelo.bvsalud.org/php/index.php?lang=pt] [[BR]]
Copyright (c)BIREME/PAHO 2008. [!http://bvsmodelo.bvsalud.org/php/level.php?lang=pt&component=28&item=1] [[BR]]

WXIS release date: Sep 24 2008[[BR]]

[[BR]]
== 2.5 - Configurar el archivo /home/scielo/www/htdocs/scielo.def.php ==

Este es un tema que requiere mayor atención, puesto que hay que configurar varios parámetros.

Renombrar el archivo scielo.def.php.template para scielo.def.php
{{{
#>cp htdocs/scielo.def.php.template htdocs/scielo.def.php
#>vi htdocs/scielo.def.php
}}}

El archivo esta organizado en secciones identificadas por '''[ ]''', donde cada sección tiene un grupo de variables .

Hay que seguir las siguientes indicaciones:

    * Las líneas en cursiva pueden ser modificadas para personalizar el sitio.
    * Las líneas en negrita deben ser modificadas para el funcionamiento del sitio.
    * Las líneas sin formatación no deben ser cambiadas.


Contenido del archivo: [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/htdocs/scielo.def.php.template scielo.def.php][[BR]]

[SITE_INFO][[BR]]
''SITE_NAME=SciELO - Scientific Electronic Library Online''[[BR]]
''SHORT_NAME=Scielo Brazil''[[BR]]
''SITE_AUTHOR=FAPESP – BIREME''[[BR]]
''ADDRESS_1=Rua Botucatu, 862 - Vila Clementino''[[BR]]
''ADDRESS_2=04023-901 São Paulo SP''[[BR]]
''COUNTRY=Brasil''[[BR]]
''PHONE_NUMBER="+55 11 5576-9863 begin_of_the_skype_highlighting              +55 11 5576-9863      end_of_the_skype_highlighting begin_of_the_skype_highlighting              +55 11 5576-9863      end_of_the_skype_highlighting"''[[BR]]
''FAX_NUMBER="+55 11 5575-8868"''[[BR]]
''E_MAIL=!scielo@bireme.br''[[BR]]
''STANDARD_LANG=en''[[BR]][[BR]]
'''APP_NAME=scielo'''
{{{
El contenido de APP_NAME debrá ser consultado con el equipo de Bireme.
}}}
[LILACS][[BR]]
SERVER_LILACS=www.bireme.br[[BR]]
PATH_WXIS_LILACS=/cgi-bin/wxislind.exe[[BR]]
PATH_CGI_BIN_IAH_LILACS=iah/[[BR]]
PATH_DATA_IAH_LILACS=/iah/online/[[BR]]

[MEDLINE][[BR]]
SERVER_MEDLINE=www.bireme.br[[BR]]
PATH_WXIS_MEDLINE=/cgi-bin/wxislind.exe[[BR]]
PATH_CGI_BIN_IAH_MEDLINE=iah/[[BR]]
PATH_DATA_IAH_MEDLINE=/iah/online/[[BR]]

[SCIELO][[BR]]
'''SERVER_SCIELO=vm.scielo.br'''[[BR]]
PATH_WXIS_SCIELO=/cgi-bin/wxis.exe[[BR]]
PATH_CGI_BIN_IAH_SCIELO=iah/[[BR]]
PATH_DATA_IAH_SCIELO=/iah/
{{{
El contenido de SERVER_SCIELO deberá ser cambiado por el dominio del sitio SciELO configurado en el APACHE.
}}}

[ADOLEC][[BR]]
SERVER_ADOLEC=www.bireme.br[[BR]]
PATH_WXIS_ADOLEC=/cgi-bin/wxislind.exe[[BR]]
PATH_CGI_BIN_IAH_ADOLEC=iah/[[BR]]
PATH_DATA_IAH_ADOLEC=/iah/online/[[BR]]

[PATH][[BR]]
PATH_DATA=/[[BR]]
PATH_CGI-BIN=/cgi-bin/[[BR]]
PATH_SCRIPTS=ScieloXML/[[BR]]
PATH_GENIMG=/img/[[BR]]
PATH_SERIMG=/img/revistas/[[BR]]
PATH_SERIAL_HTML=/revistas/[[BR]]
'''PATH_XSL=/home/scielo/www/htdocs/xsl/[[BR]]
PATH_DATABASE=/home/scielo/www/bases/'''[[BR]]
PATH_SETTINGS=[[BR]]
'''PATH_PDF=/home/scielo/www/bases/pdf[[BR]]
PATH_TRANSLATION=/home/scielo/www/bases/translation/[[BR]]
PATH_HTDOCS=/home/scielo/www/htdocs/[[BR]]
PATH_OAI=/home/scielo/www/htdocs/oai/[[BR]]
PATH_PROC=/home/scielo/www/proc/'''[[BR]]
{{{
Los parámetros en negrita deberán ser cambiados solamente si el path de instalación del sitio SciELO
es diferente del path que esta configurado por default.
}}}

[LOG][[BR]]
ACTIVATE_LOG=0[[BR]]
ENABLE_STATISTICS_LINK=0[[BR]]
ENABLE_CITATION_REPORTS_LINK=0[[BR]]
ENABLE_SERVICES_LOG=0[[BR]]
ENABLE_AUTH_USERS_LOG=0[[BR]]
AUTH_USERS_LOG_FILENAME=auth_users_log[[BR]][[BR]]
''SERVICES_LOG_DIRECTORY=/home/scielo/www/logs/services''[[BR]][[BR]]
SERVICES_LOG_ERROR_MAIL_ALERT=0[[BR]]
#SERVICES_LOG_ERROR_MAIL_ALERT=!scielo@bireme.br[[BR]]
SERVER_LOG=localhost[[BR]]
SCRIPT_LOG_NAME=scielolog/updateLog02.php[[BR]]
SCRIPT_LOG_RUN=scielolog/scielolog03B2.php[[BR]]
ACTIVATE_GOOGLE=0[[BR]]
GOOGLE_CODE=UA-604844-1[[BR]][[BR]]
''PATH_LOG_CACHE=/home/scielo/www/bases/pages/sci_stat/''[[BR]][[BR]]
'''SCRIPT_TOP_TEN="!http://scielo-log.bireme.br/scielolog/ofigraph20.php?app=scielo" [[BR]]
SCRIPT_ARTICLES_PER_MONTH="!http://scielo-log.bireme.br/scielolog/ofigraph21.php?app=scielo"'''

{{{
El contenido de SCRIPT_TOP_TEN, SCRIPT_ARTICLES_PER_MONTH deberá ser consultado con el equipo de Bireme.
El contenido de SERVICES_LOG_DIRECTORY, PATH_LOG_CACHE podrá ser configurado por el técnico responsable del 
antenimiento de los servidores, los path de esos dos parámetros deberán permitir la grabación de contenido 
por el usuario nobody o Apache.
}}}

[CACHE][[BR]]
ENABLED_CACHE=0[[BR]]
SERVER_CACHE=localhost[[BR]]
SERVER_PORT_CACHE=11211[[BR]]
MAX_DAYS = 1[[BR]]
MAX_SIZE = 9368709120[[BR]][[BR]]
''PATH_CACHE=/home/scielo/www/bases/pages/''[[BR]][[BR]]
CACHE_STATUS = off[[BR]]

{{{
El contenido de esta sección deberá ser cambiado si existe el interés de hacer el cache de contenido de 
las páginas de artículos de SciELO, para eso será necesario hacer la compilación del PHP con el paquete 
memcache.
}}}

[SOCKET][[BR]]
''SOCK_PORT=8899''[[BR]]
''ACCESS_LOG_FILE=/home/scielo/www/bases/logs/socket_access_log.log''[[BR]]
ENABLE_ACCESS_LOG=0[[BR]]
{{{
El contenido de SOCK_PORT deberá ser configurado con el mismo número de puerto configurado en el Socket de 
transformación de XML/XSL.
No se recomienda hacer la activación del log de SOCKET, puesto que el mismo podrá generar archivos de log muy 
extensos pudiendo comprometer el servidor. Se aconseja utilizar el log solamente para ayudar en la identificación 
de problemas en el sitio SciELO. 
}}}

[SCIELO_REGIONAL][[BR]]
SCIELO_REGIONAL_DOMAIN=www.scielo.org[[BR]]
login_url=/applications/scielo-org/sso/loginScielo.php[[BR]]
logout_url=/applications/scielo-org/sso/logoutScielo.php[[BR]]
check_login_url=/applications/scielo-org/sso/checkLogin.php[[BR]]

[LINKS][[BR]]
''show_home_scieloorg=1[[BR]]
show_home_journal_evaluation=1[[BR]]
show_home_help=1[[BR]]
show_home_about=1[[BR]]
show_home_scielo_news=1[[BR]]
show_home_scielo_team=1[[BR]]
show_home_scielo_signature=1''[[BR]]
[[BR]]
[services][[BR]]
''show_toolbox=1'' [[BR]]
show_requests=0[[BR]]
''show_login=1'' [[BR]]
show_datasus=0[[BR]]
''show_scimago=1[[BR]]
show_comments=0[[BR]]
show_send_by_email=1[[BR]]
show_cited_scielo=1[[BR]]
show_cited_google=1[[BR]]
show_similar_in_scielo=1[[BR]]
show_similar_in_google=1[[BR]]
google_last_process=20060901[[BR]]
show_article_references=1[[BR]]
show_press_releases=1'' [[BR]]
[[BR]]

[FULLTEXT_SERVICES][[BR]]
'''access="!http://vm.scielo.br/applications/scielo-org/pages/services/articleRequestGraphicPage.php?pid=PARAM_PID&caller=PARAM_SERVER"'''
'''cited_SciELO="!http://vm.scielo.br/scieloOrg/php/citedScielo.php?pid=PARAM_PID"''' [[BR]]
cited_SciELO_service="!http://trigramas.bireme.br/cgi-bin/mxlind/cgi=@cited?pid=PARAM_PID" [[BR]]
similar_SciELO_service="!http://trigramas.bireme.br/cgi-bin/mx/cgi=@1?xml&collection=SciELO.org.TiKwAb&minsim=0.30&maxrel=30&show=scielo1&text=PARAM_TEXT" [[BR]]
cited_Google="!http://scholar.google.com/scholar?q=link:CURRENT_URL" [[BR]]
related_Google="!http://scholar.google.com/scholar?q=related:CURRENT_URL" [[BR]]
'''related="!http://vm.scielo.br/scieloOrg/php/related.php?pid=PARAM_PID" [[BR]]
related_service="!http://trigramas.bireme.br/cgi-bin/mxlind/cgi=@related?pid=PARAM_PID" [[BR]]
send_mail="!http://vm.scielo.br/applications/scielo-org/pages/services/sendMail.php?pid=PARAM_PID&caller=PARAM_SERVER"'''

{{{
El contenido de los parámetros access, cited_SciELO, related, send_mail, deberá ser corregido, cambiando el 
dominio que aparece por el dominio de la nueva instalación SciELO.
}}}

[mimetex][[BR]]
mimetex=/cgi-bin/mimetex.exe[[BR]]


[XML_ERROR][[BR]]
ENABLED_XML_ERROR=0[[BR]]
ENABLED_MAIL_ALERT=0[[BR]]
ENABLED_LOG_XML_ERROR=1[[BR]]
MAILTO_XML_ERROR=!xxx@xxx.xxx[[BR]]
NAMETO_XML_ERROR=SciELO[[BR]]
''LOG_XML_ERROR_FILENAME=/home/scielo/www/bases/logs/xml_error_log.txt''[[BR]]


[DIVULGACAO][[BR]]
ENABLE_DIVULGACAO=0[[BR]]

[PRESENTATION][[BR]]
BEFOREPRINT_ISSUES=splited[[BR]]
BEFOREPRINT_ISSUETOC=splited[[BR]]
xBEFOREPRINT_ISSUES=together[[BR]]
xBEFOREPRINT_ISSUETOC=together[[BR]]

[DATABASES][[BR]]
''DB_SCIELO=scieloorgusers[[BR]]
DB_BLOG=blog[[BR]]
DB_USER_SCIELO=fabio[[BR]]
DB_USER_BLOG=fabio[[BR]]
DB_USER_SCIELO_PASSWORD=batalha[[BR]]
DB_USER_BLOG_PASSWORD=batalha[[BR]]
DB_HOST_BLOG = 172.27.0.155[[BR]]
DB_HOST_SCIELO = 172.27.0.155''[[BR]]

{{{
El contenido de eses parámetros deberán ser consultados con el equipo SciELO en Bireme, y van a 
ser utilizados solamente si en la sección [services] el parámetro show_comments está configurado 
con el valor 0.
}}}

[[BR]]
== 2.6 - Configurar el archivo /home/scielo/www/htdocs/applications/scielo-org/scielo.def.php para integración con portal SciELO Regional “!http://www.scielo.org” ==

Este es un tema que requiere mayor atención, puesto que hay que configurar varios parámetros.[[BR]]
Renombrar el archivo scielo.def.php.template para scielo.def.php [[BR]]

{{{
#>cp htdocs/applications/scielo-org/scielo.def.php.template htdocs/applications/scielo-org/scielo.def.php
#>vi htdocs/applications/scielo-org/scielo.def.php
}}}

El archivo esta organizado en secciones identificadas por '''[ ]''', donde cada sección tiene un grupo de variables.[[BR]]
Hay que seguir las siguientes indicaciones:[[BR]]
    * Las líneas en cursiva pueden ser modificadas para personalizar el sitio.
    * Las líneas en negrita deben ser modificadas para el funcionamiento del sitio.
    * Las líneas sin formatación no deben ser cambiadas.


Contenido del archivo: [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/htdocs/applications/scielo-org/scielo.def.php.template scielo.def.php][[BR]]


[collections][[BR]]
SciELO.br=SciELO.scl.!TiKwAb[[BR]]


[article_metadata_server][[BR]]
'''SciELO.br="!http://vm.scielo.br"'''

{{{
El contenido de SciELO.br deberá ser cambiado para el dominio del sitio SciELO configurado en el Apache.
}}}

[article_server][[BR]]
'''SciELO.br="!http://vm.scielo.br"'''

{{{
El contenido de SciELO.br deberá ser cambiado para el dominio del sitio SciELO configurado en el APACHE.
}}}

[trigrama_server]
[[BR]]
server="!http://trigramas.bireme.br"
[[BR]]

[trigrama_parameter]
[[BR]]
SciELO.br=!SciELO.scl.!TiKwAb[[BR]]

[requests_server]
[[BR]]
SciELO.br="!http://scielo-log.bireme.br"
[[BR]]

[logout_urls]
[[BR]]
SciELO.org="!http://www.scielo.org/applications/scielo-org/sso/logout.php"
[[BR]]
'''SciELO.br=!http://vm.scielo.br/sso/logout.php'''

{{{
El contenido de SciELO.br deberá ser cambiado para el dominio del sitio SciELO configurado en el APACHE.
}}}

[scielo_org_urls]
[[BR]]
logout="!http://www.scielo.org/applications/scielo-org/sso/logoutScielo.php"
[[BR]]
login="!http://www.scielo.org/applications/scielo-org/sso/loginScielo.php"
[[BR]]
home="!http://www.scielo.org"
[[BR]]

[this][[BR]]
'''url="!http://vm.scielo.br"''' [[BR]]
'''path="/home/scielo/www/htdocs/applications/scielo-org"''' [[BR]]
relpath="/applications/scielo-org" [[BR]]
'''name=Brasil'''

{{{
El contenido de "url" deberá ser cambiado para el dominio del sitio SciELO configurado en el APACHE.
El contenido de "path" deberá ser cambiado para el path de la aplicación SciELO configurado en el APACHE.
El contenido de "name" deberá ser cambiado por el nombre de la instancia SciELO instalada.
}}}

[controler][[BR]]
url="!http://www.scielo.org"

[sgu][[BR]]
enabled=on[[BR]]
data_group_id=10000[[BR]]
app_user=scielo_app[[BR]]
app_pass=12345[[BR]]

[services][[BR]]
IAH = 1[[BR]]
IAHPATH = applications/scielo-org/iah[[BR]]
METAIAHPATH = metaiah[[BR]]

[LOGS][[BR]]
''SERVICESLOGPATH=/home/scielo/www/bases/logs/''[[BR]]

[[BR]]
== 2.7 - Configurar el archivo /home/scielo/www/htdocs/iah/iah.def ==

Este es un tema que requiere mayor atención, puesto que hay que configurar varios parámetros.[[BR]]
Renombrar el archivo iah.def.template para iah.def.php

{{{
#>cp htdocs/iah/iah.def.template htdocs/iah/iah.def
#>vi htdocs/iah/iah.def
}}}

El archivo esta organizado en secciones identificadas por '''[ ]''', donde cada sección tiene un grupo de variables.[[BR]]
Hay que seguir las siguientes indicaciones:
    * Las líneas en cursiva pueden ser modificadas para personalizar el sitio.
    * Las líneas en negrita deben ser modificadas para el funcionamiento del sitio.
    * Las líneas sin formatación no deben ser cambiadas.


Contenido del archivo: [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/htdocs/iah/iah.def.template iah.def.php][[BR]]

[PATH][[BR]]
PATH_DATA=/iah/[[BR]]
'''PATH_CGI-BIN=/home/scielo/www/cgi-bin/iah/'''[[BR]]
'''PATH_DATABASE=/home/scielo/www/bases/'''[[BR]]

{{{
El contenido de “PATH_CGI-BIN” deberá ser cambiado para el path de la aplicación SciELO configurado en el APACHE.
El contenido de “PATH_DATABASE” deberá ser cambiado para el path de la aplicación SciELO configurado en el APACHE.
}}}


[APPEARANCE][[BR]]
BODY BACKGROUND COLOR=white[[BR]]
BODY BACKGROUND IMAGE=[[BR]]
BODY TEXT COLOR=black[[BR]]
BODY LINK COLOR=blue[[BR]]
BODY VLINK COLOR=blue[[BR]]
BAR BACKGROUND COLOR=#B0C2D5[[BR]]
BAR TEXT COLOR=black[[BR]]
ERROR TEXT COLOR=[[BR]]
WARNING TEXT COLOR=[[BR]]

[HEADER][[BR]]
LOGO IMAGE=scielog.gif[[BR]]
LOGO TEXT COLOR=[[BR]]
LOGO BACKGROUND COLOR=[[BR]]
'''LOGO URL=www.scielo.br'''[[BR]]
HEADER IMAGE=!^ponlinep.gif!^eonlinee.gif!^ionlinei.gif[[BR]]
HEADER TEXT COLOR=[[BR]]
HEADER BACKGROUND COLOR=[[BR]]
'''HEADER URL=www.scielo.br'''[[BR]]

{{{
El contenido de “LOGO URL” deberá ser cambiado para el dominio de la aplicación SciELO configurado en el APACHE.
El contenido de “HEADER URL” deberá ser cambiado para el dominio de la aplicación SciELO configurado en el APACHE.
}}}

[IAH][[BR]]
MANAGER E-MAIL=!scielo@bireme.br[[BR]]
MAINTENANCE=OFF[[BR]]
REVERSE MODE=ON[[BR]]
MULTI-LANGUAGE=ON[[BR]][[BR]]
''LOG_DATABASE=/home/scielo/www/bases/logdia/iahlog''[[BR]][[BR]]

{{{
El contenido de “MANAGER E-MAIL” deberá ser cambiado por el email del administrador del nuevo sitio SciELO.
La carpeta configurada en el parámetro LOG_DATABASE deberá tener permisos de escrita para el usuario apache 
o nobody.
}}}

[[BR]]
== 2.8 - Configurar el archivo /home/scielo/www/htdocs/iah/article.def ==

Este es un tema que requiere mayor atención, puesto que hay que configurar varios parámetros.[[BR]]
Renombrar el archivo article.def.template para article.def.php

{{{
#>mv htdocs/iah/article.def.template htdocs/iah/article.def
#>vi htdocs/iah/article.def
}}}

El archivo esta organizado en secciones identificadas por [ ], donde cada sección tiene un grupo de variables.[[BR]]
Hay que seguir las siguientes indicaciones:

    * Las líneas en cursiva pueden ser modificadas para personalizar el sitio.
    * Las líneas en negrita deben ser modificadas para el funcionamiento del sitio.
    * Las líneas sin formatación no deben ser cambiadas.


Contenido del archivo: [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/htdocs/iah/article.def.template article.def][[BR]]


[FILE_LOCATION][[BR]]
FILE DATABASE.*=%path_database%artigo/artigo.*[[BR]]
FILE FULINV.*=%path_database%iah/library/search.*[[BR]]
FILE PREINV.*=%path_database%iah/library/searchp.*[[BR]]
FILE artigo_a.*=%path_database%artigo/artigo_a.*[[BR]]
FILE artigo_b.*=%path_database%artigo/artigo_b.*[[BR]]
FILE artigo_c.*=%path_database%artigo/artigo_c.*[[BR]]
FILE artigo_d.*=%path_database%artigo/artigo_d.*[[BR]]
FILE artigo_e.*=%path_database%artigo/artigo_e.*[[BR]]
FILE artigo_f.*=%path_database%artigo/artigo_f.*[[BR]]
FILE artigo_g.*=%path_database%artigo/artigo_g.*[[BR]]
FILE artigo_h.*=%path_database%artigo/artigo_h.*[[BR]]
FILE artigo_i.*=%path_database%artigo/artigo_i.*[[BR]]
FILE artigo_j.*=%path_database%artigo/artigo_j.*[[BR]]
FILE artigo_k.*=%path_database%artigo/artigo_k.*[[BR]]
FILE artigo_l.*=%path_database%artigo/artigo_l.*[[BR]]
FILE artigo_m.*=%path_database%artigo/artigo_m.*[[BR]]
FILE artigo_n.*=%path_database%artigo/artigo_n.*[[BR]]
FILE artigo_o.*=%path_database%artigo/artigo_o.*[[BR]]
FILE artigo_p.*=%path_database%artigo/artigo_p.*[[BR]]
FILE artigo_q.*=%path_database%artigo/artigo_q.*[[BR]]
FILE artigo_r.*=%path_database%artigo/artigo_r.*[[BR]]
FILE artigo_s.*=%path_database%artigo/artigo_s.*[[BR]]
FILE artigo_t.*=%path_database%artigo/artigo_t.*[[BR]]
FILE artigo_u.*=%path_database%artigo/artigo_u.*[[BR]]
FILE artigo_v.*=%path_database%artigo/artigo_v.*[[BR]]
FILE artigo_w.*=%path_database%artigo/artigo_w.*[[BR]]
FILE artigo_x.*=%path_database%artigo/artigo_x.*[[BR]]
FILE artigo_y.*=%path_database%artigo/artigo_y.*[[BR]]
FILE artigo_z.*=%path_database%artigo/artigo_z.*[[BR]]
FILE artigo_1.*=%path_database%artigo/artigo_1.*[[BR]]
KEYRANGE SUFFIX=_KEY[[BR]]
FILE FULINV_KEY.*=%path_database%iah/#/search.*[[BR]]
FILE PREINV_KEY.*=%path_database%iah/#/searchp.*[[BR]]
[[BR]]
[AOT][[BR]]
FILE AFPAIS.*=%path_database%iah/library/AfPais.*[[BR]]
FILE AFUFBR.*=%path_database%iah/library/AfUfBr.*[[BR]]
FILE TIPART.*=%path_database%iah/library/TipArt.*[[BR]]
FILE AFPAIS_KEY.*=%path_database%iah/library/AfPais.*[[BR]]
FILE AFUFBR_KEY.*=%path_database%iah/library/AfUfBr.*[[BR]]
FILE TIPART_KEY.*=%path_database%iah/library/TipArt.*[[BR]]
FILE AFORG.*=%path_database%iah/library/AfOrg.*[[BR]]
FILE AFORG_KEY.*=%path_database%iah/library/AfOrg.*[[BR]]
FILE AFCID.*=%path_database%iah/library/AfCid.*[[BR]]
FILE AFCID_KEY.*=%path_database%iah/library/AfCid.*[[BR]]
FI_LE AFPAISPAIS.*=%path_database%iah/library/AfPaisPais.*[[BR]]
FI_LE AFPAISPAIS_KEY.*=%path_database%iah/library/AfPaisPais.*[[BR]]
FILE AFPAISPAIS.*=%path_database%iah/library/v677iah%lang%.*[[BR]]
FILE AFPAISPAIS_KEY.*=%path_database%iah/library/v677iah%lang%.*[[BR]]
![/AOT][[BR]]
[[BR]]
'''FILE HEADER.IAH=/home/scielo/www/cgi-bin/iah-styles/header.pft[[BR]]
FILE QUERY.IAH=/home/scielo/www/cgi-bin/iah-styles/query.pft[[BR]]
FILE LIST6003.PFT=/home/scielo/www/cgi-bin/iah-styles/list6003.pft[[BR]]
FILE PROC.PFT=/home/scielo/www/htdocs/pfts/proc_split_mst.pft[[BR]]
FILE iso.pft=/home/scielo/www/cgi-bin/iah-styles/fbiso.pft[[BR]]
FILE abn.pft=/home/scielo/www/cgi-bin/iah-styles/fbabn.pft[[BR]]
FILE van.pft=/home/scielo/www/cgi-bin/iah-styles/fbvan.pft[[BR]]
FILE places.pft=/home/scielo/www/cgi-bin/iah-styles/place-generico.pft[[BR]]
FILE month1.pft=/home/scielo/www/cgi-bin/iah-styles/month1.pft[[BR]]
FILE month2.pft=/home/scielo/www/cgi-bin/iah-styles/month2.pft[[BR]]
FILE scistyle.pft=/home/scielo/www/cgi-bin/iah-styles/scistyle.pft[[BR]]
FILE AHBTOP.HTM=/home/scielo/www/cgi-bin/iah-styles/%lang%/ahbtop.htm[[BR]]
FILE AHLIST.PFT=/home/scielo/www/cgi-bin/iah-styles/%lang%/ahlist.pft[[BR]]
FILE ahlist.pft=/home/scielo/www/cgi-bin/iah-styles/%lang%/ahlist.pft'''[[BR]]
FILE LATTES.*=%path_database%lattes/lattes.*[[BR]]
'''FILE citation.xml=/home/scielo/www/cgi-bin/iah-styles/fbisoXML.pft'''[[BR]]
FILE issue.*=%path_database%issue/issue.*[[BR]]
FILE facic.*=%path_database%issue/facic.*[[BR]]
FILE artigo.*=%path_database%artigo/artigo.*[[BR]]
FILE author.*=%path_database%artigo/author.*[[BR]]
FILE title.*=%path_database%title/title.*[[BR]]
FILE logo.*=%path_database%title/logo.*[[BR]]
FILE ftp.*=%path_database%ftp/ftp.*[[BR]]
FILE user.*=%path_database%user/user.*[[BR]]
FILE newissue.*=%path_database%newissue/newissue.*[[BR]]
[[BR]]

[INDEX_DEFINITION][[BR]]
INDEX To=!^pTodos os índices!^eTodos los indices!^iAll indexes!^d*!^xTO !^yFULINV[[BR]]
INDEX Ti=!^pPalavras do título!^ePalabras del título!^iTitle words!^xTI !^yPREINV!^uTI_!^mTI_[[BR]]
INDEX Au=!^pAutor!^eAutor!^iAuthor!^xAU !^yPREINV!^uAU_!^mAU_[[BR]]
INDEX Kw=!^pAssunto!^eMateria!^iSubject!^xKW !^yPREINV!^uKW_!^mKW_[[BR]]
INDEX Ab=!^pResumo!^eResumen!^iAbstract!^xAB !^yPREINV!^uAB_!^mAB_[[BR]]
INDEX Yr=!^pAno de publicação!^eAño de publicación!^iPublication year!^xYR !^yPREINV!^uYR_!^mYR_!^tshort[[BR]][[BR]]
[AOT][[BR]]
INDEX Ta=!^pTipo de artigo!^eTipo de artículo!^iArticle type!^xTA !^yTIPART!^mTA_!^tshort!^rCollection[[BR]]
INDEX Or=!^pAfiliação - Organização!^eAfiliación - Organización!^iAffiliation - Organization!^xOR !^yAFORG!^mOR_!^rCollection[[BR]]
INDEX Pp=!^pAfiliação - País, País!^eAfiliación - Pais, Pais!^iAffiliation - Country, Country!^xPP !^yAFPAISPAIS!^mPP_!^rCollection[[BR]]
IN_DEX Ci=!^pAfiliação - Cidade!^eAfiliación - Ciudad!^iAffiliation - City!^xCI !^yAFCID!^mCI_!^rCollection[[BR]]
IN_DEX Ax=!^pAfiliação - País, País!^eAfiliación - Pais, Pais!^iAffiliation - Country, Country!^xAX !^yAFPAISPAIS!^mAX_!^rCollection[[BR]]
![/AOT]

[APPLY_GIZMO][[BR]]
FPAISPAIS_KEY.*=%path_database%iah/#/AfPaisPais.*[[BR]]

[FORMAT_NAME][[BR]]
FORMAT iso.pft=!^pISO 690!^eISO 690!^iISO 690[[BR]]
FORMAT abn.pft=!^pABNT NBR 6023/89!^eABNT NBR 6023/89!^iABNT NBR 6023/89[[BR]]
FORMAT van.pft=!^pVancouver!^eVancouver!^iVancouver[[BR]]
FORMAT DEFAULT=iso.pft[[BR]]

[HELP_FORM][[BR]]
NOTE FORM F=nota_form1_scielo.htm[[BR]]

[DISPLAY_FORM][[BR]]
AVAILABLE FORMS=B,F[[BR]]
NAVIGATION BAR=OFF[[BR]]
SEND RESULT BY EMAIL=ON[[BR]]

[VARIABLES][[BR]]
'''VARIABLE APP_PATH=/home/scielo/www[[BR]]
VARIABLE APP_REVISTAS_PATH=/home/scielo/www/htdocs/revistas/'''[[BR]]
VARIABLE APP_REVISTAS_RELPATH=/revistas/[[BR]]
VARIABLE APP_IMG_REVISTAS_RELPATH=/img/revistas/[[BR]]
VARIABLE APP_IMG_RELPATH=/img/[[BR]]

{{{
Eses parámetros configuran el archivo cgi-bin/iah-styles/place-generico.pft
}}}

[[BR]]

== 2.9 - Configurar el archivo /home/scielo/www/htdocs/iah/title.def ==

Este es un tema que requiere mayor atención, puesto que hay que configurar varios parámetros.[[BR]]
Renombrar el archivo article.def.template para article.def.php

{{{
#>cp htdocs/iah/title.def.template htdocs/iah/title.def
#>vi htdocs/iah/title.def
}}}

El archivo esta organizado en secciones identificadas por '''[ ]''', donde cada sección tiene un grupo de variables.
Hay que seguir las siguientes indicaciones:
    * Las líneas en cursiva pueden ser modificadas para personalizar el sitio.
    * Las líneas en negrita deben ser modificadas para el funcionamiento del sitio.
    * Las líneas sin formatación no deben ser cambiadas.

Contenido del archivo: [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/htdocs/iah/title.def.template title.def][[BR]]

[FILE_LOCATION][[BR]]
...[[BR]]
'''FILE HEADER.IAH=/home/scielo/www/cgi-bin/iah-styles/header.pft[[BR]]
FILE scistyle.pft=/home/scielo/www/cgi-bin/iah-styles/scistyle.pft[[BR]]
FILE places.pft=/home/scielo/www/cgi-bin/iah-styles/place-generico.pft[[BR]]
FILE iso.pft=/home/scielo/www/cgi-bin/iah-styles/fbsrc1.pft[[BR]]
FILE van.pft=/home/scielo/www/cgi-bin/iah-styles/fbsrc1.pft[[BR]]
FILE abn.pft=/home/scielo/www/cgi-bin/iah-styles/fbsrc1.pft'''[[BR]]
...[[BR]]

[VARIABLES][[BR]]
'''VARIABLE APP_PATH=/home/scielo/www[[BR]]
VARIABLE APP_REVISTAS_PATH=/home/scielo/www/htdocs/revistas/[[BR]]
VARIABLE APP_REVISTAS_RELPATH=/revistas/[[BR]]
VARIABLE APP_IMG_REVISTAS_RELPATH=/img/revistas/[[BR]]
VARIABLE APP_IMG_RELPATH=/img/'''[[BR]]
...[[BR]]

{{{
Eses parámetros configuran el archivo cgi-bin/iah-styles/place-generico.pft
}}}

[[BR]]
== 2.10 - Configurar el Socket de transformación JAVA  '''(APENAS PARA VERSIONES V4.X DEL SITIO SCIELO)''' ==
{{{
#>cp proc/transform/chama.sh.template proc/transform/chama.sh
#>vi proc/transform/chama.sh
}}}


'''java1_5_0/jre1.5.0_06/bin/java''' -server -Xincgc -ea -[[BR]]
Djava.util.logging.config.file=transfLog.properties -[[BR]]
Djavax.xml.transform.!TransformerFactory=net.sf.saxon.!TransformerFactoryImpl [[BR]] 
-cp .:XSLTransformer.jar:saxon8.jar XSLTransformer.XSLTServer '''8899''' xslts.ini 10

El contenido en negrita debe ser el mismo valor configurado en el archivo htdocs/scielo.def.php en el parámetro “SOCK_PORT” que por default es 8899. La configuración del archivo htdocs/scielo.def.php esta aclarada en el punto 4.1.6 de este documento.

{{{
#>cp proc/transform/xslts.ini.template proc/transform/xslts.ini
#>vi proc/transform/xslts.ini
}}}

Contenido del archivo: [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/proc/transform/xslts.ini.template xslts.ini][[BR]]

'''SCI_SERIAL /home/scielo/www/htdocs/xsl/sci_serial.xsl[[BR]]
SCI_ALPHABETIC /home/scielo/www/htdocs/xsl/sci_alphabetic.xsl[[BR]]
SCI_ABSTRACT_HTML /home/scielo/www/htdocs/xsl/sci_abstract_html.xsl[[BR]]
SCI_ABSTRACT_MATHML /home/scielo/www/htdocs/xsl/sci_abstract_mathml.xsl[[BR]]
SCI_ARTTEXT_HTML /home/scielo/www/htdocs/xsl/sci_arttext_html.xsl[[BR]]
SCI_ARTTEXT_MATHML /home/scielo/www/htdocs/xsl/sci_arttext_mathml.xsl[[BR]]
SCI_COMMON /home/scielo/www/htdocs/xsl/sci_common.xsl[[BR]]
SCI_ERROR /home/scielo/www/htdocs/xsl/sci_error.xsl[[BR]]
SCI_HOME /home/scielo/www/htdocs/xsl/sci_home.xsl[[BR]]
SCI_ISOREF /home/scielo/www/htdocs/xsl/sci_isoref.xsl[[BR]]
SCI_ISSUES /home/scielo/www/htdocs/xsl/sci_issues.xsl[[BR]]
SCI_ISSUETOC /home/scielo/www/htdocs/xsl/sci_issuetoc.xsl[[BR]]
SCI_JOURNALSTAT /home/scielo/www/htdocs/xsl/sci_journalstat.xsl[[BR]]
SCI_JSTAT /home/scielo/www/htdocs/xsl/sci_jstat.xsl[[BR]]
SCI_MYSQLERROR /home/scielo/www/htdocs/xsl/sci_mysqlerror.xsl[[BR]]
SCI_NAVEGATION /home/scielo/www/htdocs/xsl/sci_navegation.xsl[[BR]]
SCI_PDF /home/scielo/www/htdocs/xsl/sci_pdf.xsl[[BR]]
SCI_STAT /home/scielo/www/htdocs/xsl/sci_stat.xsl[[BR]]
SCI_STATART /home/scielo/www/htdocs/xsl/sci_statart.xsl[[BR]]
SCI_SUBJECT /home/scielo/www/htdocs/xsl/sci_subject.xsl[[BR]]
SCI_STATISS /home/scielo/www/htdocs/xsl/sci_statiss.xsl[[BR]]
CREATEBIBTEXTREFERENCE /home/scielo/www/htdocs/xsl/createBibTexReference.xsl[[BR]]
CREATEENDNOTEREFERENCE /home/scielo/www/htdocs/xsl/createEndNoteReference.xsl[[BR]]
CREATEPROCCITEREFERENCE /home/scielo/www/htdocs/xsl/createProCiteReference.xsl[[BR]]
CREATEREFMANREFERENCE /home/scielo/www/htdocs/xsl/createRefManReference.xsl[[BR]]
CREATEREFWORKSREFERENCE /home/scielo/www/htdocs/xsl/createRefWorksReference.xsl[[BR]]
CREATERSS /home/scielo/www/htdocs/xsl/createRSS.xsl[[BR]]
CREATEXMLREFERENCE /home/scielo/www/htdocs/xsl/createXMLReference.xsl[[BR]]
CITED /home/scielo/www/htdocs/xsl/cited.xsl[[BR]]
RELATED /home/scielo/www/htdocs/xsl/related.xsl[[BR]]
SIMILAR /home/scielo/www/htdocs/xsl/similar.xsl[[BR]]
SCI_REFLINKS /home/scielo/www/htdocs/xsl/sci_reflinks.xsl[[BR]]
GETREFERENCEBYID /home/scielo/www/htdocs/xsl/getReferencebyId.xsl[[BR]]
REFERENCE /home/scielo/www/htdocs/xsl/reference.xsl[[BR]]
DATASUS /home/scielo/www/htdocs/xsl/datasus.xsl[[BR]]
REPORT /home/scielo/www/htdocs/crossref/report.xsl[[BR]]
IDENTIFY /home/scielo/www/htdocs/oai/Identify.xsl[[BR]]
GETRECORD /home/scielo/www/htdocs/oai/GetRecord.xsl[[BR]]
LISTIDENTIFIERS /home/scielo/www/htdocs/oai/ListIdentifiers.xsl[[BR]]
LISTMETADATAFORMATS /home/scielo/www/htdocs/oai/ListMetadataFormats.xsl[[BR]]
LISTRECORDS /home/scielo/www/htdocs/oai/ListRecords.xsl[[BR]]
LISTSETS /home/scielo/www/htdocs/oai/ListSets.xsl[[BR]]
OAI_COMMON /home/scielo/www/htdocs/oai/oai_common.xsl[[BR]]
COMMENTS /home/scielo/www/htdocs/xsl/comments.xsl[[BR]]
OAI_AGRIS_COMMON /home/scielo/www/htdocs/oai/oai_agris_common.xsl[[BR]]
LISTRECORDS_AGRIS /home/scielo/www/htdocs/oai/ListRecords_agris.xsl[[BR]]
GETRECORD_AGRIS /home/scielo/www/htdocs/oai/GetRecord_agris.xsl[[BR]]
SCI_ARTMONTHYEARSTAT /home/scielo/www/htdocs/xsl/sci_artmonthyearstat.xsl[[BR]]
SCIOFI_ARTMONTHYEARSTAT /home/scielo/www/htdocs/xsl/sciofi_artmonthyearstat.xsl'''[[BR]]


En este archivo, todos los paths deberán ser cambiados por el path donde fue instalado el sitio SciELO.

{{{
#>cp proc/transform/transfLog.properties.template proc/transform/transfLog.properties
#>vi proc/transform/transfLog.properties
}}}

java.util.logging.!FileHandler.pattern = /home/scielo/www/proc/transform/logs/java%u.log[[BR]]

En este archivo el path deberá ser cambiado por el path donde fue instalado el sitio SciELO[[BR]]
Para poner en marcha el socket de transformación JAVA ejecutar el comando:
{{{
#>cd proc/transform
#>nohup ./chama.sh &
#>cd ../../
}}}
Es importante tener en cuenta que ese servicio es fundamental para el funcionamiento correcto del sitio SciELO. Por lo tanto es importante que la inicialización de el esté en el start del servidor.[[BR]]
Para comprobar si el socket de transformación JAVA esta funcionando correctamente se tiene que ver el código fuente del browser mientras accede cualquier pagina del sitio SciELO.[[BR]]
Presionar el botón derecho del ratón en la primera página del sitio SciELO y elegir “Ver Código Fuente”[[BR]]


[[Image(source:/trunk/docs/images/2_10_ver_cod_fuente_80.jpg)]]

[[BR]]
Ir al final del archivo de texto y verificar si muestra el comentario '''transformed by JAVA 10:05:15 29-05-2008'''


[[Image(source:/trunk/docs/images/2_10_cod_fuente_80.jpg)]]

[[BR]]

== 2.11 - Configurar el procesamiento de SCIMAGO ==

El procesamiento de SGIMAGO es responsable de poner en el sitio de la revista el indicador de SCIMAGO, es prerrequisito que en el servidor esté instalado la última versión del paquete “Wget”.


[[Image(source:/trunk/docs/images/2_11_scimago_80.jpg)]]

{{{
#>cp proc/scielo_sjr/shs/conf.sh.template proc/scielo_sjr/shs/conf.sh
#>vi proc/scielo_sjr/shs/conf.sh
}}}


archivo: [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/proc/scielo_sjr/shs/conf.sh.template conf.sh][[BR]]

#!/bin/bash[[BR]]
# ------------------------------------------------------------------------#[[BR]]
# variaveis com caminho para bases de dados utilizadas no processmento.[[BR]]
# ------------------------------------------------------------------------#[[BR]]
'''export scielo_dir="/home/scielo/www"[[BR]]
export scielo_proc="/home/scielo/www/proc"'''[[BR]]
export database_dir="$scielo_dir/bases"[[BR]]
export cisis_dir="$scielo_dir/proc/cisis"[[BR]]

#JAVA RUNTIME ENVIRONMENT VARS[[BR]]
'''export JAVA_HOME=/usr/local/jdk1.5.0_06'''[[BR]]
# ------------------------------------------------------------------------#[[BR]]


Cambiar el contenido de los parámetros “scielo_dir, scielo_proc” por el path donde está  instalado el sitio SciELO y del parámetro “JAVA_HOME” por el path donde está instalado el JRE del servidor.[[BR]]
Para poner en marcha el procesamiento de SCIMAGO, ejecutar el comando:[[BR]]

{{{
#>cd proc/scielo_sjr/shs
#>./sjr_run.sh
#>cd ../../
}}}

Al final del procesamiento el resultado esperado es un archivo XML con la relación de títulos que tiene indicadores registrados en el sitio de SCIMAGO, para mirar el archivo XML ejecutar:[[BR]]

{{{
#>vi bases/scimago/scimago.xml
}}}

El contenido del archivo [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/bases_modelo/scimago/scimago.xml scimago.xml] deberá ser algo como:[[BR]]

{{{
#!xml
<?xml version="1.0" encoding="utf-8"?>
<SCIMAGOLIST>
        <title ISSN="00445967" SCIMAGO_ID="18748"/>
        <title ISSN="01023306" SCIMAGO_ID="4800153106"/>
        <title ISSN="01028650" SCIMAGO_ID="146161"/>
        <title ISSN="14137852" SCIMAGO_ID="4500151524"/>
        <title ISSN="01032100" SCIMAGO_ID="5100155097"/>
        <title ISSN="03650596" SCIMAGO_ID="24247"/>
        <title ISSN="01020935" SCIMAGO_ID="17672"/>
        <title ISSN="0066782X" SCIMAGO_ID="33067"/>
<SCIMAGOLIST>
}}}

[[BR]]
Se recomienda programar el procesamiento SCIMAGO para que se ejecute con una periodicidad diaria o semanal.
Garantizar que el paramétro show_scimago en el archivo htdocs/scielo.def.php esté con el valor 1.

[[BR]]
== 2.12 - Configurar el procesamiento de creación de XML´s para indización en Google Scholar == 

El procesamiento de Google Scholar es responsable de generar XML´s en el formato de metadatos de !PubMed Central con algunos cambios especificados por Google Scholar. Esos XML´s deberán ser publicados en una dirección electrónica para que los robots de Google Scholar hagan la recolección de metadatos. La dirección electrónica deberá seguir una regla especifica: Poner la palabra “artigos” antes del dominio principal del sitio SciELO.[[BR]]

Ejemplo: [[BR]]
||Domain||Dirección para Google||
||http://www.scielo.br||http://artigos.scielo.br||
||http://www.scielo.cl || http://artigos.scielo.cl||
||http://www.scielo.org.ar||http://artigos.scielo.org.ar||

Para utilizar !GoogleSchoolar es requisito dar de alta un Virtual Hosts con el dominio “http://artigos.scielo.xx”, que tenga definido un !DocumentRoot diferente al del sitio Scielo.[[BR]]

{{{
#>cp proc/scielo_gsc/shs/googleSchoolar_config.sh.template proc/scielo_gsc/shs/googleSchoolar_config.sh
#>vi proc/scielo_gsc/shs/googleSchoolar_config.sh
}}}

Contenido del archivo: [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/proc/scielo_gsc/shs/googleSchoolar_config.sh.template googleSchoolar_config.sh][[BR]]

##################[[BR]]
# variáveis com caminho para bases de dados utilizadas no processmento.[[BR]]
##################[[BR]]
'''export database_title="/home/scielo/www/bases/title/title"[[BR]]
export database_article="/home/scielo/www/bases/artigo/artigo"[[BR]]
export database_issue="/home/scielo/www/bases/issue/issue"'''[[BR]]

Cambiar el contenido de los parámetros “database_title, database_article, database_issue” por el path donde esta instalado el sitio SciELO.

{{{
#>cp proc/scielo_gsc/formats/googleSchoolar_XMLPubMed.pft.template proc/scielo_gsc/formats/googleSchoolar_XMLPubMed.pft
#>vi proc/scielo_gsc/formats/googleSchoolar_XMLPubMed.pft
}}}

Contenido del archivo: googleSchoolar_XMLPubMed.pft[[BR]]

  ...[[BR]]
  '<self-uri xlink:href="http://localhost/scielo.php?script=sci_arttext&amp;pid=',v880,'&amp;lng=en&amp;nrm=iso&amp;tlng=en"></self-uri>'[[BR]]
  '<self-uri xlink:href="http://localhost/scielo.php?script=sci_abstract&amp;pid=',v880,'&amp;lng=en&amp;nrm=iso&amp;tlng=en"></self-uri>'[[BR]]
  '<self-uri xlink:href="http://localhost/scielo.php?script=sci_pdf&amp;pid=',v880,'&amp;lng=en&amp;nrm=iso"></self-uri>'[[BR]]
  ...[[BR]]


Cambiar el contenído de localhost por el contenído del host de su aplicación.[[BR]]

Garantizar que la versión de CISIS que está en proc/scielo_crs/cisis sea la misma que está en proc/cisis[[BR]]
{{{
#>cp proc/cisis/* proc/scielo_gsc/cisis
}}}

Garantizar permisos de ejecución para los archivos en proc/scielo_gsc/cisis[[BR]]
Para poner en marcha el procesamiento de Google Scholar, ejecutar el comando:[[BR]]
{{{
#>cd proc/scielo_gsc/shs
#>./googleSchoolar_run.sh
#>cd ../../
}}}

Al final del procesamiento el resultado esperado es la grabación/actualización de los XML en la carpeta proc/scielo_gsc/output/googleSchoolar.[[BR]] 
Se va a generar un archivo XML por cada issue del sitio SciELO y un archivo .htm. [[BR]]
Estos archivos deberán ser copiados para la carpeta configurada como !DocummentRoot en el “Virtual Host” de http://artigos.scielo.xx el proceso de copiar estos archivos deberá realizarse siempre que las bases de datos de SciELO sean actualizadas.[[BR]]


[[BR]]
== 2.13 - Configurar el procesamiento de requisición de DOI ==

El procesamiento de requisición de DOI hace el envío de metadatos de los artículos de la colección SciELO para Crossref, para eso es necesario crear una cuenta de acceso en el sitio de Crossref.[[BR]]

Hay que tener en cuenta que existen costos para cada DOI creado y ese costo deberá ser financiado por la institución propietaria del sitio SciELO. Antes de activar este procesamiento verifique los costos en el sitio http://www.crossref.org/02publishers/20pub_fees.html [[BR]]

Seguir los pasos de este punto solamente si está de acuerdo con la política del Crossef: http://www.crossref.org/02publishers/59pub_rules.html [[BR]]

Crear una cuenta de Publisher en el sitio Crossref: http://www.crossref.org/02publishers/index.html

{{{
#>cp proc/scielo_crs/shs/crossref_config.sh.template proc/scielo_crs/shs/crossref_config.sh
#>vi proc/scielo_crs/shs/crossref_config.sh
}}}

Contenido del archivo: [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/proc/scielo_crs/shs/crossref_config.sh.template crossref_config.sh] [[BR]]
# ----------------------------------------------------------------------- #[[BR]]
# variaveis com caminho para bases de dados utilizadas no processmento.[[BR]]
# ----------------------------------------------------------------------- #[[BR]]
'''export scielo_dir="/home/scielo/www"'''[[BR]]
'''export scielo_proc="/home/scielo/www/proc"'''[[BR]]
export database_dir="$scielo_dir/bases"[[BR]]
export conversor_dir="$scielo_dir/proc/scielo_crs"[[BR]]
export cisis_dir="$scielo_dir/proc/cisis" [[BR]]
[[BR]]
#JAVA RUNTIME ENVIRONMENT VARS[[BR]]
'''export JAVA_HOME=/usr/local/jdk1.5.0_06'''[[BR]]
[[BR]]
#variaveis com dados de conexao ao crossref[[BR]]
export crossrefUserName=[[BR]]
export crossrefPassword=[[BR]]
[[BR]]
#SERVERS NAME[[BR]]
#informar os nomes dos servidores de cada ambiente para que no final [[BR]]
#do processamento a base de relatório seja copiada para cada um deles[[BR]]
#é necessário ter uma chave para o usuário que roda o processamento em cada [[BR]]
#um dos servidores e o serviço de SCP deve estar instalado nos servidores.[[BR]]
'''export scieloteste=scielo3'''[[BR]]
'''export scielohomol=scielohm1'''[[BR]]
'''export scieloprodu=scieloprod'''[[BR]]
# ----------------------------------------------------------------------- #[[BR]]

Cambiar el contenido de los parámetros “scielo_dir, scielo_proc” por el path donde está instalado el sitio SciELO.[[BR]]
Cambiar el contenido de “JAVA_HOME” por el path donde está instalado el JRE o el JDK del servidor.[[BR]]
Cambiar el contenido de “crossrefUserName, crossrefPassword” por el nombre y password del usuario registrado en el sitio Crossref. [[BR]]
Configurar los otros parámetros de acuerdo con las capertas de instalación del sitio SciELO.[[BR]]

{{{
#>vi proc/scielo_crs/shs/crossref_config.sh
}}}
Para poner en marcha el procesamiento de requisición de DOI, ejecutar el comando:[[BR]]
{{{
#>cd proc/scielo_crs/shs
#>./crossref_run.sh
#>cd ../../
}}}

Al final del procesamiento el resultado esperado es la grabación/actualización de los XML en la carpeta:[[BR]]
proc/scielo_crs/output/crossref [[BR]][[BR]]

Se va a generar un archivo XML por cada artículo y cada artículo se guardará  en una carpeta seguido la siguiente estructura:[[BR]]
issn/ano/vol/num/ requestDOIXML_num.xml[[BR]][[BR]]

Acceder a dirección electrónica para consultar el reporte de requisición de DOI en  !http://siteScielo/crossref , la interfaz de consulta es auto explicativa.[[BR]]

[[BR]]
== 2.14 - Configuración del modulo de estadísticas de acceso ==

El modulo de estadísticas de acceso se compone de tres partes. [[BR]]
    1.El registro de accesos en base de datos local [[BR]]
    2.El envío de la base de datos de logs de acceso para procesamiento en Bireme [[BR]]
    3.La actualización de los datos por intermedio de una cuenta FTP [[BR]]

Abajo siguen las configuraciones para cada una de esas partes.[[BR]]

'''1.'''Configuración del registro de accesos en base de datos local.[[BR]]

Editar el archivo scielo.def.php[[BR]]

{{{
#>vi htdocs/scielo.def.php
}}}

Contenido de archivo: [http://reddes.bvsalud.org/projects/scielo-metodologia/browser/trunk/www/htdocs/scielo.def.php.template scielo.def.php]

...[[BR]]
[PATH][[BR]]
'''PATH_PROC=/home/scielo/www/proc/'''[[BR]]
...[[BR]]
[LOG][[BR]]
'''ACTIVATE_LOG=1[[BR]]
ENABLE_STATISTICS_LINK=1[[BR]]
...[[BR]]
SERVER_LOG=localhost[[BR]]'''
SCRIPT_LOG_NAME=scielolog/updateLog02.php[[BR]]
...[[BR]]
'''ACCESSSTAT_LOG_DIRECTORY=/home/scielo/www/bases/pages/sci_stat/[[BR]]'''


Para probar si la configuración fue hecha, verificar si en el final de las páginas de artículos contiene una tag HTML Del tipo “image”, ejemplo: [[BR]]

“<img src="!http://host/updateLog02.php?app=scielo&amp;page=sci_abstract&amp;pid=S0044-59672004000200010&amp;lang=en&amp;norm=iso" border="0" height="1" width="1">”[[BR]]

Garantizar permiso de escrita para la carpeta configurada en el parámetro PATH_LOG_CACHE y para la carpeta bases/tmp.[[BR]]

Garantizar ejecución par la carpeta configurada en el parámetro PATH_PROC, para el usuário apache.[[BR]]


    '''2.'''El envío del archivo de logs de acceso para procesamiento en Bireme deberá ser hecho periódicamente con el objetivo de actualizar los datos de estadística de acceso del sitio SciELO. [[BR]]
Una cuenta de FTP deberá ser solicitada para el equipo técnico de Bireme y una rutina de envío de los datos deberá ser creada para el envío de los datos para procesamiento en Bireme.[[BR]]
Los archivos de log quedan en la carpeta configurada en el parámetro ACCESSSTAT_LOG_DIRECTORY. Es generado un archivo por día. Los archivos enviados para Bireme no podrán ser enviados nuevamente.[[BR]]
Los archivos deberán ser depositados en una carpeta con el nombre sci_stat/archivo.log[[BR]]

    '''3.'''Una vez que Bireme recibe datos para procesamiento, los datos son procesado y actualizados en la misma cuenta de FPT en la carpeta accesslog/trab/* [[BR]]
Los archivos de esta carpeta deberán ser copiados para la carpeta bases/accesslog/log_scielo/trab. [[BR]]
Esa actualización deberá seguir la misma periodicidad del envío de logs.[[BR]]

[[BR]]
== 2.15 - Actualización de los índices related y cited ==

La actualización de los índices related, y cited es indispensable para mantener los enlaces entre las diversas colecciones de SciELO. Los enlaces pueden ser vistos en la caja de servicios de usuarios.[[BR]]


'''Imagen de la caja de servicios'''[[BR]]
[[Image(source:/trunk/docs/images/2_15_caja_de_servicios_80.jpg)]]


'''Imágen del servicio “Citados”'''[[BR]]
[[Image(source:/trunk/docs/images/2_15_citados_80.jpg)]]

'''Imágen del servicio “Similares”'''[[BR]]
[[Image(source:/trunk/docs/images/2_15_similares_80.jpg)]]



Para mantener los índices actualizados es necesario acceder al servidor  FTP de SciELO en Bireme, copiar los índices y sustituirlos en el servidor del sitio SciELO. Si no tienes una cuenta de FTP en ftp.scielo.br debes ponerte en contacto con el equipo de SciELO obtener una cuenta.[[BR]]
[[BR]]
Los archivos que deben ser copiados son:[[BR]]
Para relate – relate.* [[BR]]
Para cited – cited.* [[BR]]
[[BR]]

Los destinos de estos archivos son:[[BR]]
Para relate – bases/related[[BR]]
Para cited – bases/cited[[BR]]

[[BR]]
La periodicidad de actualización en el servidor de ftp.scielo.br es semanal, por lo que se debe hacer la copia de estos archivos cada semana.

[[BR]]

= 3 - Citas bibliográficas =

1. PACKER, Abel Laerte. SciELO: metodología para la preparación, almacenamiento, diseminación y evaluación de revistas científicas electrônicas. In: Congreso Regional de Información en Ciencias de la Salud, 4 [online]. San José, 1998. Available from internet: <!http://www.bireme.br/cgi-bin/crics4w/text0?id=crics4-mr3-co3>.[[BR]]

2. PACKER, Abel Laerte; et al. SciELO: uma metodologia para publicação eletrônica. Ciência da Informação [online]. 1998, v. 27, n. 2 [cited 2005 Set 21]. Available from: !http://www.scielo.br/scielo.php?script=sci_arttext&pid=S0100-19651998000200002&tlng=en&lng=en&nrm=iso. ISSN 0100-1965.[[BR]]


