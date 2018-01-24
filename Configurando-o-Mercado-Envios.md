Esse processo irá explicar como configurar o módulo para aceitar Mercado Envios:

1. Primeiro, Você precisa habilitar o Mercado Envios na sua conta Mercado Pago.

	Você consegue fazer isso acessando, de acordo com o seu país, o link abaixo:

	* Argentina: http://shipping.mercadopago.com.ar/optin/doOptin
	* Brasil: http://shipping.mercadopago.com.br/optin/doOptin
	* Mexico: http://shipping.mercadopago.com.mx/optin/doOptin

> 	IMPORTANTE: A sua conta Mercado Pago tem que ser do tipo **Vendedor**.

2. Setup Mercado Pago Standard Checkout (redirect, iframe or lightbox).

3. Vá até o menu **Sales > Configuration > Sales > Shipping Methods > MercadoEnvios**.

4. Setup the plugin:


![MercadoEnvios Configuration](https://github.com/mercadopago/cart-magento2/raw/master/README.img/mercadoenvios.png?raw=true)

* **Enabled**: Enables/disables this Mercado Envios solution.
* **Title**: Sets up the shipping method label displayed in the shipping section in checkout process.
* **Product attributes mapping**: Maps the system attributes with the dimensions and weight. Also allows to set up the attribute unit.
* **Available shipping methods**: Sets up the shipping options visible in the checkout process.
* **Free Method**: Sets up the method to use as free shipping.
* **Free Shipping with Minimum Order Amount**: Enables/disables the order minimum for free shipping to be available.
* **Minimum Order Amount for Free Shipping**: Define Minimum Order Amount for Free Shipping
* **Show method if not applicable**: If enabled, the shipping method is displayed when it's not available.
* **Displayed Error Message**: Sets up the text to be displayed when the shipping method is not available.
* **Log**: Enables/disables system logs.
* **Debug Mode**: If enabled, displays the raw response from the API instead of a friendly message.
* **Sort order**: Sets up the sort order to be displayed in the shipping step in checkout process.
* **Shipping label download option**: Set the format option for downloading shipping labels.

5. Very good! The Mercado Envios has been configured and enable successfully!