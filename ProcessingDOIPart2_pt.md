== 5. Parte 2 - Query == #P2
=== 5. 1. Configuración === #P2CFG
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
||VALOR_USER_NAME || 	Nombre de usuario proveído por [http://www.crossref.org CrossRef]||
||VALOR_CONTRASENA ||	Contraseña proveída por [http://www.crossref.org CrossRef]||
||VALOR_INSTITUTION||	Nombre de la institución que va a enviar el registro de DOI a CrossRef. Ej.: BIREME/OPS/OMS ||
||VALOR_PREFIX||	Prefijo que compone el DOI, proveído por !CrossRef||
||VALOR_EMAIL||	Cuenta de correo electrónico creado exclusivamente para recibir retornos de procesamiento de DOI en !CrossRef||
||VALOR_SCIELO_SITE||	Dirección del sitio SciELO que provee los datos a !CrossRef||
=== 5. 2. Cuándo ejecutar === #P22
Este proceso debe ser ejecutado un tiempo (1 día a 1 semana) después que haber sido ejecutado la primera parte, para que !CrossRef tenga tiempo para procesar los depósitos.[[BR]]
Después de obtener una scilista, que es un fichero conteniendo un listado de acrónimo espacio volumen_numero espacio S seguido por PID del numero.
La última línea tiene que ser vacía.
Ejemplo:[[BR]]
{{{
neuro v19n6 S1130-147320080006

}}}

Este fichero puede ser un fichero editable manualmente o generado por doi/scilista/scilista4art.bat.
==== Cómo generar una scilista automáticamente ====
Desde proc, ejecutar ./doi/scilista/scilista4art.bat <scilista>, dónde <scilista> es el nombre/ruta del fichero scilista a ser generado.

=== 5. 3. Dónde está === #P23
Este proceso está en proc/doi/create.
=== 5. 4. Cómo ejecutar === #P24
Se ejecuta desde proc.[[BR]]
Comando:
{{{
./doi/create/doi4art.bat <scilista>
}}}
dónde <scilista> es el archivo scilista (ruta completa)[[BR]]


=== 5. 5. Resultados del procesamiento === #P25
Este procesamiento va a generar bases en bases-work/doi/, con la siguiente estructura de <acron>/<issue>/<issue>.[[BR]]
Se copia la carpeta bases-work/doi para bases/doi del servidor público.[[BR]]
Después de esta copia, verificar si los DOI están presentes en el sitio.[[BR]]
