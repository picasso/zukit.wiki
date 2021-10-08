## REST API requests and Custom Stores

There are situations when a custom block needs additional data from the server. This can be either single requests or the need to organize your own custom store and its synchronization with the server. For simple requests, you can use [the functionality of WordPress](https://developer.wordpress.org/block-editor/packages/packages-api-fetch/) or the functions that come with the framework. Using the framework functions makes working with the REST API a little easier.

> &#x2757; Требует доработки API и примеры

### Read-only store that can be extended

The framework supports a custom store in which you can add your data. In a basic configuration, this store (`zudata`) returns a set of SVG loaders that can be used in your components. The [Zu Media  plugin](https://github.com/picasso/zumedia) supplements the store with information about folders and galleries. You can also add your own data to this store - how to do this on the server side is detailed in [[Extending zudata|[Basics]-REST-Ajax#extending-zudata]].

To simplify the work with this store in JavaScript, it is recommended to use custom hooks that are included in the framework.

```js
// WordPress dependencies

const { map } = lodash;
const { __ } = wp.i18n;
const { Spinner, SelectControl } = wp.components;
const { useState } = wp.element;

// Zukit dependencies

const { useFolders, useGalleries, useLoaders } = wp.zukit.data;
const { LoaderControl, Loader } = wp.zukit.components;

const SomeBlockEdit = ({
    attributes,
    setAttributes,
}) => {

    const { loader } = attributes;

    const [ currentFolder, setCurrentFolder ] = useState(0);
    const [ currentGallery, setCurrentGallery ] = useState(0);

    const loaders = useLoaders();

    // const folders = useFolders();
    // const unsortedFolderOptions = map(folders, val => ({ label: val.title, value: val.id }));

    // if second argument 'asOptions' is true, then return folders formatted for SelectControl
    // sorted and with nested levels
    const folderOptions = useFolders(null, true);

    const galleries = useGalleries();
    const galleryOptions = map(galleries, val => ({ label: val.title, value: val.id }));

    return (
        <div>
            { !folderOptions ? <Spinner/> : (
                <SelectControl
                    id="folders"
                    label={ __('Folders', 'myplugin') }
                    value={ currentFolder }
                    onChange={ value => setCurrentFolder(value) }
                    options={ folderOptions }
                />
            ) }
            { !galleries ? <Spinner/> : (
                <SelectControl
                    id="galleries"
                    label={ __('Galleries', 'myplugin') }
                    value={ currentGallery }
                    onChange={ value => setCurrentGallery(value) }
                    options={ galleryOptions }
                />
            ) }
            <LoaderControl
                shape={ loader }
                loaders={ loaders }
                setAttributes={ setAttributes }
            />
        </div>
    );
};

export default SomeBlockEdit;
```

### Plugin/theme options store

Read-only store `zudata` does not require a `router` to work. Therefore, custom hooks can be used immediately to access the data of this store. Unlike `zudata`, custom store for plugin/theme `options` requires a [[router|[Basics]-REST-Ajax#rest-api-router]]. And to use custom hooks for this store, you need to create them using a special function. Your JavaScript receives a router for working with the REST API as part of a JSON object (for more details, see section [[Scripts & Styles|[Basics]-Scripts-and-Styles#json-data-for-the-main-scripts]]).

After creating a store you get 4 custom hooks. Two for getting and setting a value by single key and two for group operations with options.

> &#x2757; Don't forget to register the store you created (the store for `zudata` is automatically registered, for options you must do this in your code).

```js
// WordPress dependencies

const { map } = lodash;
const { __ } = wp.i18n;
const { Spinner, SelectControl } = wp.components;

// Zukit dependencies

export const { externalData } = wp.zukit.utils;
const { setupOptionsStore } = wp.zukit.data;
const { LoaderControl, Loader } = wp.zukit.components;

// Gets JSON data from PHP
const pluginData = externalData('myplugin_blocks_data');

const themeOptions = [
    { value: 'light', label: __('Light Theme', 'myplugin') },
    { value: 'dark', label: __('Dark Theme', 'myplugin') },
    { value: 'red', label: __('Red Theme', 'myplugin') },
];

// Setup and register Options Store -------------------------------------------]

const { router } = pluginData;

const {
    registerOptionsStore,
    useGetOption,
    useSetOption,
    // useGetOptions,
    // useUpdateOptions,
} = setupOptionsStore(router);

registerOptionsStore();

const SomeBlockEdit = () => {

    const setOption = useSetOption();
    const theme = useGetOption('theme');

    return (
        <div>
            { option1 === null ? <Spinner/> : (
                <SelectControl
                    id="theme"
                    label={ __('Plugin Theme', 'myplugin') }
                    value={ theme }
                    onChange={ value => setOption('theme', value) }
                    options={ themeOptions }
                />
            ) }
        </div>
    );
};

export default SomeBlockEdit;
```

### Plugin/theme custom store

There are situations when you need to maintain your own store with the data necessary for the plugin/theme to work. In this case, you can also use the functionality of the framework.

The easiest way is to use special REST API methods `cuget` and `cuset` - how to do this on the server side is detailed in [[Custom REST API endpoints|[Basics]-REST-Ajax#custom-rest-api-endpoints-simple-way]].

If you do not need complex data processing, then the default values are enough. You just need to define the name of the store, choose whether you will save data in the store or it will only be read-on and define a `fetchKey` that will connect your store with processing REST API requests on the server (`$request_id` argument for the `get_custom_value` and` set_custom_value` methods):

```js

// Zukit dependencies

const { setupStore } = wp.zukit.data;

// Create and register my custom store

const MY_STORE = 'mypluging/stats';
const fetchKey = 'my_stats';

const { register: registerMyStore } = setupStore({
    name: MY_STORE,
    fetchKey,
});

registerMyStore();
```

I recommend creating custom hooks to make it easier to work with the store.


```js
// WordPress dependencies

const { useSelect, useDispatch } = wp.data;

// Custom hooks which get and set my custom store data
const useStats = (key, params) => {
	const { data = null } = useSelect((select) => {
		return { data: select(MY_STORE).getValue(key, params) };
	}, [key, params]);

	return isEmpty(data) ? null : data;
};

const useSetStats = () => {
    const { updateValues } = useDispatch(MY_STORE);
    return (key, value) => updateValues({ [key]: value });
};
```
