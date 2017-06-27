1r paso: descargamos fiscalberry en el lugar que deseemos, lo bajamos de aqui: https://github.com/paxapos/fiscalberry/archive/master.zip

2r paso: editamos config.ini.install a config.ini y lo abrimos, modificamos esta linea: path = /tmp/respuestas.txt ![](https://image.prntscr.com/image/3dW5iI5gRZuUVXgKrS94Jw.png) a path = C:\respuestas.txt ![](https://image.prntscr.com/image/GcDm2jFVQm6kjQsaCscDDw.png) y se configuran los campos respectivos de las impresoras.

3r paso: se tiene que descargar python en su version 2.7, lo bajamos de aqui: https://www.python.org/ftp/python/2.7.13/python-2.7.13.msi

4r paso: se descarga nmap para windows de aqui y se instala: https://nmap.org/dist/nmap-7.50-setup.exe

5r paso: se instalan las dependencias: 
   comandos: pip install pyutf8, pip install pyserial, pip install tornado, install python-nmap, pip install python-escpos

6r paso: añadimos un icono de autorranque en %appdata%\Microsoft\Windows\Start Menu\Programs\Startup y le configuramos el destino en donde descargamos nuestra carpeta de fiscalberry al archivo start_windows.bat.