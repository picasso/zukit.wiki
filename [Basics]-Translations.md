## Translations

The framework supports loading translations for both PHP files (in `.MO` format) and JS files (in `.JSON` format). To do this, you need to add parameters to [[your configuration|[Basics]-Config]].

If the `domain` key is given, then its value will be used as the `Text Domain`. If the `domain` key is not found in the configuration, then the framework will use `prefix` as domain. The `path` key must point to the directory containing the translation files. If the `path` key is not found in the configuration, then translations won't be loaded:

```php
protected function config() {
    return  [
        // other config options...         

        // translations
        'translations'  => [
            'path'    => 'lang',
            'domain'  => 'myplugin',
        ],    
    ];
}
```

------------------------------------------------------
&#x2668; Useful Tips

For working with translations, I recommend using the translation editor [Poedit](https://poedit.net). It does an excellent job of creating and updating `.MO `files, but unfortunately (*yet?*) does not allow you to create the `JSON` files required for translation functions under __Gutenberg__. To overcome this problem, I wrote several scripts that automate the creation and correct renaming of files. These scripts require the installation of `WP-CLI` and` replace-in-file` node module to work. The main script to work with is `translate.sh`. If you call it with the `--help` parameter, it will show all the options necessary for operation. You can modify it to fit your needs, if necessary:

```shell
#  install WP-CLI
$ curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
$ chmod +x wp-cli.phar
$ sudo mv wp-cli.phar /usr/local/bin/wp

#  install 'replace-in-file'
npm install --save-dev replace-in-file

# execute script
$ sh translate.sh -f lang/it_IT.po -d myplugin
```
------------------------------------------------------
