Esse processo irá explicar a instalação do módulo Mercado Pago via Composer:

**Instalação via Composer**

1. No momento disponibilizamos duas versões de módulos, onde cada uma delas irá disponibilizar um tipo de checkout:

* Caso queira processar pagamentos com **Checkout Redirecionado**, será necessário instalar a versão 2.x do módulo do Mercado Pago. Para isso execute o comando:

> composer require mercadopago/magento2-plugin:2.**

* Caso queira processar pagamentos com **Checkout Transparente (Custom)** Com cartão de crédito ou Boleto, utilize a versão 3.x do módulo, pois é a versão que esta melhor otimizada para esse checkout. Para isso execute o comando:

> composer require mercadopago/magento2-plugin:3.*

2. Execute o comando para atualizar o Magento:

> bin/magento setup:upgrade

3. Pronto! o módulo do Mercado Pago foi instalado com sucesso.