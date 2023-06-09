Shady Lua is a Module for
[SokuEngine](https://hisouten.koumakan.jp/wiki/Mods/Creating). It
allows to run Lua scripts to modify the game

## C++ API

Include the `script.hpp` header to dynamically use the interface.

```cpp
  // Creates a script (encapsulates a lua_State), using a path as root for the running scripts
  auto script = new ShadyLua::LuaScriptFS(rootFolderName);
  // Load a lua file from a path relative to the root
  if (script->load(filename) == LUA_OK) {
    // Execute the lua file
    script->run();
  }
```

## Lua API

The lua code includes all default libraries.

Extra modules are described below:

### Memory

```lua
memory -- namespace
  -- Read from memory into a string
  .readbytes(address, size) -- string(int, int)
  -- Read a double from memory
  .readdouble(address) -- number(int);
  -- Read a float from memory
  .readfloat(address) -- number(int)
  -- Read an integer from memory
  .readint(address) -- number(int);
  -- Writes a string into memory
  .writebytes(address, data) -- void(int, string)
  -- Writes a double into memory
  .writedouble(address, value) -- void(int, number)
  -- Writes a float into memory
  .writefloat(address, value) -- void(int, number)
  -- Writes an integer into memory
  .writeint(address, value) -- void(int, int)
```

### Loader

```lua
loader -- namespace
  .addData(name, data) -- bool(string, string)
  .addResource(name, resource) -- bool(string, resource.*)
  .addAlias(aliasName, targetName) -- bool(string, string)
  .addFile(name, path) -- bool(string, string)
  .addPackage(path) -- int(string)
  .removeFile(name) -- bool(string)
  .removePackage(id) -- bool(int)
```

### Resource

This is still incomplete. (TODO)

```lua
resource -- namespace
  .Type -- enum{Unknown, Text, Table, Label, Image, Palette, Sfx, Bgm, Schema, Texture}
  .Format -- enum{...}
  .createfromfile(path, format) -- resource.*(string, resource.format)
  .export(resource, path, format) -- void(resource.*, path, format)
  .Text() -- class
    .data -- string
  .Palette() -- class
    .data -- string
  .Image -- class
    .raw -- string
  .Sfx -- class
    .data -- string
```

### Soku

```lua
soku -- namespace
  .BattleEvent -- enum{GameStart, RoundPreStart, RoundStart, RoundEnd, GameEnd, EndScreen, ResultScreen}
  .Character -- enum{Reimu, Marisa, Sakuya, Alice, Patchouli, Youmu,
      -- Remilia, Yuyuko, Yukari, Suika, Reisen, Aya, Komachi, Iku, Tenshi,
      -- Sanae, Cirno, Meiling, Utsuho, Suwako, Random, Namazu}
  .Scene -- enum{Logo, Opening, Title, Select, Battle, SelectSV, SelectCL,
      -- LoadingSV, LoadingCL, LoadingWatch, BattleSV, BattleCL, BattleWatch,
      -- SelectScenario, Ending, Submenu}
  .Stage -- enum{RepairedHakureiShrine, ForestOfMagic, CreekOfGenbu,
      -- YoukaiMountain, MysteriousSeaOfClouds, BhavaAgra, HakureiShrine,
      -- KirisameMagicShop, SDMClockTower, ForestOfDolls, SDMLibrary, Netherworld,
      -- SDMFoyer, HakugyokurouSnowyGarden, BambooForestOfTheLost, ShoreOfMistyLake,
      -- MoriyaShrine, MouthOfGeyser, CatwalkInGeyser, FusionReactorCore}
  .PlayerInfo -- class
    .character -- soku.Character
    .isRight -- int
    .palette -- int
    .deck -- int
  .isReady -- bool
  .P1 -- soku.PlayerInfo
  .P2 -- soku.PlayerInfo
  .sceneId -- int
  .SubscribePlayerInfo(callback) -- int(function)
  .SubscribeSceneChange(callback) -- int(function)
  .SubscribeReady(callback) -- int(function)
  .UnsubscribeEvent(int) -- void(int)
```

### Gui

```lua
gui -- namespace
  .OpenMenu(onProcess) -- gui.Menu(function)
  .IsOpenMenu() -- bool()
  .Menu -- class
    .Renderer -- gui.Renderer
    .Input -- gui.KeyInput
    .Data -- {}
  .Scene -- class
    .Renderer -- gui.Renderer
    .Input -- gui.KeyInput
    .Data -- {}
  .Renderer -- class
    .Schema -- gui.Design
    .IsActive -- bool
    .LoadEffectPattern(name, reserve) -- void(string, int)
    .CreateSprite(name, x=0, y=0, w=-1, h=-1, ax=0, ay=0, layer=0) -- gui.Sprite(string, int, int, int, int, int, int, int)
    .CreateText(text, font, w, h, layer=0) -- gui.Sprite(string, gui.Font, int, int, int)
    .CreateEffect(id, x, y, dir=1, layer=0) -- gui.Effect(int, number, number, int, int)
    .CreateCursorH(width, max=1, pos=0) -- gui.Cursor(int, int, int)
    .CreateCursorV(width, max=1, pos=0) -- gui.Cursor(int, int, int)
    .Destroy(object) -- gui.*
  .Design -- class
    .SetColor(color) -- void(int)
    .LoadResource(name) -- void(string)
    .Clear() -- void()
  .KeyInput -- class
    .HAxis -- int
    .VAxis -- int
    .A -- int
    .B -- int
    .C -- int
    .D -- int
    .Change -- int
    .Spell -- int
  .Sprite -- class
    .IsEnabled -- bool
    .Position -- Point
    .Scale -- Point
    .Rotation -- Point
    .SetColor(color) -- void(int)
  .Cursor -- class
    .Active -- bool
    .Index -- int
    .SetPosition(index, x, y) -- void(int, int, int)
    .SetRange(x, y, dx, dy) -- void(int, int, int)
  .Effect -- class
    .IsEnabled -- bool
    .IsAlive -- bool
    .Position -- Point
    .Speed -- Point
    .Gravity -- Point
    .Center -- Point
  .Font() -- class
    .SetFontName(fontname) -- void(string)
    .SetColor(c1, c2) -- void(int, int)
    .Height -- int
    .Weight -- int
    .Italic -- int
    .Shadow -- int
    .Wrap -- int
    .OffsetX -- int
    .OffsetY -- int
    .SpacingX -- int
    .SpacingY -- int
```