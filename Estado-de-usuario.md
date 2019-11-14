## Estado de Usuario ##
Este servicio brinda un resumen de las facturas de un usuario; este resumen incluye, el total de cargos, total de pagos y diferencia entre ambos.

### Detalle del servicio 
URL: 
                                                                                  
                                                   localhost:8081/invoices/summary


Request type:                                                                     
                                                               
                                                                 GET

Filtros(Query Params):
 
                                                    "user_id": String                
                                                    "date_from": Option[String] -> "yyyy-MM-dd"
                                                    "date_to": Option[String] -> "yyyy-MM-dd"

Output:

                                                    {
                                                        "user_id": String,
                                                        "total_charges": Double,
                                                        "total_payments": Double,
                                                        "total": Double
                                                     }