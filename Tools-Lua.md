Shady Lua is a Module for
[SokuEngine](https://hisouten.koumakan.jp/wiki/Mods/Creating). It
allows to run Lua scripts to modify the game

## C++ API

Include the `shady-lua.hpp` header to dynamically use the interface.

```cpp
/*** Checks if Lua module can be used */
bool ShadyLua::isAvailable();

/*** Load lua scripts from filesystem and return it */
void* ShadyLua::LoadFromFilesystem(const char* filename);

/*** Load lua scripts from Soku Added Files and return it */
void* ShadyLua::LoadFromZip(const char* zipFile, const char* filename);

/*** Frees a loaded lua script */
void ShadyLua::FreeScript(void* script);

/*** Checks if a file exists in a zip archive */
bool ShadyLua::ZipExists(const char* zipFile, const char* filename);
```

## Lua API

The lua code includes all default libraries, with the following overrides:
`loadfile` - In Filesystem mode the path is relative to starting file. In Zip mode the path is the internal zip filename
`dofile` - Same as above
`readfile` - Same as above, return the file content as string

Extra modules are described below:

### Memory

```lua
-- Read from memory into a string
string memory.readbytes(int address, int size);

-- Read a double from memory
number memory.readdouble(int address);

-- Read a float from memory
number memory.readfloat(int address);

-- Writes a string into memory
void memory.writebytes(int address, string value);

-- Writes a double into memory
void memory.readdouble(int address, number value);

-- Writes a float into memory
void memory.readfloat(int address, number value);
```

### Soku

```lua
enum soku.Event = {Render, WindowProc, Keyboard, BattleEvent, GameEvent,
    StageSelect, FileLoader, Input}

enum soku.Character = {Reimu, Marisa, Sakuya, Alice, Patchouli, Youmu,
    Remilia, Yuyuko, Yukari, Suika, Reisen, Aya, Komachi, Iku, Tenshi,
    Sanae, Cirno, Meiling, Utsuho, Suwako, Random, Namazu}

enum soku.BattleEvent = {GameStart, RoundPreStart, RoundStart, RoundEnd,
    GameEnd, EndScreen, ResultScreen}

enum soku.GameEvent = {ServerSetup, ServerRelease, ConnectToServer, TitleCreate,
    TitleProcess, BattleManagerCreate, BattleManagerClear, SubmenuProcess,
    SubmenuRelease, StoryCreate, ArcadeCreate, VsComCreate, VsPlayerCreate,
    VsClientCreate, VsServerCreate, WatchCreate, PracticeCreate, ReplayCreate,
    ResultCreate, Unknown}

enum soku.Menu = {Custom, VsNetwork, Replay, MusicRoom, Result, Profile,
    Profile2, Config, Practice, Pause, None, Unknown}

enum soku.Mode = {Story, Arcade, VsCom, VsPlayer, VsClient, VsServer, VsWatch,
    Practice, Replay, None}

enum soku.Scene = {Logo, Opening, Title, Select, Battle, SelectSV, SelectCL,
    LoadingSV, LoadingCL, LoadingWatch, BattleSV, BattleCL, BattleWatch,
    SelectScenario, Ending, Submenu}

enum soku.Stage = {RepairedHakureiShrine, ForestOfMagic, CreekOfGenbu,
    YoukaiMountain, MysteriousSeaOfClouds, BhavaAgra, HakureiShrine,
    KirisameMagicShop, SDMClockTower, ForestOfDolls, SDMLibrary, Netherworld,
    SDMFoyer, HakugyokurouSnowyGarden, BambooForestOfTheLost, ShoreOfMistyLake,
    MoriyaShrine, MouthOfGeyser, CatwalkInGeyser, FusionReactorCore}

class Player {
    enum Character;
    -- Play a SFX from the player's character.
    void PlaySE(int id);
}
-- Access Player 1 and 2 info
Player P1, P2;

-- Try to load a SokuEngine Module, if successful returns true
bool soku.Module(string name);

-- Play a Global SFX
void soku.PlaySE(int id);

-- Reload a Global SFX (since it is loaded early by default)
void soku.ReloadSE(int id);

-- Register to receive Soku Events
EventID soku.SubscribeEvent(soku.Event eventType, function callback);

-- Unregister an event
void soku.UnsubscribeEvent(EventID id);

-- Short-hand `soku.SubscribeEvent(soku.Event.Render, callback)`
EventID soku.SubscribeRender(function<void(soku.Scene, soku.Mode, soku.Menu)> callback);

-- Short-hand `soku.SubscribeEvent(soku.Event.WindowProc, callback)`
EventID soku.SubscribeWindowProc(function<void(int, int, int)> callback);

-- Short-hand `soku.SubscribeEvent(soku.Event.Keyboard, callback)`
EventID soku.SubscribeKeyboard(function<void(Key, int)> callback);

-- Short-hand `soku.SubscribeEvent(soku.Event.BattleEvent, callback)`
EventID soku.SubscribeBattleEvent(function<void(soku.BattleEvent)> callback);

-- Short-hand `soku.SubscribeEvent(soku.Event.GameEvent, callback)`
EventID soku.SubscribeGameEvent(function<void(soku.GameEvent)> callback);

-- Short-hand `soku.SubscribeEvent(soku.Event.StageSelect, callback)`
EventID soku.SubscribeStageSelect(function<soku.Stage(soku.Stage)> callback);

-- Short-hand `soku.SubscribeEvent(soku.Event.FileLoader, callback)`
EventID soku.SubscribeFileLoader(function<string|Resource(string)> callback);

-- Short-hand `soku.SubscribeEvent(soku.Event.Input, callback)`
EventID soku.SubscribeInput(function<void()> callback);
```

### Resource

```lua
-- Creates a resource from a file in script space
Resource resource.createfromfile(string filename);

-- Saves a resource into filesystem
Resource resource.export(string filename, bool encryptedFormat);

-- Creates a Text soku resource
Resource resource.Text();

-- Creates a Label soku resource
Resource resource.Label();

-- Creates a Palette soku resource
Resource resource.Palette();

-- Creates a Image soku resource
Resource resource.Image (int width, int height, int bitsPerPixel);

-- Creates a Sfx soku resource
Resource resource.Sfx();

resource.Text {
    string data
}

resource.Label {
    string name
    int offset
    int size
}

resource.Palette {
    string data
    int getColor(int index) -- rgba
    void setColor(int index, int value) --rgba
    static int packColor(int value) -- rgba to soku color
    static int unpackColor(int value) -- soku to rgba color
}

resource.Image {
    string raw
    int width
    int height
    int paddedwidth
    int bitsperpixel
}

resource.Sfx {
    string data
    int channels
    int samplerate
    int byterate
    int blockalign
    int bitspersample
}
```

### ImGui

ImGui is Available but not complete, use in your own discretion