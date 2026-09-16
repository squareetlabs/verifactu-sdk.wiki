# Validación de facturas

`InvoiceValidator` realiza validaciones **locales** (sin llamar a la AEAT) sobre un `VeriFactuInvoice` antes de enviarlo. Es un buen primer filtro para detectar errores obvios antes de gastar una llamada SOAP real.

## Uso

`validate(...)` es un método **estático** — no se instancia `InvoiceValidator`:

```java
InvoiceValidator.ValidationResult result = InvoiceValidator.validate(invoice);

if (result.isValid()) {
    System.out.println("Factura válida");
} else {
    System.out.println(result.getErrorMessage()); // todos los errores formateados en un solo String
    // o iterar manualmente:
    for (String error : result.getErrors()) {
        System.out.println(error);
    }
}
```

`ValidationResult` expone:

- `isValid()` → `boolean`
- `getErrors()` → `List<String>`
- `getErrorMessage()` → `String` con todos los errores formateados
- `toString()` → equivalente a `getErrorMessage()`

## Qué valida exactamente

1. **Campos obligatorios**: número de factura, fecha de emisión, tipo de factura.
2. **NIF del emisor**: obligatorio; si `invoice` es una instancia de `Invoice` (POJO del SDK), lee `getIssuerTaxId()` mediante detección de tipo — si usas tu propia implementación de `VeriFactuInvoice`, este campo no forma parte de la interfaz, así que la validación del NIF del emisor solo funciona out-of-the-box con la clase `Invoice`.
3. **NIF del cliente** (`customerTaxId`), si está presente.
4. **Importes no negativos**: `totalAmount` y `taxAmount`.
5. **Coherencia de importes**: `sum(base) + sum(cuota)` de todos los `Breakdown` debe coincidir con `totalAmount` (tolerancia de 0.02€ por redondeo), y `sum(cuota)` debe coincidir con `taxAmount`.
6. **Desgloses individuales**: cada `Breakdown` debe tener base y cuota no negativas, y un tipo impositivo entre 0 y 100.

> Nota: esta validación **no** comprueba nada relativo a rectificativas, encadenamiento ni representación de terceros — es una validación de consistencia aritmética y de formato, no de reglas de negocio fiscales completas.

## Validación de NIF / NIE / CIF

`NifValidator` valida formato y dígito de control de identificadores fiscales españoles:

```java
boolean isValid = NifValidator.isValid("B12345678");
String idType = NifValidator.getIdType("B12345678"); // "NIF", "NIE", "CIF" o "UNKNOWN"
```

Soporta:
- **NIF**: 8 dígitos + 1 letra de control.
- **NIE**: `X`/`Y`/`Z` + 7 dígitos + 1 letra de control.
- **CIF**: 1 letra de tipo de organización + 7 dígitos + 1 dígito o letra de control (según el tipo de organización).

Ambos métodos son estáticos.

Ejemplo completo: [`ValidationExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/ValidationExample.java).
