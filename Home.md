# ¿Para qué sirve?
Para enviar un JSON (mediante websocket), que fiscalberry lo reciba, lo transforme en un conjunto de comandos compatible con la impresora instalada, conecte con la impresora y responda al websocket con la respuesta que nos envió la impresora.

# ¿Qué es?
Fiscalberry es un servidor de websockets desarrollado en python pensado para que corra en una raspberry-pi (de ahi viene el nombre de este proyecto). **Pero funciona perfectamente en otros sistemas operativos.**
![fiscalberry JSON](http://alevilar.com/uploads/entendiendo%20fiscalberry.jpg)

# ¿Qué impresoras son compatibles?
Fiscalberry tiene drivers desarrollados para conectarse con 2 tipos de impresoras: Fiscales y Receipt.

Impresoras Fiscales compatibles: Hasar y Epson

Impresoras Receipt (de comandas) compatibles: las que soportan ESC/P

Impresoras que se conectan mediante: USB, Serial y ethernet están funcionando.

# ¿Hacia donde vamos?
Nuestra intención es generar un servidor de comunicación IoT. ¿A que nos referimos con esto?, hoy en día tenemos un servidor de impresión, pero queremos que el destino final (el HW) no sea solo una impresora. Sino que pueda ser un sensor, un lector de código de barras, lo que sea.... 

## NEW FEATURE QR de Mercado Pago
Ahora se le puede pasar el QR y lo imprime asi
![ticket example](https://user-images.githubusercontent.com/222193/45922583-7913f600-bea6-11e8-8a6b-bbf57fb3cd34.jpeg)

# Sobre el Repo en Github
En el branch "master" siempre se subirán versiones que consideramos estables. Pero que tienen un testeo mínimo. 
Las versiones del release son completamente estables y súper probadas.


¡Si querés colaborar, sumate al proyecto y logremos que todas las impresoras sean compatibles!
