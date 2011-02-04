=Processamento DOI. Parte 1. Sem controle de orçamento=

{{{
Uma vez executado este processamento, não usar o processamento com controle de orçamento
}}}


Este processamento faz o registo de cada DOI de cada artigo da base SciELO.

Genera los XML de todos los artículos y los envia, sin considerar un presupuesto.

{{{
IMPORTANTE: DESPUÉS DE ELEGIR UNO DE LOS MODOS, MANTENERSE EJECUTANDO LO MISMO PARA QUE LOS INFORMES MANTENGANSE CONFIABLES.
}}}
=== 3.1. Configuración === #P1SPCFG
==== Archivo proc/scielo_crs/shs/crossref_config.sh ====
Editar el archivo, ingresando o cambiando los valores de:[[BR]]
{{{
#variaveis com dados de conexao ao crossref
crossrefUserName=VALOR_USER_NAME
crossrefPassword=VALOR_CONTRASENA
depositor_institution=VALOR_INSTITUTION
depositor_prefix=VALOR_PREFIX
depositor_email=VALOR_EMAIL
depositor_url=VALOR_SCIELO_SITE
}}}
Siendo:
||VALOR_USER_NAME  ||	Nombre de usuario proveído por [http://www.crossref.org CrossRef]||
||VALOR_CONTRASENA|| 	Contraseña proveída por [http://www.crossref.org CrossRef]||
||VALOR_INSTITUTION||	Nombre de la institución que va a enviar el registro de DOI a !CrossRef. Ej.: BIREME/OPS/OMS ||
||VALOR_PREFIX||	Prefijo que compone el DOI, proveído por [http://www.crossref.org/02publishers/doi-guidelines.pdf DOI Guidelines]||
||VALOR_EMAIL||	Cuenta de correo electrónico creado exclusivamente para recibir retornos de procesamiento de DOI en !CrossRef||
||VALOR_SCIELO_SITE||	Dirección del sitio SciELO que provee los datos a !CrossRef||
=== 3.2. Cuándo ejecutar === #P1SP2
Este proceso debe ser ejecutado después de haber sido procesado GeraPadrao.bat, es decir, siempre que haya nuevos registros en la base de artículos. PERO JAMÁS PROCESAR MIENTRAS ESTÉ PROCESANDO GeraPadrao.bat.[[BR]]
=== 3.3. Dónde está === #P1SP3
Este proceso está en proc/scielo_crs/shs/xref_run.sh[[BR]]
=== 3.4. Cómo ejecutar === #P1SP4
Se ejecuta desde proc/scielo_crs/shs/.[[BR]]
Comando:[[BR]]
{{{
./xref_run.sh <ISSN_OR_PID>
}}}
dónde <ISSN_OR_PID > es opcional, puede ser un ISSN de una revista, parte de un PID de número o un PID. Si no está, genera para todos los artículos a aquellos todavía no fueron generado el XML.
=== 3.5. Resultados del procesamiento ===  #P1SP5
==== Informe de requisiciones de DOI ====
Acceder a la dirección electrónica  http://SITIO_SCIELO/crossref (donde SITIO_SCIELO es el valor del dominio de la instancia SciELO, ej.: www.scielo.br) para consultar el informe de requisiciones de DOI. La interfaz de consulta es auto explicativa.

==== XML de los artículos ====
Los ficheros XML son generados en proc/scielo_crs/output/crossref/.[[BR]]
La estructura de las carpetas son: ISSN/ANIO/NUMERO/ARTICULO/xml.
==== LOG de los errores detectados en el XML: ====
Después de cada procesamiento es necesario revisar el archivo proc/scielo_crs/output/crossref /report_error.txt, que indica todos los artículos que no fueron enviados porque presentaron algún tipo de error.[[BR]]
La información que entrega es:
{{{
PID=S0717-73562009000100001
log file: ../output/crossref/log/validationErrors_200907151502S0717-73562009000100001.log
fecha de procesamiento: 2009000100001
}}}
====  Base crossref_DOIReport ====
En proc/scielo_crs/databases/crossref/crossref_DOIReport está la base resultante de este procesamiento.[[BR]]
En esta base se almacena el resultado del envío de cada registro, que corresponde a un registro por cada artículo enviado.[[BR]]
Visualizando la base con mx desde proc/scielo_crs/shs, con la instrucción[[BR]]
{{{
../../cisis/mx ../databases/crossref/crossref_DOIReport 
}}}
La información a visualizar es:[[BR]]
{{{
mfn=     2 
 30  "new"
930  "crossref_sent_200907141104S0717-73562009000100008.log"
880  "S0717-73562009000100008"
 10  "20090714 110457 2 194"
}}}
Descripción de campos:
||30  ||	Indica el estado lo cual puede ser new (para recién enviados) o update (cuando son reenviados). ||
||930||	Indica el resultado de evaluación del XML (formato y DTD) ||
||880||	Corresponde al PID del artículo. ||
||10||	Fecha y hora de envío. ||

