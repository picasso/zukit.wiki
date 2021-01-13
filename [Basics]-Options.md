## Plugin/Theme Options

To work with options, it is recommended to use class methods.
> &#x2757; Please note that you cannot use these methods in the `construct_more` method, since the `options` there are not yet *synchronized* with the class methods.

- methods `options` and `update_options` are used to get __options__ and update them;
- the `reset_options` method is used to reset __options__ to default values. On the settings page, a button is automatically created that calls this method via AJAX;
- the `get_option` method is used to get the __options__ value for a given key. If argument `$key` contains *path* (dots separated keys) then the value will be get from nested options;
- the `set_option` method is used to set the __options__ value for a given key and then update `options` in WordPress. Option `$value` cannot be `undefined` or `null`! Use `del_option` method to remove option by key. If argument `$key` contains *path* (dots separated keys) then the required key will be found in nested options. By default, if a path to a nonexistent object is given, then nothing will happen and the option value will not be saved. To change this behavior, you need to set the internal variable `path_autocreated` to` true` before using the `set_option` method. Then, if a portion of path doesn't exist, it's created:

```php
protected function construct_more() {
    // some other logic...
    $this->path_autocreated = true;
}
```

- the `is_option` method is used to compare the value by the given key with the second argument of the method. For types `bool`, `int` and` string`, a cast to required value type occurs;

```php
if($this->is_option('option1')) {
    add_action('pre_get_posts', [$this, 'pre_get_attachments']);
}

if($this->is_option('option3', 'value3')) {
    add_image_size($name, $width, $height, $crop);
}

// will be set ['more_option' => ['nextkey' => true]]
$this->set_option('more_option.nextkey', true);

```
