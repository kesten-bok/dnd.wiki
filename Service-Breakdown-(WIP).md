### This document provides a breakdown of the services that this repository will be comprised of

Characters:

- create characters (this is a huge feature)
- manage characters (update, delete)
- progress characters (level up, manage inventory, spells, etc.)

Party:

- keep track of current party members (live updates)
- provide live updates for:
    - level ups
    - damage taken/healed
    - status effects

Encounters:

- generate encounters with random monsters, based on campaign level
- keep track of encounter status:
    - initiative
    - turn order
    - monster HP
- generate automatic monster behaviour
    - pick spells
    - pick targets

Monsters:

- provide monsters based on provided campaign level
- allow for creation/management of custom monsters

Items:

- provide library of items, based on list of filters (campaign level, location, etc.)
- allow for creation/management of custom items

Gateway:

- general proxy; gets requests from client apps and calls any number of services, providing them a user id that is parsed from the request
