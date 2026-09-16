# Facturas rectificativas

Las facturas rectificativas (`InvoiceType.R1` a `R5`) requieren informar `correctionType`, que determina cómo interpreta la AEAT la corrección:

- **`"S"` (Sustitución)**: la nueva factura sustituye por completo a la original. Hay que informar además los importes **originales** en el bloque `ImporteRectificacion`.
- **`"I"` (Por diferencia / Incremento)**: la factura rectificativa solo declara la **diferencia** respecto a la original. No se informa `ImporteRectificacion`.

```java
invoice.setCorrectionType("S"); // o "I"
```

`AeatClient` mapea este valor a `RegistroFacturacionAltaType.TipoRectificativa` mediante `ClaveTipoRectificativaType.fromValue(...)`.

## Rectificativa por sustitución

```java
Invoice invoice = new Invoice();
invoice.setInvoiceNumber("FR2026-001");
invoice.setIssueDate(LocalDate.now());
invoice.setInvoiceType(InvoiceType.R1);
invoice.setCorrectionType("S");

// Importes NUEVOS (los de esta factura rectificativa)
invoice.setTotalAmount(150.00);
invoice.setTaxAmount(31.50);

// Importes ORIGINALES de la factura que se corrige -> bloque ImporteRectificacion
invoice.setCorrectedBaseAmount(100.00);
invoice.setCorrectedTaxAmount(21.00);
invoice.setCorrectedSurchargeAmount(5.20); // Opcional: recargo de equivalencia original

invoice.setBreakdowns(Collections.singletonList(
    new Breakdown(RegimeType.GENERAL.getCode(), OperationType.S1.getCode(), 21.0, 150.00, 31.50)));
```

`AeatClient` solo construye el bloque `ImporteRectificacion` cuando:
1. `correctionType` es `"S"`, **y**
2. el tipo de factura es corrective (`R1`-`R5`), **y**
3. tanto `correctedBaseAmount` como `correctedTaxAmount` no son `null` (`correctedSurchargeAmount` es opcional).

Si falta `correctedBaseAmount` o `correctedTaxAmount`, el bloque simplemente se omite (no lanza excepción) — asegúrate de rellenarlos siempre en facturas de sustitución.

## Rectificativa por diferencia

```java
Invoice invoice = new Invoice();
invoice.setInvoiceNumber("FR2026-002");
invoice.setIssueDate(LocalDate.now());
invoice.setInvoiceType(InvoiceType.R1);
invoice.setCorrectionType("I");
invoice.setTotalAmount(29.00); // Solo la diferencia
invoice.setTaxAmount(5.00);
invoice.setBreakdowns(Collections.singletonList(
    new Breakdown(RegimeType.GENERAL.getCode(), OperationType.S1.getCode(), 21.0, 24.00, 5.00)));
```

No es necesario informar `correctedBaseAmount`/`correctedTaxAmount` en este caso.

## Qué causa usar (R1 vs R2 vs R3 vs R4 vs R5)

| Tipo | Causa legal |
|---|---|
| `R1` | Error fundado en derecho y las causas del art. 80.1, 80.2 y 80.6 LIVA |
| `R2` | Art. 80.3 LIVA (concurso de acreedores) |
| `R3` | Art. 80.4 LIVA (créditos incobrables) |
| `R4` | Resto de causas |
| `R5` | Rectificación de facturas simplificadas |

Consulta con tu asesoría fiscal la causa correcta para cada caso; el SDK no valida qué código `R1`-`R5` corresponde a cada situación, solo transmite el que le indiques.

## Nota sobre `originalInvoiceNumber` / `originalIssueDate`

Documentación previa de este proyecto mencionaba campos `originalInvoiceNumber`/`originalIssueDate` en `Invoice` para referenciar la factura original. **Estos campos no existen** en la implementación actual — `Invoice` no los declara y `AeatClient` no los usa. El vínculo con la factura original en el modelo actual se establece únicamente a través del **encadenamiento** (`Huella`/`RegistroAnterior`, ver [Encadenamiento y hash](Encadenamiento-y-Hash)) y de los importes de `ImporteRectificacion`, no de una referencia explícita número+fecha de la factura original. Si tu caso de uso necesita trazabilidad explícita adicional, considera guardarla en tu propia base de datos (fuera del XML enviado a la AEAT) o abrir un issue para valorar añadir soporte.

Ejemplos completos: [`InvoiceTypesExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/InvoiceTypesExample.java) (`rectificativeBySubstitution()` / `rectificativeByDifference()`).
