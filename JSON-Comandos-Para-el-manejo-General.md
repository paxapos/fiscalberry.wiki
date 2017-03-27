Aca irian los comandos generales.

* 'powerOff' --> Apaga la maquina, no se requieren de parametros extra y no devuelve nada a menos que algo haya 
                 salido mal.

* 'osReboot' --> Reinicia la maquina, en cuanto a lo demas lo mismo que a powerOff.

* 'getStatus' --> Devuelve configuracion actual del server, no requiere de parametros extra.

* 'restart' --> Reinicia el servicio de fiscalberry, devuelve la accion ejecutada, no requiere de parametros.

* 'getAvaliablePrinters' --> Se devuelven las impresoras configuradas en el config.ini, no parametros.

* 'configure' --> Configura nuevas impresoras en config.ini, devuelve la accion realizada y requiere de 
                  parametros adicionales, como es el nombre de la impresora y parametros relacionados con la 
                  misma.

* 'serviceStatus' --> Devuelve el estado actual del servicio de fiscalberry en un JSON, no se requieren de 
                      parametros extra.

* 'serviceStop' --> Apaga el servicio de fiscalberry, devuelve lo que la accion devolvio.

* 'serviceStart' --> Lo mismo que 'serviceStop', pero en este caso arrancando el servicio. 