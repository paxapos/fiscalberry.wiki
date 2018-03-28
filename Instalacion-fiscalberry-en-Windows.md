## Paso nr 1: 

Descargamos fiscalberry en la carpeta que deseemos, lo bajamos de aqui: https://github.com/paxapos/fiscalberry/archive/master.zip

## Paso nr 2: 

Editamos config.ini.install a config.ini y lo abrimos; modificamos el path que viene por defecto para la IMPRESORA_FISCAL:
path = /tmp/respuestas.txt -> path = respuestas.txt


## Paso nr 3: 

Se tiene que tener descargado python en su version 2.7, lo bajamos de aqui: https://www.python.org/ftp/python/2.7.13/python-2.7.13.msi

## Paso nr 4: 

Se tiene que tener descargado nmap para windows; lo bajamos de aqui y lo instalamos: https://nmap.org/dist/nmap-7.50-setup.exe

## Paso nr 5: 

Una vez tengamos el python instalado necesitamos instalar las dependencias, abrimos en ejecutar la cmd y tecleamos los siguentes comandos uno por uno: 

        pip install pyutf8
        pip install pyserial
        pip install tornado
        pip install python-nmap
        pip install python-escpos
        pip install requests
        pip install PyJWT

## Paso nr 6:

Abrir archivo logging.ini que esta dentro de la carpeta de fiscalberry.
En las secciones `[handler_fileHandler]` y `[handler_rotatingFileHandler]` en el parametro args cambiarlo de la siguiente manera:
args=('/tmp/fiscalberry.log','a') -> args=('fiscalberry.txt','a')

args=('/tmp/rotatingfile.log',) -> args=('rotatingfile.log', 'a')

## Paso nr 7: 

Añadimos un icono de autorranque para que fiscalberry se ejecute al inicio de windows como un servicio, en esta direccion que teclearemos en "buscar" 

"%appdata%\Microsoft\Windows\Start Menu\Programs\Startup" 

y le configuramos el destino al archivo start_windows.bat en donde tengamos nuestra carpeta de fiscalberry.

PD: El archivo start_windows.bat contiene unicamente dos lineas de codigo las cuales son: 
![](https://image.prntscr.com/image/-WtM1ou2RKqGaZkhqy_SOw.png)