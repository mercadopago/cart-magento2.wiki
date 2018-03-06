Esse processo irá explicar a instalação do módulo Mercado Pago via Composer:

**Instalação via Composer**

1. Adicione o repositório ao seu arquivo composer.json:

> "repositories": [ { "type": "vcs", "url": "https://github.com/mercadopago/cart-magento2" } ]

ou execute o comando:
> composer config repositories.repo-name vcs https://github.com/mercadopago/cart-magento2

2. Execute o comando do **composer** para baixar o plugin:

> composer require mercadopago/magento2-plugin

3. Execute o comando para atualizar o Magento:

> bin/magento setup:upgrade

4. Pronto! o módulo do Mercado Pago foi instalado com sucesso.