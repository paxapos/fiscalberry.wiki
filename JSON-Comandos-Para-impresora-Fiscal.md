# **Listado de comandos fiscales**
***

# dailyClose

Realiza el cierre fiscal. Acepta como parámetro el tipo de cierre (X o Z) y si no se le pasa parámetro realiza el cierre X. Devuelve un JSON con el número de comprobante y los montos (monto neto, IVA del neto, nota de crédito neto e IVA de la nota de crédito).

`//JSON que se envía al servidor desde el cliente según el tipo de cierre:`

``{``

  ``"dailyClose": "Z"``

``}``

``{``

  ``"dailyClose": "X"``

``}``

`//JSON que recibe el cliente como respuesta:`

**{**  
  _**RESERVADO_SIEMPRE_CERO**_: "0" (Integer)  
  _**cant_doc_fiscales**_: "0" (Integer)  
  _**cant_doc_fiscales_a_emitidos**_: "0" (Integer)  
  _**cant_doc_fiscales_bc_emitidos**_: "0" (Integer)  
  _**cant_doc_fiscales_cancelados**_: "0" (Integer)  
  _**cant_doc_nofiscales**_: "1" (Integer)  
  _**cant_doc_nofiscales_homologados**_: "0" (Integer)  
  _**cant_nc_a_fiscales_a_emitidos**_: "0" (Integer)  
  _**cant_nc_bc_emitidos**_: "0" (Integer)  
  _**cant_nc_canceladas**_: "0" (Integer)  
  _**monto_credito_nc**_: "0.00" (Float)  
  _**monto_imp_internos**_: "0.00" (Float)  
  _**monto_imp_internos_nc**_: "0.00" (Float)  
  _**monto_iva_doc_fiscal**_: "0.00" (Float)  
  _**monto_iva_nc**_: "0.00" (Float)  
  _**monto_iva_no_inscripto**_: "0.00" (Float)  
  _**monto_iva_no_inscripto_nc**_: "0.00" (Float)  
  _**monto_percepciones**_: "0.00" (Float)  
  _**monto_percepciones_nc**_: "0.00" (Float)  
  _**monto_ventas_doc_fiscal**_: "0.00"(Float)  
  _**status_fiscal**_: "0600" (Hexadecimal)  
  _**status_impresora**_: "C080" (Hexadecimal)  
  _**ultima_nc_a**_: "30" (Integer)  
  _**ultima_nc_b**_: "327" (Integer)  
  _**ultimo_doc_a**_: "2262" (Integer)  
  _**ultimo_doc_b**_: "66733" (Integer)  
  _**ultimo_remito**_: "0" (Integer)  
  _**zeta_numero**_: "1" (Integer)  
**}**  
***

* 'setHeader' --> 
Setea el encabezado del ticket
Se le debe pasar una Lista con los renglones a colocar donde cada item es un renglon []

* 'setTrailer' -->
Setea el pie de pagina
Se le debe pasar una Lista con los renglones a colocar donde cada item es un renglon []

* 'openDrawer' --> Abre caja registradora, no parametros

* 'getlastNumber' --> Devuelve el último número de comprobante

* 'cancelDocument' --> Se cancela documento en curso, no parametros

* 'printTicket' --> Imprime el ticket, se le deben pasar parametros como, el encabezado, items, pagos que son 
                    listas [], addAdditional, setHeader, setTrailer. Devuelve lo que _cerrarComprobante() a su 
                    vez devolvio.