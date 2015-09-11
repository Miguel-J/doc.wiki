# Configuración inicial

Antes de iniciar el trabajo con Eneboo debemos configurar una serie de datos necesarios para su funcionamiento:

- Almacenes
- Formas de pago
- Serie y ejercicio de facturación
- Fichas de clientes y proveedores
- Artículos
- Datos de la empresa



## Almacenes

Los almacenes sirven para controlar el stock de los artículos. Es posible controlar el stock independiente en varias localizaciones. Las compras y las ventas afectan al stock de un almacén en concreto. En las fichas de artículos podemos consultar el stock actual en cada almacén.

Podemos registrar todos los que necesitemos:

1. Abrimos la opción de menú _Área de Facturación > Almacén > Almacenes_.
2. Pulsamos el botón _Insertar Registro_.
3. Indicamos al menos un nombre para el almacén. También podemos registrar datos de dirección y contacto de ese almacén.



## Formas de pago

Para generar documentos de compra o venta, necesitaremos indicar una forma de pago. Podemos registrar todas las que necesitemos:

1. Abrimos la opción de menú _Área de Facturación > Principal > Formas de pago_.
2. Indicamos un código y la descripción de la forma de pago.
3. Insertamos cada plazo de la forma de pago, indicando para cada uno el número de días aplazados y el % del importe.



## Serie y ejercicio de facturación

Para generar documentos de compra o venta, necesitaremos indicar una serie y un ejercicio de facturación para el documento. Podemos registrar todos los que necesitemos:

#### Series
1. Abrimos la opción de menú _Área de Facturación > Principal > Series de facturación_.
2. Indicamos un código y la descripción de la serie.
3. Marcamos la casilla correspondiente si la serie es sin IVA.
4. Si es necesario, indicamos el % de I.R.P.F. y la cuenta de ventas para contabilidad.

#### Ejercicios:
1. Abrimos la opción de menú _Área de Facturación > Principal > Ejercicios Fiscales_.
2. Indicamos un código y la descripción del ejercicio.
3. Indicamos las fechas de inicio y fin del ejercicio.
4. Registramos las series que se podrán usar en ese ejercicio.


## Fichas de clientes y proveedores

#### Clientes:
1. Abrimos la opción de menú _Área de Facturación > Principal > Clientes_.

#### Proveedores:
1. Abrimos la opción de menú _Área de Facturación > Principal > Proveedores_.


## Artículos

Podemos registrar todos los artículos que necesitemos abriendo una ficha para cada uno:

1. Abrimos la opción de menú _Área de Facturación > Almacén > Artículos_.
2. Pulsamos el botón _Insertar Registro_.
3. Indicamos datos del artículo.

Notas: Es posible hacer una importación masiva de referencias de artículos con el módulo de importación de datos. 


## Registrar los datos de la empresa

1. Abrimos la opción de menú _Área de Facturación > Principal > Empresa_.
2. En la pestaña "General" sustituimos los datos que aparecen por los de nuestra empresa.
3. En la pestaña "Valores por defecto" podemos indicar la divisa, forma de pago, almacén y serie de facturación que se usarán por defecto. También podemos configurar si queremos aplicar recargo de equivalencia, contabilidad integrada, control de stock desde pedidos o permitir referencias obsoletas.
4. En la pestaña "Conf. local" podemos indicar navegador, cliente de correo y ruta para los documentos temporales (se puede dejar sin configurar).








# Cómo crear una factura de venta

En esta sección veremos cómo crear una factura de venta para un cliente en unos pocos y sencillos pasos.

1. Hacemos doble clic en la opción de menú _Area de Facturación -> Facturación -> Facturas_ (el icono verde).
1. Pulsamos en el botón _Insertar registro (A)_.
![Botón insertar registro](https://raw.githubusercontent.com/eneboo/doc/master/images/standard/btn_insertar_registro.png)
1. Para seleccionar un cliente, pulsamos el botón con el icono de la lupa que hay a la derecha de _Cliente_. Aparecerá la lista de clientes. Pulsamos de nuevo _Insertar registro (A)_. Aparecerá una ficha de cliente vacía.
1. Rellenamos al menos los campos obligatorios (marcados con asterisco).
1. Para rellenar la dirección de facturación, pulsamos el botón _Insertar_, rellenamos los campos y pulsamos el botón _Aceptar los cambios y cerrar formulario (F10)_ (el que está en la parte inferior derecha de la pantalla con un icono de un aspa verde).
![Editar direcciones de clientes](https://raw.githubusercontent.com/eneboo/doc/master/images/standard/editar_direcciones_clientes.png)
1. Para meter cada línea de factura pulsamos el botón _Insertar registro (A)_ que parece bajo la etiqueta _Líneas_. Podemos insertar nuevas líneas seleccionando un artículo previamente creado o sin seleccionar artículo. En este apartado usaremos la segunda forma por ser más inmediata.
1. Rellenamos el campo _Descripción_ con una línea o más líneas de texto.
1. Seleccionamos el tipo de _I.V.A._ pulsando el botón de la lupa que hay junto a esa etiqueta.
1. Rellenamos _Cantidad_ y _Precio unidad_. El campo _Importe_ será calculado de forma automática.
![Editar líneas de facturas de clientes](https://raw.githubusercontent.com/eneboo/doc/master/images/standard/editar_lineas_facturas_clientes.png)
1. Pulsamos el botón _Aceptar los cambios y cerrar formulario (F10)_.
1. Repetimos los pasos anteriores para insertar nuevas líneas tantas veces como deseemos.
1. Imprimimos la factura pulsando el botón _Imprimir tabla (I)_.
![Impresión de factura de cliente](https://raw.githubusercontent.com/eneboo/doc/master/images/standard/impresion_factura_cliente.png)


# Cómo introducir una factura de compra

Veremos cómo introducir una factura de compra.

1. Hacemos doble clic en la opción de menú *Area de Facturación -> Facturación -> Facturas* (el icono rosa, el que está más abajo de los dos).
1. Pulsamos en el botón *Insertar registro (A)*.
![Botón de instertar registro](https://raw.githubusercontent.com/eneboo/doc/master/images/standard/btn_insertar_registro.png)
1. Para seleccionar un proveedor, pulsamos el botón con el icono de la lupa que hay a la derecha de _Proveedor_. Aparecerá la lista de proveedores. Pulsamos de nuevo _Insertar registro (A)_. Aparecerá una ficha de proveedor vacía.
1. Rellenamos al menos los campos obligatorios (marcados con asterisco).
1. Para rellenar la dirección de facturación, pulsamos el botón _Insertar_, rellenamos los campos y pulsamos el botón _Aceptar los cambios y cerrar formulario (F10)_ (el que está en la parte inferior derecha de la pantalla con un icono de un aspa verde).
