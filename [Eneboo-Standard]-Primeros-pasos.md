# Instalación

## Instalador automático

Este instalador permite que en pocos minutos Eneboo Standard esté listo para trabajar. El instalador realiza las siguientes tareas de forma automática:

* Instala el motor de Eneboo.
* Instala el gestor de bases de datos PostgreSQL con la configuración por defecto.
* Carga los módulos y extensiones del proyecto Eneboo Standard.
    
Se puede descargar en el apartado [Versiones Estables](http://www.eneboo.org/site/stable) del área de descarga de Eneboo. Buscaremos el _Windows Installer Quick_ que mejor se adapte a nuestras necesidades (Windows o Linux, 32 ó 64 bits).

De momento no hay instalador automático para Mac.

## Instalación manual

### Macintosh

1. Descargar y descomprimir el [motor de Eneboo para Mac OS X] (http://eneboo.com/pub/eneboo/builds/v2.4.0/eneboo-v2.4.0-alpha5-mac32.zip) (sólo para 32 bits).
2. Descargar e instalar el gestor de bases de datos PostgreSQL (recomendamos la versión 8.4) para Mac del [área de descarga de PostgreSQL](http://www.enterprisedb.com/products-services-training/pgdownload). La instalación solicitará un usuario y una contraseña de administrador de la base de datos que conviene anotar, ya que serán necesarios más adelante.
3. Descargar el [paquete de Eneboo Standard](http://www.eneboo.com/pub/contrib/standard-modules/standard.eneboopkg).
4. [Cargar el paquete de Eneboo Standard](#cargar-el-paquete-de-eneboo-standard).
    
### Linux

1. Descargar y descomprimir el motor de Eneboo para Linux en el apartado [Versiones Estables](http://www.eneboo.org/site/stable). Buscaremos el _Build dbAdmin Linux_ de 32 o 64 bits.
2. Descargar e instalar el gestor de bases de datos PostgreSQL (recomendamos la versión 8.4) para Linux del [área de descarga de PostgreSQL](http://www.enterprisedb.com/products-services-training/pgdownload). La instalación solicitará un usuario y una contraseña de administrador de la base de datos que conviene anotar, ya que serán necesarios más adelante.
3. Descargar el [paquete de Eneboo Standard](http://www.eneboo.com/pub/contrib/standard-modules/standard.eneboopkg).
4. [Cargar el paquete de Eneboo Standard](#cargar-el-paquete-eneboo-standard).


## Cargar el paquete de Eneboo Standard

1. Abrir Eneboo. Aparecerá la pantalla _Conectar_.
2. Rellenar los campos con los siguientes valores:
    * Base de datos: standard
    * Usuario: el administrador de la base de datos PostgreSQL.
    * Contraseña: la del administrador de la base de datos PosgtreSQL.
        
3. Pulsar el botón de la flecha hacia la derecha _Más opciones_.
4. Rellenar los campos de esta pantalla con los siguientes valores: 
    * Controlador: PosgtreSQL
    * Servidor: localhost
    * Puerto: 5432
    ![Pantalla de conexión](https://raw.githubusercontent.com/eneboo/doc/master/standard/images/btn_insertar_registro.png)
5. Pulsar el botón _Conectar_. Se mostrará un mensaje con el texto _La base de datos standard no existe ¿Quiere crearla?_. Pulsar _Sí_.
6. Se iniciará el programa y se mostrará el entorno Eneboo. En el área de _Módulos_ de la parte izquierda, abrir la opción _Sistema -> Administración -> Cargar Paquete de módulos_.
7. Localizar el archivo standard.eneboopkg y pulsar _Abrir_. Cuando finalice la carga, Eneboo Standard estará listo para empezar a trabajar.


# Configuración inicial

## Datos de la empresa

1. Abrimos la opción de menú _Área de Facturación > Principal > Empresa_.
2. Sustituimos los datos que aparecen por los de nuestra empresa.

# Entorno Eneboo

El entorno de trabajo Eneboo consiste en un _menú de opciones_ situado a la izquierda y un _área de datos_ situado a la derecha.

![Entorno Eneboo](https://raw.githubusercontent.com/eneboo/doc/master/standard/images/entorno.png)

## El menú de opciones

Aquí podemos encontrar todas las opciones y funciones de Eneboo. Para abrir cada una haremos doble clic con el botón izquierdo del ratón sobre ellas. La pantalla correspondiente a la opción seleccionada se abrirá en el área de datos.

En la vista _Módulos_ podemos encontrar todas las opciones. La vista _Recientes_ se irá rellenando automáticamente con las últimas opciones usadas. En la vista _Marcadores_ podemos situar las opciones que usamos con más frecuencia. Para hacerlo, localizamos una opción en la vista _Módulos_, hacemos clic derecho y seleccionamos _Añadir a marcadores_.

# Cómo crear una factura de venta

En esta sección veremos cómo crear una factura de venta para un cliente en unos pocos y sencillos pasos.

1. Hacemos doble clic en la opción de menú _Area de Facturación -> Facturación -> Facturas_ (el icono verde).
1. Pulsamos en el botón _Insertar registro (A)_.
![Botón insertar registro](https://raw.githubusercontent.com/eneboo/doc/master/standard/images/btn_insertar_registro.png)
1. Para seleccionar un cliente, pulsamos el botón con el icono de la lupa que hay a la derecha de _Cliente_. Aparecerá la lista de clientes. Pulsamos de nuevo _Insertar registro (A)_. Aparecerá una ficha de cliente vacía.
1. Rellenamos al menos los campos obligatorios (marcados con asterisco).
1. Para rellenar la dirección de facturación, pulsamos el botón _Insertar_, rellenamos los campos y pulsamos el botón _Aceptar los cambios y cerrar formulario (F10)_ (el que está en la parte inferior derecha de la pantalla con un icono de un aspa verde).
![Editar direcciones de clientes](https://raw.githubusercontent.com/eneboo/doc/master/standard/images/editar_direcciones_clientes.png)
1. Para meter cada línea de factura pulsamos el botón _Insertar registro (A)_ que parece bajo la etiqueta _Líneas_. Podemos insertar nuevas líneas seleccionando un artículo previamente creado o sin seleccionar artículo. En este apartado usaremos la segunda forma por ser más inmediata.
1. Rellenamos el campo _Descripción_ con una línea o más líneas de texto.
1. Seleccionamos el tipo de _I.V.A._ pulsando el botón de la lupa que hay junto a esa etiqueta.
1. Rellenamos _Cantidad_ y _Precio unidad_. El campo _Importe_ será calculado de forma automática.
![Editar líneas de facturas de clientes](https://raw.githubusercontent.com/eneboo/doc/master/standard/images/editar_lineas_facturas_clientes.png)
1. Pulsamos el botón _Aceptar los cambios y cerrar formulario (F10)_.
1. Repetimos los pasos anteriores para insertar nuevas líneas tantas veces como deseemos.
1. Imprimimos la factura pulsando el botón _Imprimir tabla (I)_.
![Impresión de factura de cliente](https://raw.githubusercontent.com/eneboo/doc/master/standard/images/impresion_factura_cliente.png)


# Cómo introducir una factura de compra

Veremos cómo introducir una factura de compra.

1. Hacemos doble clic en la opción de menú *Area de Facturación -> Facturación -> Facturas* (el icono rosa, el que está más abajo de los dos).
1. Pulsamos en el botón *Insertar registro (A)*.
![Botón de instertar registro](https://raw.githubusercontent.com/eneboo/doc/master/standard/images/btn_insertar_registro.png)
1. Para seleccionar un proveedor, pulsamos el botón con el icono de la lupa que hay a la derecha de _Proveedor_. Aparecerá la lista de proveedores. Pulsamos de nuevo _Insertar registro (A)_. Aparecerá una ficha de proveedor vacía.
1. Rellenamos al menos los campos obligatorios (marcados con asterisco).
1. Para rellenar la dirección de facturación, pulsamos el botón _Insertar_, rellenamos los campos y pulsamos el botón _Aceptar los cambios y cerrar formulario (F10)_ (el que está en la parte inferior derecha de la pantalla con un icono de un aspa verde).