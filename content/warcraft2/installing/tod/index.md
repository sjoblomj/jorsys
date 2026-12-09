# Warcraft II: Tides of Darkness

Warcraft II: Tides of Darkness was released [December 9, 1995](../archive/december_2025.html#newsitem_2025-12-09T07:42:19Z).

Warcraft II: Tides of Darkness is seen as one of the most iconic classic games. While its precursor Warcraft: Orcs and Humans had laid the foundations of the series {{dash}} arguably even for the RTS genre at a whole {{dash}} it was really Warcraft II: Tides of Darkness that took things to new heights. More units could be selected at once, the player could right-click to issue commands, naval and aerial combat was introduced, and buildings and units could be upgraded. The graphics were more vivid and visually appealing, and features like the Fog of War was introduced, where you could only see in the vicinity of your own units {{dash}} unlike in the first game, where you could indefinitely see any area you had previously visited, you now had to continuously scout the map.

It is a DOS game (which Windows 95 and Windows 98 natively supported).



## Screenshots

{{img |file=Warcraft-2-Screenshot.jpg |title=Screenshot from the game}}

Screenshot from the game.

---

## Downloading

It is possible to play Warcraft II: Tides of Darkness online in your browser at [dos.zone](https://dos.zone/warcraft-ii-tides-of-darkness/).

You can download Warcraft II: Tides of Darkness for free from the [Internet Archive](https://archive.org/details/WarCraftIITidesOfDarknessUSA).


## Installation Instructions

This is a DOS game, so you need an emulator such as [dosbox](https://dosbox.com) to run it. Install dosbox, unzip the files you downloaded from the Internet Archive (I will unzip it to `~/Downloads/WarCraft II - Tides of Darkness (USA).cue`), start dosbox and run the following commands inside it:

1. Mount the CD inside dosbox: `imgmount D "~/Downloads/WarCraft II - Tides of Darkness (USA).cue" -t iso -fs iso`. This mounts the CD to drive D, and you need to make sure to always mount the CD to the same drive when running the game.
2. Mount your filesystem: `mount C ~/games`. I will install the game in `~/games` on my machine; change this to the directory you want to install in.
3. Go to the CD: `D:`
4. Run the installation executable on the CD: `setup.exe`
5. Go to the drive you installed the game in: `C:`
6. Go to the directory you installed the game in: `cd war2`. If you entered a different directory than "war2" in the installation executable, you'll need to change the directory name accordingly here.
7. Start the game: `war2.exe`

## Subsequent Runs

To run the game in the future, the below commands are what you need to run. You can put them under the `[autoexec]` section in the dosbox configuration file (usually located at `~/.dosbox/dosbox-<version>.conf`), to automatically mount the CD and go to the game directory when you start dosbox:

```
imgmount D "~/Downloads/WarCraft II - Tides of Darkness (USA).cue" -t iso -fs iso
mount C ~/games
C:
cd war2
```
