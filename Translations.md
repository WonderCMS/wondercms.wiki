WonderCMS uses plugins for translating the Settings panel.

# How to adapt WonderCMS Settings to another language
1. Fork the following repository (which is the latest with all included translations): https://github.com/robiso/translation-slovenian/
2. Rename repository to `translation-yourlanguage`. (If you need help with renaming a repository: https://help.github.com/en/github/administering-a-repository/renaming-a-repository)
3. Rename translation-slovenian.php to "translation-yourlanguage.php" (replace `yourlanguage` with your actual language).
4. Make sure the repository name matches/is the same as the PHP file mentioned in point 3.
5. Edit the SVG file (picture) directly on GitHub (or choose any other editor): https://github.com/robiso/translation-slovenian/edit/master/language-solid.svg
- on line 78, change `Slovenian` to your language.
6. Rename `sl.csv` to your country locale (list of country locales https://www.science.co.il/language/Locale-codes.php) and save.
7. Open `translation-yourlanguage.php` and change the name of the CSV file to be the same as point 6 above:
'$translations = array_map('str_getcsv', file(__DIR__ . '/sl.csv')); // change  `sl.csv` CSV name accordingly to your country locale'
8. Translate the .csv file.
9. Create wcms-modules.json file: https://github.com/robiso/wondercms/wiki/Custom-modules
10. Create a pull request to https://github.com/robiso/wondercms-cdn-files to the plugins-list file with your repository URL.