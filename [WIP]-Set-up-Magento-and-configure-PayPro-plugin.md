Wiki

1. Install Magento 1.8.1 on Ubuntu 18.04

a) You need to register on Magento site to get access to downloads
b) Download archive from https://magento.com/tech-resources/download#download1711
c) Remove php 7.*
    sudo apt purge php7.*-common
d) Install php 5.6 https://tecadmin.net/install-php5-on-ubuntu/

sudo add-apt-repository ppa:ondrej/apache2
sudo apt-get update
sudo apt-get install -y php5.6

Additional php packages to install

sudo apt install php5.6 php5.6-common php5.6-mbstring php5.6-xmlrpc php5.6-soap php5.6-gd php5.6-xml php5.6-intl php5.6-mysql php5.6-cli php5.6-bcmath php5.6-mcrypt php5.6-ldap php5.6-zip php5.6-curl php5.6-bcmath -y
e) check php version
  php -v
f) Install apache2, mariadb, Magento using link
https://www.techrepublic.com/article/how-to-install-magento-on-ubuntu-18-04/

Please skip PHP part and use Magento 1.8.1 downloaded in step b)

In `Configure Apache` part use the following contents instead:

<VirtualHost *:80>
    ServerAdmin admin@example.com
    DocumentRoot /var/www/html/magento/
    ServerName localhost
    ServerAlias www.example.com

    <Directory /var/www/html/magento/>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Order allow,deny
        allow from all
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

g) You can access magento in browser http://localhost/magento

To create a product to sell

a) go to Catalog -> Manage Products
b) click `Add product`
c) Choose `simple product`
d) Enter required fields on General tab
e) Enter required fields on Price tab
e) Enter required fields on Inventory tab
f) Click save

To sell the product
a) go to 127.0.0.1/magento
b) enter to search field your product name, click Enter
c) Your product now should be visible in search results.

If your product is not shown up check this link
https://support.magento.com/hc/en-us/articles/360029754111-Product-is-not-displayed-on-storefront

Check out testing

a) start your panther application `rails s`
b) start ngrok `ngrok http 3000`
c) create webshop using Magento plugin
d) follow installation steps from wizard (copy API key to Magento PayPro plugin)
c) replace production URL in Magento plugin with ngrok URL

in file /var/www/html/magento/lib/PayPro/PayProApi.php
replace
$url = 'https://www.paypro.nl/post_api/';
with
$url = 'http://3f7dde55.ngrok.io/post_api/';


d) add your product to cart
e) proceed to checkout
f) during redirects in your browser address bar replace `localhost:3000` with ngrok URL
g) check `payments` table afterwards to verify payment success

To reset Magento:

1. Truncate tables:
mysql -u root

SET FOREIGN_KEY_CHECKS=0;

