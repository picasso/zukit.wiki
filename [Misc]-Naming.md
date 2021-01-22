## Naming Conventions

The framework assumes a specific __folders/directories__ structure and default __filenames__. Usually a plugin has only one JS script file and one style file (or even none). In order to avoid the constant transfer of file names and their `handles`, this naming convention was created, which is used by default. Of course, you can intervene in this process, set your own names and even your own directory structure (how to do this is described in the [[Folder Structure|[Misc]-Enqueue-Params#folder-structure]] topic).

### Defaults

By default, the following names will be used:

The script/style names will be equivalent to the `prefix` you set in [[your configuration|[Basics]-Config]]. Styles and scripts will be placed inside `/css/` and `/js/` folders, respectively. Styles and scripts for admin pages will be additionally placed in the `/admin/` folder, that is, the scripts will be in `/admin/js/` folder.


The general plugin/theme `prefix` will be automatically added to the names of scripts/styles for add-ons (unless you force this off for a specific script/style as indicated in the [[Add-on Scripts & Styles|[Addons]-Basics#add-on-scripts--styles]]).

The suffix `'blocks'` will be automatically appended to the script/style file names for your [[Custom Blocks|[Blocks]-Basics]].

### Example for naming conventions

As an example, if the `prefix` for plugin you want to create is `'myplugin'`, its directory and file structure might look something like this (but not necessarily exactly the same):

```shell
    ├── myplugin.php
    ├── README.md
    ├── ...
    ├── zukit
    │    ├── ...
    │    └── ...
    │
    ├── includes
    │    ├── ...
    │    └── myplugin-class.php
    │
    ├── js
    │    ├── ...  
    │    └── myplugin.min.js
    │
    ├── css
    │    ├── ...  
    │    └── myplugin.css
    │
    ├── admin
    │    ├── js
    │    │    ├── myplugin.min.js
    │    │    ├── myplugin-colors.min.js
    │    │    ├── ...    
    │    │    └── myplugin-blocks.min.js
    │    └── css
    │         ├── myplugin.css
    │         ├── myplugin-colors.css
    │         ├── ...    
    │         └── myplugin-blocks.css
    ├── ...
    └── ...
```
