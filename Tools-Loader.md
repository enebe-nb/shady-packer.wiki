Shady Loader is a Module for
[SWRSToys](https://hisouten.wordpress.com/2012/07/19/swrstoys-usage-guide/). It
loads extra custom packages (mods) into the game.

## How it works

After the th123c.dat is loaded, it immediately loads all files in `DataPackages`
parameter of ini file (splitted by commas). Then it gets all zip files in
`ZipPackages` of ini file and creates a new th123e.dat with their merged
contents.

**Note: Remember to backup your th123e.dat**

**Note: Zip packages are always loaded after the data packages and only works
with th123e.exe**

You can get a list of mods from:
(https://mega.nz/#F!wV5FELwT!3nPWM5yk3oaPdM7XzgeXeg) Data Packages will have
`.dat` extension and Zip Packages will have `.zip` extension.

## Installing:

- Copy the folder `shady-loader` into `Modules` folder of the SWRSToys.
- Add the line `shady-loader=Modules/shady-loader/shady-loader.dll` to your
`SWRSToys.ini` file.
- Edit the `Modules/shady-loader/shady-loader.ini` file to point to your custom
packages.

## How to make a mod for shady-loader:

Make a Data or Zip (depending your needs) Package with only your modified files.