DROP TABLE IF EXISTS `admin_assert`;
DROP TABLE IF EXISTS `admin_role`;
DROP TABLE IF EXISTS `admin_rule`;
DROP TABLE IF EXISTS `admin_user`;
DROP TABLE IF EXISTS `adminnotification_inbox`;
DROP TABLE IF EXISTS `api2_acl_attribute`;
DROP TABLE IF EXISTS `api2_acl_role`;
DROP TABLE IF EXISTS `api2_acl_rule`;
DROP TABLE IF EXISTS `api2_acl_user`;
DROP TABLE IF EXISTS `api_assert`;
DROP TABLE IF EXISTS `api_role`;
DROP TABLE IF EXISTS `api_rule`;
DROP TABLE IF EXISTS `api_session`;
DROP TABLE IF EXISTS `api_user`;
DROP TABLE IF EXISTS `captcha_log`;
DROP TABLE IF EXISTS `catalog_category_anc_categs_index_idx`;
DROP TABLE IF EXISTS `catalog_category_anc_categs_index_tmp`;
DROP TABLE IF EXISTS `catalog_category_anc_products_index_idx`;
DROP TABLE IF EXISTS `catalog_category_anc_products_index_tmp`;
DROP TABLE IF EXISTS `catalog_category_entity`;
DROP TABLE IF EXISTS `catalog_category_entity_datetime`;
DROP TABLE IF EXISTS `catalog_category_entity_decimal`;
DROP TABLE IF EXISTS `catalog_category_entity_int`;
DROP TABLE IF EXISTS `catalog_category_entity_text`;
DROP TABLE IF EXISTS `catalog_category_entity_varchar`;
DROP TABLE IF EXISTS `catalog_category_flat_store_1`;
DROP TABLE IF EXISTS `catalog_category_product`;
DROP TABLE IF EXISTS `catalog_category_product_index`;
DROP TABLE IF EXISTS `catalog_category_product_index_enbl_idx`;
DROP TABLE IF EXISTS `catalog_category_product_index_enbl_tmp`;
DROP TABLE IF EXISTS `catalog_category_product_index_idx`;
DROP TABLE IF EXISTS `catalog_category_product_index_tmp`;
DROP TABLE IF EXISTS `catalog_compare_item`;
DROP TABLE IF EXISTS `catalog_eav_attribute`;
DROP TABLE IF EXISTS `catalog_product_bundle_option`;
DROP TABLE IF EXISTS `catalog_product_bundle_option_value`;
DROP TABLE IF EXISTS `catalog_product_bundle_price_index`;
DROP TABLE IF EXISTS `catalog_product_bundle_selection`;
DROP TABLE IF EXISTS `catalog_product_bundle_selection_price`;
DROP TABLE IF EXISTS `catalog_product_bundle_stock_index`;
DROP TABLE IF EXISTS `catalog_product_enabled_index`;
DROP TABLE IF EXISTS `catalog_product_entity`;
DROP TABLE IF EXISTS `catalog_product_entity_datetime`;
DROP TABLE IF EXISTS `catalog_product_entity_decimal`;
DROP TABLE IF EXISTS `catalog_product_entity_gallery`;
DROP TABLE IF EXISTS `catalog_product_entity_group_price`;
DROP TABLE IF EXISTS `catalog_product_entity_int`;
DROP TABLE IF EXISTS `catalog_product_entity_media_gallery`;
DROP TABLE IF EXISTS `catalog_product_entity_media_gallery_value`;
DROP TABLE IF EXISTS `catalog_product_entity_text`;
DROP TABLE IF EXISTS `catalog_product_entity_tier_price`;
DROP TABLE IF EXISTS `catalog_product_entity_varchar`;
DROP TABLE IF EXISTS `catalog_product_flat_1`;
DROP TABLE IF EXISTS `catalog_product_index_eav`;
DROP TABLE IF EXISTS `catalog_product_index_eav_decimal`;
DROP TABLE IF EXISTS `catalog_product_index_eav_decimal_idx`;
DROP TABLE IF EXISTS `catalog_product_index_eav_decimal_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_eav_idx`;
DROP TABLE IF EXISTS `catalog_product_index_eav_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_group_price`;
DROP TABLE IF EXISTS `catalog_product_index_price`;
DROP TABLE IF EXISTS `catalog_product_index_price_bundle_idx`;
DROP TABLE IF EXISTS `catalog_product_index_price_bundle_opt_idx`;
DROP TABLE IF EXISTS `catalog_product_index_price_bundle_opt_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_price_bundle_sel_idx`;
DROP TABLE IF EXISTS `catalog_product_index_price_bundle_sel_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_price_bundle_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_price_cfg_opt_agr_idx`;
DROP TABLE IF EXISTS `catalog_product_index_price_cfg_opt_agr_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_price_cfg_opt_idx`;
DROP TABLE IF EXISTS `catalog_product_index_price_cfg_opt_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_price_downlod_idx`;
DROP TABLE IF EXISTS `catalog_product_index_price_downlod_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_price_final_idx`;
DROP TABLE IF EXISTS `catalog_product_index_price_final_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_price_idx`;
DROP TABLE IF EXISTS `catalog_product_index_price_opt_agr_idx`;
DROP TABLE IF EXISTS `catalog_product_index_price_opt_agr_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_price_opt_idx`;
DROP TABLE IF EXISTS `catalog_product_index_price_opt_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_price_tmp`;
DROP TABLE IF EXISTS `catalog_product_index_tier_price`;
DROP TABLE IF EXISTS `catalog_product_index_website`;
DROP TABLE IF EXISTS `catalog_product_link`;
DROP TABLE IF EXISTS `catalog_product_link_attribute`;
DROP TABLE IF EXISTS `catalog_product_link_attribute_decimal`;
DROP TABLE IF EXISTS `catalog_product_link_attribute_int`;
DROP TABLE IF EXISTS `catalog_product_link_attribute_varchar`;
DROP TABLE IF EXISTS `catalog_product_link_type`;
DROP TABLE IF EXISTS `catalog_product_option`;
DROP TABLE IF EXISTS `catalog_product_option_price`;
DROP TABLE IF EXISTS `catalog_product_option_title`;
DROP TABLE IF EXISTS `catalog_product_option_type_price`;
DROP TABLE IF EXISTS `catalog_product_option_type_title`;
DROP TABLE IF EXISTS `catalog_product_option_type_value`;
DROP TABLE IF EXISTS `catalog_product_relation`;
DROP TABLE IF EXISTS `catalog_product_super_attribute`;
DROP TABLE IF EXISTS `catalog_product_super_attribute_label`;
DROP TABLE IF EXISTS `catalog_product_super_attribute_pricing`;
DROP TABLE IF EXISTS `catalog_product_super_link`;
DROP TABLE IF EXISTS `catalog_product_website`;
DROP TABLE IF EXISTS `cataloginventory_stock`;
DROP TABLE IF EXISTS `cataloginventory_stock_item`;
DROP TABLE IF EXISTS `cataloginventory_stock_status`;
DROP TABLE IF EXISTS `cataloginventory_stock_status_idx`;
DROP TABLE IF EXISTS `cataloginventory_stock_status_tmp`;
DROP TABLE IF EXISTS `catalogrule`;
DROP TABLE IF EXISTS `catalogrule_affected_product`;
DROP TABLE IF EXISTS `catalogrule_customer_group`;
DROP TABLE IF EXISTS `catalogrule_group_website`;
DROP TABLE IF EXISTS `catalogrule_product`;
DROP TABLE IF EXISTS `catalogrule_product_price`;
DROP TABLE IF EXISTS `catalogrule_website`;
DROP TABLE IF EXISTS `catalogsearch_fulltext`;
DROP TABLE IF EXISTS `catalogsearch_query`;
DROP TABLE IF EXISTS `catalogsearch_result`;
DROP TABLE IF EXISTS `checkout_agreement`;
DROP TABLE IF EXISTS `checkout_agreement_store`;
DROP TABLE IF EXISTS `cms_block`;
DROP TABLE IF EXISTS `cms_block_store`;
DROP TABLE IF EXISTS `cms_page`;
DROP TABLE IF EXISTS `cms_page_store`;
DROP TABLE IF EXISTS `core_cache`;
DROP TABLE IF EXISTS `core_cache_option`;
DROP TABLE IF EXISTS `core_cache_tag`;
DROP TABLE IF EXISTS `core_config_data`;
DROP TABLE IF EXISTS `core_email_template`;
DROP TABLE IF EXISTS `core_flag`;
DROP TABLE IF EXISTS `core_layout_link`;
DROP TABLE IF EXISTS `core_layout_update`;
DROP TABLE IF EXISTS `core_resource`;
DROP TABLE IF EXISTS `core_session`;
DROP TABLE IF EXISTS `core_store`;
DROP TABLE IF EXISTS `core_store_group`;
DROP TABLE IF EXISTS `core_translate`;
DROP TABLE IF EXISTS `core_url_rewrite`;
DROP TABLE IF EXISTS `core_variable`;
DROP TABLE IF EXISTS `core_variable_value`;
DROP TABLE IF EXISTS `core_website`;
DROP TABLE IF EXISTS `coupon_aggregated`;
DROP TABLE IF EXISTS `coupon_aggregated_order`;
DROP TABLE IF EXISTS `coupon_aggregated_updated`;
DROP TABLE IF EXISTS `cron_schedule`;
DROP TABLE IF EXISTS `customer_address_entity`;
DROP TABLE IF EXISTS `customer_address_entity_datetime`;
DROP TABLE IF EXISTS `customer_address_entity_decimal`;
DROP TABLE IF EXISTS `customer_address_entity_int`;
DROP TABLE IF EXISTS `customer_address_entity_text`;
DROP TABLE IF EXISTS `customer_address_entity_varchar`;
DROP TABLE IF EXISTS `customer_eav_attribute`;
DROP TABLE IF EXISTS `customer_eav_attribute_website`;
DROP TABLE IF EXISTS `customer_entity`;
DROP TABLE IF EXISTS `customer_entity_datetime`;
DROP TABLE IF EXISTS `customer_entity_decimal`;
DROP TABLE IF EXISTS `customer_entity_int`;
DROP TABLE IF EXISTS `customer_entity_text`;
DROP TABLE IF EXISTS `customer_entity_varchar`;
DROP TABLE IF EXISTS `customer_form_attribute`;
DROP TABLE IF EXISTS `customer_group`;
DROP TABLE IF EXISTS `dataflow_batch`;
DROP TABLE IF EXISTS `dataflow_batch_export`;
DROP TABLE IF EXISTS `dataflow_batch_import`;
DROP TABLE IF EXISTS `dataflow_import_data`;
DROP TABLE IF EXISTS `dataflow_profile`;
DROP TABLE IF EXISTS `dataflow_profile_history`;
DROP TABLE IF EXISTS `dataflow_session`;
DROP TABLE IF EXISTS `design_change`;
DROP TABLE IF EXISTS `directory_country`;
DROP TABLE IF EXISTS `directory_country_format`;
DROP TABLE IF EXISTS `directory_country_region`;
DROP TABLE IF EXISTS `directory_country_region_name`;
DROP TABLE IF EXISTS `directory_currency_rate`;
DROP TABLE IF EXISTS `downloadable_link`;
DROP TABLE IF EXISTS `downloadable_link_price`;
DROP TABLE IF EXISTS `downloadable_link_purchased`;
DROP TABLE IF EXISTS `downloadable_link_purchased_item`;
DROP TABLE IF EXISTS `downloadable_link_title`;
DROP TABLE IF EXISTS `downloadable_sample`;
DROP TABLE IF EXISTS `downloadable_sample_title`;
DROP TABLE IF EXISTS `eav_attribute`;
DROP TABLE IF EXISTS `eav_attribute_group`;
DROP TABLE IF EXISTS `eav_attribute_label`;
DROP TABLE IF EXISTS `eav_attribute_option`;
DROP TABLE IF EXISTS `eav_attribute_option_value`;
DROP TABLE IF EXISTS `eav_attribute_set`;
DROP TABLE IF EXISTS `eav_entity`;
DROP TABLE IF EXISTS `eav_entity_attribute`;
DROP TABLE IF EXISTS `eav_entity_datetime`;
DROP TABLE IF EXISTS `eav_entity_decimal`;
DROP TABLE IF EXISTS `eav_entity_int`;
DROP TABLE IF EXISTS `eav_entity_store`;
DROP TABLE IF EXISTS `eav_entity_text`;
DROP TABLE IF EXISTS `eav_entity_type`;
DROP TABLE IF EXISTS `eav_entity_varchar`;
DROP TABLE IF EXISTS `eav_form_element`;
DROP TABLE IF EXISTS `eav_form_fieldset`;
DROP TABLE IF EXISTS `eav_form_fieldset_label`;
DROP TABLE IF EXISTS `eav_form_type`;
DROP TABLE IF EXISTS `eav_form_type_entity`;
DROP TABLE IF EXISTS `gift_message`;
DROP TABLE IF EXISTS `googlecheckout_notification`;
DROP TABLE IF EXISTS `importexport_importdata`;
DROP TABLE IF EXISTS `index_event`;
DROP TABLE IF EXISTS `index_process`;
DROP TABLE IF EXISTS `index_process_event`;
DROP TABLE IF EXISTS `log_customer`;
DROP TABLE IF EXISTS `log_quote`;
DROP TABLE IF EXISTS `log_summary`;
DROP TABLE IF EXISTS `log_summary_type`;
DROP TABLE IF EXISTS `log_url`;
DROP TABLE IF EXISTS `log_url_info`;
DROP TABLE IF EXISTS `log_visitor`;
DROP TABLE IF EXISTS `log_visitor_info`;
DROP TABLE IF EXISTS `log_visitor_online`;
DROP TABLE IF EXISTS `newsletter_problem`;
DROP TABLE IF EXISTS `newsletter_queue`;
DROP TABLE IF EXISTS `newsletter_queue_link`;
DROP TABLE IF EXISTS `newsletter_queue_store_link`;
DROP TABLE IF EXISTS `newsletter_subscriber`;
DROP TABLE IF EXISTS `newsletter_template`;
DROP TABLE IF EXISTS `oauth_consumer`;
DROP TABLE IF EXISTS `oauth_nonce`;
DROP TABLE IF EXISTS `oauth_token`;
DROP TABLE IF EXISTS `paypal_cert`;
DROP TABLE IF EXISTS `paypal_payment_transaction`;
DROP TABLE IF EXISTS `paypal_settlement_report`;
DROP TABLE IF EXISTS `paypal_settlement_report_row`;
DROP TABLE IF EXISTS `persistent_session`;
DROP TABLE IF EXISTS `poll`;
DROP TABLE IF EXISTS `poll_answer`;
DROP TABLE IF EXISTS `poll_store`;
DROP TABLE IF EXISTS `poll_vote`;
DROP TABLE IF EXISTS `product_alert_price`;
DROP TABLE IF EXISTS `product_alert_stock`;
DROP TABLE IF EXISTS `rating`;
DROP TABLE IF EXISTS `rating_entity`;
DROP TABLE IF EXISTS `rating_option`;
DROP TABLE IF EXISTS `rating_option_vote`;
DROP TABLE IF EXISTS `rating_option_vote_aggregated`;
DROP TABLE IF EXISTS `rating_store`;
DROP TABLE IF EXISTS `rating_title`;
DROP TABLE IF EXISTS `report_compared_product_index`;
DROP TABLE IF EXISTS `report_event`;
DROP TABLE IF EXISTS `report_event_types`;
DROP TABLE IF EXISTS `report_viewed_product_aggregated_daily`;
DROP TABLE IF EXISTS `report_viewed_product_aggregated_monthly`;
DROP TABLE IF EXISTS `report_viewed_product_aggregated_yearly`;
DROP TABLE IF EXISTS `report_viewed_product_index`;
DROP TABLE IF EXISTS `review`;
DROP TABLE IF EXISTS `review_detail`;
DROP TABLE IF EXISTS `review_entity`;
DROP TABLE IF EXISTS `review_entity_summary`;
DROP TABLE IF EXISTS `review_status`;
DROP TABLE IF EXISTS `review_store`;
DROP TABLE IF EXISTS `sales_bestsellers_aggregated_daily`;
DROP TABLE IF EXISTS `sales_bestsellers_aggregated_monthly`;
DROP TABLE IF EXISTS `sales_bestsellers_aggregated_yearly`;
DROP TABLE IF EXISTS `sales_billing_agreement`;
DROP TABLE IF EXISTS `sales_billing_agreement_order`;
DROP TABLE IF EXISTS `sales_flat_creditmemo`;
DROP TABLE IF EXISTS `sales_flat_creditmemo_comment`;
DROP TABLE IF EXISTS `sales_flat_creditmemo_grid`;
DROP TABLE IF EXISTS `sales_flat_creditmemo_item`;
DROP TABLE IF EXISTS `sales_flat_invoice`;
DROP TABLE IF EXISTS `sales_flat_invoice_comment`;
DROP TABLE IF EXISTS `sales_flat_invoice_grid`;
DROP TABLE IF EXISTS `sales_flat_invoice_item`;
DROP TABLE IF EXISTS `sales_flat_order`;
DROP TABLE IF EXISTS `sales_flat_order_address`;
DROP TABLE IF EXISTS `sales_flat_order_grid`;
DROP TABLE IF EXISTS `sales_flat_order_item`;
DROP TABLE IF EXISTS `sales_flat_order_payment`;
DROP TABLE IF EXISTS `sales_flat_order_status_history`;
DROP TABLE IF EXISTS `sales_flat_quote`;
DROP TABLE IF EXISTS `sales_flat_quote_address`;
DROP TABLE IF EXISTS `sales_flat_quote_address_item`;
DROP TABLE IF EXISTS `sales_flat_quote_item`;
DROP TABLE IF EXISTS `sales_flat_quote_item_option`;
DROP TABLE IF EXISTS `sales_flat_quote_payment`;
DROP TABLE IF EXISTS `sales_flat_quote_shipping_rate`;
DROP TABLE IF EXISTS `sales_flat_shipment`;
DROP TABLE IF EXISTS `sales_flat_shipment_comment`;
DROP TABLE IF EXISTS `sales_flat_shipment_grid`;
DROP TABLE IF EXISTS `sales_flat_shipment_item`;
DROP TABLE IF EXISTS `sales_flat_shipment_track`;
DROP TABLE IF EXISTS `sales_invoiced_aggregated`;
DROP TABLE IF EXISTS `sales_invoiced_aggregated_order`;
DROP TABLE IF EXISTS `sales_order_aggregated_created`;
DROP TABLE IF EXISTS `sales_order_aggregated_updated`;
DROP TABLE IF EXISTS `sales_order_status`;
DROP TABLE IF EXISTS `sales_order_status_label`;
DROP TABLE IF EXISTS `sales_order_status_state`;
DROP TABLE IF EXISTS `sales_order_tax`;
DROP TABLE IF EXISTS `sales_order_tax_item`;
DROP TABLE IF EXISTS `sales_payment_transaction`;
DROP TABLE IF EXISTS `sales_recurring_profile`;
DROP TABLE IF EXISTS `sales_recurring_profile_order`;
DROP TABLE IF EXISTS `sales_refunded_aggregated`;
DROP TABLE IF EXISTS `sales_refunded_aggregated_order`;
DROP TABLE IF EXISTS `sales_shipping_aggregated`;
DROP TABLE IF EXISTS `sales_shipping_aggregated_order`;
DROP TABLE IF EXISTS `salesrule`;
DROP TABLE IF EXISTS `salesrule_coupon`;
DROP TABLE IF EXISTS `salesrule_coupon_usage`;
DROP TABLE IF EXISTS `salesrule_customer`;
DROP TABLE IF EXISTS `salesrule_customer_group`;
DROP TABLE IF EXISTS `salesrule_label`;
DROP TABLE IF EXISTS `salesrule_product_attribute`;
DROP TABLE IF EXISTS `salesrule_website`;
DROP TABLE IF EXISTS `sendfriend_log`;
DROP TABLE IF EXISTS `shipping_tablerate`;
DROP TABLE IF EXISTS `sitemap`;
DROP TABLE IF EXISTS `tag`;
DROP TABLE IF EXISTS `tag_properties`;
DROP TABLE IF EXISTS `tag_relation`;
DROP TABLE IF EXISTS `tag_summary`;
DROP TABLE IF EXISTS `tax_calculation`;
DROP TABLE IF EXISTS `tax_calculation_rate`;
DROP TABLE IF EXISTS `tax_calculation_rate_title`;
DROP TABLE IF EXISTS `tax_calculation_rule`;
DROP TABLE IF EXISTS `tax_class`;
DROP TABLE IF EXISTS `tax_order_aggregated_created`;
DROP TABLE IF EXISTS `tax_order_aggregated_updated`;
DROP TABLE IF EXISTS `weee_discount`;
DROP TABLE IF EXISTS `weee_tax`;
DROP TABLE IF EXISTS `widget`;
DROP TABLE IF EXISTS `widget_instance`;
DROP TABLE IF EXISTS `widget_instance_page`;
DROP TABLE IF EXISTS `widget_instance_page_layout`;
DROP TABLE IF EXISTS `wishlist`;
DROP TABLE IF EXISTS `wishlist_item`;
DROP TABLE IF EXISTS `wishlist_item_option`;
DROP TABLE IF EXISTS `xmlconnect_application`;
DROP TABLE IF EXISTS `xmlconnect_config_data`;
DROP TABLE IF EXISTS `xmlconnect_history`;
DROP TABLE IF EXISTS `xmlconnect_images`;
DROP TABLE IF EXISTS `xmlconnect_notification_template`;
DROP TABLE IF EXISTS `xmlconnect_queue`;

SET FOREIGN_KEY_CHECKS=1;

2. Delete magento folder (/var/www/html/magento)

3. Unpack magento archive magento-1.8.0.0-2015-02-10-11-06-52.zip to directory /var/www/html/.

4. Repeat Magento installation steps from https://www.techrepublic.com/article/how-to-install-magento-on-ubuntu-18-04/
