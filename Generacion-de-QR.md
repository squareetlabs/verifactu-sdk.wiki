# Generación de QR de validación

La AEAT exige incluir en las facturas VeriFactu una URL/código QR que permita validar la factura en su sede electrónica. **No existe una clase `QrHelper` independiente** — estos métodos viven directamente en `Invoice`.

## Solo la URL

```java
String url = invoice.getValidationUrl(false); // false = entorno de pruebas, true = producción
```

Requiere que `issuerTaxId`, `invoiceNumber` e `issueDate` estén rellenos en el `Invoice` (lanza `IllegalStateException` si falta alguno). La URL generada sigue el formato:

```
https://prewww2.aeat.es/wlpl/TIKE-CONT/ValidarQR?nif=...&numserie=...&fecha=dd-MM-yyyy&importe=...
```

(o `https://www2.aeat.es/...` en producción).

## Imagen PNG del QR

```java
byte[] qrPngDefault = invoice.getValidationQR(false);       // 200x200 px (tamaño por defecto)
byte[] qrPng300 = invoice.getValidationQR(false, 300);      // tamaño personalizado en píxeles
```

Internamente usa ZXing (`QRCodeWriter` + `MatrixToImageWriter`) para generar la imagen PNG codificando la URL de validación. Ambos métodos declaran `throws Exception` (propagado desde ZXing).

Para guardar el resultado a disco:

```java
java.nio.file.Files.write(java.nio.file.Paths.get("factura-qr.png"), qrPng300);
```

O para incrustarlo en un PDF/HTML, conviértelo a Base64:

```java
String base64Png = java.util.Base64.getEncoder().encodeToString(qrPng300);
String dataUri = "data:image/png;base64," + base64Png;
```

Ejemplo completo: [`QrCodeExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/QrCodeExample.java).
