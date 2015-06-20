**This currently still results in invalid paths to module images in the portal. Please refrain from using this on a live board.**

### Step 1
Copy phpBB's `app.php` to your websites root folder. For example from `example.com/forum/app.php` to `example.com/app.php`. **Do not delete the old `app.php`!**

### Step 2
Open `example.com/app.php`

Find:
```
$phpbb_root_path = (defined('PHPBB_ROOT_PATH')) ? PHPBB_ROOT_PATH : './';
```
Replace with:
```
$phpbb_root_path = (defined('PHPBB_ROOT_PATH')) ? PHPBB_ROOT_PATH : './forum/';
```
Use a different path than `./forum/` if your forum is located in a different directory.

### Step 3
Rename `app.php`, for example to `index.php`.