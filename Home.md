Welcome to the FactionsPHP documentation!

This is pretty basic for now but outlines how to use it. 

# FactionsPHP\Factions
```use FactionsPHP\Factions;```

### Factions::getAll( includePermanent = true )

Get all factions, set ```$includePermanent``` to false to not include permanent Factions. 

The returned result is an array

### Factions::getById( id )

Get a Faction by it's id. Return a Faction object (```FactionsPHP\Faction```)

### Factions::setMStorePath( path )

Set the path to MStore, this is required.

### Factions::getMStorePath()

Returns the path to MStore

### Factions::getMConf()

Returns the JSON of the MConf

# FactionsPHP\Faction
```use FactionsPHP\Faction;```

### Faction::getId()

Returns the id of the Faction

### Faction::getName()

Returns the name of the Faction

### Faction::getDescription()

Returns the description of the Faction

### Faction::getCreationDate( $format = null )

Returns the creation date of the Faction, passing a Date format if you want it formatted 

### Faction::getFlags()

Returns an array of flags for the Faction (```FactionsPHP\Flag```)

### Faction::getFlag( $flag )

Returns the value of a flag (```FactionsPHP\Flag```)

### Faction::hasFlag( $flag )
Generally used internally, but used to see if the flag exists in our local data

### Faction::getPerms()
Returns an array of perms applied to the Faction (```FactionsPHP\Perm```)

### Faction::getPerm( $perm )

Returns a single perm for the Faction (```FactionsPHP\Perm```)

### Faction::hasPerm( $perm )

Generally used internally, but used to see if the perm exists in our local data

### Faction::isPermanent()

Shortcut to ```Faction::getFlag("permanent");```

### Faction::getLeader()

Returns the player that is the leader of the Faction or null if no leader exists (```FactionsPHP\Player```)

### Faction::getMembers() 

Returns an array of players that are members in the Faction (```FactionsPHP\Player```)

### Faction::getOfficers()

Returns an array of players that are officers in the Faction (```FactionsPHP\Player```)
