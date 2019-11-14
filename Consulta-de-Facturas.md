## Consulta de facturas ##
Este servicio brinda la posibilidad de consultar las facturas procesadas por braavos. El feature cuenta con paginado (una factura es un item de la página) el cual puede ser manipulado por el consumidor para tratar con una margen de datos acotado. Este páginado está administrado por dos variables:
* limit: cantidad de resultados a visuaizar. Si al request no se pasa un parámetro, este tomará por default el valor máximo de 100.
* offset: si al request no se le pasa este parámetro, este tomará por default el valor 0.
* total (informativo): muestra el total de "paginas" tomando como size de página el valor configurado en el limit.

### Detalle del servicio
URL:

                                                      localhost:8081/invoices

Tipo de request

                                                               GET

Filtros(Query Params): 

                                                      
                                                      user_id: Option[String]
                                                      date_from: Option[String]
                                                      date_to: Option[String]
                                                      limit: Option[Int]
                                                      offset_ Option[Int]

Output: 
 

                                           {
                                             "items": [
                                                       { 
                                                        "user_id": String,
                                                        "period_date": LocalDate,
                                                        "charges": [
                                                              {
                                                                "event_id": String,
                                                                "event_type": String,
                                                                "amount": Double,
                                                                "currency": String,
                                                                "date": String,
                                                                "conversion_factor": Option of {
                                                                        "date": Instant,
                                                                        "value": Double
                                                                },
                                                                "payments": [
                                                                     {
                                                                      "date": Instant,
                                                                      "amount_in_charge": Double,
                                                                      "currency": String,
                                                                      "original_amount": Double,
                                                                      "conversion_factor": null
                                                                     }
                                                                 ]
                                                              }
                                                          ]
                                                       }
                                                      ],
                                               "offset": Int,
                                               "limit": Int,
                                               "total": Int
                                             }
            