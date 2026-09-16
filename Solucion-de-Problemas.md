# Solución de problemas

## El WSDL no se encuentra al usar el SDK como dependencia

**Síntoma**: al llamar a `client.sendInvoice(...)` desde una aplicación que consume `com.squareetlabs:verifactu` vía Maven Central/Gradle (no desde un checkout del propio SDK), obtienes un error como `FileNotFoundException` o `MalformedURLException` relacionado con `src/main/resources/SistemaFacturacion.wsdl`, y la respuesta llega con `status=error`.

**Causa**: `AeatClient.performSoapCall()` carga el WSDL así:

```java
URL wsdlUrl = new File("src/main/resources/SistemaFacturacion.wsdl").toURI().toURL();
service = new SfVerifactu(wsdlUrl);
```

Esta es una ruta de fichero **relativa al directorio de trabajo (`user.dir`) del proceso Java**, no una carga desde el classpath/JAR. Aunque el fichero `SistemaFacturacion.wsdl` sí viaja empaquetado dentro del `.jar` publicado en Maven Central (en `src/main/resources`), el código actual **no lo carga desde ahí** — solo funciona si, además, existe físicamente esa ruta relativa `src/main/resources/SistemaFacturacion.wsdl` bajo el directorio desde el que arrancas tu aplicación. Esto se cumple casi siempre cuando ejecutas los tests dentro del propio checkout del SDK, pero **casi nunca** en una aplicación real que solo depende del paquete.

**Workarounds mientras no se corrija en el SDK:**

1. **Más simple**: crea manualmente la carpeta `src/main/resources/` en el directorio desde el que arranca tu aplicación (tu working directory en producción) y copia ahí el `SistemaFacturacion.wsdl` (puedes extraerlo del jar de `verifactu` con `jar xf verifactu-1.1.0.jar SistemaFacturacion.wsdl` o descargarlo del repositorio). Frágil si cambias el working directory (por ejemplo, entre un contenedor Docker y tu máquina local).
2. **Más robusto**: si tienes control sobre el `Dockerfile`/script de arranque, fija el `workingDir` para que esa ruta relativa exista siempre en el mismo sitio en todos los entornos.
3. Si esto te bloquea, abre un issue en el repositorio — es candidato claro a solucionarse en el SDK cargando el WSDL vía classpath (`AeatClient.class.getResourceAsStream(...)`) en una futura versión.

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
