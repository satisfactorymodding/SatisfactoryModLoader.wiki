## Configs
SML uses configs to change certain behaviors. To change a config yourself, edit the file `SatisfactoryModLoader.cfg` with any text editor. This file will be found in the same folder that you installed SML to.

### Console
#### Default = true
Specifies whether or not to open the console for output when opening Satisfactory.

### Debug
#### Default = false
Whether or not to display extra debug info when certain functions are called.

### Suppress Errors
#### Default = false
Disables the version checking and missing dependency error popups.

### Chat Commands
#### Default = true
Toggles the usage of chat commands starting with `/sml` which can be used for debugging purposes but may allow cheating.

### Crash Reporter (Unreleased)
#### Default = true
Toggles the disabling of the crash reporter. Useful for developers. If you're disabling the crash reporter, make sure to alt+F4 out of the crash reporter so Coffee Stain Studios don't get your modded crash.

### Unsafe Mode (Unreleased)
#### Default = false
Unsafe mode allows SML to do weird things that are normally not allowed: like keeping DLLs loaded when they shouldn't be, allowing duplicate mod installation, ignoring version errors, and disabling the ability to crash the game entirely. With great power comes great responsibility, so you are not able to report any bugs with this enabled.