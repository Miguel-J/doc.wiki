###Instalación de Eneboo-Tools:

Para usar las herramientas de Eneboo-Tools se necesita un sistema Linux y, como mínimo, las siguientes dependencias:

- python 2.5
     - sqlite3

- lxml (python-lxml)
     - libxml2
     - libxslt


Para disponer del código actualizado tenemos que clonar el repositorio GIT de proyecto:

https://github.com/gestiweb/eneboo-tools

También podemos descargar el código del siguiente enlace y luego descomprimirlo:

https://github.com/gestiweb/eneboo-tools/archive/master.zip


La instalación recomendada es enlazar los comandos en /usr/local/bin

Hemos creado un Makefile que lo hace automáticamente al lanzar el comando:

`$ sudo make install`

Si se quiere realizar manualmente, se puede hacer del siguiente modo:

`$ sudo ln -s $HOME/git/eneboo-tools/eneboo-mergetool /usr/local/bin/eneboo-mergetool`



###Video Tutoriales de Eneboo-Tools:
* https://www.youtube.com/watch?v=8f6LL8dRZ2s
* https://www.youtube.com/watch?v=tSWC-_fmM2w

###Guías de uso de Eneboo-Tools:
* https://github.com/gestiweb/eneboo-tools/blob/master/README.rst
* https://github.com/gestiweb/eneboo-tools/blob/master/extraer_extensiones.rst