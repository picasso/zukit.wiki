## Settings page for plugin/theme

In order to create the Settings Page for the plugin/theme, you need to create a JS script that will be loaded in the WordPress admin mode. All Gutenberg components are based on [React](https://reactjs.org), so without knowing this library it will be very difficult. But first, you can just copy the example. Even using the default parameters, you will get a page displaying your plugin/theme settings and can easily change them:

```js
// WordPress dependencies

const { __ } = wp.i18n;
const { PanelBody } = wp.components;

// Zukit dependencies

const { renderPage, toggleOption, selectOption } = wp.zukit.render;

// Options labels and descriptions

const optionsData = {
	option1: {
		label: 	__('Use Option1?', 'myplugin'),
		help:	__('Detailed description for option1.', 'myplugin'),
	},
	option1_1: {
		label: 	__('Use Option1_1?', 'myplugin'),
		help:	__('Detailed description for option1_1.', 'myplugin'),
        // will be displayed only when 'option1' is true
        depends: 'option1',
        // divider will be added after this option
        // 2em -> margins above and under the divider
		divider: 2,
	},
	option2: {
		label: 	__('Use Option2?', 'myplugin'),
		help:	__('Detailed description for option2.', 'myplugin'),
	},
};

const selectData = {
	id: 'font_size',
	label: 	__('Font Size', 'myplugin'),
	help:	__('Choose which page slug will be considered as a gallery', 'myplugin'),
	options: [
		{ value: 'small', label: __('Small font size', 'myplugin') },
		{ value: 'normal', label: __('Normal font size', 'myplugin') },
		{ value: 'large', label: __('Large font size', 'myplugin') },
	],
	defaultValue: 'normal',
}

const EditMySettings = ({
		title,
		options,
		updateOptions,
}) => {

	return (
		<PanelBody title={ title }>
			{ toggleOption(optionsData, options, updateOptions) }
			{ selectOption(options[selectData.id], selectData, updateOptions) }
		</PanelBody>
	);
};

renderPage('myplugin', {
    edit: EditMySettings,
});
```

This example will work provided that the `prefix` key is defined in [[your configuration|[Basics]-Config]] as `myplugin`.

More details on how to create your own component for [[Edit Settings|[Settings]-Edit-Component]].
