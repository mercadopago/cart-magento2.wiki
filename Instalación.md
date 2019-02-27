Este proceso explicará la instalación del módulo Mercado Pago vía Composer:

**Instalación vía Composer**

1. En el momento tenemos dos versiones de módulos, donde cada una de ellas tendrá un tipo de checkout:

* Si desea procesar pagos con **Checkout Redireccionado**, deberá instalar la versión 2.x del módulo del Mercado Pago. Para instalar ejecute el comando:

> composer require mercadopago/magento2-plugin:2.*

* Si desea procesar pagos con **Checkout Transparente (Custom)** con Tarjeta de Crédito o Ticket, utilice la versión 3.x del módulo. Esta versión esta mejor optimizada para este tipo de checkout. Para instalar ejecute el comando:

> composer require mercadopago/magento2-plugin:3.*

2. Ejecutar el comando para actualizar Magento:

> bin/magento setup:upgrade

3. Ejecute el comando para limpiar el cache de Magento:

> bin/magento setup:upgrade

4. Cuando la tienda está en modo **productivo**, es necesario generar los archivos static nuevamente:

> bin/magento setup:static-content:deploy

5. Si tiene problemas de permiso de carpeta al acceder a la tienda, debe renovar los permisos:

> chmod 777 -R var/ pub/ generated/

6. ¡Listo! El módulo del Mercado Pago fue instalado con éxito.