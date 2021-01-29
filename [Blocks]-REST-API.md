## REST API requests and Custom Stores

There are situations when a custom block needs additional data from the server. This can be either single requests or the need to organize your own custom store and its synchronization with the server. For simple requests, you can use [the functionality of WordPress](https://developer.wordpress.org/block-editor/packages/packages-api-fetch/) or the functions that come with the framework. Using the framework functions makes working with the REST API a little easier.

> &#x2757; Требует доработки API и примеры

### Read-only store that can be extended

The framework supports a custom store in which you can add your data. In a basic configuration, this store returns a set of SVG loaders that can be used in your components. The [Zu Media  plugin](https://github.com/picasso/zumedia) supplements the store with information about folders and galleries. You can also add your own data to this store - how to do this on the server side is detailed in [[Extending zudata|[Basics]-Ajax#extending-zudata]].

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



> &#x2757; Please note
