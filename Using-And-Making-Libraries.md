# What Are Libraries
Libraries are scripts that extend the functionality of the game. Mods can depend on these libraries to build more complex mods. Some examples:<br>
1. Yakuza 5 Co-op, which depends on Y5Lib library which provides a C# API for Yakuza 5.
2. Like A Brawler 8, which depends on DELib library which provides a C# API for Like a Dragon 8.
3. Yakuza 3/4 moveset mods, which may depend on OgreCommand library which unhardcodes Fighter Command data from those games.

# Using Libraries
Your mod can depend on libraries by including the GUID on `mod-meta.yaml`. These libraries will be installed automatically when the mod is installed without the library being bundled with the mod.\
An example of this from the mod meta of Yakuza 5 Co-op mod:\
`Dependencies: 79f1ce9b-e09c-447a-a3e8-a36ce886e1b0`<br><br>
The line above makes it clear that the mod depends on Y5Lib.