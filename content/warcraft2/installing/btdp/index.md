# Warcraft II: Beyond the Dark Portal

Warcraft II: Beyond the Dark Portal was released on [May 16, 1996](../archive/may_2026.html#newsitem_2026-05-16T10:19:51Z) as an expansion to Warcraft II: Tides of Darkness.

Beyond the Dark Portal brings a new tileset, representing the Orc homeworld of Draenor. Online play was in its infancy and widely inaccessible in 1996, so the new single player campaign of 12 Human and 12 Orc missions, in addition to 50 custom maps, were very welcome by players.

The game most memorably introduces several heroes. They don't have abilities beyond what normal units have, but they are much tougher and more dangerous, although most missions that feature them also require them to stay alive through the game. They can be seen as "proto-heroes" and paved the way for characters in later games {{dash}} and of course Warcraft III, released in 2002, would heavily expand on the concept.


## Screenshots

{{img |file=war2btdp-1.png |title=Meeting Grom Hellscream on Dreanor.}}
{{img |file=war2btdp-2.png |title=A speeded, bloodlusted Deathwing lays waste to the Human defenses.}}

---

## Download

You can download Warcraft II: Beyond the Dark Portal for free from the [Internet Archive](https://archive.org/details/WarCraftIIBeyondTheDarkPortalExpansionSetUSA).

## Installing

Start by installing Warcraft II: Tides of Darkness as described [here](tod.html), and download and unzip Beyond the Dark Portal (I will unzip them to `~/Downloads`).

1. Linux file names are case-sensitive, and the file names in the zip file from Internet Archive don't match the case inside the *.cue file. On Windows and Mac this does not matter, but on Linux, start by renaming the bin files that you unzipped: `cd ~/Downloads ; for f in *.bin; do mv "$f" "${f/Warcraft/WarCraft}"; done`
2. Open dosbox, or restart it if it was already open. Then mount the CD inside dosbox: `imgmount D "~/Downloads/WarCraft II - Beyond the Dark Portal (Expansion Set) (USA).cue" -t iso -fs iso`
3. Mount your filesystem: `mount C ~/games`. I will install the game in `~/games` on my machine; change this to the directory you want to install in.
4. Go to the CD: `D:`
5. Run the installation executable on the CD: `install.exe`
6. Go to the drive you installed the game in: `C:`
7. Go to the directory you installed the game in: `cd war2`. If you entered a different directory than "war2" in the installation executable, you'll need to change the directory name accordingly here.
8. Start the game: `war2.exe`


### Subsequent Runs

To play Beyond the Dark Portal, it is enough to use the Tides of Darkness CD, and the instructions [Subsequent Runs for Tides of Darkness](tod.html) will work also for Beyond the Dark Portal.


## Patches

It is highly recommended to install Patch 1.33 for Beyond the Dark Portal. This is not the latest patch, but many mods rely on it, and later patches don't contain much of interest for single player.

- [Patch 1.5](btdp-files/W2XPTCH_1.5.EXE)
- [Patch 1.33 (Recommended!)](btdp-files/war2x133.exe)

To install, make sure you place the patch file in the Warcraft II directory, and that you have mounted your filesystem and made your way to the game directory (steps 1-7 under Installing). Then simply run the patch by typing its name: `war2x133.exe` or `W2XPTCH_1.5.EXE`. When it asks you to Enter the directory where your current system resides, you can just type `.`. When it is done, start the game as normal by typing its name: `war2.exe`.
