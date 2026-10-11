# Tipos de factura

El SDK soporta todos los tipos de factura definidos por la AEAT a través del enum `InvoiceType`:

| Enum | Código AEAT | Descripción |
|---|---|---|
| `InvoiceType.F1` | F1 | Factura (art. 6, 7.2 y 7.3 RD 1619/2012) — factura estándar |
| `InvoiceType.F2` | F2 | Factura simplificada (art. 7.2 y 7.3 RD 1619/2012) |
| `InvoiceType.F3` | F3 | Factura emitida en sustitución de facturas simplificadas facturadas y declaradas |
| `InvoiceType.F4` | F4 | Asiento resumen de facturas. **No admitido**: el esquema de la AEAT que usa el SDK no lo incluye |
| `InvoiceType.R1` | R1 | Rectificativa (art. 80.1, 80.2 y 80.6 LIVA) |
| `InvoiceType.R2` | R2 | Rectificativa (art. 80.3 LIVA) |
| `InvoiceType.R3` | R3 | Rectificativa (art. 80.4 LIVA) |
| `InvoiceType.R4` | R4 | Rectificativa (resto de causas) |
| `InvoiceType.R5` | R5 | Rectificativa de facturas simplificadas |

Para rectificativas (R1-R5), ver la página específica: [Facturas rectificativas](Facturas-Rectificativas).

## Asignar el tipo

```java
invoice.setInvoiceType(InvoiceType.F1);       // Recomendado: usando el enum
invoice.setInvoiceType("F1");                  // Alternativa legacy: usando el código como String (deprecated)
```

`Invoice.getInvoiceType()` (heredado de la interfaz `VeriFactuInvoice`) siempre devuelve el código como `String`; usa `Invoice.getInvoiceTypeEnum()` si necesitas el enum de vuelta.

## Desgloses (`Breakdown`)

Cada factura necesita al menos un `Breakdown` (desglose). El constructor recibe **códigos AEAT en formato `String`**, no enums:

```java
public Breakdown(String claveRegimen, String calificacionOperacion,
                  double taxRate, double baseAmount, double taxAmount)
```

- `claveRegimen`: código de `ClaveRegimen` — usa `RegimeType.XXX.getCode()` para no memorizar los códigos numéricos (p. ej. `RegimeType.GENERAL.getCode()` → `"01"`).
- `calificacionOperacion`: código de `CalificacionOperacion` — usa `OperationType.XXX.getCode()` (p. ej. `OperationType.S1.getCode()` → `"S1"`, sujeta y no exenta sin inversión del sujeto pasivo).
- `taxRate`: tipo impositivo en porcentaje (`21.0`, `10.0`, `4.0`, `0.0`...).
- `baseAmount` / `taxAmount`: base imponible y cuota repercutida.

> ⚠️ No existe una clase `TaxType`. Si ves referencias a `TaxType.IVA` en código o documentación antigua, es un error — ese tipo nunca existió en el SDK.

### `RegimeType` (claves de régimen más comunes)

| Enum | Código | Descripción |
|---|---|---|
| `RegimeType.GENERAL` | 01 | Régimen general |
| `RegimeType.EXPORTACION` | 02 | Exportación |
| `RegimeType.BIENES_USADOS` | 03 | Bienes usados |
| `RegimeType.ORO_INVERSION` | 04 | Oro de inversión |
| `RegimeType.AGENCIAS_VIAJES` | 05 | Agencias de viajes |
| `RegimeType.GRUPO_ENTIDADES` | 06 | Grupo de entidades (nivel avanzado) |
| `RegimeType.CRITERIO_CAJA` | 07 | Criterio de caja |
| `RegimeType.IPSI_IGIC` | 08 | IPSI / IGIC |
| ... | 09-15 | Ver `RegimeType.java` para el resto (agencias mediadoras, cobros por cuenta de terceros, arrendamientos, IVA pendiente de devengo, inversión del sujeto pasivo) |

### `OperationType` (calificación de la operación)

