# Respuesta de la AEAT

`sendInvoice` y `sendAnnulment` devuelven un `Map<String, Object>`. Hay tres resultados distintos:

| Resultado | Cómo reconocerlo |
|---|---|
| **Error sin respuesta de la AEAT** | `status = "error"`. `message` dice por qué: validación local (`validation_errors`), comunicación, certificado o cabecera (por ejemplo el código 4116). |
| **Aceptado** | `status = "success"` y `aeat_status` `Correcto` o `ParcialmenteCorrecto`. |
| **Rechazado** | `status = "success"` y `aeat_status = "Incorrecto"`. El motivo está en `aeat_error_code`, `aeat_error_message` y `aeat_record_errors`. |

En modo NO VERI\*FACTU (`submittedToAeat = false`) no hay respuesta de la AEAT: el registro se genera, se encadena y se firma localmente (`signedXml`).

## Claves

| Clave | Contenido |
|---|---|
| `status` | `success` o `error` |
| `message` | Descripción del error (solo con `status=error`) |
| `timeout` | `true` si se agotó el tiempo de espera de la llamada a la AEAT (solo con `status=error`): el registro pudo llegar a registrarse, reenvíalo sin cambios |
| `generation_timestamp_warning` | Texto con el aviso si la fecha de generación se aleja más de 240 s de la hora actual al remitir: la AEAT acepta el registro con errores (código 2004) |
| `validation_errors` | Lista de errores de la validación local (solo si falló) |
| `aeat_status` | `Correcto`, `ParcialmenteCorrecto`, `Incorrecto` (o `NoRemitido` en NO VERI\*FACTU) |
| `csv`, `hash`, `hashInput`, `number`, `date`, `timestamp`, `submittedToAeat`, `signedXml` | Como en versiones anteriores |
| `aeat_error_code` / `aeat_error_message` | Código y descripción de error del primer registro que lo tenga |
| `aeat_record_status` | Estado del primer registro (`Correcto`, `AceptadoConErrores`, `Incorrecto`) |
| `aeat_record_errors` | Detalle por registro: `recordStatus`, `errorCode`, `errorMessage`, `operation`, `invoiceId` (`issuerNif`, `number`, `date`) y `duplicate` si lo hay |
| `aeat_submission_wait` | Tiempo de espera entre envíos indicado por la AEAT |
| `aeat_presenter_nif` | NIF del presentador |
| `aeat_message` | Resumen en una línea: `Codigo[<código>].<descripción>` |

Las claves `aeat_*` están siempre presentes (con `null`, lista vacía o cadena vacía si no hay dato).

## Encadenar con el último registro aceptado

Un registro rechazado por la AEAT no existe en su sistema. En las pruebas contra la preproducción de la AEAT, un registro rechazado, corregido y reenviado, encadenado con el último registro **aceptado**, fue aceptado. La normativa habla del "último registro de facturación generado" (Orden HAC/1177/2024, art. 7), así que si tu caso es distinto contrástalo con la AEAT. Pasa como `previous` solo respuestas aceptadas (o generadas en NO VERI\*FACTU); si el último fue rechazado o dio error, vuelve a pasar el último aceptado:

```java
Map<String, Object> previous = ResponseHandlingExample.isChainable(lastResponse) ? lastResponse : lastAccepted;
```

Una **anulación** rechazada tampoco es un eslabón: el alta sigue vigente en la AEAT.

## Errores frecuentes

| Código | Significado | Qué revisar |
|---|---|---|
| 4116 | Formato de NIF incorrecto en `ObligadoEmision` | NIF y razón social del emisor |
| 1244 | `FechaHoraHusoGenRegistro` con formato incorrecto | Resuelto desde 1.3.3 (ISO 8601 sin fracción) |

## Registro duplicado

Si la AEAT ya tiene un registro con el mismo identificador de factura (emisor, número y fecha), rechaza el nuevo como duplicado y lo indica en `aeat_record_errors[n].duplicate`: `requestId` (la petición que lo registró), `recordStatus` (`Correcta`, `AceptadaConErrores` o `Anulada`), `errorCode` y `errorMessage`. Un reenvío tras un fallo de comunicación con la misma fecha de generación (`setGenerationTimestamp`, ver [Encadenamiento y hash](Encadenamiento-y-Hash)) y los mismos datos produce el mismo registro y la misma huella. La AEAT decide la duplicidad por el identificador de la factura (emisor, número y fecha), no por la huella, y no devuelve la huella del registro almacenado: un duplicado `Correcta` te dice que existe un registro con ese identificador, no que sea idéntico al tuyo. Concíliarlo como propio solo es razonable si un envío anterior sin respuesta pudo llegar y los datos y el eslabón anterior no han cambiado.

Ejemplo completo: [`ResponseHandlingExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/ResponseHandlingExample.java).
