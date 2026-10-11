# Validación local

`InvoiceValidator` valida **antes de enviar** lo que la AEAT rechaza, con mensajes legibles. Es un buen filtro para no gastar una llamada SOAP real con un registro que sabemos que fallará, y `AeatClient` lo ejecuta automáticamente antes de firmar y enviar.

## Uso

Todos los métodos son **estáticos** — no se instancia `InvoiceValidator`:

```java
ValidationResult result = InvoiceValidator.validate(invoice, config);   // factura, con el emisor de la configuración
InvoiceValidator.validate(annulment, config);                           // anulación
InvoiceValidator.validate(config);                                      // emisor, representante y sistema informático
InvoiceValidator.validate(invoice);                                     // el emisor se toma de Invoice#getIssuerTaxId

if (!result.isValid()) {
    System.out.println(result.getErrorMessage()); // lista formateada
    for (String error : result.getErrors()) { ... }
    result.getErrorSummary();                     // todos en una línea (logs, respuestas)
}
for (String warning : result.getWarnings()) { ... }
```

`ValidationResult` expone `isValid()`, `getErrors()`, `getWarnings()`, `getErrorMessage()`, `getErrorSummary()` y `toString()`. Las listas son inmutables.

- **Errores**: la AEAT rechazará el registro o el SDK no puede representarlo. El resultado no es válido.
- **Avisos**: datos sospechosos que la AEAT podría rechazar según el caso. No invalidan.

## Qué ocurre al enviar

`AeatClient.sendInvoice` y `sendAnnulment` ejecutan esta validación. Con errores **no se firma, no se encadena y no se envía nada**, y la respuesta es:

```
status            = "error"
message           = "Validacion local: <errores separados por ;>"
validation_errors = [ "<error 1>", "<error 2>", ... ]
```

Ver [Respuesta de la AEAT](Respuesta-de-la-AEAT).

## Qué valida

**Facturas**
1. Obligatorios y longitudes: número (máx. 60), fecha, tipo, razón social y NIF del emisor (máx. 120).
2. **NIF/CIF/NIE** del emisor, destinatarios, tercero y referencias: formato y dígito de control. Los NIF especiales K, L y M se aceptan por formato.
3. **Fecha de emisión** no posterior a hoy (Europe/Madrid).
4. **Tipo de factura** admitido por el esquema: F1, F2, F3, R1-R5 (F4 no).
5. **Importes**: numéricos y de hasta 12 dígitos enteros. Los **negativos son legales** (rectificativas por diferencias) y no son un error; en una factura que no es rectificativa solo generan un aviso.
6. **Desglose**: de 1 a 12 líneas; cada una con exactamente una de `CalificacionOperacion` (S1, S2, N1, N2) u `OperacionExenta` (E1-E8); `ClaveRegimen` válida; tipo impositivo entre 0 y 100. Las líneas exentas, no sujetas y de inversión del sujeto pasivo solo suman base.
7. **Coherencia**: `Σ base + Σ cuota + Σ recargo` = total, y `Σ cuota + Σ recargo` = cuota total (tolerancia 0,02 € más 0,01 € por línea).
8. **Rectificativas**: tipo de rectificación obligatorio (`S` o `I`); por sustitución, importes corregidos; aviso si no indican la factura rectificada. **F3**: obligatorio indicar las facturas sustituidas.
9. **Destinatarios**: razón social obligatoria; NIF válido o, si son extranjeros, país ISO válido, tipo de documento 02-07 e identificador de hasta 20 caracteres. Aviso si una factura completa (F1, F3, R1-R4) no identifica al destinatario ni está marcada como emitida sin identificación (art. 6.1.d); error si se marca así y además lleva destinatarios.
10. Referencia externa (máx. 60), huella anterior (64 hexadecimales), tercero (`T` exige nombre y NIF).

**Anulaciones**: número y fecha obligatorios, fecha no futura, NIF emisor, huella anterior, `GeneradoPor` (`T`/`D` exigen nombre y NIF del generador).

**Configuración**: emisor, representante (nombre y NIF a la vez), desarrollador, y los límites del sistema informático (nombre máx. 30, identificador máx. 2, versión máx. 50, instalación máx. 100, indicadores `S`/`N`).

> Esta validación comprueba formato, límites y coherencia. No comprueba que el NIF esté censado en la AEAT ni que el obligado haya otorgado representación al titular del certificado: eso solo lo sabe la AEAT.

## Validación de NIF / NIE / CIF

`NifValidator` valida formato y dígito de control de identificadores fiscales españoles:

```java
boolean isValid = NifValidator.isValid("B72877814");
String idType = NifValidator.getIdType("B72877814"); // "NIF", "NIE", "CIF" o "UNKNOWN"
```

Soporta **NIF** (8 dígitos + letra), **NIE** (`X`/`Y`/`Z` + 7 dígitos + letra) y **CIF** (letra de organización + 7 dígitos + dígito o letra de control). Ambos métodos son estáticos.

Ejemplo completo: [`ValidationExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/ValidationExample.java).
