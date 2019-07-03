Este proceso explicará la instalación del módulo Mercado Pago vía Composer:

**Instalación vía Composer**

1. Ejecute el comando para agregar el modulo en Composer:

> composer require mercadopago/magento2-plugin

2. Ejecute el comando para actualizar Magento:

> bin/magento setup:upgrade

3. Ejecute el comando para limpiar el cache de Magento:

> bin/magento cache:clean

4. Cuando la tienda está en modo **productivo**, es necesario generar los archivos static nuevamente:

> bin/magento setup:static-content:deploy

5. Si tiene problemas de permiso de carpeta al acceder a la tienda, debe renovar los permisos:

> chmod 777 -R var/ pub/ generated/

6. ¡Listo! El módulo del Mercado Pago fue instalado con éxito.