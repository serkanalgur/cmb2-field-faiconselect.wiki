Welcome to the cmb2-field-faiconselect wiki!

You can clone or download this repo directly or you can insall as WordPress plugin. 

# As WordPress plugin

Go to `Plugins -> Add New` and search for `CMB2 Field Type: Font Awesome` after install & activate you can use like this;

```php
$cmb->add_field( array(
    'name' => __( 'Select Font Awesome Icon', 'cmb' ),
    'id'   => $prefix . 'iconselect',
    'desc' => 'Select Font Awesome icon',
    'type' => 'faiconselect',
    'options' => array(
	'fa fa-facebook' => 'fa fa-facebook',
	'fa fa-500px'  	 => 'fa fa-500px',
	'fa fa-twitter'	 => 'fa fa-twitter'
    )
) );
```

Or with predefined Font Awesome List with `returnRayFaPre` function.

```php
$cmb->add_field( array(
    'name' => __( 'Select Font Awesome Icon', 'cmb' ),
    'id'   => $prefix . 'iconselect',
    'desc' => 'Select Font Awesome icon',
    'type' => 'faiconselect',
    'options_cb' => 'returnRayFaPre'
) );
```

# As Include (like standart CMB2 add-on)
Download this repo and place where if you want.

You need to change some code if you want to include (i will add a file for include)

Find this code in `iconselect.php` 
```php
$asset_path = apply_filters( 'sa_cmb2_field_faiconselect_asset_path', plugins_url( '', __FILE__  ) );
```
and change this to;
```php
$file = __DIR__; 
$asset_path = str_replace( WP_CONTENT_DIR, WP_CONTENT_URL, $file );
```
Other options like WordPress Plugin.

That's All!

