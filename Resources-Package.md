Package file Containing many others resource files.

## Information

This is the basic resource managed by shady packer, it can be represented in two
basic formats:

- *Data Package*: is used by the game and encrypted, it contains filenames in
slash notation, similar to a directory structure.
- *Zip Package*: is used by the english patch is just a zip file with filenames
in underscore notation, with a undercore replacing the slash character.

Packages have a order to be loaded and colliding filenames uses the last loaded
package, the default game order is: th105a; th105b; th123a; th123b; th123c;

Shady viewer always extracts the files into a directory structure (shady cli can
filter into underscore notation). when repacking into a package the tools will
compress the **contents of a selected folder**, so if you are using a directory
structure then you must select the folder that contains the `data` folder.
