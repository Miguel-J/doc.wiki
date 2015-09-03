Para trabajar con Eneboo necesitamos lo siguiente:

* [Instalar el motor Eneboo.](#instalar-el-motor-eneboo)
* [Instalar un gestor de bases de datos (recomendado PostgreSQL).](#instalar-un-gestor-de-bases-de-datos-PostgreSQL)
* [Acceder a la aplicación.](#acceder-a-la-aplicación)
* [Cargar los módulos y extensiones deseadas.](#cargar-los-módulos-y-extensiones-deseadas)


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

Descargar e instalar el gestor de bases de datos PostgreSQL del [área de descarga de PostgreSQL](http://www.enterprisedb.com/products-services-training/pgdownload), eligiendo el instalador adecuado para el sistema operativo en el que queremos instalarlo.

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

    * La primera vez que accedamos, cuando aun no existe la base de datos, se mostrará un mensaje con el texto _La base de datos XXXXXX no existe ¿Quiere crearla?_. Pulsar _Sí_.

1. Se iniciará el programa y se mostrará el entorno Eneboo.


## Añadir usuarios para acceder a eneboo (usando PostgreSQL):

- Durante la instalación/configuración de postgresql te habrá pedido contraseña para el usuario "postgres". Si no fue asi, su contraseña estará vacía

- Abre el pgAdminIII y haz doble clic sobre tu servidor postgreSQL

- Te pedirá la contraseña del usuario postgres... le das la que configuraste o la dejas vacía si no lo hiciste

- Se desplegará una lista de opciones para tu servidor... haz clic derecho sobre "Roles de login" y pincha en "Nuevo rol de login"

- Se abrirá una ventana para que configures el nuevo usuario... le das nombre y contraseña, en la pestaña "privilegios de rol" marcas todas las casillas y aceptas

- A partir de este momento, estos son tu usuario y contraseña para acceder a eneboo (puedes crear tantos usuarios como quieras)




# 4. Cargar los módulos y extensiones deseadas

Eneboo es una aplicación modular. Esto significa que podemos ampliarlo añadiendo funcionalidades sobre la aplicación base.

Actualmente ya existen módulos para:

- Facturación (compras, ventas, almacen, tesorería, etc.)
- Contabilidad (contabilidad integrada, modelos fiscales, etc.)
- CRM (gestión de la relación con los clientes)
- Colaboracion (proyectos, procesos, gestión documental, etc.)
- Dirección (analisis de datos)
- Formacion, Recursos Humanos, Sistema, etc.

Además de los _módulos_, existen las _extensiones_ que permiten modificar el comportamiento estandar de los módulos o añadir nuevas funciones.

## Cargar el paquete de Eneboo Standard

El proyecto _Eneboo Standard_ añade los módulos oficiales de Facturación y Contabilidad (Financiera) y algunas de las extensiones que consideramos imprescindibles para cualquier empresa:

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

Para empezar a trabajar podemos instalar este paquete de la siguiente forma:

1. Descargar el [paquete de Eneboo Standard](http://www.eneboo.com/pub/contrib/standard-modules/standard.eneboopkg).

2. Cargar el paquete de Eneboo Standard (solo disponible con el motor versión dbAdmin):
    * En el área de _Módulos_ de la parte izquierda, abrir la opción _Sistema -> Administración -> Cargar Paquete de módulos_.
    * Localizar el archivo standard.eneboopkg y pulsar _Abrir_. Cuando finalice la carga, Eneboo Standard estará listo para empezar a trabajar.


## Cargar módulos en Eneboo:

Todos los módulos de eneboo se pueden descargar del GIT oficial: https://github.com/eneboo/eneboo-modules

- Verás que en esa página del GIT tienes a la derecha un botón para "Descargar ZIP"... descárgalo y descomprime

- En el menú Sistema > Administración pincha ahora en "Cargar directorio de módulos"

- Busca el ZIP que descomprimiste y selecciona la carpeta del módulo que quires probar (o, si quieres hacer pruebas de todos, selecciona toda la carpeta)

- Empezará un proceso automático que significa que los nuevos módulos se están cargando en la base de datos



## Aplicar extensiones para modificar los módulos de eneboo:

Todos las extensiones de eneboo publicadas se pueden descargar del GIT oficial: https://github.com/eneboo/eneboo-features

Las extensiones se pueden aplicar con las _eneboo-tools_.