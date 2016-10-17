# ¿Para qué sirve?
Para enviar un JSON (mediante websocket), que fiscalberry lo reciba, lo transforme en un conjunto de comandos compatible con la impresora instalada, conecte con la impresora y responda al websocket con la respuesta que nos envió la impresora.

# ¿Qué es?
Fiscalberry es un servidor de websockets desarrollado en python pensado para que corra en una raspberry-pi (de ahi viene el nombre de este proyecto). **Pero funciona perfectamente en otros sistemas operativos.**
![fiscalberry JSON](http://alevilar.com/uploads/entendiendo%20fiscalberry.jpg)

# ¿Qué impresoras son compatibles?
Fiscalberry tiene drivers desarrollados para conectarse con 2 tipos de impresoras: Fiscales y Receipt.
Impresoras Fiscales compatibles: Hasar y Epson
Impresoras Receipt (de comandas) compatibles: las que soportan ESC/P (solo testeadas con impresoras que funcionan en Red, marca Bematech MP4000, pero debería funcionar con el resto sin problemas)


# Sobre el Repo en Github
En el branch "master" siempre se subirán versiones estables. Pero es bueno que sepan que la API de JSON estará en constantes cambios y mejoras hasta alcanzar la primer versión estable.

En esta wiki intentaré mejorar la documentación explicando el protocolo JSON utilizado para comunicar tu desarrollo a cualquier impresora fiscal soportada.


¡Si querés colaborar, sumate al proyecto y hagamos que todas las impresoras sean compatibles!
