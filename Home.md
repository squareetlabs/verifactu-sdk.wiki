# VeriFactu Java SDK — Documentación

Bienvenido a la documentación completa del [SDK Java para VeriFactu](https://github.com/squareetlabs/verifactu-sdk). Para una introducción rápida, instalación básica y el ejemplo mínimo de uso, consulta el [README](https://github.com/squareetlabs/verifactu-sdk#readme) del repositorio.

Todos los ejemplos de código de estas páginas tienen su equivalente **compilable y verificado en cada build** en [`src/test/java/com/squareetlabs/verifactu/examples/`](https://github.com/squareetlabs/verifactu-sdk/tree/main/src/test/java/com/squareetlabs/verifactu/examples) — si algo aquí no compila, ese código de ejemplo es la referencia definitiva.

## Índice

- [Instalación y configuración](Instalacion-y-Configuracion)
- [Tipos de factura](Tipos-de-Factura)
- [Facturas rectificativas](Facturas-Rectificativas)
- [Representación de terceros](Representacion-de-Terceros)
- [Sistemas multi-tenant / SaaS](Multi-Tenant-SaaS)
- [Encadenamiento y hash](Encadenamiento-y-Hash)
- [Validación local](Validacion-de-Facturas)
- [Respuesta de la AEAT](Respuesta-de-la-AEAT)
- [Generación de QR](Generacion-de-QR)
- [Firma digital XAdES](Firma-Digital-XAdES)
- [Registro de eventos](Registro-de-Eventos)
- [Solución de problemas](Solucion-de-Problemas)

## Alcance y limitaciones

El SDK cubre la remisión voluntaria VERI\*FACTU (altas, anulaciones, subsanaciones y reenvíos tras rechazo) y el registro firmado local en modo NO VERI\*FACTU. No cubre todavía la remisión bajo requerimiento, la consulta de registros presentados, los registros de evento ni los acuerdos de facturación. Detalle en el [README](https://github.com/squareetlabs/verifactu-sdk#alcance-y-limitaciones).

## Referencia de API (Javadoc)

El Javadoc completo de todas las clases públicas se genera automáticamente en cada release y se publica junto al paquete en Maven Central, accesible en [javadoc.io/doc/com.squareetlabs/verifactu](https://javadoc.io/doc/com.squareetlabs/verifactu).

## Enlaces útiles

- [Documentación técnica oficial de la AEAT sobre VeriFactu](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/informacion-tecnica.html)
- [Issues del proyecto](https://github.com/squareetlabs/verifactu-sdk/issues)
- [Paquete en Maven Central](https://central.sonatype.com/artifact/com.squareetlabs/verifactu)
