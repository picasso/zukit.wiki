## Init
The plugin does not need to add action to the `init` and `admin_init` events - you just need to override the methods with such names and perform the necessary initializations in them. Within these methods, you can safely refer to `options`.
```php
public function init() {
    if($this->is_option('add_category')) {
        register_taxonomy_for_object_type('category', 'attachment');
    }
}

public function admin_init() {
    if(!session_id()) session_start();
}
```
