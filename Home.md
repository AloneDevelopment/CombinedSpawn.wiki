**Combined Spawn is an all-in-one Spawn plugin made to manage numerous components of your player's experience through a 100% customisable configuration.**

## Features include:

### Death System:
The death system implemented into CombinedSpawn allows users to customise what happens when a player dies on the server. These features include death messages, private death messages, death titles, respawn cooldowns; money, level, exp consequences; and settings like "keep inventory".

```
Deaths:
  Gamemode_Before_Respawn: SPECTATOR
  Gamemode_After_Respawn: SURVIVAL
  Enable_Respawn_Countdown_Titles: true
  No_Move_On_Respawn: true
  Skip_Death_Screen: true
  Auto_Fill_Incomplete_Death_Types_With_Default: true
  Types:
    DEFAULT:
      Messages:
        - "%player_name% said \"ALLAHU AKBAR!\""
        - "%player_name% left the lobby on the 9th of September"
        - "%player_name% left the game on the 9th of September"
        - "%player_name% left the chat on the 9th of September"
        - "%player_name% was in Hiroshima on the 6th of August, 1945"
        - "%player_name% joined ISIS"
        - "%player_name% joined Al-Qaeda"
        - "%player_name% started singing \"Here Comes the Sun\""
      Private_Message: "Unfortunately you died and lost $100"
      Money_Penalty: 100
      Level_Penalty: 5
      exp_Penalty: 0
      Titles:
        Title: "You died."
        Subtitle: "You Lost $100"
        FadeIn: 5
        Stay: 5
        FadeOut: 5
      Respawn_Cooldown: 10
      Keep_Inventory: true
      Keep_Levels: true
    FALL:
      Messages:
        - "%player_name% committed seppuku"
        - "%player_name% became a furry"
        - "%player_name% wanted to identify as an attack helicopter"
        - "%player_name%'s Discord kitten left"
      Private_Message: "Unfortunately you died and lost $300"
      Money_Penalty: 300
      Level_Penalty: 5
      exp_Penalty: 0
      Titles:
        Title: "You died from falling"
        Subtitle: "You Lost $300"
        FadeIn: 5
        Stay: 5
        FadeOut: 5
      Respawn_Cooldown: 10
      Keep_Inventory: true
      Keep_Levels: true
```

Other Death Types Include:
- WITHER
- SUFFOCATION
- BLAZE
- ZOMBIE



