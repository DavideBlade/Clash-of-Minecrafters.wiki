By default, all permissions are given only to operators (`/op`). Therefore, if permissions are not explicitly given, no user can execute any command.

Each indentation level indicates the permissions that the root inherits. For example, `com.commands.*` provides all permissions found indented one more level (thus all those beginning with `com.command.`).
- **com.*** - Gives access to all Clash of Minecrafters' permissions.
  - **com.island.*** - Gives access to build, drop, pick-up and interact with items in all islands.
    - **com.island.build**: gives access to build in the world of villages.
    - **com.island.drop**: allows dropping items even outside one's village.
    - **com.island.pickup**: allows collecting items in others' villages.
    - **com.island.interact**: allows interaction with items and entities in others' villages.
  - **com.commands.*** - Gives access to all Clash of Minecrafters' commands.
    - **com.commands.clan.*** - Gives access to all _/clan_ commands.
      - **com.command.clan.join**: gives access to use _/clan join_ command.
      - **com.command.clan.create**: gives access to use _/clan create_ command.
      - **com.command.clan.leave**: gives access to use _/clan leave_ command.
    - **com.commands.island.*** - Gives access to all _/island_ commands.
      - **com.command.island**: gives access to use _/island_ command.
      - **com.command.island.setspawn**: gives access to use _/island setspawn_ command.
    - **com.commands.war.*** - Gives access to all _/war_ commands.
      - **com.command.war.state**: gives access to use _/war state_ command.
    - **com.command.open.other** - Gives access to use _/open_ command also for other players.
      - **com.command.open**: gives access to use _/open_ command.
    - **com.command.add.other** - Gives access to use _/add_ command also for other players.
      - **com.command.add**: gives access to use _/add_ command.
    - **com.command.take.other** - Gives access to use _/take_ command also for other players.
      - **com.command.take**: gives access to use _/take_ command.
    - **com.command.raid**: gives access to use _/raid_ command.
    - **com.command.balance**: gives access to use _/balance_ command.
    - **com.command.upgrade**: gives access to use _/upgrade_ command.
    - **com.command.trophies**: gives access to use _/trophies_ command.
    - **com.command.extractors**: gives access to use _/extractors_ command.