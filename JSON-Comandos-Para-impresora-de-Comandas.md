Actualmente la impresion de comandas esta bastante definida para ser utilizada en el rubro gastronómico. Habria que repensar o generar mas Traductores, que permitan formatear de forma distinta las impresiones generadas para Comanderas o Receipt Printers.


# Listado de Comandos

* 'printRemito' --> Imprime un Remito, comando de accion valido solo para Comandos de Receipt, la funcion acepta 
                    un **kwargs que es una lista de diccionarios.

* 'printComanda' --> Imprime una Comanda, comando de accion valido solo para Comandos de Receipt, los parametros 
                     aceptados son, comanda, setHeader que por defecto = None y setTrailer que por defecto es = 
                     None.
* 'printPedido' --> Imprime un pedido de compras de mercadería.

* 'printTexto' --> Imprime texto libre, que ha de ser pasado mediante el parametro 'texto'


## Ejemplo de Print Remito:
```json
{
	"printRemito": {
		"qr": "UN_QR_CODE",
		"barcode": "7790000000000", 
		"qr-mercadopago": "XXXXXXcom.mercadolibre0139https://mpago.la/s/qr/XXXX/CLIENT_CODE",
		"encabezado": {
			"tipo_cbte": "T"
		},
		"items": [{
			"alic_iva": "21",
			"qty": 1,
			"ds": "Agua Gasificada",
			"importe": 55
		}],
		"setTrailer": [" ", "Mozo: Carlos", "Mesa: 1", " "]
	},
	"printerName": "comandera"
}
```

## Ejemplo JSON PrintComanda:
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

## Ejemplo JSON para printPedido:
```
{
	"printPedido": {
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

## Ejemplo JSON PrintComanda:
```json
{
    "printTexto":{
        "texto": "aca puede ir una cadena de texto enorme.\nSaltos de página son permitidos."
    }
}
```


* 'setHeader' --> Setea el encabezado del ticket
                  Se le debe pasar una Lista con los renglones a colocar donde cada item es un renglon []

* 'setTrailer' --> Setea el pie de pagina
                   Se le debe pasar una Lista con los renglones a colocar donde cada item es un renglon []

Las siguientes son opciones válidas únicamente en PrintRemito

* 'qr-mercadolibre' --> Es el string del código QR  que te da Mercado Pago para el comercio

* 'qr' --> Imprime lo que sea, en formato QR.

* 'barcode' --> Imprime en formato EAN-13. Asegurar pasar un numero válido.


## Ejemplo JSON printFacturaElectronica:
```json
{
    "printTexto":{
        "texto": "aca puede ir una cadena de texto enorme.\nSaltos de página son permitidos."
    }
}
```


* 'setHeader' --> Setea el encabezado del ticket
                  Se le debe pasar una Lista con los renglones a colocar donde cada item es un renglon []

* 'setTrailer' --> Setea el pie de pagina
                   Se le debe pasar una Lista con los renglones a colocar donde cada item es un renglon []

Las siguientes son opciones válidas únicamente en PrintRemito

* 'qr-mercadolibre' --> Es el string del código QR  que te da Mercado Pago para el comercio

* 'qr' --> Imprime lo que sea, en formato QR.

* 'barcode' --> Imprime en formato EAN-13. Asegurar pasar un numero válido.
