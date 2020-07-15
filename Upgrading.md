The generator tool functionality itself is relatively small, so upgrading is generally quite quick and speedy. **The generator is still in beta** so breaking changes may occur, so please check the changelogs.

## Process (involves downtime)
* Backup the generator and database.
* [Download the latest release zip (wordpress-generator-x.x.zip)](https://github.com/bredigital/wordpress-generator/releases).
* Delete the 'vendor' and 'node_modules' folders. **Do not delete .env or the folder containing your numerical site folders.**
* Replace the following files and folders with the contents of the zip:
  * src
  * index.php
  * composer.json
  * composer.lock

You should now be running the latest version of the Generator.