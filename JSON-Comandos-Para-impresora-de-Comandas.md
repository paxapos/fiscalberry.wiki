Actualmente la impresion de comandas esta bastante definida para ser utilizada en el rubro gastronómico. Habria que repensar o generar mas Traductores, que permitan formatear de forma distinta las impresiones generadas para Comanderas o Receipt Printers.


# Listado de Comandos

* 'printRemito' --> Imprime un Remito, comando de accion valido solo para Comandos de Receipt, la funcion acepta 
                    un **kwargs que es una lista de diccionarios.

* 'printComanda' --> Imprime una Comanda, comando de accion valido solo para Comandos de Receipt, los parametros 
                     aceptados son, comanda, setHeader que por defecto = None y setTrailer que por defecto es = 
                     None.

`// Ejemplo JSON PrintComanda:
```json
{

"printComanda":{

"comanda":{

"id":"123", "platos":[{

"cant":1,"nombre":"blblabla"}]

}, "setTrailer":[

"","MOZO: mozo1","MESA: asad",""]},

"printerName":"IMPRESORA_RED"

}`
```
* 'printTexto' --> Imprime texto libre, que ha de ser pasado mediante el parametro 'texto'

* 'setHeader' --> Setea el encabezado del ticket
                  Se le debe pasar una Lista con los renglones a colocar donde cada item es un renglon []

* 'setTrailer' --> Setea el pie de pagina
                   Se le debe pasar una Lista con los renglones a colocar donde cada item es un renglon []