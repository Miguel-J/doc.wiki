## Introducción

El Área de Sistema sólo estará disponible usando un motor Eneboo versión dbAdmin)

Aqui se encuentran los módulos que afectan a la base de datos:

## Administración

En este menú podemos encontrar las siguientes herramientas de administración:

**- Cargar Paquete de Módulos:** Permite cargar módulos mediante un paquete .eneboopkg

**- Cargar Módulo:** Permite cargar un módulo mediante su archivo .mod

**- Cargar Directorio de Módulo:** Permite cargar todos los módulos contenidos en el directorio que indiquemos.

**- Recargar último módulo**

**- Reiniciar**

**- Regenerar base de datos**

**- Áreas:** Listado de las diferentes áreas (grupos de módulos).

**- Módulos:** Listado de los módulos cargados.

**- Usuarios:** Listado de usuarios de Eneboo.

**- Grupos:** Listado de grupos de usuarios.

**- Copia de Seguridad**

**- Opciones de comportamiento:** Permite configurar algunas caracteristicas de Eneboo (desactivar la edición con doble-click, los atajos de teclado, la opción de exportar a hoja de cálculo y activar el modo desarrollo).


## Control de acceso

Si instalamos el módulo de control de acceso, tendremos disponible las siguientes herramientas:

**- Usuarios y Grupos:** Son los mismos listados de usuarios y grupos que tenemos disponibles desde el menú administración

**- Listas de control de acceso (ACL):** Permite registrar diferentes listas que controlarán los permisos que los usuarios y grupos tienen sobre los datos. Cada vez que lo necesitemos, podremos cambiar de una lista a otra para modificar de forma rápida los permisos de los usuarios.

Podemos registrar una lista de acceso de la siguiente manera:

1. Antes de nada tenemos que registrar los diferentes usuarios que acceden a Eneboo (con los mismos nombres de los usuarios de la base de datos).

2. A continuación podemos registrar grupos y en cada uno asignar varios usuarios a los que queramos darles los mismos permisos.

3. Por último tenemos que registrar y configurar una lista de acceso.

4. Para activar una lista de acceso solo tenemos que seleccionarla y pulsar el botón _"Instalar"_


[pendiente: incluir texto del manual de ACL de abanq]


## Importación de datos

Si instalamos el módulo de importación de datos, tendremos disponible las siguientes herramientas:

**- Ficheros:** Permite registrar la estructura y localización de los ficheros que usaremos para la importación

**- Esquemas:** Permite registrar la correlación entre los campos de un fichero y los de la tabla de datos que queremos actualizar

**- Importaciones:** Permite registrar diferentes tipos de importación indicando el esquema que debe usar para cada una.


_**Nota:**_ La importación de datos es un proceso delicado, por lo que se aconseja realizar copia de seguridad antes de empezar una importación.