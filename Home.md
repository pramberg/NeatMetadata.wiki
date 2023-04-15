## Getting Started
After installing the plugin, it is easy to get started. The plugin simply adds an extension to the **Details** panel for variables added in a blueprint. So simply select a variable in a blueprint and you will be able to add whatever metadata is supported for that variable type. Below is an example of what it could look like for a float variable.

[[https://github.com/pramberg/NeatMetadata/blob/main/Documentation/Example_FloatVariable.png|alt=Example of a float variable being edited]]

## Examples
The plugin ships with a blueprint that demonstrates a lot of the available features. Navigate to the plugin's **Content** folder and drag the *B_NeatMetadata_Examples* blueprint into a level to try out the variables with various metadata assigned. Then you can open the blueprint and look at how a specific feature you're interested in is implemented.

## Exposing your own metadata
If you have added custom metadata in your project that you want to expose, you may create a subclass of `UNeatMetadataCollection` or `UNeatMetadataCollectionStruct`. This can be done in both C++ and blueprint, although blueprint support is extremely barebones, and requires that the blueprint is manually loaded on startup.

After that you may add variables with the exact name of the metadata you want to expose to that new class.

## Tweaking Settings
This plugin exposes both project settings and user settings, located in under the Plugins category, with the *NeatMetadata* name.
### Project Settings
Project settings for NeatMetadata involves either allowing or denying certain metadata collections from appearing. If both of these arrays are empty, all collections will be visible, which is the default behavior.

If you choose to create your own collections and groups, this is also where you can add tooltips to groups.
### User Settings
Individual users can choose to enable the option to view all metadata assigned to a variable. This can be helpful if you need to debug something, or want to remove metadata after having changed the type of a variable. It is however not recommended to enable for inexperienced users, since it increases the risk of specifying incorrect values.