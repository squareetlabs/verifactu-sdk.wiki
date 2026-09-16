# Firma digital XAdES

`SignatureService` firma documentos XML con firma electrónica avanzada XAdES, usando la librería [EU DSS](https://ec.europa.eu/cefdigital/DSS/webapp-demo/doc/dss-documentation.html) (Digital Signature Services).

## Uso

```java
SignatureService signatureService = new SignatureService(
    "/ruta/al/certificado.p12",
    "contraseñaDelCertificado"
);

byte[] xmlBytes = xmlString.getBytes("UTF-8");
byte[] signedXml = signatureService.signXml(xmlBytes);
```

> ⚠️ **`SignatureService` solo expone `signXml(byte[])`.** No existe un método `verifySignature(...)` en esta clase — si necesitas verificar una firma, tendrás que implementarlo aparte usando las APIs de `eu.europa.esig.dss` directamente (por ejemplo con `SignedDocumentValidator`), o abrir un issue si te interesa que se añada al SDK.

## Detalles técnicos de la firma generada

`signXml(...)` produce una firma:

- **Nivel**: `XAdES_BASELINE_B`
- **Empaquetado**: `ENVELOPED` (la firma queda insertada dentro del propio XML)
- **Algoritmo de resumen**: `SHA256`
- El certificado se carga como `Pkcs12SignatureToken` (formato `.p12`/`.pfx`), usando la primera clave privada disponible en el almacén (`token.getKeys().get(0)`).

## Relación con el envío a la AEAT

Actualmente, `AeatClient.sendInvoice()` **no invoca `SignatureService` internamente** — el envío a la AEAT se realiza vía SOAP sobre TLS mutuo usando directamente el certificado `.p12` (ver `AeatClient.configureSSL()`), que es el mecanismo de autenticación que exige el servicio web de la AEAT para VeriFactu. `SignatureService` es una utilidad independiente disponible si necesitas firmar XML por tu cuenta (por ejemplo, para archivar copias firmadas de las facturas o para otros flujos que sí requieran XAdES explícito).

Ejemplo completo: [`SignatureExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/SignatureExample.java).
