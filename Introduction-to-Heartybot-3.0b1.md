Heartybot 3.0 has been rewritten in node.js and discord.js from the ground up in the past 6-7 months, as of this writing. With the rewrite, many bugs have been avoided and there is now a better framework to build on going forward. There are also many new features that have been added along the way.

# Major Changes

* Code base is completely new.
* **Raids**
   * Raids are reported in a new "#raids" channel which automatically cleans up after itself.
   * This channel will display raid cards for current raids.
* Less discord channels are needed. "Raid feed" and "report raids" are now a single channel. The static "command list" channel is now irrelevant.
* You can no longer use general commands (commands with the "!" prefix) in a raid channel.

# Missing Features

* The website is currently non-existent.
* The !cal command has not yet been rewritten.
* The !channel command is no longer needed. Channels are automatically opened when a raid is successfully reported.

# New Features

* Raid status cards are kept up to date.
* Commands and actions attempt to have easily remembered aliases. For example, instead of `!boss` you can use `!b` or `!bos`. For a list of valid aliases use the help command.
* Some commands, such as `!raid`, may prompt you for further information if it is missing or can't figure it out.
* Most commands allow you to get just the information you want For example, `!b 5` will return a list of Tier 5 raid bosses.
* Raid channels allow you to request more information. For example, you can use `fast` to see the bosses fast moves or `perfect` to see what a bosses perfect cps are.
* **!Help command**
   * The new help command can be accessed by entering a `?`.
   * You can get help for any command by using the "?" prefix. For example, use `?raid` to get help for the raid command.
   * You can also get help for a command action. For example, to get help for the !me code command, use `?me code`.
   * The help command is contextual and will show you commands based on what channel you are in. For example, a raid channel will show you all the possible commands for that channel.
   * Help is now better at showing command syntax and showing usage examples.
* **Current Commands**
   * **boss**: Display bosses
   * **code**: View a trainer code
   * **commands**: Show help
   * **gyms**: Search gyms
   * **me**: Me card
   * **pokedex**: View pokemon card
   * **raid**: List/Create Raids
   * **types**: View pokemon types

* **Raid Channel has more commands:**
   * **address**: Show gym address.
   * **boss**: View/Set raid boss
   * **charge**: Show charge moves.
   * **code**: Show a trainer code.
   * **codes**: List codes for raid.
   * **commands**: Show help
   * **coordinates**: Show gym coordinates.
   * **ends**: Show/Set end time.
   * **eta**: Show/Set eta.
   * **fast**: Show fast moves.
   * **hatches**: Show/Set hatch time.
   * **list**: List trainers.
   * **people**: Show/set people/accounts count.
   * **perfect**: Show perfects.
   * **start**: Show/Set start time.
   * **states**: List possible states.
   * **status**: Show raid status.
   * **team**: Show/set team.
   * **trainer_status**: Set your status
   * **type**: Show boss type.
* **More Raid states** - You can use the following states to indicate your status or state for a raid.
   * :eyes: Interested (int, inter) -  I am interested in going.
   * :vertical_traffic_light: Going (go, goi) -  I'm going to the raid!
   * :door: On My Way (on my way, on my way!, omw, omy) -  I'm on my way!
   * :red_car: Driving (d, dri, drive) -  I am currently driving.
   * :world_map: Here (her) -  I am at the raid IRL.
   * :ticket: Invite (inv, invite me) -  I need a remote raid invite
   * :ok: Ready (rea) -  I'm ready to go in
   * :x: Cancel (can) -  Sorry, I can't make it.
   * Reporting (rep, report) -  I'm just reporting the raid.
   * :heavy_check_mark: Done (don, dn) -  I completed the raid.

# Future

So many ideas, so little time. Heartybot is now open source and available on [Github](https://github.com/traynham/heartybot). In theory, this will allow for more people to contribute to the project in a number of ways. If you are interested in contributing, join the discussion [here](https://github.com/traynham/heartybot/discussions)

Proposed commands and features will be added to [Projects](https://github.com/traynham/heartybot/projects) soon.

A lot of time and work as been put into this project. If you would like to help support the effort, you can sponsor it at [ko-fi.com](https://ko-fi.com/heartyjessman)
