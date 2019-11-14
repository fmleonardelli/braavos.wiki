Este servicio, brinda la posibilidad de que un consumidor informe de un pago. Actualmente existen dos versiones del servicio que tienen la misma funcionalidad, solo que el v1 está de forma sincrónica y la nueva versión no. Por este motivo se recomienda a nuevos clientes que se utilice la segunda versión ya que el servicio v1 se marcó deprecado y en próximas releases no se encontrá disponible.

### Detalle del servicio 
URL: 
                                                                                  
                                                   http://localhost:8081/payments/v1
                                                   http://localhost:8081/payments


Request type:                                                                     
                                                               
                                                                 POST

Body:
 
                                                    userId: String
                                                    currency: String
                                                    amount: Double