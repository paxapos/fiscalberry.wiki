Primero tenemos que conectar la impresora a la red e ingresar a la pantalla de administración web.
Para ello abrimos el browser de nuestra PC y vamos a la IP **http://192.168.0.253**. El pass por defecto de esta impresora es **0821**.

una vez ingresado podemos ir a la configuracion (Solapa "User Setup") y allí seleccionar el Codepage **PC 858**

![pantalla admin http giant](https://user-images.githubusercontent.com/222193/45922104-91c9df00-be99-11e8-9c69-9abd92c3e8d8.png)


luego en la configuración de nuestro fiscalberry tenemos que poner lo siguiente:

config.ini
```ini
[sam4sgiant100]
marca = EscP
driver = ReceiptDirectJet
host = 192.168.0.253
port = 6100
codepage = cp858
```

notar que esta impresora escucha en el puerto 6100, mientras que el puerto por defecto en fiscalbery es el 9100.
Podemos configurar nuestro fiscalberry para que se conecte con el puerto por defecto dela impresora (como hice en este ejemplo). O modificar el puerto en la impresora, desde la solapa "TCP/IP Setting" de la pantalla de administración.