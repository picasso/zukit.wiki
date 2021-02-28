## Plugin/Theme Scripts & Styles

The plugin/theme can load the main JS script and CSS style for the frontend and also the JS script and CSS style for the backend (__admin__ in WordPress terminology). In addition, other additional scripts and styles can be loaded depending (or certainly) on some conditions. By default, neither scripts nor styles are loaded (*i.e. without overriding any of the methods described below, the plugin/theme will not load anything*).

> &#x2757; All information about the default script and style file names, as well as the folder structure is described in the [[Naming Conventions|[Misc]-Naming]].

### Scripts

To load JS scripts, you need to override the `should_load_js` method in which to return __true__ if the script should be loaded (if the script is not needed, then overriding the method is not required). The method has two arguments: `$is_frontend` and `$hook` (the last argument is always __null__ for front-end scripts/styles, because it doesn't make sense there). The script file name will be generated automatically based on the `prefix` (see [[configuration|[Basics]-Config]]). For the script loaded to the front-end it will be the file `js/<prefix>.min.js`, and for the admin pages it will be the file `admin/js/<prefix>.min.js`. If the admin script contains only the [[Settings Page|[Settings]-Page]] management, then it is better to limit its loading only to this page using the helper method `ends_with_slug` (see example).

```php
// for front-end and admin scripts
protected function should_load_js($is_frontend, $hook) {
    return $is_frontend ? true : $this->ends_with_slug($hook);
}

// for admin script only
protected function should_load_js($is_frontend, $hook) {
    return !$is_frontend && $this->ends_with_slug($hook);
}
```

### Styles

To load styles, you need to override the `should_load_css` method. The arguments and logic are the same as with scripts. For styles loaded on the front-end it will be the file `css/<prefix>.css`, and for the admin pages it will be the file `admin/css/<prefix>.css`. You can set your own names and even your own directory structure (see the [[Naming Conventions|[Misc]-Naming]]).

### Enqueue more

If you need to load more than one file for script or styles, then you need to override the `enqueue_more` method. It also has two arguments: `$is_frontend` and `$hook` (the last argument is always __null__ for front-end scripts/styles, because it doesn't make sense there). For convenience, you can use the helper methods `sprintf_dir` and `sprintf_uri`, which work similarly to the `sprintf` function, but add plugin directory or *uri* to the beginning of the generated line, respectively. Also there are helper methods `enqueue_style` and `enqueue_script` for adding files on front-end pages and `admin_enqueue_style` and `admin_enqueue_script` for adding files on admin pages. All of these methods have the same set of arguments: `$file` and `$params`. More details about script and styles enqueue parameters are described in the [[Scripts & Styles Params|[Misc]-Enqueue-Params]]. With parameters, you can also specify `defer` and `async` attributes for the script if needed.

```php
protected function enqueue_more($is_frontend, $hook) {
    if($is_frontend) {

        // the styles with path 'css/gallery.css',
        // without dependencies
        // with handle 'gallery'
        // will be added in header
        $this->enqueue_style('gallery');

    } else if(in_array($hook, ['customize.php', 'widgets.php'])) {

        // the script with path 'admin/js/my-colors.min.js',
        // with dependency 'jquery'
        // without wp_localize_script() data (default value),
        // with handle 'my-colors' (default handle)
        // will be added in footer (default value)
        $this->admin_enqueue_script('my-colors', [
            'deps'  => ['jquery'],
        ]);

        // the script with path '/dist/js/more.js',
        // with JS data,
        // with dependency 'lodash' and 'jquery-ui-droppable'
        // with handle 'more-plus'
        // will be added in header
        $filename = 'more';
        $absolute_path = $this->sprintf_dir('/dist/js/%1$s.js', $filename);
        // if we use absolute path then $file should start with '!'
        $this->admin_enqueue_script('!'.$absolute_path, [
            'data'      => ['ajaxurl' => admin_url('admin-ajax.php')],
            'deps'      => ['lodash','jquery-ui-droppable'],
            'handle'    => 'more-plus',
            'bottom'    => false,
        ]);
    }
}

// params to enqueue Google reCAPTCHA script
private function enqueue_recaptcha() {
    $absolute_path = 'https://www.google.com/recaptcha/api.js?hl='.get_locale();
    $this->enqueue_script($absolute_path, [
        'handle'      => 'recaptcha2',
        'bottom'      => false,
        'absolute'    => true,
        'async'       => true,
        'defer'       => true,
    ]);
}
```

### Main script & styles enqueue parameters

Enqueue parameters for the main script & styles can be set via [[your configuration|[Basics]-Config]]. For the front-end, you must set the parameters for the `style` and `script` keys and for [[the Settings Page|[Settings]-Page]] - for the `settings_script` and `settings_style` keys. These are the same parameters used when calling [[enqueue methods|[Misc]-Enqueue-Params]]. Examples of setting parameters for scripts and styles:

```php
protected function config() {
    return  [
        // other config options...         

        // redefine dependencies for scripts and 'in-footer' param
        'script'            => [
            'deps'      => ['jquery'],
            'bottom'    => true,
        ],    
        // redefine dependencies for the Settings Page styles and handle
        'settings_style'    => [
            'deps'	    => ['wp-edit-post', 'wp-editor-font'],
            'handle'    => 'my-gallery',
        ],    

    ];
}
```

### JSON data for the main scripts

By default, a JSON object is created for a JS script, accessible from the script by a variable named `'<prefix>_jsdata'`. You also could rename the variable which will be available in javascript via `jsdata_name` key (see example). For the [[Settings Page|[Settings]-Page]], the variable name will be `<prefix>_settings`. And although this can also be renamed, it is highly discouraged in order to keep the default data set necessary for the framework to work. If additional JS data is required, then you need to set it in [[your configuration|[Basics]-Config]]. Your data will be added to those that the framework creates [[by default|[Basics]-Config#default-configuration]]. You can simply define your data as regular static data, but you can specify the name of a function or a class method as a value for the `data` key, and then this method/function will be called at the time of script enqueue (this is useful when you cannot get the required data at the time of your class creation). Your method/function will be called with an argument `$is_frontend` (which allows you to write just one method for the front-end data and the admin data):

```php

protected function config() {
    return  [
        // other config options...         

        // define as regular static data
        'script'            => [
            'data'  => [
                'jsdata_name'	=> 'myplugin_data',
                'important_id'  => 12345,
            ],
        ],
        // add some data for the Settings Page        
        'settings_script'	=> [
            'data'  => [
                'preview_mode'	=> $this->mode()
            ],
        ],
    ];
}

protected function config() {
    return  [
        // other config options...         

        // define using a callback if the data cannot be obtained
        // at the time of creating the class for the plugin/theme
        'script'            => [
            'data'  => [$this, 'my_jsdata'],
        ],    
    ];
}

protected function my_jsdata($is_frontend) {
    return  $is_frontend ? [
        'jsdata_name'	=> 'myplugin_data',
        'important_id'  => $this->very_important_id,
    ] : [
        'locale'	=> get_locale(),
        'templates'	=> $this->templates(),
        'recaptcha'	=> $this->ajax_recaptcha_data(),
    ];
}
```

### Register without enqueue

If you __only__ need to __register__ the script so that later it will be enqueued, depending on some conditions (for example, when calling the shortcode on the page), then you need to set the `register_only` key to __true__. And after, when the condition is met, call the `enqueue_only` method. This method has two arguments: `$is_style` and `$handle`. The first one defines what will be enqueued - script or style. If `$handle` is *null* or omitted then it will be generated based on the `prefix`. If call the `enqueue_only` method without arguments, both the script and the style with handles based on `prefix` will be enqueued.

```php
protected function enqueue_more($is_frontend, $hook) {
    if($is_frontend) {
        $this->script_handle = $this->enqueue_script('my-gallery', [
            'deps'          => ['jquery'],
            'register_only' => true,    
        ]);
    }
}

public function gallery_shortcode($atts, $content = null) {

    extract(shortcode_atts([
        'columns'       => 3,
        'border'        => 'thin',
    ], $atts));

    // enqueue js script with the stored handle
    $this->enqueue_only(false, $this->script_handle);

    // some shortcode logic here

    return $shortcode_output;
}
```
