Actualmente la impresion de comandas esta bastante definida para ser utilizada en el rubro gastronómico. Habria que repensar o generar mas Traductores, que permitan formatear de forma distinta las impresiones generadas para Comanderas o Receipt Printers.


# Listado de Comandos

* 'printRemito' --> Imprime un Remito, comando de accion valido solo para Comandos de Receipt, la funcion acepta 
                    un **kwargs que es una lista de diccionarios.

* 'printComanda' --> Imprime una Comanda, comando de accion valido solo para Comandos de Receipt, los parametros 
                     aceptados son, comanda, setHeader que por defecto = None y setTrailer que por defecto es = 
                     None.

Ejemplo JSON PrintComanda:
```json
{

"printComanda":{

"comanda":{

"id":"123", "platos":[{

"cant":1,"nombre":"blblabla"}]

}, "setTrailer":[

"","MOZO: mozo1","MESA: asad",""]},

"printerName":"IMPRESORA_RED"

}
```
* 'printTexto' --> Imprime texto libre, que ha de ser pasado mediante el parametro 'texto'

* 'setHeader' --> Setea el encabezado del ticket
                  Se le debe pasar una Lista con los renglones a colocar donde cada item es un renglon []

* 'setTrailer' --> Setea el pie de pagina
                   Se le debe pasar una Lista con los renglones a colocar donde cada item es un renglon []

* 'qr-mercadolibre' --> Es el string del código QR  que te da Mercado Pago para el comercio

* 'qr' --> Imprime lo que sea, en formato QR.

* 'barcode' --> Imprime en formato EAN-13. Asegurar pasar un numero válido.

* 'printPedido' --> Imprime un pedido de compras de mercadería.
Ejemplo JSON para printPedido:
```
{
	"printPedido": {
                "qr-mercadolibre": "STRING-QR-ML",
                "qr": "STRING QR GENERICO",
                "barcode": "7790000000000",
                "encabezado": {
                                "nombre_proveedor": "El Verdulero X"
                                "pedido_recepcionado": 0 //en caso de ir en 1, imprimirá un párrafo avisando de que dicho pedido ya ha sido recepcionado.
                },
		"items": [{
				"ds": "naranja",
				"qty": 5,
				"unidad_de_medida": "Kilo",
				"importe": 74.29,
				"observacion": "esta es la primer fila"
			},
			{
				"ds": "manzana",
				"qty": 2,
				"unidad_de_medida": "Cajones",
				"importe": 125.15,
				"observacion": "esta es la segunda fila"
			}
		]
	},
	"printerName": "IMPRESORA_RED"
}
```