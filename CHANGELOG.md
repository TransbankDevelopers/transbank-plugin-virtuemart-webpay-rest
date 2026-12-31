# Changelog
Todos los cambios notables a este proyecto serán documentados en este archivo.

El formato está basado en [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
y este proyecto adhiere a [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [2.1.0] - 2026-12-31
### Added
- Se refuerza el tratamiento de la información que se muestra en el panel de administración.
- Se normaliza el monto del pedido a un valor entero al iniciar la transacción con Webpay.
- Se mejora la trazabilidad de la conexión con Joomla, de la configuración del plugin y del SDK de Webpay.

### Changed
- Se reemplaza la librería de manejo de logs del plugin por Monolog.
- Se ajustan los permisos del directorio de logs.
- Se alinean los métodos de pago del plugin con el contrato esperado por VirtueMart.
- Se mejora el cierre de la aplicación Joomla en la confirmación de pedidos.
- Se corrige la ruta del logo de Webpay para que funcione en cualquier instalación de Joomla.

### Deleted
- Se elimina el panel de información de PHP del panel de diagnóstico administrativo.
- Se elimina la funcionalidad de listado y descarga de logs desde el panel de administración, junto con su configuración de retención (activar o desactivar el registro, días y peso máximo). El manejo del archivo de log ahora lo realiza Monolog.
- Se elimina la generación en PDF del documento de diagnóstico.

## [2.0.0] - 2022-03-10
### Fixed
- Se corrige error en la generación de documentos delivery note e invoices.
- Se corrige nombre de método createTransaction.
- Se actualiza el logo de Webpay en el modal de información.

### Deleted
- Se elimina librería TCPDF del plugin. Desde ahora se utiliza versión de la misma librería
disponible en Joomla.

## [1.2.0] - 2021-09-12
### Added
- Se actualiza SDK de PHP a versión 2.0.8
- Se actualiza la versión de TCPDF a 6.4.2
- Soporte para PHP desde la versión  7.0.0
- Se soluciona problema que impedía mostrar el modal de diagnóstico.
- Se elimina soporte de SOAP del modal de diagnóstico.

## [1.1.0] - 2021-04-09
### Added
- Se actualiza SDK de PHP a versión 2.0, por lo que ahora se usa la API v1.2 de Transbank.

### Fixed
- Se debe resolver posible problema de perder sesión al volver del medio de pago.

## [1.0.0] - 2020-11-03
### Added
Se agrega soporte para REST. Basado en la versión 2.0.9 del plugin Virtuemart SOAP.
### Fixed
- Se arregla texto en configuración referente a API Key
