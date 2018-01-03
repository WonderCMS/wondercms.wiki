### List of hooks/listeners
- Used for attaching your functions to WonderCMS
```
 wCMS::addListener('page', 'yourFunctionName');
 wCMS::addListener('js', 'yourFunctionName');
 wCMS::addListener('css', 'yourFunctionName');
 wCMS::addListener('settings', 'yourFunctionName');
 wCMS::addListener('menu', 'yourFunctionName');
 wCMS::addListener('getMenuSettings', 'yourFunctionName');
 wCMS::addListener('footer', 'yourFunctionName');
```

#### Check out this [simple hits counter plugin](https://github.com/robiso/wondercms-plugins/blob/master/plugins/hits-counter/hits-counter.php) to see how simple it is to create plugins.