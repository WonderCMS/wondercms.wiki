## wCMS::set()
- can be used to save data to database.js

### Examples
```
// Set new website title 
wCMS::set('config', 'siteTitle', 'My website title');
```

```
// Set current theme to "default"
wCMS::set('config', 'theme', 'default');
```

### Additional examples
```
// Set title for "Page-name"
wCMS::set('pages', 'Page-name', 'title', 'Your title here');
```

```
// Set content for "Page-name"
wCMS::set('pages', 'Page-name', 'content', 'Page content here');
```

```
// Set SEO keywords for "Page-name"
wCMS::set('pages', 'Page-name', 'keywords', 'Page, keywords, here');
```


```
// Set SEO description for "Page-name"
wCMS::set('pages', 'Page-name', 'description', 'Page description for search engines.');
```

To make this even easier to understand, take a look at the default database structure, and you'll quickly notice how you can set data to it.
- [Default database structure](https://github.com/robiso/wondercms/wiki/Default-database.js)

Additional links
- [How to get data from database](https://github.com/robiso/wondercms/wiki/Get-data-from-database)