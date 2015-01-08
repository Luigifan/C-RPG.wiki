**C#RPG** uses 2 main file formats to write player files and inventory files. the *inv* and *sav* file format, which are structured differently than other games' *inv* or *sav* formats. For instance, **C#RPG**'s formats are stored in plain text to allow for easy reading and writing.

# Folder Structure

**C#RPG** stores its saves in the user's `Documents\My Games\C#RPG\` folder. Inside of this folder are other folders that match the in game name of the character. The data structure example as follows is assuming the player's name is 'Mike' and the username is 'Admin'.

`C:\`

`|-Users`

`|------Admin`

`|-----------Documents`

`|--------------------My Games`

`|----------------------------C#RPG`

`|---------------------------------Big Mike (contains files)`

# player.inv

The player's inventory is stored in a file named *player.inv*. The file format is plain text.

Each line represents the in-game item ID as an integer. In addition, weapons with custom names will contain a "," and then have the custom weapon name in quotes.

## Example:

    2
    1
    3
    2,"Excalibur"

# player.sav

The player's main information is stored in a file named *player.sav*. The file format is plain text.

Each line strictly represents a data piece. The line numbering (from 0-7) is as follows

0. Name (`string`)

1. In-game height (`decimal`)

2. In-game weight (`decimal`)

3. Gender (`Gender`)

4. Maximum Hitpoints (`int`)

5. Current Hitpoints (`int`)

6. Equipped Weapon inventory index (`int`)

7. Player status (`int`)