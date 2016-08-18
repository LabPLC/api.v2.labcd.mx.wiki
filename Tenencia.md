**Este servicio web es relacionado al impuesto de [Tenencia](http://www.finanzas.df.gob.mx/formato_lc/lc_new/tenencia/calculo/) en la Ciudad de México.**
## **Descripción**

**URL:/getOwnershipTaxDebts/** + placa

___
### Método
**GET**
### Párametros

* **placa** - (string)

**Descripción:** Debe ser una placa válida de la Ciudad de México. La petición se hace en **mayúsculas** sin espacios ni guiones. 

Ejemplo: **123ABC**

___
### Respuesta

* **placa_response** - (string)

**Descripción:** Placa de la cual se está haciendo la consulta.

Ejemplo: **123ABC**
___
* **tiene_adeudos** - (string)

**Descripción:** Estatus de adeudo de la placa.
- Tipos de respuesta
  - **0**: La placa **NO** tiene adeudo.
  - **1**: La placa tiene adeudo.

___
* **adeudos** - (string)

**Descripción:** Años registrados como adeudo en el registro de la placa.

Ejemplo: **2014,2015,2016**

___
* **external_server_respose** - (integer)
**Descripción:** Código de estado del servidor de la Secretaría de Finanzas.
Para más información consultar el estándar [HTTP - RFC 2616](https://es.wikipedia.org/wiki/Anexo:C%C3%B3digos_de_estado_HTTP)

___

## Ejemplo de respuesta:

**Respuesta con adeudo:**
```json
{
 "external_server_response": "200",
 "placa_response": "111AAA",
 "tiene_adeudos": "1",
 "adeudos": "2008,2009,2010,2011,2012,2013,2014,2015,2016",
 "kind": "vehicles#resourcesItem",
 "etag": "\"Bgiiw6thFzdvyJcmZA8qiI7De_8/7Ws6ayEZU5Io-GgeRTeglQgTC-c\""
}
```

**Respuesta sin adeudo:**
```json
{
 "external_server_response": "200",
 "placa_response": "123ABC",
 "tiene_adeudos": "0",
 "kind": "vehicles#resourcesItem",
 "etag": "\"Bgiiw6thFzdvyJcmZA8qiI7De_8/dPvuDT6lq9oib_2dVCsrlo0JL6E\""
}
```

**Respuesta con error:**
```json
{
 "external_server_response": "504",
 "kind": "vehicles#resourcesItem",
 "etag": "\"Bgiiw6thFzdvyJcmZA8qiI7De_8/dPvuDT6lq9oib_2dVCsrlo0JL6E\""
}
```





___
Este servicio fue creado gracias a la [Secretaría de Finanzas de la Ciudad de México](http://www.finanzas.cdmx.gob.mx/).

Para cualquier duda relacionada a la información accede a la siguiente [liga](http://data.finanzas.cdmx.gob.mx/ssac/).

