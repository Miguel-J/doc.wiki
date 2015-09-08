Para trabajar con Eneboo necesitamos lo siguiente:

1. [Instalar el motor Eneboo.](#1-instalar-el-motor-eneboo)
2. [Instalar un gestor de bases de datos (recomendado PostgreSQL).](#2-instalar-un-gestor-de-bases-de-datos-postgresql)
3. [Acceder a la aplicación.](#3-acceder-a-la-aplicación)
4. [Cargar el paquete de Eneboo Standard.](#4-cargar-el-paquete-de-eneboo-standard)


# 1. Instalar el motor Eneboo:

El motor Eneboo se distribuye en 2 versiones. En cada puesto de trabajo debe instalar la que corresponda según el siguiente criterio:

**- Versión Quick:** No incluye herramientas de administración ni permite modificar la base de datos de forma inadvertida, evitando posibles problemas y bloqueos en entornos multiusuario. Además contiene optimizaciones para trabajar a través de redes lentas. Esta versión es la adecuada si usted forma parte de una red local y es usuario de unos modulos ya instalados de Eneboo.

**- Versión dbAdmin:** Incluye las herramientas de administración y permite cargar módulos y actualizaciones. Esta versión es la adecuada si usted va a modificar el programa, cargar o actualizar los módulos existentes o va a desarrollar sobre Eneboo.


## Instalador automático
El instalador permite que en pocos minutos Eneboo Standard esté listo para trabajar, realizando las siguientes tareas de forma automática:

* Instala el motor de Eneboo.
* Instala el gestor de bases de datos PostgreSQL con la configuración por defecto.
* Carga los módulos y extensiones del proyecto Eneboo Standard.

Se puede descargar en el apartado [Versiones Estables](http://www.eneboo.org/site/stable) del área de descarga de Eneboo:

- Para Windows buscaremos el _Windows Installer_ que mejor se adapte a nuestras necesidades.
- Para GNU/Linux buscaremos el _Linux Installer_ que mejor se adapte a nuestras necesidades.
- Para MacOS no hay instalador automático de momento.

Si no está disponible el instalador automático de la versión que necesita, puede realizar una instalación manual como se describe a continuación.

## Instalación manual

Para realizar una instalación manual debemos descargar el motor Eneboo en el apartado [Versiones Estables](http://www.eneboo.org/site/stable), eligiendo la versión adecuada para el sistema operativo en el que queremos ejecutarlo.

#### Windows
- Para instalar la versión Quick, buscaremos el "Build Quick Windows" (sólo para 32bits)
- Para instalar la versión dbAdmin, buscaremos el "Build dbAdmin Windows" (sólo para 32bits)

#### GNU/Linux
- Para instalar la versión Quick, buscaremos el "Build Quick GNU/Linux" (para 32 o 64 bits)
- Para instalar la versión dbAdmin, buscaremos el "Build dbAdmin GNU/Linux" (para 32 o 64 bits)

#### MacOS (Macintosh)
- Para instalar la versión Quick en sistemas i686, buscaremos el "Build Quick OS X i686"
- Para instalar la versión Quick en sistemas PowerPC, buscaremos el "Build Quick OS X PPC"
- Para instalar la versión dbAdmin en sistemas i686, buscaremos el "Build dbAdmin OS X i686"
- Para instalar la versión dbAdmin en sistemas PowerPC, buscaremos el "Build dbAdmin OS X PPC"

Una vez descargado el motor adecuado, sólo tenemos que descomprimirlo y obtendremos una carpeta que podemos colocar en cualquier lugar de nuestro sistema. Dentro encontraremos una carpeta "bin" y dentro de esta veremos un fichero "eneboo" (eneboo.exe para windows) que es el ejecutable de la aplicación.

Tenemos que tener disponible el motor adecuado en cada puesto de trabajo que vaya a acceder a Eneboo.

El motor Eneboo nos permite acceder, desde cualquier equipo, a los datos de la aplicación. Estos datos se almacenan en una base de datos, para lo cual necesitamos instalar un gestor como se describe a continuación.


# 2. Instalar un gestor de bases de datos PostgreSQL:

El instalador oficial PostgreSQL incluye:

- El gestor de bases de datos **PostgreSQL**
- Herramienta de administración gráfica **pgAdminIII**

Podemos descargar el instalador del [área de descarga de PostgreSQL](http://www.enterprisedb.com/products-services-training/pgdownload), eligiendo el adecuado para el sistema operativo en el que queremos instalarlo.

* Recomendamos la última versión estable (actualmente la 9.1)

* La instalación solicitará un usuario y una contraseña de administrador que conviene anotar, ya que más adelante serán necesarios para conectar a la base de datos.

* Si vamos a trabajar en red (varios equipos accediendo a los mismos datos), sólo uno de los equipos alojará la base de datos (servidor) y el resto accederá remotamente (clientes).



# 3. Acceder a la aplicación:

Cuando tengamos instalados el motor Eneboo y el gestor de bases de datos, ya podremos acceder a la aplicación de la siguiente forma:

![Pantalla de conexión](https://raw.githubusercontent.com/eneboo/doc/master/images/standard/conectar.png)

1. Iniciar Eneboo. Aparecerá la pantalla _Conectar_ (la que vemos en la imagen superior).

1. Rellenar los campos con los siguientes valores:
    * Base de datos: nombrebdd (cualquier nombre que queramos, p.ej. el nombre de nuestra empresa)
    * Usuario: el administrador de la base de datos PostgreSQL.
    * Contraseña: la del administrador de la base de datos PosgtreSQL.
        
1. Pulsar el botón de la flecha hacia la derecha _Más opciones_.

1. Rellenar los campos de esta pantalla con los siguientes valores: 
    * Controlador: PosgtreSQL
    * Servidor: localhost (o la dirección IP del equipo que aloja la base de datos, el servidor)
    * Puerto: 5432 (para la configuración por defecto)

1. Pulsar el botón _Conectar_.

    * La primera vez que conectemos, cuando aun no existe la base de datos, se mostrará un mensaje con el texto _"La base de datos no existe ¿Quiere crearla?"_. Pulsar _Sí_.

1. Se iniciará el programa y se mostrará el entorno Eneboo.

    * Podemos crear tantas bases de datos como queramos, una para cada empresa que queramos gestionar con Eneboo. Siempre se usarán los mismos usuarios con sus contraseñas.


## Añadir usuarios para acceder a eneboo (usando PostgreSQL):

En el paso anterior nos conectamos con el usuario administrador (postgres), pero cada usuario que trabaja con Eneboo puede tener su propio usuario y contraseña. Para esto podemos crear nuevos usuarios:

1. Iniciamos la aplicación pgAdminIII (instalada junto al gestor PostgreSQL en el punto 2)

2. Hacemos doble clic en la linea de nuestro servidor postgreSQL

3. Nos pedirá la contraseña del usuario postgres (la del administrador, configurada en el punto 2)

    * Durante la instalación/configuración nos habrá pedido contraseña para el usuario "postgres". Si no fue asi, su contraseña estará vacía.

4. Se desplegará una lista de opciones. Hacemos clic derecho sobre la linea "Roles de login" y pinchamos en "Nuevo rol de login"

5. Se abrirá una ventana para configurar el nuevo usuario. Le damos nombre y contraseña y, en la pestaña "privilegios de rol", marcamos todas las casillas y aceptamos.

A partir de este momento, podemos acceder a Eneboo con este nuevo usuario y su contraseña. Ppodemos crear tantos usuarios como necesitemos.



# 4. Cargar el paquete de Eneboo Standard

El proyecto _Eneboo Standard_ es un paquete que añade de una sola vez los módulos oficiales de Facturación y Contabilidad (Financiera) y algunas de las extensiones que consideramos imprescindibles para cualquier empresa. Permite que en pocos minutos Eneboo esté listo para trabajar con las funcionalidades básicas.

La primera versión del paquete Standard incluye las siguientes extensiones:

    * ext0001-co_subarticulo - Subcuenta de venta asociada a los artículos
    * ext0002-norma58 - Creación de un fichero de texto de una remesa de recibos según la norma 58
    * ext0005-infovtos - Informe de vencimientos de recibos de clientes y proveedores
    * ext0011-info_riesgocli - Informe de riesgo acumulado de clientes.
    * ext0014-recibosprov - Informe de riesgo acumulado de clientes.
    * ext0020-co_renumasiento - Renumeración automática de asientos
    * ext0022-diaspagoprov - Establecimiento de determinados días del mes como días de pago para un proveedor
    * ext0048-listadoscliprov - Listados de clientes y proveedores
    * ext0125-cambio_empresa - Cambio de empresa sin salir de la aplicación
    * ext0157-co_traspasoejer - Traspaso de movimientos contables entre dos subcuentas
    * ext0224-pgc2008 - Adaptaciones al nuevo plan general contable 2008
    * ext0308-multilinea - Descripción de texto largo multilínea en los artículos 
    * ext0599-iva_periodos - Distintos % de iva para un determinado tipo de impuesto
    * ext0450-envio_mail - Envío directo de emails

La segunda versión del paquete añade, a las anteriores, las siguientes extensiones:

    * ext9002-jasper_plugin - Implementación de Jasper Reports para el uso de informes Jasper
    * ext1058-jplugin_plus - jasper_plugin extendida para listar informes de un directorio al imprimir
    * ext9049-sepa_19b2b - Generación de ficheros formato SEPA19 para remesas


Para empezar a trabajar podemos instalar este paquete de la siguiente forma:

1. Descargar el [paquete de Eneboo Standard]
    * Primera versión: http://www.eneboo.com/pub/contrib/standard-modules/standard.eneboopkg
    * Segunda versión: http://www.eneboo.org/pub/contrib/2.4.5.1-rc7/prj0001-standard-2015_06_25.eneboopkg

2. Cargar el paquete de Eneboo Standard (solo disponible con el motor versión dbAdmin):
    * En el área de _Módulos_ de la parte izquierda, abrir la opción _Sistema -> Administración -> Cargar Paquete de módulos_.
    * Localizar el archivo standard.eneboopkg y pulsar _Abrir_. Cuando finalice la carga, Eneboo Standard estará listo para empezar a trabajar.
