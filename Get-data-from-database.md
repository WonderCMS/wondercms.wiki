## $Wcms->get()
- can be used to get data from database.js
- **$Wcms->get('pages', 'PAGENAME')->PARAM;**
  - Param examples: title, content, keywords, description
# WonderCMS 3.0.0 and above
Explanation of **PAGENAME** and **PARAM** and how they can be used:
- **PAGENAME** - name of the page you want to get data from. For this example, we will use the page _about_.
- **PARAM** - page parameter. Available page parameters (for pages) are:
  - content
    - example: `<?php echo $Wcms->get('pages', 'about')->content; ?>` returns _content_ for page about
  - title
    - example: `<?php echo $Wcms->get('pages', 'about')->title; ?>` returns _title_ for page about
  - description
    - example: `<?php echo $Wcms->get('pages', 'about')->description; ?>` returns _description_ for page about
  - keywords
    - example: `<?php echo $Wcms->get('pages', 'about')->keywords; ?>` returns _keywords_ for page about
  - other PARAMs are available with plugins (such as additional contents)


## Get dynamic page content
- `<?php echo $Wcms->page('content'); ?>` returns _content_ for current page
- `<?php echo $Wcms->page('title'); ?>` returns _title_ for current page
- `<?php echo $Wcms->page('keywords'); ?>` returns _keywords_ for current page
- `<?php echo $Wcms->page('description'); ?> ` returns _description_ for current page

## How to get other data (data unrelated to pages)
Getting other data using the Wcms get function **$Wcms->get('config', 'PARAM');** (notice how the syntax is shorter than fetching page data shown above).

- Available PARAMs for config
  - dbVersion
    - example: `<?php echo $Wcms->('config', 'dbVersion'); ?>` returns _database version_
  - siteTitle
    - example: `<?php echo $Wcms->('config', 'siteTitle'); ?>` returns _main website title_
  - theme
    - example: `<?php echo $Wcms->('config', 'theme'); ?>` returns current chosen theme
  - defaultPage
    - example: `<?php echo $Wcms->('config', 'defaultPage'); ?>` returns the default home page
  - login
    - example: `<?php echo $Wcms->('config', 'login'); ?>` returns the default login URL 
  - password
    - example: `<?php echo $Wcms->('config', 'password'); ?>` returns hashed password
  - menuItems
    - example: `<?php echo $Wcms->('config', 'menuItems'); ?>` returns each menu item as list item `<li><a href="//example.com/home">home</a></li>`


# WonderCMS 2.7.0 and below
Explanation of **PAGENAME** and **PARAM** and how they can be used:
- **PAGENAME** - name of the page you want to get data from. For this example, we will use the page _about_.
- **PARAM** - page parameter. Available page parameters (for pages) are:
  - content
    - example: `<?php echo wCMS::get('pages', 'about')->content; ?>` returns _content_ for page about
  - title
    - example: `<?php echo wCMS::get('pages', 'about')->title; ?>` returns _title_ for page about
  - description
    - example: `<?php echo wCMS::get('pages', 'about')->description; ?>` returns _description_ for page about
  - keywords
    - example: `<?php echo wCMS::get('pages', 'about')->keywords; ?>` returns _keywords_ for page about
  - other PARAMs are available with plugins (such as additional contents)


## Get dynamic page content
- `<?php echo wCMS::page('content'); ?>` returns _content_ for current page
- `<?php echo wCMS::page('title'); ?>` returns _title_ for current page
- `<?php echo wCMS::page('keywords'); ?>` returns _keywords_ for current page
- `<?php echo wCMS::page('description'); ?> ` returns _description_ for current page

## How to get other data (data unrelated to pages)
Getting other data using the wCMS get function **wCMS::get('config', 'PARAM');** (notice how the syntax is shorter than fetching page data shown above).

- Available PARAMs for config
  - dbVersion
    - example: `<?php echo wCMS::get('config', 'dbVersion'); ?>` returns _database version_
  - siteTitle
    - example: `<?php echo wCMS::get('config', 'siteTitle'); ?>` returns _main website title_
  - theme
    - example: `<?php echo wCMS::get('config', 'theme'); ?>` returns current chosen theme
  - defaultPage
    - example: `<?php echo wCMS::get('config', 'defaultPage'); ?>` returns the default home page
  - login
    - example: `<?php echo wCMS::get('config', 'login'); ?>` returns the default login URL 
  - password
    - example: `<?php echo wCMS::get('config', 'password'); ?>` returns a hashed password
  - menuItems
    - example: `<?php echo wCMS::get('config', 'menuItems'); ?>` returns each menu item as list item `<li><a href="//example.com/home">home</a></li>`

### Helpful links
- [Default database structure](https://github.com/robiso/wondercms/wiki/Default-database.js)
- [How to get data from database](https://github.com/robiso/wondercms/wiki/Get-data-from-database)