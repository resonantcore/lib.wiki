## Using the Resonant Core Libraries

There's more than one way to skin a bulletin board. So too are there multiple ways to use our libraries. The easiest is, by far, to download the contents of our `src` directory into a directory outside of your document root and include `src/autoload.php` in your code (preferably before any of the library-provided features are used).

To elaborate: Let's say your website is hosted in `/home/bobsmith/public_html`. An ideal place to upload the contents of the `src` folder would be `/home/bobsmith/includes/resonantcore`. Then, at the top of your `index.php` file (if your framework routes all request through index.php) or every file (if you have a lot of files named `$feature.php`), just add this line:

```php
<?php
require_once "/home/bobsmith/includes/resonantcore/autoload.php";
require_once "/home/bobsmith/includes/whatever_was_here_before.php";
```

Install complete! All of the features will be autoloaded the first time they are used, and will not be loaded if they are not needed. (Our autoloader comes from PSR-4.)

If you'd like to remain up to date with our latest changes/features, instead of uploading files to the aforementioned directory, clone the repository somewhere (`/home/bobsmith/thirdparty/resonantcore/lib` perhaps?) and symlink `/home/bobsmith/includes/resonantcore` to it). Then periodically `git pull` and you'll get the latest features and bugfixes.