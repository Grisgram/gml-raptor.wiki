One of the most important parts of every game, that exceeds the volume of a quick game jam, is the file access.\
As you could see in other chapters, there's already some file action going on in raptor, like in [[LG Localization]], [[Race File Specifications]] or the [[Savefile structure]].

Aside of that, you will likely have your own data files, you want to access during the game.

`raptor` offers two groups of file access functions: Sync and Async. Both offer the same signatures, but of course, as the nature of async access is a little different and depends on callbacks, the usage differs a bit.

> [!TIP]
> In general, you should use async file access all the time, there's no real reason to do it synchronously.\
> Even more, on consoles you _have to_ access all files asynchronously, every other access is denied on these platforms.\
> With [Release 2407](https://github.com/Grisgram/gml-raptor/releases/tag/2407), every internal file access of `raptor` has also been converted to async file access.

# Important Macros For The File Subsystem
There are four macros, you should spend a little attention, when setting up your project. All of them can be found quite at the top of the `Game_Configuration` script of the `_GAME_SETUP_` folder of the project template.

|Macro|Default|Description|
|---|---|---|
|`GAME_FILE_PREFIX`|`"gml_raptor"`|This is the prefix for all raptor-internal temp files and for the game settings file.<br/>You want to change this to some name fitting your game, but keep it short|
|`DATA_FILE_EXTENSION`<br/>`release:DATA_FILE_EXTENSION`|`".json"`<br/>`".jx"`|Use this macro for every json file you access, because in `release` mode, the build-script will launch the raptor json compiler tool, introduced with [Release 2405](https://github.com/Grisgram/gml-raptor/releases/tag/2405) and compile your json files to `.jx` files (or whatever extension you define here), which is more or less just an encryption of the files, so users can not tinker with your data files easily.|
|`FILE_CRYPT_KEY`<br/>`release:FILE_CRYPT_KEY`|`""`<br/>`"<some long salt>"`|The raptor json compiler will look for this crypt key to encrypt your data files during release compile. In debug/default configuration, this is an empty string, so your files are not encrypted and you can modify and read them freely, which is great for debugging. In beta/release mode, the json compiler will encrypt your files, so your end users can't see plain text|
|`GAME_SETTINGS_FILENAME`|`$"<pre>_game_settings<ext>"`|This is a composed string of the other macro values and will define the name of your game settings file for the game and doesn't need to be changed under normal circumstances|

# File Access Functions In Raptor
As mentioned at the top of this page, both systems, synchronous and asynchronous, offer the same signatures. The async functions have an `_async` postfix appended to their name, which is quite industry standard.

```js
/// @func	file_read_text_file(filename, cryptkey = "", remove_utf8_bom = true, add_to_cache = false)
/// @desc	Reads an entire file and returns the contents as string
///		checks whether the file exists, and if not, undefined returned.
///		Returns undefined, if the file is not a text file
function file_read_text_file      (filename, cryptkey = "", remove_utf8_bom = true, add_to_cache = false) {
function file_read_text_file_async(filename, cryptkey = "", remove_utf8_bom = true, add_to_cache = false) {
```

```js
/// @func	file_read_text_file_lines(filename, cryptkey = "", remove_empty_lines = true, 
///					  remove_utf8_bom = true, add_to_cache = false)
/// @desc	Reads an entire file and returns the contents as string array, line by line
///		Checks whether the file exists, and if not, undefined returned.
///		Returns undefined, if the file is not a text file
function file_read_text_file_lines      (filename, cryptkey = "", remove_empty_lines = true, 
					 remove_utf8_bom = true, add_to_cache = false) {
function file_read_text_file_lines_async(filename, cryptkey = "", remove_empty_lines = true, 
					 remove_utf8_bom = true, add_to_cache = false) {
```

```js
/// @func	file_write_text_file(filename, text, cryptkey = "")
/// @desc	Saves a given text as a plain text file. Can write any string, not only json.
function file_write_text_file      (filename, text, cryptkey = "") {
function file_write_text_file_async(filename, text, cryptkey = "") {
```

```js
/// @func	file_write_text_file_lines(filename, lines_array, cryptkey = "", line_delimiter = "\n")
/// @desc	Saves a given string array as a plain text file.
function file_write_text_file_lines      (filename, lines_array, cryptkey = "", line_delimiter = "\n") {
function file_write_text_file_lines_async(filename, lines_array, cryptkey = "", line_delimiter = "\n") {
```

```js
/// @func	file_read_struct(filename, cryptkey = "", add_to_cache = false)
/// @desc	Reads a given struct from a file, optionally encrypted
function file_read_struct      (filename, cryptkey = "", add_to_cache = false) {
function file_read_struct_async(filename, cryptkey = "", add_to_cache = false) {
```

```js
/// @func	file_write_struct(filename, struct, cryptkey = "")
/// @desc	Saves a given struct to a file, optionally encrypted
function file_write_struct      (filename, struct, cryptkey = "") {
function file_write_struct_async(filename, struct, cryptkey = "") {
```

> [!NOTE]
> The following function is meant to be used, when [Sandbox in GameMaker](https://manual.gamemaker.io/monthly/en/Additional_Information/The_File_System.htm) is disabled and will mostly be used, when you write tools, but not in actual games.\
> Information about the `_attributes` argument can be found at the [GameMaker Attributes Page](https://manual-en.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FFile_Handling%2FFile_System%2Ffile_attributes.htm).

```js
/// @func	file_list_directory(_folder = "", _wildcard = "*.*", _recursive = false, attributes = 0)
/// @desc	List all matching files from a directory in an array, optionally recursive
///		_attributes	is one of the attr constants according to yoyo manual
///		
function file_list_directory(_folder = "", _wildcard = "*.*", _recursive = false, _attributes = 0) {
```

