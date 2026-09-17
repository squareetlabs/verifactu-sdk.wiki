# Solución de problemas

## El WSDL no se encuentra al usar el SDK como dependencia (resuelto en v1.2.0)

> ✅ **Corregido.** Este problema afectaba a versiones `< 1.2.0` y ya no debería reproducirse si usas `com.squareetlabs:verifactu:1.2.0` o posterior. Se deja documentado por si alguien sigue en una versión anterior.

**Síntoma**: al llamar a `client.sendInvoice(...)` desde una aplicación que consume `com.squareetlabs:verifactu` vía Maven Central/Gradle (no desde un checkout del propio SDK), obtienes un error como `FileNotFoundException` o `MalformedURLException` relacionado con `src/main/resources/SistemaFacturacion.wsdl`, y la respuesta llega con `status=error`.

**Causa (versiones antiguas)**: `AeatClient.performSoapCall()` cargaba el WSDL desde una ruta relativa del sistema de archivos:

```java
URL wsdlUrl = new File("src/main/resources/SistemaFacturacion.wsdl").toURI().toURL();
service = new SfVerifactu(wsdlUrl);
```

Esa era una ruta de fichero **relativa al directorio de trabajo (`user.dir`) del proceso Java**, no una carga desde el classpath/JAR. Aunque el fichero `SistemaFacturacion.wsdl` sí viaja empaquetado dentro del `.jar` publicado en Maven Central (en `src/main/resources`), aquel código no lo cargaba desde ahí — solo funcionaba si, además, existía físicamente esa ruta relativa `src/main/resources/SistemaFacturacion.wsdl` bajo el directorio desde el que arrancaba la aplicación. Esto se cumplía casi siempre al ejecutar los tests dentro del propio checkout del SDK, pero **casi nunca** en una aplicación real que solo dependía del paquete.

**Solución aplicada desde la v1.2.0**: `AeatClient.performSoapCall()` ahora carga el WSDL desde el **classpath** (está empaquetado como recurso dentro del propio jar de `verifactu`), no desde una ruta relativa del sistema de archivos:

```java
URL wsdlUrl = AeatClient.class.getClassLoader().getResource("SistemaFacturacion.wsdl");
service = new SfVerifactu(wsdlUrl);
```

Esto funciona igual sin importar el working directory desde el que arranque tu aplicación (contenedor Docker, jar sombreado, tests, etc.). Si sigues en una versión `< 1.2.0` y no puedes actualizar todavía, los workarounds eran: copiar manualmente `src/main/resources/SistemaFacturacion.wsdl` al working directory de arranque, o fijar ese working directory en tu `Dockerfile`/script de arranque para que la ruta relativa siempre exista.

**Nota**: este problema solo podía darse en modo **VERI\*FACTU** (`verifactuMode=true`), porque es el único que llega a cargar/usar el WSDL para hacer la llamada SOAP real. En modo NO VERI\*FACTU (`verifactuMode=false`) nunca se toca el WSDL — ver [Firma digital XAdES](Firma-Digital-XAdES).

## `SOAPFaultException` / errores de conexión al ejecutar `mvn test`

Es **esperado**: varios tests (p. ej. los relacionados con `AeatClientTest`) intentan una conexión real contra el WSDL/endpoint de la AEAT sin certificado válido ni red disponible en el entorno de CI, y verifican que el resultado sea un error controlado (`status=error` con mensaje), no que la llamada tenga éxito. Si ves una traza de `SOAPFaultException` o de conexión rechazada en la salida de `mvn test` pero el build termina en `BUILD SUCCESS`, no es un fallo real.

## `IllegalArgumentException: thirdPartyName and thirdPartyTaxId are required...`

Estás usando `invoice.setIssuedByThirdPartyOrRecipient("T")` sin rellenar `thirdPartyName`/`thirdPartyTaxId`. Ver [Representación de terceros](Representacion-de-Terceros) — ambos campos son obligatorios cuando el valor es `"T"`.

## El destinatario extranjero no se envía correctamente

`AeatClient.buildRecipients()` solo mapea `NombreRazon` + `NIF` de cada `Recipient`. No existe (todavía) soporte para el bloque `IDOtro`/`CodigoPais` que la AEAT exige para destinatarios sin NIF español. Ver la nota en [Tipos de factura](Tipos-de-Factura#destinatarios-recipient).

## Los importes no coinciden y `InvoiceValidator` lo marca como inválido

`InvoiceValidator` exige que `sum(base) + sum(cuota)` de todos los `Breakdown` coincida con `totalAmount` (tolerancia 0.02€), y que `sum(cuota)` coincida con `taxAmount`. Revisa que la suma de tus desgloses sea exactamente coherente con los totales declarados en el `Invoice`. Ver [Validación de facturas](Validacion-de-Facturas).

## ¿Dónde se configura el certificado del representante vs. el del emisor?

Siempre en el constructor de `AeatClient` (`certPath`/`certPassword`), independientemente de si hay representación configurada o no. Si `VeriFactuConfig.hasRepresentative()` es `true`, ese certificado debe ser el del **representante** (quien se autentica frente a la AEAT), no el del obligado. Ver [Representación de terceros](Representacion-de-Terceros).

## ¿Cómo reporto un bug o pido una funcionalidad?

Abre un issue en [github.com/squareetlabs/verifactu-sdk/issues](https://github.com/squareetlabs/verifactu-sdk/issues).
