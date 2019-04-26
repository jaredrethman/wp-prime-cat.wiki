# Documentation - Wiki:

## Developing:

* `npm i && npm run dev` or for ssl support `npm run devs`
* Add `define( 'Wp\PrimeCat\DEBUG', true );` to `wp-config.php`.

## Building

* `npm run build`

---

## WP_Query:

PrimeCat offers the ability to query post_types based on specific PrimeCat's assigned to posts.

### Usage:
By passing `prime_cat` query var to [WP_Query](https://codex.wordpress.org/Class_Reference/WP_Query), the post_types returned will be ones assigned to those term ids.

```php
$prime_query = new WP_Query([
    'post_type' => ['post', 'product'],
    'ignore_sticky_posts' => true,
    'prime_cat' => [4, 227] 
]);
while($prime_query->have_posts()) : $prime_query->the_post();
endwhile;
```

---

## Utility Functions:

PrimeCat offers various utility functions for managing PrimeCat retrieval and detection.

## [get_prime_cat()](https://bitbucket.org/jared-rethman/wp-prime-cat/src/master/includes/functions.php#lines-19)

**Usage:**
```
use function Wp\PrimeCat\{
	get_prime_cat
};
$prime_cat = get_prime_cat( $post_id, $term_id, $default );
```

**Args:**

* `$post_id` (int) post type id id. Default `0` (Optional)
* `$term_id` (int) category term id. Default `0` (Optional)
* `$default` (Array) default value to return if no term is returned. Default `[]` (Optional)

Main function for retrieving Prime Categories associated to the current global `$post`.

---

## [has_prime_cat()](https://bitbucket.org/jared-rethman/wp-prime-cat/src/master/includes/functions.php#lines-56)

**Usage:**
```
use function Wp\PrimeCat\{
	has_prime_cat
};
if(has_prime_cat(){
   //Do cool things with you PrimeCat
}
```

**Args:**

* `$post_id` (int) post type id id. Default `0` (Optional)

Conditional function for detecting PrimeCat support for current global `$post`.

---

## [get_prime_cat_id()](https://bitbucket.org/jared-rethman/wp-prime-cat/src/master/includes/functions.php#lines-64)

**Usage:**
```
use function Wp\PrimeCat\{
	get_prime_cat_id
};
$prime_cat_id = get_prime_cat_id();
```

Get PrimeCat id for current global `$post`.
