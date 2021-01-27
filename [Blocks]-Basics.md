## Custom Blocks Basics

If you plan to support custom blocks for WordPress Block Editor in a plugin/theme, then the framework has some functionality, which makes it easier to create such blocks.

Basically, all the functionality of custom blocks is implemented in JavaScript and it takes little effort and a little PHP code to register and activate them in WordPress. And precisely because these actions are quite the same and are repeated from project to project - all this was moved into a separate block of functionality, which is implemented in this framework as an [[add-on|[Addons]-Basics]].

In order to use this functionality, you need to specify a list of blocks in [[your configuration|[Basics]-Config]].

### Blocks Names and Namespace

The minimum you should do is specify the names of the block/blocks you are going to support. This is done through the `blocks` key in the `blocks` section of the configuration. You can specify one name or an array of names if you want to register multiple blocks. The names can be specified together with the namespace in the form `myplugin/block-one` or you can specify the `namespace` separately and list only the block names (in this case, the namespace you specified will be added to the block name automatically). You can also change which blocks are available on your front-end (by default, all are assumed to be available).

```php
protected function config() {
    return  [
        // other config options...         

        // custom blocks
        'blocks'          => [
            'namespace'         => 'myplugin',
            'blocks'            => ['block-one', 'block-two'],
            'frontend_blocks'   => 'block-one',
        ],
    ];
}
```

### Scripts & Styles

The main functionality of the blocks is implemented in JavaScript. That is why the script for your blocks will be loaded automatically when requested by WordPress. The name for the script and its location will be generated based on [[Naming Conventions|[Misc]-Naming]]. You can change this by overriding the `handle` key in the config. If you do not need to load CSS styles for the WordPress Block Editor, then you need to set the `load_css` key to __false__ (here we are talking about the styles that are required by your blocks in the Block Editor, but not those that are needed for the block to display correctly on front-end - they will be discussed below).
