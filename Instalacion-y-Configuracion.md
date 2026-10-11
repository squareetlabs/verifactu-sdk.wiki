# Instalación y configuración

## Instalación

### Maven Central (recomendado)

```xml
<dependency>
    <groupId>com.squareetlabs</groupId>
    <artifactId>verifactu</artifactId>
    <version>1.4.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'com.squareetlabs:verifactu:1.4.0'
```

### Desde el código fuente

```bash
git clone https://github.com/squareetlabs/verifactu-sdk.git
cd verifactu-sdk
mvn clean install
```

Requiere Java 8+ y Maven 3+.

## `VeriFactuConfig`

`VeriFactuConfig` centraliza los datos del **emisor** (obligado tributario) y del **sistema informático**. Es importante entender qué campos existen y para qué se usa cada uno, porque no todos viajan a la AEAT del mismo modo:

```java
VeriFactuConfig config = new VeriFactuConfig(
    "Mi Empresa S.L.",   // issuerName -> Cabecera.ObligadoEmision.NombreRazon
    "B12345678"          // issuerVat  -> Cabecera.ObligadoEmision.NIF
);
```

### Campos del sistema informático (`SistemaInformatico`)

| Setter | Valor por defecto | Campo AEAT |
|---|---|---|
| `setDeveloperName(String)` | `"SQUAREET LABS"` | `SistemaInformatico.NombreRazon` |
| `setDeveloperNif(String)` | `"B12345678"` (ficticio e inválido: **hay que configurarlo**) | `SistemaInformatico.NIF` |
| `setConnectTimeoutMillis(int)` | `10000` | Tiempo máximo para conectar con la AEAT (ms, mayor que 0) |
| `setReadTimeoutMillis(int)` | `30000` | Tiempo máximo de espera de la respuesta de la AEAT (ms, mayor que 0) |
| `setSystemName(String)` | `"JavaVeriFactu"` | `SistemaInformatico.NombreSistemaInformatico` |
| `setSystemId(String)` | `"JV"` | `SistemaInformatico.IdSistemaInformatico` |
| `setSystemVersion(String)` | `"1.0"` | `SistemaInformatico.Version` |
| `setInstallationNumber(String)` | `"001"` | `SistemaInformatico.NumeroInstalacion` |
| `setOnlyVerifactuCapable(String)` | `"S"` | `SistemaInformatico.TipoUsoPosibleSoloVerifactu` |
| `setMultiObligatedCapable(String)` | `"N"` | `SistemaInformatico.TipoUsoPosibleMultiOT` |
| `setHasMultipleObligated(String)` | `"N"` | `SistemaInformatico.IndicadorMultiplesOT` (valor de respaldo, ver [Multi-Tenant / SaaS](Multi-Tenant-SaaS)) |

> ⚠️ **Desde la 1.4.2 el cliente valida la configuración antes de enviar** (`InvoiceValidator.validate(config)`): con el NIF de desarrollador por defecto, que no es válido, `sendInvoice` y `sendAnnulment` devuelven `status=error` en lugar de enviar un `SistemaInformatico` que la AEAT rechazaría. Configura siempre `setDeveloperNif` (y `setDeveloperName`).

> ⚠️ **`setDeveloperName`/`setDeveloperNif` identifican al fabricante del software (vosotros como proveedores del SIF), no al cliente que factura.** Cambiadlos solo si vuestro sistema informático real tiene otro nombre/NIF que el genérico de SquareetLabs que trae por defecto.

### Campos de representación

`representativeName` / `representativeVat` controlan quién **remite el fichero** a la AEAT en nombre del obligado. Ver [Representación de terceros](Representacion-de-Terceros) para el detalle legal y los otros dos mecanismos de representación disponibles.

## `AeatClient`

```java
AeatClient client = new AeatClient(
    certPath,        // Ruta al certificado .p12
    certPassword,    // Contraseña del certificado
    config,          // VeriFactuConfig
    production,      // false = preproducción (prewww10.aeat.es), true = producción
    verifactuMode    // true = modo VERI*FACTU (remisión síncrona), false = NO VERI*FACTU (requerimiento)
);
```

- El **certificado** debe pertenecer a quien se autentica frente a la Sede Electrónica de la AEAT: normalmente el emisor, o el **representante** si aplica ese mecanismo (ver [Representación de terceros](Representacion-de-Terceros)).
- `AeatClient` cachea internamente el servicio SOAP (carga el WSDL una sola vez por JVM), así que reutiliza la misma instancia de `AeatClient` para varias facturas en lugar de crear una nueva por cada envío. (El WSDL solo se carga de forma perezosa la primera vez que se hace una llamada SOAP real, es decir, solo en modo VERI\*FACTU — en NO VERI\*FACTU nunca se toca.)
- `verifactuMode` **no afecta al cálculo ni encadenamiento del hash** (es idéntico en ambos modos): solo decide si el registro se remite por SOAP a la AEAT (`true`) o se firma con XAdES y se conserva en local sin remitir (`false`). Ver [Encadenamiento y hash](Encadenamiento-y-Hash) y [Firma digital XAdES](Firma-Digital-XAdES) para el detalle completo.

## Importante: de dónde saca `AeatClient` cada dato

Un error de documentación habitual (ya corregido en esta Wiki) era mezclar los datos de `VeriFactuConfig` con los del `Invoice`. En la implementación real:

- `Cabecera.ObligadoEmision` (NIF/nombre del emisor que se envía a la AEAT) → sale de **`VeriFactuConfig`**, no de `Invoice.getIssuerTaxId()`/`getIssuerName()`.
- `Invoice.issuerTaxId` / `issuerName` **sí existen** como campos del POJO, pero solo se usan localmente en `InvoiceValidator` (para comprobar que el NIF del emisor es válido) — `AeatClient` no los lee al construir el XML.

Si tu backend gestiona varios clientes (multi-tenant), esto implica crear/reutilizar un `VeriFactuConfig` (y normalmente un `AeatClient`) **distinto por cada obligado tributario**, no un único `VeriFactuConfig` compartido con el NIF cambiando por factura.
