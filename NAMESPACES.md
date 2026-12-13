# BlossomMods Namespaces

Since 26.4, BlossomMods have switched permissions from the v0 (dot separated) to the v1 ID-based system.

Since the biggest impact is that the permissions now have a namespace, this document intends to describe the old logic
and how it changes to the new logic.

The generic `blossom.` prefix will now be the `blossom-mods` namespace.
So `blossom.tpcancel` will now be `blossom-mods:tpcancel`.

Mod-specific permissions will now use the mods' namespace.
So `blossom.lib.base-command.clear.cooldowns` will now be `blossom-lib:base-command/clear/cooldowns`.

The rest of this document describes the migration of all BlossomMods permission keys.

## Migration

### BlossomLib

`blossom.tpcancel` => `blossom-mods:tpcancel`  
`blossom.lib.base-command` => `blossom-lib:base-command`  
`blossom.lib.base-command.reload-config` => `blossom-lib:base-command/reload-config`  
`blossom.lib.base-command.clear.countdowns` => `blossom-lib:base-command/clear/countdowns`  
`blossom.lib.base-command.clear.cooldowns` => `blossom-lib:base-command/clear/cooldowns`  
`blossom.lib.base-command.debug` => `blossom-lib:base-command/debug`

### BlossomBack

`blossom.back` => `blossom-back:back`  
`blossom.last-death` => `blossom-back:last-death`

### BlossomEnderChest

`blossom.ender-chest` => `blossom-ender-chest:ender-chest`

### BlossomHomes

`blossom.home` => `blossom-homes:home`  
`blossom.home.set` => `blossom-homes:home/set`  
`blossom.home.set.pos` => `blossom-homes:home/set/pos`  
`blossom.home.set.dim` => `blossom-homes:home/set/dim`  
`blossom.home.remove` => `blossom-homes:home/remove`  
`blossom.home.list` => `blossom-homes:home/list`  
`blossom.homes.list` => `blossom-homes:homes/list`  
`blossom.homes.list` => `blossom-homes:homes/list`  
`blossom.homes.set` => `blossom-homes:homes/set`  
`blossom.homes.add` => `blossom-homes:homes/add`  
`blossom.homes.delete` => `blossom-homes:homes/delete`  
`blossom.homes.remove` => `blossom-homes:homes/remove`  
`blossom.homes.set-max` => `blossom-homes:homes/set-max`  
`blossom.homes.load-legacy` => `blossom-homes:homes/load-legacy`  
`blossom.homes.set.in-blacklist` => `blossom-homes:homes/set/in-blacklist`

### BlossomPVP

`blossom.pvp` => `blossom-pvp:pvp`
`blossom.pvp.query-player` => `blossom-pvp:pvp/query-player`

### BlossomTPA

`blossom.tpa.command.tpa` => `blossom-tpa:tpa`  
`blossom.tpa.command.tpahere` => `blossom-tpa:tpahere`  
`blossom.tpa.command.tpaaccept` => `blossom-tpa:tpaaccept`  
`blossom.tpa.command.tpadeny` => `blossom-tpa:tpadeny`  
`blossom.tpa.command.tpacancel` => `blossom-tpa:tpacancel`  
`blossom.tpa.disallowed` => `blossom-tpa:disallowed` 
`blossom.tpa.accept.always.tpa` => `blossom-tpa:accept/always/tpa`  
`blossom.tpa.accept.always.tpahere` => `blossom-tpa:accept/always/tpahere`  
`blossom.tpa.accept.force.tpa` => `blossom-tpa:accept/force/tpa`  
`blossom.tpa.accept.force.tpahere` => `blossom-tpa:accept/force/tpahere`

### BlossomWarps

`blossom.warps.warp` => `blossom-warps:warp`  
`blossom.warps.warp.others` => `blossom-warps:warp/others`  
`blossom.warps.warps` => `blossom-warps:warps`  
`blossom.warps.add` => `blossom-warps:warps/add`  
`blossom.warps.remove` => `blossom-warps:warps/remove`  
`blossom.warps.add.global` => `blossom-warps:warps/add/global`  
`blossom.warps.global.<name>` => `blossom-warps:global/<name>`


For migration from 26.3 or earlier to 26.4 or later, see [the migration guide](https://github.com/BlossomMods/BlossomLib/blob/2.7.0%2B26.4/README.md).
For use before 26.4, use the migration guide backwards.
