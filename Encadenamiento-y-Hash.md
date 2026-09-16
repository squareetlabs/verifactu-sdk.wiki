# Encadenamiento y hash

VeriFactu exige que cada registro de facturación esté "encadenado" con el anterior mediante su huella (hash SHA-256), formando una cadena inalterable. El SDK gestiona esto a través del segundo parámetro de `AeatClient.sendInvoice(invoice, previous)`.

## Primer registro de la cadena

```java
Map<String, Object> response = client.sendInvoice(invoice, null);
```

Pasar `null` (o un `Map` vacío) indica que es el **primer registro** de la cadena: `AeatClient.buildChaining()` establece `Encadenamiento.PrimerRegistroCadenaType.S` y no referencia ningún registro anterior.

## Registros siguientes: encadenar con la respuesta anterior

```java
Map<String, Object> firstResponse = client.sendInvoice(first, null);
Map<String, Object> secondResponse = client.sendInvoice(second, firstResponse);
```

Al pasar el `Map` de respuesta de la factura anterior como segundo argumento, el SDK rellena `Encadenamiento.RegistroAnterior` con:

- `IDEmisorFactura` = el NIF del emisor actual (`issuerVat`)
- `NumSerieFactura` = `previous.get("number")`
- `FechaExpedicionFactura` = `previous.get("date")`
- `Huella` = `previous.get("hash")`

## Alternativa: persistir el hash tú mismo

Si tu proceso de facturación es asíncrono, tiene reinicios, o simplemente prefieres no mantener el `Map` de respuesta en memoria entre llamadas, puedes guardar el hash en tu base de datos y fijarlo directamente en la siguiente factura:

```java
invoice.setPreviousHash(hashGuardadoEnBD);
client.sendInvoice(invoice, null); // previous=null, pero el SDK usa invoice.getPreviousHash() como respaldo
```

`AeatClient.sendInvoice()` solo lee `invoice.getPreviousHash()` cuando `previous` es `null` o no contiene la clave `"hash"` — si pasas ambos, `previous` tiene prioridad.

## Cómo se calcula el hash

El hash lo genera `HashHelper.generateInvoiceHash(...)` internamente, concatenando (con `&` como separador) los campos `IDEmisorFactura`, `NumSerieFactura`, `FechaExpedicionFactura`, `TipoFactura`, `CuotaTotal`, `ImporteTotal`, `Huella` (del registro anterior) y `FechaHoraHusoGenRegistro`, y aplicando SHA-256 en mayúsculas al resultado.

Si necesitas calcular o verificar un hash de forma independiente (fuera de un envío real), `HashHelper` expone dos variantes públicas equivalentes:

```java
// Variante con Map (valida que no falten ni sobren campos)
Map<String, String> data = new HashMap<>();
data.put("issuer_tax_id", "B12345678");
data.put("invoice_number", "F2026-001");
data.put("issue_date", "16-09-2026");
data.put("invoice_type", "F1");
data.put("total_tax", "21.00");
data.put("total_amount", "121.00");
data.put("previous_hash", ""); // "" para el primer registro
data.put("generated_at", "16-09-2026T12:00:00+02:00");
Map<String, String> result = HashHelper.generateInvoiceHash(data);
String hash = result.get("hash");

// Variante posicional (la que usa internamente AeatClient)
String hash2 = HashHelper.generateInvoiceHash(
    "B12345678", "F2026-001", "16-09-2026", "F1",
    "21.00", "121.00", "", "16-09-2026T12:00:00+02:00");
```

Ambas producen el mismo resultado; usa la que mejor se adapte a tu contexto (la de `Map` valida explícitamente que no falte ningún campo requerido).

Ejemplos completos: [`ChainingExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/ChainingExample.java) y [`HashHelperExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/HashHelperExample.java).
