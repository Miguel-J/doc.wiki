Eneboo-Reports es una extensión de Eneboo que añade un visor interno de informes que usa plantillas Jasper (.jrxml) y que puede sustituir o complementar al viejo sistema de informes oficial (que usa los .kut)


Para usar Eneboo-Reports necesitamos lo siguiente:

1. Aplicar a nuestro código las extensiones 'ext9002-jasper_plugin' y 'ext1058-jplugin_plus' y volver a cargar los módulos.
1. Tener acceso a la librería .jar
1. Plantillas .jrxml para cada informe que se quiera generar con eneboo-reports
1. Instalar Java SDK (javac es necesario para "compilar" los reportes).
1. Configurar eneboo-reports


# Aplicar las extensiones:

1. Descargar ext9002 y ext1058 de github.
2. Ejecutar los siguientes comandos:
- parcheamos con la ext9002
`# eneboo-mergetool folder-patch ext9002-jasper_plugin original parcheado9002`
- parcheamos con ext1058 la version ya parcheada con ext9002
`# eneboo-mergetool folder-patch ext1058-jplugin_plus parcheado9002 final`
3. En eneboo, cargamos los módulos de la carpeta "final" que acabamos de generar

# Paquete de módulos de Eneboo Standar

Hay disponible un paquete standar que ya tiene incluidas las siguientes extensiones:

+ext9002-jasper_plugin
+ext1058-jplugin_plus
+ext9049-sepa_19b2b 

www.eneboo.org/pub/contrib/2.4.5.1-rc7/prj0001-standard-2015_06_25.eneboopkg


# Enlaces:

https://github.com/eneboo/eneboo-reports
https://github.com/eneboo/reports4eneboo-reports