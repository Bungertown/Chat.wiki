Targets you can use for chat channels.

## How they work

The `audience` field in a channel config decides who receives messages through a channel.

They can be simple:
```hocon
# Send to all players on the server, and console.
audience = "server"
```

Or complex:
```hocon
# Send to all factionless players who are in an mcMMO party, not in the same world.
audience = "factionsuuid:factionless & mcmmo:party ~ world"
```

### EBNF grammar

```ebnf
; ignore whitespace
     <item> ::= <key> | <item> <operation> <item> | "(" <item> ")"
<operation> ::= "&" | "|" | "~"
      <key> ::= (<text> ":")? <text>
     <text> ::= <alphanum>+
 <alphanum> ::= [a-z] | [0-9] | "." | "_"
```

## Builtin

- `console`: Sends to the console.
- `proxy`: Sends to all players on the same proxy (Velocity only).
- `server`: Sends to all players on the same server, including console.
- `world`: Sends to all players on the same world.

## 3rd-Party Integrations

### [AdvancedClans](https://www.spigotmc.org/resources/%E2%AD%90-advanced-clans-1-8-1-20-4-%E2%AD%90-gui-based-levels-individual-statistics-banks-and-much-more.72061/) (WIP)

- `advancedclans:clan`: Sends to all players in the same clan.
- `advancedclans:mod`: Sends to all players in the same clan with moderator rank.

### [ClansLite](https://www.spigotmc.org/resources/clanslite-1-20-4-support.97163/) (WIP)

- `clanslite:clan`: Sends to all players in the same clan.
- `clanslite:alliance`: Sends to all players in clans allied with your clan.
- `clanslite:enemy`: Sends to all players in clans that are enemies with your clan.

### [ClansX](https://www.spigotmc.org/resources/clansx-the-best-clan-system-1-8-1-20-4.114316/) (WIP)

- `clansx:clan`: Sends to all players in the same clan.
- `clansx:alliance`: Sends to all players in clans allied with your clan.
- `clansx:enemy`: Sends to all players in clans that are enemies with your clan.

### [FactionsUUID](https://www.spigotmc.org/resources/factionsuuid.1035/)

- `factionsuuid:no_faction`: Sends to all players not in a faction.
- `factionsuuid:any_faction`: Sends to all players who are in any faction.
- `factionsuuid:same_faction`: Sends to all players in the same faction.
- `factionsuuid:same_faction_mod`: Sends to all players with mod status in the same faction.
- `factionsuuid:allied_faction`: Sends to all players in factions allied with your faction.
- `factionsuuid:truced_faction`: Sends to all players in factions your faction has a truce with.

### [FunctionalClans](https://www.spigotmc.org/resources/functionalclans-%E2%9E%A2-extensive-clan-system-1-12-1-20.108574/) (WIP)

- `functionalclans:clan`: Sends to all players in the same clan.
- `functionalclans:rank;n=1`: Sends to all players in the same clan with at least rank 1.
- `functionalclans:rank;n=2`: Sends to all players in the same clan with at least rank 2.
- `functionalclans:rank;n=3`: Sends to all players in the same clan with at least rank 3.
- `functionalclans:rank;n=4`: Sends to all players in the same clan with at least rank 4.
- `functionalclans:alliance`: Sends to all players in clans allied with your clan.

### [GriefPrevention](https://www.spigotmc.org/resources/griefprevention.1884/) (WIP)

- `griefprevention:trusted`: Sends to all players trusted in your claims.
- `griefprevention:access_trusted`: Sends to all players access-trusted in your claims.
- `griefprevention:container_trusted`: Sends to all players container-trusted in your claims.
- `griefprevention:permission_trusted`: Sends to all players permission-trusted in your claims.

### [HuskTowns](https://www.spigotmc.org/resources/husktowns-1-16-1-20-towny-style-claims-customizable-easy-to-use-works-cross-server.92672/) (WIP)

- `husktowns:town`: Sends to all players in the same town.
- `husktowns:role;weight=X`: Sends to all players in the same town with a role weight of at least X.
- `husktowns:alliance`: Sends to all players in towns allied with your town.
- `husktowns:enemy`; Sends to all players in towns that are enemies of your town.

### [Improved Factions](https://www.spigotmc.org/resources/improved-factions.95617/) (WIP)

- `improvedfactions:faction`: Sends to all players in the same faction.
- `improvedfactions:alliance`: Sends to all players in factions allied with your faction.
- `improvedfactions:enemy`: Sends to all players in factions that are enemies of your faction.

### [MarriageMaster](https://www.spigotmc.org/resources/marriage-master-mc-1-7-1-20.19273/) (WIP)

- `marriagemaster:married`: Sends to all players married to you.

### [McMMO](https://www.spigotmc.org/resources/official-mcmmo-original-author-returns.64348/)

- `mcmmo:party`: Sends to all players in the same party.

### [Medieval Factions](https://www.spigotmc.org/resources/medieval-factions.79941/) (WIP)

- `medievalfactions:faction`: Sends to all players in the same faction.
- `medievalfactions:vassal`: Sends to all players in the same vassal.
- `medievalfactions:fief`: Sends to all players in the same fief.
- `medievalfactions:alliance`: Sends to all players in factions allied with your faction.
- `medievalfactions:enemy`: Sends to all players in factions that are enemies of your faction.

### [Parties](https://hangar.papermc.io/AlessioDP/Parties) (WIP)

- `parties:party`: Sends to all players in the same party.

### [Party and Friends Extended](https://www.spigotmc.org/resources/party-and-friends-extended-for-spigot-supports-1-7-1-20-x.11633/) (WIP)

- `partyandfriendsextended:party`: Sends to all players in the same party.
- `partyandfriendsextended:friend`: Sends to all players in the same faction.
- `partyandfriendsextended:clan`: Sends to all players in the same clan.

### [PartyChat](https://github.com/MajekDev/PartyChat) (WIP)

- `partychat:party`: Sends to all players in the same party.

### [Quarters](https://hangar.papermc.io/Fruit/Quarters) (WIP)

- `quarters:region`: Sends to all players in the same region.

### [RedProtect](https://www.spigotmc.org/resources/redprotect-anti-grief-server-protection-region-management-1-7-1-19.15841/) (WIP)

- `redprotect:region`: Sends to all players in the same region.

### [SimpleClans](https://www.spigotmc.org/resources/simpleclans.71242/) (WIP)

- `simpleclans:clan`: Sends to all players in the same clan.
- `simpleclans:alliance`: Sends to all players in clans allied with your clan.
- `simpleclans:rival`: Sends to all players in clans rivaled with your clan.

### [Towny](https://www.spigotmc.org/resources/towny-advanced.72694/)

- `towny:townless`: Sends to all players without a town.
- `towny:nationless`: Sends to all players without a nation (regardless if they're in a town).
- `towny:same_town`: Sends to all players in the same town.
- `towny:same_nation`: Sends to all players in the same nation.
- `towny:alliance`: Sends to all players in towns allied with your town.

### [UselessClan](https://hangar.papermc.io/778b/UselessClan) (WIP)

- `uselessclan:clan`: Sends to all players in the same clan.

### [WorldGuard](https://dev.bukkit.org/projects/worldguard) (WIP)

- `worldguard:region`: Sends to all players in the same region.