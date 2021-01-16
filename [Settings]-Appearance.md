## Settings Page Appearance

To a certain extent, you can change the appearance of the settings page. To do this, you need to add parameters to [[your configuration|[Basics]-Config]].

At the moment, you can set the icon that will be displayed in the header, as well as change some colors. If the `icon` key is given, then its value will be used as the SVG element. If the `icon` key is not found in the configuration, then the framework will try to load the SVG from the `images/logo.svg` file, otherwise the icon will not be displayed. If colors are specified, they will be used for some elements, instead of default values:

```php
protected function config() {
    return  [
        // other config options...         

        // appearance
        'appearance'    => [
            'icon'          => $myplugin_svg,    
            'colors'        => [
                'backdrop'      => '#f0f2f1',
                'header'        => '#b1eed5',
                'title'         => '#016760',
            ],
        ],
    ];
}
```
