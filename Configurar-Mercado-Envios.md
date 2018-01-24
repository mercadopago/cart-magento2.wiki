Este proceso explicará cómo configurar el módulo para aceptar Mercado Envios:

1. Es necesario habilitar el Mercado Envios en su cuenta Mercado Pago.

	Puede hacer esto accediendo, de acuerdo con su país, el link:

	* Argentina: http://shipping.mercadopago.com.ar/optin/doOptin
	* Brasil: http://shipping.mercadopago.com.br/optin/doOptin
	* Mexico: http://shipping.mercadopago.com.mx/optin/doOptin

> 	IMPORTANTE: Su cuenta de Mercado Pago tiene que ser del tipo **Vendedor**.

2. Configure el método de pago **Mercado Pago Standard Checkout (redirect, iframe or lightbox)**, es un requisito previo para el funcionamiento del Mercado de envíos.

3. Vaya al menú **Sales > Configuration > Sales > Shipping Methods > MercadoEnvios**.

4. Setup the plugin:


![MercadoEnvios Configuration](https://github.com/mercadopago/cart-magento2/raw/master/README.img/mercadoenvios.png?raw=true)

* **Enabled**: Habilitar/Deshabilitar Mercado Envíos.
* **Title**: Defina el título del método de envío que se mostrará en el momento del Checkout.
* **Product attributes mapping**: Configure los atributos de dimensión y peso. También es posible configurar las unidades de medida.
* **Available shipping methods**: Elija qué métodos de envío estarán disponibles para el comprador.
* **Free Method**: Seleccione los métodos de envío que estará con envío gratuito.
* **Free Shipping with Minimum Order Amount**: Habilitar/Deshabilitar la funcionalidad de valor mínimo de Pedido para mostrar el método de envío gratuito.
* **Minimum Order Amount for Free Shipping**: Defina el valor mínimo de Pedido para envío gratuito.
* **Show method if not applicable**: Si habilitado, el método de envío se muestra cuando no está disponible (mostrando un mensaje de alerta).
* **Displayed Error Message**: Personalice el mensaje de error cuando el método de envío no está disponible.
* **Log**: Habilitar/Deshabilitar logs.
* **Debug Mode**: Si está habilitado, mostrará la respuesta de la API en el lugar de un mensaje amigable.
* **Sort order**: Defina el orden en que el método de envío se muestra en el flujo de envío en el proceso de compra.
* **Shipping label download option**: Defina el formato para descargar la etiqueta de envío.

5. ¡Listo! El Mercado Envios ha sido configurado y habilitado con éxito!