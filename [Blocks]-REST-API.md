## REST API requests and Custom Stores

There are situations when a custom block needs additional data from the server. This can be either single requests or the need to organize your own custom store and its synchronization with the server. For simple requests, you can use [the functionality of WordPress](https://developer.wordpress.org/block-editor/packages/packages-api-fetch/) or the functions that come with the framework. Using the framework functions makes working with the REST API a little easier.

> &#x2757; Требует доработки API и примеры

### Read-only store that can be extended

The framework supports a custom store in which you can add your data. In a basic configuration, this store returns a set of SVG loaders that can be used in your components. The [Zu Media  plugin](https://github.com/picasso/zumedia) supplements the store with information about folders and galleries. You can also add your own data to this store - how to do this on the server side is detailed in [[Extending zudata|[Basics]-Ajax#extending-zudata]].

To simplify the work with this store in JavaScript, it is recommended to use custom hooks that are included in the framework.




```php
protected function config() {
    return  [
        // other config options...         

        // custom blocks
        'blocks'          => [
            'namespace'         => 'myplugin',
            'blocks'            => 'super-block',

            // scripts and styles to be loaded for the WordPress Block Editor (Gutenberg)
            'load_zukit'        => true,
            'load_css'          => false,
            'load_frontend_css' => true,
            'load_frontend_js'  => true,
            'handle'            => 'myplugin-super-block',
        ],
    ];
}
```


> &#x2757; Description required
