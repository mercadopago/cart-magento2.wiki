This process will explain the installation of the Mercado Pago module via Composer:

**Installation via Composer**

1. Currently available two versions of modules, where each of them will provide a type of checkout:

> composer require mercadopago/magento2-plugin

2. Then update magento with new modules:

> bin/magento setup:upgrade

3. Execute the command to clean the Magento cache:

> bin/magento cache:clean

4. When the store is in **productive** mode, it is necessary to generate the static files again:

> bin/magento setup:static-content:deploy

5. If you have problems with folder permission when accessing the store, you must renew the permissions:

> chmod 777 -R var/ pub/ generated/

6. Very Good! The module of Mercado Pago was successfully installed.