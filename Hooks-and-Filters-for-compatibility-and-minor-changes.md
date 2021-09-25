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