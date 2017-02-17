# **Essentials Permissions:**

## **Core**:

essentials.* = Gives the player every single essentials permission available - this is useful for admins and high ranks.


## **Warps**:

**essentials.warp** = The core warp command, will allow the player to execute /warp with no warps attached.

**essentials.warps** = allows the sender to list the warps currently available, if individual warp permission names is not set to true in the configuration of essentials / essentialsX

**essentials.warp.list** = this will allow the player to view all warps when individual warp permissions is set to true, this will not allow them to warp to the specified warps still though.

**essentials.warps.(warp name)** = this will allow the player to warp to the specific warp named, when individual warp permissions are set to true in the essentials configuration


## **Kits**:

**essentials.kit** = allows the player to run the core /kit command - without this the kits feature will not work for non-opped players.

**essentials.kits** = the core command to list kits that are available. excluding those the player doesn't have permission to use.

**essentials.kits.(kit name)** = the permission to allow a player to use a specific kit, i recommend making all your kit names lower case to make sure this permission works properly.

**essentials.kits.*** = Allows the player to use all the kits currently created - admin permission. and entire kits section permission.


## **Messaging**:

**essentials.msg** = allows the player to message another player using the commands /msg ( player ) ( message ) & /m ( player ) ( message )

**essentials.msg.color** = this allows the player to use coloured text when messaging a player. Colour codes normally begin with "&" and then a value such as "1-9" or "a-e"

**essentials.msg.format** = allows the use of text formatting. this includes the codes: "&m" "&n" and "&l"

**essentials.msg.magic** = this allows the use of crazy text formatting added to essentials. currently only includes the code: "&k"

**essentials.r** = allows the player to use /r ( message ) to instantly reply to the person that messaged the sender last. ( This bypasses vanish currently ).

**essentials.msg.console** = allows the console to appear as a player and allow messages to be sent to it. with the format: /msg "Console" ( message ).


## **teleportation**:

**essentials.tpa** = Allows the player to send a "Request" to teleport to another player.

**essentials.tpaccept** = Allows the player to accept a teleportation request sent by another player.

**essentials.tpdeny** = Allows the player to deny & remove a pending request from another player.

**essentials.tpahere** = Allows the player to send a request to teleport another player to their position.

**essentials.tp** = Force teleports you to another player. ( Doesn't bypass /tptoggle )

**essentials.tpo** = Force Teleports to another player. Ignoring the "/tptoggle" command.

**essentials.tptoggle** = Toggles teleportation requests and /tp requests from being sent to you.

**essentials.tp.exemptdelay** = Removes the teleportation delay set in the config, allowing instant teleportation.


## **Misc**:

**essentials.fly** = Allows the player to fly like he is in creative.

**essentials.feed** = Saturates the players hunger completely.

**essentials.heal** = Allows the player to use the /heal command

**essentials.heal.exemptdelay** = Allows the player to bypass heal delays ( Config )

**essentials.kittycannon** = Only in the original version of essentials. Fires an exploding tamed ocelot. Fun!

**essentials.nuke** = Spawns a massive amount of non-lethal tnt above your head - be careful though. spamming this will make the tnt actually explode.

**essentials.powertool** = Allows the binding of a command to an item. This can be any item.

**essentials.repair** = Allows the Fixing of a Single Item ( Enchanted ) By Executing the commands "/fix" or "/repair"

**essentials.repair.all** = Allows the fixing of an entire inventory of items ( including armour ) by executing the command "/fix all" or "/repair all"

**essentials.antioch** = When the command "/antioch" is executed, a non-lethal tnt block will spawn next to opped players.


## **Administration / Admin**:

**essentials.vanish** = Allow The Vanishing of players using "/v" and "/vanish" - These players will still appear for ops.

**essentials.vanish.total** = This Will Make A Vanished Player Invisible to opped players.

**essentials.kick** = This Will Kick A Non-Opped Player Specified From The Server! Format: "/kick ( Player Kicked ) ( Reason )

## **Economy**:

**essentials.balance** = Allows the Player To Check Their current Balance on the server

**essentials.balancetop** = Allows the Player to Check All The Server(s) Top Balances.

**essentials.pay** = Allows the Server to Pay Another Player a Specific Amount Of Money

**essentials.eco** = The Core /eco Command Permission.

**essentials.eco.give** = The Permission To Give yourself money with the format: /eco give ( player ) ( amount )

**essentials.eco.reset** = The Permission To Reset Your Balance to the starting amount set in the config - Format: /eco reset (player).

**essentials.balance.other** = The Permission To Check Other Player(s) Balances. - Format: /bal & /balance ( player ).