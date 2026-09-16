# Facturación en representación de terceros

VeriFactu contempla **tres mecanismos distintos** de "representación", todos opcionales e independientes entre sí. Ninguno se activa a menos que lo configures explícitamente.

> ⚠️ **Aviso legal**: rellenar `Representante` sin tener la autorización legal correspondiente (apoderamiento inscrito en el registro de apoderamientos, o Convenio de colaboración social Tipo 017 con los modelos normalizados firmados según la Resolución de la AEAT de 18-dic-2024) es un incumplimiento. Consulta con tu asesoría fiscal antes de activarlo en producción.

## 1. Quién remite el fichero a la AEAT (`Cabecera.Representante`)

Cuando tu plataforma (p. ej. una empresa de software o gestoría) envía los registros de facturación a la AEAT en nombre de tus clientes, en lugar de que cada cliente lo haga con su propio certificado:

```java
VeriFactuConfig config = new VeriFactuConfig("Cliente S.L.", "B12345678"); // el obligado tributario
config.setRepresentativeName("Odei Software S.L.");   // quien remite el fichero
config.setRepresentativeVat("B87654321");

// El certPath/certPassword del AeatClient debe ser el certificado cualificado
// del REPRESENTANTE (Odei), no el del cliente, ya que es quien se autentica
// frente a la Sede Electrónica de la AEAT.
AeatClient client = new AeatClient("/ruta/certificado-odei.p12", "password", config, false, true);
```

`VeriFactuConfig.hasRepresentative()` devuelve `true` solo cuando **ambos** campos (`representativeName` y `representativeVat`) están rellenos; en ese caso, `AeatClient.buildHeader()` añade automáticamente el bloque `Cabecera.Representante`. Si dejas cualquiera de los dos vacíos, el bloque se omite (comportamiento por defecto: el emisor remite su propio fichero).

## 2. Quién emite la factura (`Tercero` / `EmitidaPorTerceroODestinatario`)

Cuando la factura la expide materialmente un tercero en nombre del obligado (no solo el envío del fichero, sino la propia emisión de la factura):

```java
Invoice invoice = new Invoice();
invoice.setIssuerTaxId("B12345678"); // el obligado a expedir factura (el cliente)
// ...

invoice.setIssuedByThirdPartyOrRecipient("T"); // "T" = Tercero, "D" = autofactura por el destinatario
invoice.setThirdPartyName("Odei Software S.L.");
invoice.setThirdPartyTaxId("B87654321");
```

Valores válidos de `issuedByThirdPartyOrRecipient`:

- `null` (por defecto): el propio obligado emite su factura. No se rellena nada.
- `"T"` (Tercero): un tercero expidió la factura en nombre del obligado. **Requiere** `thirdPartyName` y `thirdPartyTaxId` — si los omites, `AeatClient.sendInvoice()` lanza `IllegalArgumentException` al construir el registro.
- `"D"` (Destinatario): autofacturación — la propia factura fue expedida por el destinatario de la operación. No requiere `Tercero`, porque el destinatario ya está identificado en el bloque `Destinatarios`.

## 3. Sistema multi-cliente / SaaS (`IndicadorMultiplesOT`)

Este mecanismo no es "representación" en sentido estricto, pero forma parte del mismo bloque de configuración para integradores que gestionan la facturación de varios obligados tributarios. Ver la página dedicada: [Multi-Tenant / SaaS](Multi-Tenant-SaaS).

## Resumen de responsabilidades

| Mecanismo | Campo | Dónde se configura | Efecto |
|---|---|---|---|
| Envío del fichero | `Cabecera.Representante` | `VeriFactuConfig.setRepresentativeName/Vat` | Una vez por integración (config), no cambia por factura |
| Emisión de la factura | `Tercero` / `EmitidaPorTerceroODestinatario` | `Invoice.setIssuedByThirdPartyOrRecipient/setThirdParty*` | Por factura |
| Multi-obligado | `IndicadorMultiplesOT` | `Invoice.setMultipleObligatedIndicator` (o `VeriFactuConfig.setHasMultipleObligated` como respaldo) | Por factura, calculado dinámicamente |

Ejemplos completos y compilables: [`ThirdPartyRepresentationExample.java`](https://github.com/squareetlabs/verifactu-sdk/blob/main/src/test/java/com/squareetlabs/verifactu/examples/ThirdPartyRepresentationExample.java).
