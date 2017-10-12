## How to create new editable areas (2 options)


### Creating new editable areas with a plugin.
1. Download the [additional contents plugin](https://github.com/robiso/wondercms-plugins/releases/download/additional-contents/addition_contents.zip), unzip and upload to your plugins folder.
2. A green "+" will appear on your website, enabling you to create new editable areas easily and additionally hide/show them for each page.


### Creating new editable areas with functions.php.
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
4. Open theme.php and paste `<?=newEditablearea()?>` anywhere you wish to display this new editable area.