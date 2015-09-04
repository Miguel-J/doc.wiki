Eneboo es una aplicación modular. Esto significa que podemos ampliarlo añadiendo funcionalidades sobre la aplicación base.

Actualmente existen módulos para:

- Facturación (compras, ventas, almacen, tesorería, etc.)
- Contabilidad (contabilidad integrada, modelos fiscales, etc.)
- CRM (gestión de la relación con los clientes)
- Colaboracion (proyectos, procesos, gestión documental, etc.)
- Dirección (analisis de datos)
- Formacion, Recursos Humanos, Sistema, etc.

Además de los _módulos_, existen _extensiones_ que permiten modificar el comportamiento estandar de los módulos o añadir nuevas funciones.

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

1. En esta página del GIT veremos a la derecha un botón para "Descargar ZIP". Lo descargamos y descomprimimos.

2. Accedemos a Eneboo. En el menú Sistema > Administración pinchamos en "Cargar directorio de módulos"

3. Se abre una ventana para que seleccionemos el directorio de módulos que queremos cargar. Buscamos la carpeta que descomprimimos en el primer paso y seleccionamos la carpeta que contenga el módulo o módulos que queremos cargar.

    * P.ej. para cargar sólo el módulo de TPV seleccionamos la carpeta /ruta-carpeta-descomprimida/facturación/tpv
    * P.ej. para cargar todos los módulos de contabilidad, seleccionamos la carpeta /ruta-carpeta-descomprimida/contabilidad
    * P.ej. si queremos probar todos los módulos disponibles, seleccionamos la carpeta descomprimida

4. Empezará un proceso automático que cargará los nuevos módulos (sabremos que terminó el proceso cuando se repliegue el menú).



## Aplicar extensiones para modificar los módulos de eneboo:

Todos las extensiones de eneboo publicadas se pueden descargar del GIT oficial: https://github.com/eneboo/eneboo-features

Las extensiones se pueden aplicar con las _eneboo-tools_, que se pueden instalar de la siguiente manera:

[describir instalacion de las eneboo-tools]


Una vez hayamos descargado la extensión que queremos aplicar y tengamos instaladas las eneboo-tools en un sistema GNU/Linux, podremos aplicar extensiones de la siguiente manera:

`# eneboo-mergetool folder-patch ruta_parche ruta_código ruta_mezcla`

donde:

* **eneboo-mergetool** es una de las herramientas de eneboo-tools

* **folder-patch** es la opción de eneboo-mergetool que nos permite aplicar parches

* **ruta_parche** es la ruta a una carpeta con el nombre de la extensión que encontraremos dentro de la carpeta _'patches'_ que está dentro de la carpeta de la extensión.

* **ruta_código** es la ruta del código sobre el que queremos aplicar la extensión

* **ruta_mezcla** es la ruta donde queremos que nos coloque el nuevo código con la extensión ya aplicada

