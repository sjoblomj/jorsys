# Download and Installation

## Download

- [rorv098a.zip](download-files/rorv098a.zip) {{dash}} Rituals of Rebirth 0.98, part 1
- [rorv098b.zip](download-files/rorv098b.zip) {{dash}} Rituals of Rebirth 0.98, part 2 (sounds)
- [rorv099up.zip](download-files/rorv099up.zip) {{dash}} Upgrade from 0.98 to 0.99

## Installing

Download the three Rituals of Rebirth zips above.

This assumes you have [Warcraft II: Beyond the Dark Portal](../../installing/btdp.html) with patch version 1.33 installed. Begin by installing the game and the patch.

1. Copy Beyond the Dark Portal {{dash}} its data files will be overwritten, so make sure you perform this in a directory that is a copy of the original! This tutorial assumes you copied it to `~/games/ror/`

2. Unzip rorv098a.zip and rorv098b.zip into your directory, right next to the original files {{dash}} but don't unzip rorv099up.zip yet! So `unzip rorv098a.zip -d ~/games/ror/` and `unzip rorv098b.zip -d ~/games/ror/`

3. Install Dosbox, and run `dosbox`

4. Inside Dosbox, run `mount c <path to the directory you copied>`, such as `mount c ~/games/`

5. Inside Dosbox, you need to mount your CD. If you have the game cd as an ISO, you can mount it using `imgmount D ~/path/to/warcraft2/cd.iso -t iso`. The `D` in that command is the drive letter that will be used for the CD drive; if you have a WAR2.INI file in `~/games/ror/`, it needs to match the `cdpath` value in that file.

6. Then, run `C:`, and then go to your directory, such as `cd ror`

7. Verify that you have the correct version of WarCraft II. Only version 1.33 will work. When you start the game (by typing `war2`), on the main screen you should see "WARCRAFT 2X RETAIL 1.33" at the bottom. If it says 1.3 instead of 1.33, you do not have the correct version. If so [download patch 1.33](../../installing/btdp.html), place it in the WarCraft II directory (`~/games/ror/`) and run `WAR2X133.EXE` in Dosbox to patch it. 

8. Type `rituals.bat` to install. You will be prompted over and over (18 times in total!) to overwrite files, just keep hitting `y` until it finishes. This will install Rituals of Rebirth 0.98.

9. Now unzip rorv099up.zip: `unzip rorv099up.zip -d ~/games/ror`. It will overwrite two files.

10. Type `ror099.bat` to upgrade from Rituals of Rebirth 0.98 to 0.99. You will be prompted two more times to overwrite files.

11. Start the game by typing `war2.exe`
