**config.ini**: Es el archivo de configuracion, básicamente tiene el dato donde se le deberá indicar el nombre de la impresora como nombre de sección, y luego definir que Comando y Driver se va a utilizar. 

```ini
[impresora_fiscal]  
marca = Hasar  
modelo = 715v2
path = /dev/ttyUSB0
driver = Hasar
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