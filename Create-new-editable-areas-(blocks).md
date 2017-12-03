## What are editable blocks
Blocks are _static_ editable blocks of content. In other words: static editable areas.

## What are editable areas
- Regular editable areas are _dynamic_ and different for each page.

## How to display regular editable areas and how to display blocks (static editable areas)
- Displaying dynamic page content (regular editable areas) is done with `<?=wCMS::page('content')?>`
- Displaying blocks (static editable areas) is done with: `<?=wCMS::block('yourEditableBlock')?>`

### Creating new editable areas with a plugin.
1. Download the [additional contents plugin](https://github.com/robiso/wondercms-plugins/releases/download/additional-contents/addition_contents.zip), unzip and upload to your plugins folder.
2. A green "+" will appear on your website, enabling you to create new editable areas easily and additionally hide/show them for each page.

### Creating new blocks with functions.php.
1. Create functions.php file in your theme folder.
2. Paste the following code into functions.php - **newEditableArea** can be renamed to anything else.
```
<?php
	function newEditableArea() {
		// Check if the newEditableArea area is already exists, if not, create it
		if (empty(wCMS::get('blocks','newEditableArea'))) {
			wCMS::set('blocks','newEditableArea', 'content', 'Your content here.');
		}

		// Fetch the value of the newEditableArea from database
		$value = wCMS::get('blocks','newEditableArea','content');
		// If value is empty, let's put something in it by default
		if (empty($value)) {
			$value = 'Empty content';
		}
		if (wCMS::$loggedIn) {
			// If logged in, make it editable
			return wCMS::block('newEditableArea');
		}
		// If not logged in, return non-editable block
		return $value;
	}
?>
```
3. Save functions.php and the changes made.
4. Open theme.php and paste `<?=newEditableArea()?>` anywhere you wish to display this new editable area.

You have now successfully created your first editable block called **newEditableArea** with the help of a function.

> NOTE: Since the above `<?=newEditableArea()?>` is used for creating the new editable block and not displaying it, you can now call `<?=wCMS::block('newEditableArea')?>` instead of the function`<?=newEditableArea()?>`, to avoid additional checks and calls. This way you are not calling the newEditableArea function, but calling `wCMS::block('newEditableArea') `directly from the database.