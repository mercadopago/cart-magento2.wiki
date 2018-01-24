Esse processo irá explicar como configurar o módulo para aceitar Mercado Envios:

1. Primeiro, Você precisa habilitar o Mercado Envios na sua conta Mercado Pago.

	Você consegue fazer isso acessando, de acordo com o seu país, o link abaixo:

	* Argentina: http://shipping.mercadopago.com.ar/optin/doOptin
	* Brasil: http://shipping.mercadopago.com.br/optin/doOptin
	* Mexico: http://shipping.mercadopago.com.mx/optin/doOptin

> 	IMPORTANTE: A sua conta Mercado Pago tem que ser do tipo **Vendedor**.

2. Configure o método de pagamento **Mercado Pago Standard Checkout (redirect, iframe or lightbox)**, ele é um pré-requisito para o funcionamento do Mercado Envios.

3. Vá até o menu **Sales > Configuration > Sales > Shipping Methods > MercadoEnvios**.

4. Configure o plugin:


![MercadoEnvios Configuration](https://github.com/mercadopago/cart-magento2/raw/master/README.img/mercadoenvios.png?raw=true)

* **Enabled**: Habilitar/Desabilitar o Mercado Envios.
* **Title**: Defina o titulo do método de envio que será mostrado no momento do Checkout.
* **Product attributes mapping**: Configure os atributos de dimensão e peso. Também é possível configurar as unidades de medida.
* **Available shipping methods**: Escolha quais métodos de envio estará disponível para o comprador.
* **Free Method**: Selecione os métodos de envio que estará com frete grátis.
* **Free Shipping with Minimum Order Amount**: Habilitar/Desabilitar a funcionalidade de valor mínimo de Pedido para mostrar método de envio grátis. 
* **Minimum Order Amount for Free Shipping**: Defina o valor mínimo de Pedido para frete grátis.
* **Show method if not applicable**: Se habilitado, o método de envio é exibido quando não estiver disponível (mostrando uma mensagem de alerta).
* **Displayed Error Message**: Customize a mensagem de erro quando o método de envio não esta disponível.
* **Log**: Habilitar/Desabilitar logs.
* **Debug Mode**: Se habilitado, irá mostrar a resposta da API em vez de uma mensagem amigável.
* **Sort order**: Define a ordem de que o método de envio será exibida no fluxo de envio no processo de compra.
* **Shipping label download option**: Defina o formato para download da etiqueta de envio.

5. Pronto! O Mercado Envios foi habilitado e configurado com sucesso!