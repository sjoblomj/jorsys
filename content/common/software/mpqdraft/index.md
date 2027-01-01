# MPQDraft

{{highlight |text=MPQDraft}} is a modding tool that allows in-memory patching of game data files, added features through plugins, and creation of self-executing mods.

It was originally written by {{highlight |text=Quantam}} (Justin Olbrantz) and later enhanced by {{highlight |text=milestone-dev}} and {{highlight |text=Ojan}} (Johan Sjöblom).

{{img |file=mpqdraft.svg |class=centered |alt=MPQDraft logo}}

## Download
Download [MPQDraft 2027-01-01](https://github.com/sjoblomj/MPQDraft/releases/tag/2027-01-01).

### Source code
The source code is available on [GitHub](https://github.com/sjoblomj/MPQDraft) under the CDDL license.

{{img |file=mpqdraft.png |class=centered |alt=MPQDraft}}

## Modes
{{highlight |text=MPQDraft}} supports two modes:
1. Patching games locally: You run the game you choose with the MPQs and plugins that you specify. This mode is for playing mods.
2. SEMPQ (Self-Executing MPQ) creation: You create an executable with your mod that you can distribute to others. All they need to do is to run the executable; they do not need to have {{highlight |text=MPQDraft}} installed. This mode is for mod creators, wishing to make it easy for others to run their mods.

## Supported games
There is built in-support for the following games. Other 32-bit games that use MPQs and Storm.dll should theoretically also work. Games with Storm built into the program itself, instead of in a Storm.dll, can't be patched with MPQs.

- Diablo
- Diablo: Hellfire
- Diablo II (before version 1.14, which has no Storm.dll)
- Starcraft
- Starcraft Campaign Editor (StarEdit)
- Warcraft II: Battle.net Edition
- Warcraft III: Reign of Chaos
- Warcraft III: The Frozen Throne
- Warcraft III: World Editor
- Lords of Magic SE


## GUI
{{highlight |text=MPQDraft}} comes with a GUI written in Qt. To start it, simply run the {{highlight |text=MPQDraft}} executable. It runs in CLI mode if the first argument is a command (`patch`, `sempq` or `list-games`) or an option starting with `-`, such as `--help`.

MPQs, plugins and folders of MPQs can be dropped on {{highlight |text=MPQDraft}} to open the patch wizard with them already added.

### Quick launches
The last page of the patch wizard can save the chosen game, MPQs and plugins under a name, and optionally with an icon of your choice. They are then listed on the wizard's first page, and can be launched again with one click.

## MPQs and plugins
Up to 64 MPQs and 32 plugins can be used at once. A SEMPQ carries one MPQ.

When several MPQs contain the same file, the game gets it from the MPQ with the highest priority:

- In the patch wizard, MPQs higher up in the list have higher priority.
- On the command line, the last `--mpq` has the highest priority.

### Writing plugins
Plugins can be written in any language that can make a 32-bit Windows DLL. The plugin SDK has a guide, the plugin interface and a sample plugin with its source. It is released as a zip beside {{highlight |text=MPQDraft}}, on the [release page](https://github.com/sjoblomj/MPQDraft/releases/latest). Plugins made for older versions of {{highlight |text=MPQDraft}} still work.

## Command Line Usage

### Patch Command
To run a mod on the target you specify, use the `patch` command:

```
MPQDraft.exe patch --target <exePath> --mpq <mpqFile> --plugin <qdpFile>
```

Example:
```
MPQDraft.exe patch --target "C:\Starcraft\StarCraft.exe" --mpq "C:\Mod\my_mod_1.mpq" --mpq "C:\Mod\my_mod_2.mpq" --plugin "C:\Mod\my_plugin_1.qdp" --plugin "C:\Mod\my_plugin_2.qdp"
```

Diablo II and Warcraft III are started through a launcher. Give the launcher as the target, such as `Diablo II.exe`, `Warcraft III.exe` or `Frozen Throne.exe`, and {{highlight |text=MPQDraft}} will patch the game that it starts.

### SEMPQ Command

To create a SEMPQ (Self-Executing MPQ), use the `sempq` command. Three modes are available using the `sempq` command

- **Supported game mode**: Target one of the games that {{highlight |text=MPQDraft}} has built-in support for.
- **Custom registry mode**: The SEMPQ uses the Windows Registry to find the path of the game that will be launched on the end-users system. In case you want to target something that is not in the built list of supported games, you can use this mode to specify the target.
- **Custom target mode**: Here, a hard-coded path to an executable can be given. This requires the target application to be present on the end-users system under the exact given path.

#### Supported Game Mode

```
MPQDraft.exe sempq --output <sempqFile> --name <sempqName> --icon <iconFile> --mpq <mpqFile> --plugin <qdpFile> --game <game>
```

Example:
```
MPQDraft.exe sempq --output starwars_tc.exe --name "Star Wars TC" --icon starwars.ico --mpq sctc.mpq --plugin "C:\Mod\my_plugin_1.qdp" --game starcraft
```

For the `game` parameter, use `list-games` to see a list of supported games and their aliases (use any alias at your convenience to specify the game).

#### Custom Registry Mode

```
MPQDraft.exe sempq --output <sempqFile> --name <sempqName> --icon <iconFile> --mpq <mpqFile> --plugin <qdpFile> --reg-key <regKey> --reg-value <regValue> [--exe-file <exeFile>] [--target-file <targetFile>] [--full-path]
```

Example:
```
MPQDraft.exe sempq --output starwars_tc.exe --name "Star Wars TC" --icon starwars.ico --mpq sctc.mpq --plugin "C:\Mod\my_plugin_1.qdp" --reg-key "SOFTWARE\Blizzard Entertainment\SomeGame" --reg-value "InstallPath" --exe-file "SomeGame.exe" --target-file "SomeGame.exe"
```

#### Custom Target Mode

```
MPQDraft.exe sempq --output <sempqFile> --name <sempqName> --icon <iconFile> --mpq <mpqFile> --plugin <qdpFile> --target <targetPath>
```

Example:
```
MPQDraft.exe sempq --output starwars_tc.exe --name "Star Wars TC" --icon starwars.ico --mpq sctc.mpq --plugin "C:\Mod\my_plugin_1.qdp" --target "C:\SomeGame.exe"
```

#### Replacing a file
If the output file already exists and is a SEMPQ, it is replaced. Any other file is left alone and the command fails, unless `--overwrite` is given.

### Patching Options
Additional options can also be passed on:

- `--params`: Command-line parameters to pass to the target executable. These are passed directly to the game and have no effect on {{highlight |text=MPQDraft}} itself.
- `--extended-redir` / `--no-extended-redir`: Enable or disable extended file redirection (default: enabled, or for `sempq --game`, the game's own setting, which is off for Diablo II). Blizzard games use Storm.dll to access MPQ archives. Some Storm functions (like `SFileOpenFileEx`) can bypass the normal MPQ priority chain by accepting a specific archive handle. When enabled, {{highlight |text=MPQDraft}} hooks these functions to force them to search through the entire MPQ priority chain (including your custom MPQs), even when the game tries to read from a specific archive. Most Blizzard games including StarCraft and Warcraft III require this for mods to work correctly. Only disable if you experience compatibility issues.
- `--no-spawning`: Do not inject into child processes. By default, {{highlight |text=MPQDraft}} injects itself into any child processes created by the game, ensuring that patches work even if the game launches additional executables. Enable this flag if the game launches helper processes (updaters, launchers, crash reporters) that don't need patching and may cause issues. Games that restart themselves, such as Hellfire and Diablo 1.09, are still patched. It can't be used together with a shunt count.
- `--shunt-count`: The number of times the game restarts itself before {{highlight |text=MPQDraft}} activates patching (default: 0, or for `sempq --game`, the game's own count). Use 0 for most games; it also works for games that restart themselves, such as Hellfire and Diablo 1.09. With 1, only the restarted game is patched, so if the game doesn't restart itself, as Diablo 1.00 doesn't, nothing is patched. It can't be used together with `--no-spawning`.
- `--debug-log <folder>`: Writes logs of what {{highlight |text=MPQDraft}} and the game do, step by step, to the folder, which has to exist. Useful when asking for help with a game that won't patch.

For plugin authors, the `patch` command also has `--plugin-log <file>`, which writes what the plugins report to a file, and `--wait-for-debugger`, which makes the game wait for a debugger before it loads the plugins.


### CLI Plugin Configuration
Plugins of the new kind, introduced in {{highlight |text=MPQDraft}} 2027-01-01, can have settings that are given with `--plugin-option name=value`, once for each setting. If several plugins have a setting by the same name, write `id:name=value`, with the plugin's ID.

Old plugins can have configuration dialogs instead. The CLI contains no support for those, but if one first runs {{highlight |text=MPQDraft}} in GUI mode, the plugins can be configured there, and those changes should persist when running in CLI mode.