| Enum | Código | Descripción |
|---|---|---|
| `OperationType.S1` | S1 | Sujeta y no exenta — sin inversión del sujeto pasivo |
| `OperationType.S2` | S2 | Sujeta y no exenta — con inversión del sujeto pasivo |
| `OperationType.S3` | S3 | Sujeta y exenta |
| `OperationType.N1` | N1 | No sujeta por reglas de localización |
| `OperationType.N2` | N2 | No sujeta por otras causas |

## Ejemplo: factura estándar (F1)

```java
Invoice invoice = new Invoice();
invoice.setInvoiceNumber("F2026-001");
invoice.setIssueDate(LocalDate.now());
invoice.setInvoiceType(InvoiceType.F1);
invoice.setTotalAmount(121.00);
invoice.setTaxAmount(21.00);
invoice.setBreakdowns(Collections.singletonList(
    new Breakdown(RegimeType.GENERAL.getCode(), OperationType.S1.getCode(), 21.0, 100.00, 21.00)));
```

## Ejemplo: factura simplificada (F2)

Igual que la estándar, sin destinatario obligatorio:

```java
Invoice invoice = new Invoice();
invoice.setInvoiceNumber("FS2026-001");
invoice.setIssueDate(LocalDate.now());
invoice.setInvoiceType(InvoiceType.F2);
invoice.setTotalAmount(12.10);
invoice.setTaxAmount(2.10);
invoice.setBreakdowns(Collections.singletonList(
    new Breakdown(RegimeType.GENERAL.getCode(), OperationType.S1.getCode(), 21.0, 10.00, 2.10)));
```

## Asiento resumen (F4): no admitido

`InvoiceType.F4` existe en el enum, pero el esquema de la AEAT que usa el SDK (`ClaveTipoFacturaType`) no lo incluye: `InvoiceValidator` lo rechaza ("Tipo de factura no admitido por la AEAT: F4") y `AeatClient` no lo envía.

## Ejemplo: F3, sustitución de facturas simplificadas

Hay que indicar las facturas simplificadas que sustituye (`FacturasSustituidas`). El emisor de cada una es el de la configuración salvo que se indique otro:

```java
invoice.setInvoiceType(InvoiceType.F3);
invoice.setSubstitutedInvoices(Arrays.asList(
    new InvoiceReference("FS2026-001", LocalDate.of(2026, 10, 2)),
    new InvoiceReference("FS2026-002", LocalDate.of(2026, 10, 3))));
```

## Destinatarios (`Recipient`)

Un destinatario con NIF español se crea con nombre y NIF:

```java
Recipient recipient = new Recipient("Cliente S.L.", "B12345674"); // nombre, NIF
invoice.setRecipients(Collections.singletonList(recipient));
```

### Destinatarios extranjeros (`IDOtro`)

Con país y tipo de documento, el destinatario se envía en el bloque `IDOtro` (`CodigoPais`, `IDType`, `ID`) en lugar de `NIF`:

```java
new Recipient("Client SARL", "FR12345678901", "FR", "02"); // nombre, identificador, país ISO 3166-1 alfa-2, tipo
new Recipient("John Smith", "P1234567", "GB", "03");
```

| Tipo | Documento |
|---|---|
| `02` | NIF-IVA (el prefijo del identificador ya indica el país) |
| `03` | Pasaporte |
| `04` | Documento oficial del país de residencia |
| `05` | Certificado de residencia |
| `06` | Otro documento probatorio |
| `07` | No censado |

`InvoiceValidator` comprueba el país (código ISO válido), el tipo (02 a 07) y que el identificador no supere 20 caracteres.

### Factura sin identificar al destinatario (art. 6.1.d)

Una factura completa (F1, F3, R1-R4) normalmente identifica al destinatario; sin él, `InvoiceValidator` avisa de que la AEAT puede rechazarla. Si de verdad no se identifica (art. 6.1.d RD 1619/2012), márcalo y deja los destinatarios vacíos:

```java
invoice.setWithoutRecipientIdentification(true); // FacturaSinIdentifDestinatarioArt61d = S
```

Ejemplos completos y compilables: [`InvoiceTypesExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/InvoiceTypesExample.java).
