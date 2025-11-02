# What is a skin?
A skin is a package of layout markup that defines to PHPizza how your site should look and feel.

# How to make a PHPizza skin
Follow these instructions, swapping "skinname" for the name of your skin
1. Create a new GitHub repo called "phpizza-skins-skinname"
2. Submodule it into /skins/skinname via Git
3. Copy the files of this repository from /skins/PHPizza into /skins/skinname
4. Edit the Markdown and SCSS files to change the look of your website after setting $skinName to "skinname" in config.php