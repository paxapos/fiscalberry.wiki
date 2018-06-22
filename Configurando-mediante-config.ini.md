**config.ini**: Es el archivo de configuracion, básicamente tiene el dato donde se le deberá indicar el nombre de la impresora como nombre de sección, y luego definir que Comando y Driver se va a utilizar.
El nombre de la impresora va a ser el nombre que busque el servidor cuando reciba el JSON desde el cliente.

```ini
[impresora_fiscal]  
marca = Hasar  
modelo = 715v2
path = /dev/ttyUSB0
driver = Hasar
```

**Valores posibles para marca y modelo**: Los valores posibles los se encuentran en los archivos de comandos **/Comandos/EpsonComandos.py** y **/Comandos/HasarComandos.py**. En ese directorio están todos los soportados. Actualmente los valores posibles de esos dos parámetros son

```ini
marca = Hasar  
modelo = ["615", "715v1", "715v2", "320"]
```


```ini
marca = Epson
modelo = ["tickeadoras", "epsonlx300+", "tm-220-af", "tm-t900fa"]
```

Ademas se le podrá pasar parametros determinados por el constructor del Driver (__init__)
Por ejemplo, si se usa el driver FileDriver, hay que agregar, como configuracion de esa impresora un "path", tal como es requerido en el __init__ de la clase FileDriver.

```ini
[impresora1]  
marca = EscP  
driver = File  
path = /tmp/archivo_salida.txt
```

Mientras que para usar el driver ReceiptDirectJetDriver hay que pasarle el host obligatoriamente, y, opcionalmente port, timeout y codepage.

```ini
[impresora2]  
marca = EscP  
driver = ReceiptDirectJet  
host = 192.168.1.100
```
o, si no quiero usar los valores port, y codepage que vienen por defecto, puedo sobreescribirlos:
```ini
[impresora2]  
marca = EscP  
driver = ReceiptDirectJet  
host = 192.168.1.100  
port = 9012  
codepage=cp866  
```


## Configuración del Servidor de Websockets

```ini
[SERVIDOR]  
puerto = 12000
```


## Drivers disponibles y cómo se configuran?


## Driver _ReceiptDirectJet_
Sirve para impresoras que funcionan en RED, que tienen conexion ethernet.

Variables de configuracion en el config.ini para impresoras con el driver ReceiptDirectJet:

**host** *REQUERIDO Numero Ip o hostname de la impresora receipt (comandera)
**port** default 9100, puerto donde escucha la impresora
**timeout** default 10 segundos por defecto
**codepage** default cp858


Ej:
```ini
[impresora Direct Ject Comandera]  
host = 192.168.1.250
```


## Driver _Dummy_
Es un driver que sirve para testing, cuando no tengo la impresora, puedo usarl el Dummy para no obtener salida alguna.
