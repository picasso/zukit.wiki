## Admin page and admin menu

The framework assumes the creation of a settings page using Gutenberg components, so the functionality of methods for the plugin/theme admin is quite minimal. You can modify admin parameters (hook, title, etc.) in [[your configuration|[Basics]-Config]].

### Activation & deactivation

If you need to perform any actions when activating or deactivating a plugin/theme, then you need to override the `on_activation` and `on_deactivation` methods accordingly.

```php
// delete plugin options on deactivation

protected function on_deactivation() {
    delete_option($this->get('options_key'));
}
```

### Extending plugin information

By default, a panel is displayed in the sidebar on the plugin/theme Settings Page, which contains the name of the plugin/theme, the current version and the name of the author with a link to its site. You can add your information to this panel. To do this, you need to override the `extend_info` method. This is described in detail in the [[Sidebar info|[Settings]-Sidebar#sidebar-info]].

### Admin menu

> &#x2757; Description required

### Miscellaneous

Class `'zukit-settings'` will be automatically added to the body on the plugin/theme settings page. This will allow you to create more specific CSS rules.

### Temporary image
![kristina2](https://github.com/user-attachments/assets/bca1c6de-5557-44e0-b75f-4862288e0aa0)
