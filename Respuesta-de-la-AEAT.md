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

## Encadenar solo con registros aceptados

La huella de un registro rechazado no entra en la cadena de la AEAT. Pasa como `previous` solo respuestas aceptadas (o generadas en NO VERI\*FACTU); si el último fue rechazado o dio error, vuelve a pasar el último aceptado:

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

Si la AEAT ya tiene un registro con el mismo identificador de factura (emisor, número y fecha), rechaza el nuevo como duplicado y lo indica en `aeat_record_errors[n].duplicate`: `requestId` (la petición que lo registró), `recordStatus` (`Correcta`, `AceptadaConErrores` o `Anulada`), `errorCode` y `errorMessage`. Un reenvío tras un fallo de comunicación con la misma fecha de generación (`setGenerationTimestamp`, ver [Encadenamiento y hash](Encadenamiento-y-Hash)) produce el mismo registro: si llega como duplicado con `recordStatus = Correcta`, el original ya estaba aceptado y no hay que hacer nada más.

Ejemplo completo: [`ResponseHandlingExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/ResponseHandlingExample.java).
