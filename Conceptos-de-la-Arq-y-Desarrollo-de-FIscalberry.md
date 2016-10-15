# Estructura del proyecto
Carpetas, archivos y el significado de su contenido


**Comandos**: En esta carpeta se encuentran definidos todos los comandos disponibles para las marcas de las impresoras compatibles. En estos archivos se habla el idioma de la impresora. 
Por lo tantom, por ejemplo, si quiero agregar una impresora marca "StartX" será necesario crear un archivo de comandos en esta carpeta llamado StartXComando y escribir alli cada comandos soportado por esa fiscal.

**Drivers**: Aqui están los conectores al hardware. Entonces aca dependerá de la marca de la impresora, el tipo de conector (serial, ethernet) y el output del comando. O sea, una vez generado el comando, ¿a donde hay que mandarlo?, y ¿que respuesta debo esperar? bueno, para ello están los drivers.

**Traductores**: En esta carpeta esta la logica para convertir un JSON a un Comando especifico. Los traductores son los que unen los comandos recibidos con la Clase Comando correspondiente segun la impresora. Basicamente hay 2 tipos de traductores: aquellos que sirven para impresoras fiscales, y otro que sirve para impresoras de Comandas. El traductor tiene una relacion con el formato o diseño de como saldran las impresiones. 
En el caso de una impresora fiscal, no hay mucho diseño que se pueda retocar, dado que la fiscal no lo permite. Pero en el caso de las impresoras de comandas, probablemente sea necesario retocar este archivo o generar nuevos Traductores que permitan a usted modificar el diseño de la impresión.

**config.ini**: Es el archivo de configuracion, básicamente tiene el dato donde se le deberá indicar el nombre de la impresora como nombre de sección, y luego definir que Comando y Driver se va a utilizar. 
Ademas se le podrá pasar parametros determinados por el constructor del Driver (__init__)
Por ejemplo, si se usa el driver FileDriver, hay que agregar, como configuracion de esa impresora un "path", tal como es requerido en el __init__ de la clase FileDriver.

```ini
[impresora1]  
marca = EscP  
driver = File  
path = /tmp/archivo_salida.txt
```


Mientras que para usar el driver ReceiptDirectJetDriver hay que pasarle el host obligatoriamente, y, opcionalmente port,timeout y codepage.

```ini
[impresora2]  
marca = EscP  
driver = ReceiptDirectJet  
host = 192.168.1.100
```
o
```ini
[impresora2]  
marca = EscP  
driver = ReceiptDirectJet  
host = 192.168.1.100  
port = 9012  
codepage=cp866  
```

**server.py**: este archivo es el encargado de instanciar un servidor de websockets (usando tornado), se conecta con las impresoras configuradas en el archivo config.ini

en el archivo config.ini se puede modificar el puerto de escucha del servidor que, por defecto, usa el puerto 12000

```ini
[SERVIDOR]  
puerto = 12000
```


**fiscalberry-server-rc**:  Este hace que el server.py se convierta en un servicio de linux para ejecutar en background. Antes de instalarlo es necesario modificarle la linea donde se especifica el path en donde esta instalado el proyecto: _DIR=/insertPATHHERE_ deberá ingresar el path correcto ( en el ultimo "/") EJ: _DIR=/home/USER/fiscalberry_

Ejemplo de instalación como servicio en Ubuntu:
```bash
sudo cp fiscalberry-server-rc  /etc/init.d/  
update-rc.d fiscalberry-server-rc defaults
```

listo, ya lo podemos detener o inistar usando

```sh
sudo service fiscalberry-server-rc stop
sudo service fiscalberry-server-rc start
sudo service fiscalberry-server-rc restart
```

