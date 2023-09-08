### **This will not calculate the PG fees on Woo fees when the subtotal is 0 on creating the order manually.**

```
/**
 * Add this code snippet in functions.php file of your currently active theme.
 */
function alg_wc_not_to_calculate_on_fees_callback( $cf_on_fees ) {
    $cf_on_fees = false;
    return $cf_on_fees;
}
add_filter( 'alg_wc_not_to_calculate_on_fees', 'alg_wc_not_to_calculate_on_fees_callback' );
```

### **This will Allow to show fees on shopping cart page before a payment method is selected.**

```
/**
 * Allow you to show enable default fees on shopping cart page before a payment method is selected..
 */
function add_default_gateway_on_shoping_cart( $current_gateway ) {
	if ( '' != $current_gateway ) {
		return $current_gateway;
	}
	$gateways = WC()->payment_gateways->get_available_payment_gateways();
	if ( ! empty( $gateways ) ) {
		foreach ( $gateways as $gateway ) {
			if ( 'yes' === $gateway->enabled ) {
				$current_gateway = $gateway->id;
				break;
			}
		}
	}
	return $current_gateway;
}
add_filter( 'alg_wc_add_default_gateway_on_cart', 'add_default_gateway_on_shoping_cart', 10, 1 );
```