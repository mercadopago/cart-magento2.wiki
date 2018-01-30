This process will explain the installation of the Mercado Pago module via Composer:

**Installation via Composer**

1. Add repository to your Magento installation composer.json file:

  > "repositories": [ { "type": "vcs", "url": "https://github.com/mercadopago/cart-magento2" } ]\

  or run the command:
  > composer config repositories.repo-name vcs https://github.com/mercadopago/cart-magento2

2. Execute **composer** command to download plugin package:

> composer require mercadopago/magento2-plugin

3. Then update magento with new modules:

> bin/magento setup:upgrade

4. Very Good! The module of Mercado Pago was successfully installed.