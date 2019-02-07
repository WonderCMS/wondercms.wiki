### Creating a plugin is easy
- Each plugin has to be in it's own folder (example.com/plugins/**pluginFolderName**/).
- Each plugin can have unlimited number of files.
- WonderCMS will automatically include your plugin and plugin files.
- Make sure your main PHP plugin file is named the same as the directory it's in.
  - If your plugin name is test, the plugin folder should be "_test_" and the main PHP file should be _test.php_.

### List of available hooks/listeners
- Listeners are used for attaching your functions to different parts of WonderCMS.
- These hooks can be used inside your plugin PHP files (example.com/plugins/pluginFolderName/**pluginFolderName.php**).
```
 wCMS::addListener('page', 'yourFunctionName'); // attach your function to the page
 wCMS::addListener('js', 'yourFunctionName'); // can be used for additional JavaScript
 wCMS::addListener('css', 'yourFunctionName'); // can be used for additional CSS
 wCMS::addListener('settings', 'yourFunctionName');
 wCMS::addListener('menu', 'yourFunctionName');
 wCMS::addListener('getMenuSettings', 'yourFunctionName');
 wCMS::addListener('footer', 'yourFunctionName');
```

## Simple plugin example: [hits counter plugin](https://github.com/robiso/wondercms-plugins/blob/master/plugins/hits-counter/hits-counter.php)

## How do I make my plugin downloadable by others?
- Create a ZIP file of your plugin folder. If your plugin folder is "myAwesomePlugin", create a ZIP file of the "myAwesomePlugin" folder.
- Upload ZIP file to GitHub (as a release file).
- Anyone with your ZIP link will be able to install your plugin through the WonderCMS Settings panel.