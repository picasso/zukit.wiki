## Panels

It is recommended to use the built-in panel control mechanism to create groups of options or sections to display settings and data. To do this, you need to use the `ZukitPanel` component instead of the `Panel` component that is included in Gutenberg. You also need to pass the `panels` object to the `renderPage` function when creating the page. The object should contain the panel title, default value and panel dependency on plugin/theme option (*optional*). If the dependency is specified, the panel will be automatically hidden if the option value is __false__. Using the panel system will allow you to hide and show panels with toggles in the sidebar and also store their state in the database.

&#x2757; Please note that if you use the `depends` key specifying the option that the panel depends on, then you must pass the `options` as one of props for `ZukitPanel` component, otherwise the check algorithm will not work correctly (see example):
```js
// WordPress dependencies

const { __ } = wp.i18n;
const { RangeControl, ToggleControl } = wp.components;

// Zukit dependencies

const { renderPage } = wp.zukit.render;
const { ZukitPanel } = wp.zukit.components;

// keys in this object - are ids that you should use with 'ZukitPanel' component
const panelsData = {
	section1: {
		value: true,
		label: __('Section One', 'myplugin'),
		// This will hide this panel when option is false
		depends: 'option2',
	},
	section2: {
		value: true,
		label: __('Small but important Section', 'myplugin'),
	},
};

const EditMySettings = ({
		options,
		updateOptions,
}) => {

	return (
        <>
            <ZukitPanel id="section1" options={ options } initialOpen={ false }>
                <RangeControl
                    label={ __('Tree Animation Speed, ms', 'myplugin') }
                    value={ options.anim_speed }
                    onChange={ value => updateOptions({ anim_speed: value }) }
                    step={ 100 }
                    min={ 200 }
                    max={ 600 }
                />
            </ZukitPanel>
            <ZukitPanel id="section2">
                <ToggleControl
                    label={ __('Something small', 'myplugin') }
                    checked={ !!options.small }
                    onChange={ () => updateOptions({ small: !options.small }) }
                />
            </ZukitPanel>
        </>
	);
};

renderPage('myplugin', {
	edit: EditMySettings,
	panels: panelsData,
});
```
