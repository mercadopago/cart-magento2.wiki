Este proceso explicará la instalación del módulo Mercado Pago vía Composer:

**Instalación vía Composer**

1. Agregue el repositorio a su archivo composer.json de instalación de Magento:

> "repositories": [ { "type": "vcs", "url": "https://github.com/mercadopago/cart-magento2" } ]

o ejecute el comando:

> composer config repositories.repo-name vcs https://github.com/mercadopago/cart-magento2

2. Ejecute el comando del **composer** para descargar el plugin:

> composer require mercadopago/magento2-plugin

3. Ejecutar el comando para actualizar Magento:

> bin/magento setup:upgrade

4. ¡Listo! El módulo del Mercado Pago fue instalado con éxito.