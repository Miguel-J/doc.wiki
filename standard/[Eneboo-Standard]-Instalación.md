Para trabajar con Eneboo necesitamos lo siguiente:

* Instalar el motor Eneboo
* Instalar un gestor de bases de datos (recomendado PostgreSQL)
* Cargar los módulos y extensiones deseadas


# 1.- Instalar el motor Eneboo y el gestor de bases de datos

El motor Eneboo se distribuye en 2 versiones. En cada puesto de trabajo debe instalar la que corresponda según el siguiente criterio:

- Versión Quick: No incluye herramientas de administración ni permite modificar la base de datos de forma inadvertida, evitando posibles problemas y bloqueos en entornos multiusuario. Además contiene optimizaciones para trabajar a través de redes lentas. Esta versión es la adecuada si usted forma parte de una red local y es usuario de unos modulos ya instalados de Eneboo.

- Versión dbAdmin: Incluye las herramientas de administración y permite cargar módulos y actualizaciones. Esta versión es la adecuada si usted va a modificar el programa, cargar o actualizar los módulos existentes o va a desarrollar sobre Eneboo.

Para algunas versiones del motor existen instaladores automáticos que realizan todo el proceso, pero para otras versiones es necesario hacer la instalación manualmente. A continuación se describe el proceso:

## Instalador automático
El instalador permite que en pocos minutos Eneboo Standard esté listo para trabajar. El instalador realiza las siguientes tareas de forma automática:

* Instala el motor de Eneboo.
* Instala el gestor de bases de datos PostgreSQL con la configuración por defecto.
* Carga los módulos y extensiones del proyecto Eneboo Standard.

Se puede descargar en el apartado [Versiones Estables](http://www.eneboo.org/site/stable) del área de descarga de Eneboo:

- Para Windows buscaremos el _Windows Installer_ que mejor se adapte a nuestras necesidades
- Para GNU/Linux buscaremos el _Linux Installer_ que mejor se adapte a nuestras necesidades
- Para MacOS no hay instalador automático de momento


## Instalación manual

### Windows

1 - Descargar y descomprimir el motor de Eneboo para Windows en el apartado [Versiones Estables](http://www.eneboo.org/site/stable):

`- Para instalar la versión Quick, buscaremos el "Build Quick Windows" (sólo para 32bits)`

`- Para instalar la versión dbAdmin, buscaremos el "Build dbAdmin Windows" (sólo para 32bits)`

2 - Descargar e instalar el gestor de bases de datos PostgreSQL (recomendamos la versión 8.4) para Windows del [área de descarga de PostgreSQL](http://www.enterprisedb.com/products-services-training/pgdownload). La instalación solicitará un usuario y una contraseña de administrador de la base de datos que conviene anotar, ya que serán necesarios más adelante.


### GNU/Linux

1 - Descargar y descomprimir el motor de Eneboo para GNU/Linux en el apartado [Versiones Estables](http://www.eneboo.org/site/stable):

`- Para instalar la versión Quick, buscaremos el "Build Quick GNU/Linux" (para 32 o 64 bits)`

`- Para instalar la versión dbAdmin, buscaremos el "Build dbAdmin GNU/Linux" (para 32 o 64 bits)`

2 - Descargar e instalar el gestor de bases de datos PostgreSQL (recomendamos la versión 8.4) para Linux del [área de descarga de PostgreSQL](http://www.enterprisedb.com/products-services-training/pgdownload). La instalación solicitará un usuario y una contraseña de administrador de la base de datos que conviene anotar, ya que serán necesarios más adelante.


### MacOS (Macintosh)

1 - Descargar y descomprimir el motor de Eneboo para MacOSX en el apartado [Versiones Estables](http://www.eneboo.org/site/stable):

Para i686:

`- Para instalar la versión Quick, buscaremos el "Build Quick OS X i686"`

`- Para instalar la versión dbAdmin, buscaremos el "Build dbAdmin OS X i686"`

Para PowerPC:

`- Para instalar la versión Quick, buscaremos el "Build Quick OS X PPC"`

`- Para instalar la versión dbAdmin, buscaremos el "Build dbAdmin OS X PPC"`

2 - Descargar e instalar el gestor de bases de datos PostgreSQL (recomendamos la versión 8.4) para Mac del [área de descarga de PostgreSQL](http://www.enterprisedb.com/products-services-training/pgdownload). La instalación solicitará un usuario y una contraseña de administrador de la base de datos que conviene anotar, ya que serán necesarios más adelante.



# 2.- Acceder a la aplicación:

1. Abrir Eneboo. Aparecerá la pantalla _Conectar_.
1. Rellenar los campos con los siguientes valores:
    * Base de datos: standard
    * Usuario: el administrador de la base de datos PostgreSQL.
    * Contraseña: la del administrador de la base de datos PosgtreSQL.
        
1. Pulsar el botón de la flecha hacia la derecha _Más opciones_.
1. Rellenar los campos de esta pantalla con los siguientes valores: 
    * Controlador: PosgtreSQL
    * Servidor: localhost
    * Puerto: 5432
1. Pulsar el botón _Conectar_. Se mostrará un mensaje con el texto _La base de datos standard no existe ¿Quiere crearla?_. Pulsar _Sí_.
1. Se iniciará el programa y se mostrará el entorno Eneboo.



##############
#############

Cargar los módulos y extensiones deseadas

Cuando tengamos instalados el motor Eneboo y el gestor de bases de datos


#######################
3. Descargar el [paquete de Eneboo Standard](http://www.eneboo.com/pub/contrib/standard-modules/standard.eneboopkg).

4. [Cargar el paquete de Eneboo Standard](#cargar-el-paquete-de-eneboo-standard).
##########################

## Cargar el paquete de Eneboo Standard
![Pantalla de conexión](https://raw.githubusercontent.com/eneboo/doc/master/images/standard/conectar.png)

1. Abrir Eneboo. Aparecerá la pantalla _Conectar_.
1. Rellenar los campos con los siguientes valores:
    * Base de datos: standard
    * Usuario: el administrador de la base de datos PostgreSQL.
    * Contraseña: la del administrador de la base de datos PosgtreSQL.
        
1. Pulsar el botón de la flecha hacia la derecha _Más opciones_.
1. Rellenar los campos de esta pantalla con los siguientes valores: 
    * Controlador: PosgtreSQL
    * Servidor: localhost
    * Puerto: 5432
1. Pulsar el botón _Conectar_. Se mostrará un mensaje con el texto _La base de datos standard no existe ¿Quiere crearla?_. Pulsar _Sí_.
1. Se iniciará el programa y se mostrará el entorno Eneboo. En el área de _Módulos_ de la parte izquierda, abrir la opción _Sistema -> Administración -> Cargar Paquete de módulos_.
1. Localizar el archivo standard.eneboopkg y pulsar _Abrir_. Cuando finalice la carga, Eneboo Standard estará listo para empezar a trabajar.