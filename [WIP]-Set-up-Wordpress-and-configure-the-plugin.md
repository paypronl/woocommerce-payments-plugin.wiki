### This step-by-step tutorial describes how to install Wordpress on Ubuntu 18.04 and configure the plugin.
1. Install VirtualBox
2. [Download](https://ubuntu.com/download/desktop) Ubuntu 18.04 iso
3. Create new virtual machine using iso from previous step.
4. Install latest Wordpress
* Use steps 1 - 5 from the [tutorial](https://ubuntu.com/tutorials/install-and-configure-wordpress#1-overview)
* Install **curl** and **php-curl** packages<br>
`sudo apt install curl php-curl`
* Set necessary permissions<br> 
`sudo chown -R www-data:www-data /usr/share/wordpress/`<br>
and<br>
`sudo chmod -R 755 /usr/share/wordpress/`
5. Add **WooCommerce** plugin to Wordpress
* Log in to Wordpress admin `localhost/blog/wp-admin`
* Go to Dashboard -> Plugins
* Click "Add New"<br><br>
 ![](https://user-images.githubusercontent.com/866602/78351616-62745200-75a7-11ea-8c8f-65e6ffc4b938.png)

* Find WooCommerce plugin (tip: search for "woo commerce")
![](https://user-images.githubusercontent.com/866602/78527055-342b8800-77dc-11ea-9649-088df476c2c3.png)
* Click "Install now"
* After installation completed click "Activate"
* Go through WooCommerce webshop setup steps(skip things if there is such option below)
* Create a product to sell (fill in product name and price at least)
![](https://user-images.githubusercontent.com/866602/78527145-6ccb6180-77dc-11ea-870e-07166f1d9caa.png)
6. Add PayPro plugin<br> We have 2 options:\
through plugins search (the same way as for WooCommerce plugin)\
![](https://user-images.githubusercontent.com/866602/78527239-a69c6800-77dc-11ea-9393-f3b3d757aaf3.png)<br>
 or manually (as PayPro webshop wizard suggests).<br><br>
Here are manual installation steps:
* download zip archive with plugin using instructions from webshop wizard<br>
![](https://user-images.githubusercontent.com/866602/78352419-92702500-75a8-11ea-982a-6401306c7c84.png)
* Unpack it and copy contents to Wordpress plugin directory<br>
`sudo cp -r /home/<user>/Downloads/woocommerce/paypro-gateways-woocommerce /usr/share/wordpress/wp-content/plugins/`
* Set permissions again<br>
`sudo chown -R www-data:www-data /usr/share/wordpress/`<br>
and<br>
`sudo chmod -R 755 /usr/share/wordpress/`
7. Configuration of WooCommerce payments through PayPro
* Go to WooCommerce settings page
* Enter API key from PayPro webshop wizard description
* Activate PayPro-iDEAL payment method<br><br>
![](https://user-images.githubusercontent.com/866602/78352010-fa723b80-75a7-11ea-93d7-f55761a35f5b.png)
8. Make payment
* Start panther application on your dev machine `rails s`
* Start ngrok `ngrok http 3000` on your dev machine
* Replace API URL in PayPro WooCommerce plugin with ngrok URL<br>
In `/usr/share/wordpress/wp-content/plugins/paypro-gateways-woocommerce/vendor/paypro/paypro-php-v1/lib/PayPro.php` replace<br>
`https://www.paypro.nl/post_api`<br>
with<br>
`http://<id>.ngrok.io/post_api`
* Add your product to cart
* Proceed to checkout
* During redirects in your browser address bar replace `localhost:3000` with `ngrok` URL
* Check payments database table afterwards to verify you have new record.

