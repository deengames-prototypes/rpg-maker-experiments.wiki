An RPG Maker roguelike.

# Battle Engine

If we go real time:

- Khas' seems good, but involved: http://arcthunder.blogspot.com.br/p/rpg-maker.html?m=1
- XAS, ditto: http://www.rpgmakervxace.net/topic/868-xas-ace/
- Pearl liquid abs: http://www.rpgmakervxace.net/topic/8809-falcao-pearl-abs-liquid-v3-update/

# Loading in-dungeon after modifying game gives black screen (bug)

- Start a new game
- Descend the dungeon
- Save and quit
- Edit any map, save and run the game
- Load your save game
- You get a black screen.

Notice `DataManager` has a `reload_map_if_updated` method. This is probably re-creating the map, which we want to skip if we're in a dungeon, until we change floors.