# Mobile Assignment 1
# Simple turn-based RPG battle

## Objective
Simply defeat all enemies to win.

## Game Flow
### Party select
Choose party by entering `add [class]`

ex. `add knight`

Current classes are: `knight`, `rogue`

You can add up to four party members.

Enemies (only goblins) are added to match party size

`start` - to begin game

`clear` - to remove all party members

`help` - to display commands
___
### Battle
Choose actions by entering `[action] [target]`

ex. `attack goblin1` or `attack 1`

Some actions don't require a target

ex. `defend` or `sweep`

Characters will act in order based on speed.

You win if all enemies are incapacitated, and lose if entire party is incapacitated.