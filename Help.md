# || ----------------------------------------------------------------- ||
# || Thank you for purchasing this plugin! ||
# || This is the Premium version, created by Nessus. ||
# || We hope you enjoy using it.
# || Feel free to leave a positive rating to support future updates! ||
# || Important: This plugin requires PlaceHolderAPI to function properly. ||
# || Please make sure to download and install it from: ||
# || https://www.spigotmc.org/resources/placeholderapi.6245/ ||
# || ----------------------------------------------------------------- ||


# The table name is: player_start.
# You don't have to create it; it is created automatically.
Using-MYSQL: false # If set to false, all data will be registered in the data folder using the player's UUID.
MySQL: # example: 'jdbc:mysql://{host}:{port}/{database name}?useSSL=false&autoReconnect=true'
  url: "jdbc:mysql://localhost:3306/your_database"
  user: "your_user"
  password: "your_password"


# Commands:
# - /stats: View your own statistics.
# - /stats <playername>: View another player's statistics.
# - /resetstats all <playername>: Reset all statistics for the specified player.

# Permissions:
# - playerstats.stats: Allows viewing your own statistics.
# - playerstats.stats.others: Allows viewing other players' statistics.
# - playerstats.admin: Allows resetting all statistics for any player.

stats-command:
  - ''
  - '&f&b&l%player% Statistics'
  - '&bKills&f: &f%kills%'
  - '&bDeaths&f: &f%deaths%'
  - '&bKDR&f: &f%kdr%'
  - '&bKillstreak&f: &f%killstreak%'
  - '&bTop Killstreak&f: &f%topkillstreak%'
  - ''
me: 'My'

# || ----------------------------------------------------------------- ||

# || ----------------------------------- ||
# ||        CombatLogX Settings          ||
# || ----------------------------------- ||

# CombatLog settings
Combatlog: true
combatlog-time: 15 # %sky_combatlog_timer%
combatlog-xp-drain: true
afterkill-removecombatlog: true # If true, the player will be removed from CombatLog after killing another player.
disable-commands: true  #Use the playerstats.admin permission to bypass.
allowed-commands: # List of allowed commands in CombatLog mode
  - example1
  - example2
  - example3

#If you have a spawn at the top of the map and want to disable CombatLog in that area, you can use this feature.
#In future updates, a region-based CombatLog will be added if this plugin receives strong support.
disable-above-y: 130
disable-worlds:
  - world_creative
# CombatLog Messages:
enter-message: "&eYou have entered CombatLog mode!"
exit-message: "&aYou have exited CombatLog mode!"
command-blocked-message: "&cYou cannot use commands while in CombatLog mode!"
global-disconnect-notification: "&c%player% was punished for leaving the server while in CombatLog mode!"
# ---------------------------------------------------------
# Determines whether the void limit feature is enabled or disabled.
# If set to false, the void limit check will not be applied.
void-settings:
  enabled: true  # If false, the void limit will not work
  limits:
    world: 33        # Default void limit for "world"
    Palace: 13       # Custom void limit for palace

# If the player's Y position is equal to or less than this value, they will die.
# ---------------------------------------------------------

# || ----------------------------------- ||
# ||        KillMessages Settings        ||
# || ----------------------------------- ||

killstreak:
  every: 5
  send-in-streak-message: true # If false, this feature will not work
  in-streak-message: '&fThe player &b%player% &fis in a &e&l%streak% KILLSTREAK&f!'
  send-lost-streak-message: true # If false, this feature will not work
  lost-streak-message: '&c%player% lost their kill streak of %loststreak%!'


KillMessages:
  enabled: true # Enable or disable custom kill messages
  enabled-minecraft-messages: false # If true, Minecraft's default death messages will be disabled
  disabled-worlds: # Worlds where the custom kill messages are disabled
    - duels
    - arena

staffRanks: #playerstats.rank.staff
  count: 3
  1: '&7%killer% killed %victim% - Staff Kill!'
  2: '&b%killer% strikes down %victim% in battle! Staff Power!'
  3: '&e%killer% annihilated %victim% with a staff!'

specialRanks: #playerstats.rank.special
  count: 2
  1: '&a%killer% took down %victim% in a special move!'
  2: '&6%killer% defeated %victim% with special power!'

normalRanks: # playerstats.rank.normal
  count: 2
  1: '&f%killer% has slain %victim% in battle.'
  2: '&7%killer% vanquished %victim% in a fair fight.'

defaultRanks: # default ranks no permission
  count: 3
  1: '&c%killer% killed %victim%! It’s over for them!'
  2: '&d%killer% strikes down %victim%! A brutal kill!'
  3: '&5%killer% defeats %victim% in an epic battle!'

commands:
  count: 1 # If set to zero, no command will be triggered.
  1: 'give %killer% minecraft:diamond_sword 1'
  2: 'give %killer% minecraft:diamond_block 1'
