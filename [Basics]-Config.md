## Plugin/Theme Configuration

The main way to customize the framework to work with your plugin or theme is by changing configuration options. To do this you need to override the `config` method in which to return an array with some keys. Almost all keys are optional except for the `prefix` key, which must contain some unique name used in many framework methods later.

```php
protected function config() {
    return  [
        'prefix'    => 'myplugin',
        // set true if 'Zukit' JS & CSS for 'Options Page' should be loaded
        'zukit'     => true,         
        // default values for plugin/theme options
        'options'   => [
            'option1'   => true,
            'option2'   => false,
            'option3'   => 'somevalue',
        ],
    ];
}
```

You can add any of your custom values to __configuration__, but just make sure that the key names do not overlap with those already existing in the framework (see below).

### Getting configuration value

The `get` method is used to get the __configuration__ value for a given key. If argument `$key` contains *path* (dots separated keys) then the value will be get from nested config.

```php
$options = get_option($this->get('options_key'));

$namespace = sprintf('%1$s/v%2$s', $$this->get('api.root'), $$this->get('api.version'));

```

### Default configuration

If some key is missing in your configuration, then it will be taken from the default configuration. The default values are shown below (this is not real code, but simply a "description" of all the defaults - in reality, the default values are initialized in different parts of the code). The values in `<angle brackets>` are the values that will be replaced in real code with the values of your plugin/theme.

```php
    [
        // will be added to all handles on frontend
        'suffix'        => 'frontend',

        // set true if 'Zukit' JS & CSS for 'Settings Page' should be loaded
        'zukit'         => false,     

        // default values for plugin/theme options
        'options'       => [],
        // key to store options in the database
        'options_key'   => '<prefix>_options',

        // front-end script & style
        'script'	=> [
            'deps'      => [],
            'data'      => [
                'ajaxurl'      => admin_url('admin-ajax.php'),
                'nonce'        => wp_create_nonce('<prefix>_ajax_nonce'),
                'slug'         => '<slug>',
            ],
            'handle'    => '<prefix>-<suffix>',
        ],
        'style'		=> [
            'deps'      => [],
            'handle'    => '<prefix>-<suffix>',
        ],

        // plugin/theme settings page script & style
        'settings_script'	=> [
            'deps'      => ['zukit'],
            'data'      => [
                'jsdata_name'   => '<prefix>_settings',
                'router'        => '<router>',
                'options'       => '<options>',
                'info'          => '<info>',
                'debug'         => '<debugdata>',
                'actions'       => '<actions>',
            ],
            'handle'    => '<prefix>',
        ],
        'settings_style'	=> [
            'deps'      => ['zukit'],
            'handle'    => '<prefix>',
        ],

        // admin settings
        'admin'         => [
            'hook'          =>	'options-general.php',
            'title'         =>	'<Plugin/Theme Name> Options',
            'menu'          =>	'<Plugin/Theme Name>',
            'permissions'   =>	'manage_options',
            'slug'          =>	'<prefix>-settings',            
        ],

        // appearance
        'appearance'    => [
            'icon'          => '<images/logo.svg>',
            'colors'        => [],
        ],

        // translations
        'translations'  => [
            'path'          => '<Plugin/Theme DomainPath>',
            'domain'        => '<Plugin/Theme TextDomain>' ?? '<prefix>',
        ],

        // REST API & Ajax
        'api'           => [
            'nonce'         => '<prefix>-ajax_nonce',
            'root'          => '<prefix>',  // Custom REST API namespace root
            'version'       => 1,           // Custom REST API namespace version
        ],

        // Gutenberg Custom blocks
        'blocks'        => [ 			
            'blocks'            => [],
            'frontend_blocks'   => [],
            'namespace'         => null,

            // instance of class inheriting the class 'zukit_Blocks' if was created
            'instance'          => null,

            // scripts and styles we should load for the WordPress Block Editor (Gutenberg)
            'load_zukit'        => true,
            'load_css'          => true,
            'load_frontend_css' => true,
            'load_frontend_js'  => false,
            'handle'            => null,

            'dynamic'           => false,
            'metakeys'          => false,
            'no_excerpt'        => false,
        ],
    ];
```
