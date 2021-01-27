## Custom Blocks Basics

If you plan to support custom blocks for WordPress Block Editor in a plugin/theme, then the framework has some functionality, which makes it easier to create such blocks.

Basically, all the functionality of custom blocks is implemented in JavaScript and it takes little effort and a little PHP code to register and activate them in WordPress. And precisely because these actions are quite the same and are repeated from project to project - all this was moved into a separate block of functionality, which is implemented in this framework as an [[add-on|[Addons]-Basics]].

In order to use this functionality, you need to specify a list of blocks in [[your configuration|[Basics]-Config]].

### Blocks Names and Namespace

The minimum you should do is specify the names of the block/blocks you are going to support. This is done through the `blocks` key in the `blocks` section of the configuration. You can specify one name or an array of names if you want to register multiple blocks. The names can be specified together with the namespace in the form `myplugin/block-one` or you can specify the namespace separately and list only the block names (in this case, the namespace you specified will be added to the block name automatically). You can also change which blocks are available on your front-end (by default, all are assumed to be available).

```php
protected function config() {
    return  [
        // other config options...         

        // custom blocks
        'blocks'			=> [
            'namespace'         => 'myplugin',
            'blocks'            => ['block-one', 'block-two'],
            'frontend_blocks'   => 'block-one',
        ],
    ];
}
```

### Scripts & Styles

Основная функциональность блоков реализуется на JavaScript. Собственно поэтому скрипт для ваших блоков будет загружаться автоматически по запросу WordPress. Имя для скрипта и его расположение будет сформировано на базе [[Naming Conventions|[Misc]-Naming]]. Вы можете изменить это переопределив ключ `handle` в конфигурации. Если вам не требуется загружать CSS стили для Gutenberg Blocks редактора, то вам нужно задать ключ `load_css` установленым в __false__ (тут речь идет о стилях, которые требуются вашим блокам в редакторе Gutenberg, но не о тех, что нужны блоку для правильного отображения на front-end - о них речь пойдет ниже).
