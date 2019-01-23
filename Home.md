# <img src="https://raw.githubusercontent.com/leonhard-s/auraxium/master/assets/icon_256.png" align="left" height="140"/>Auraxium Wiki

Auraxium is a Python wrapper for the [Daybreak Game Company Census API](https://census.daybreakgames.com/). While its core components have been designed to work with any title using the Census API syntax, it is mainly being developed and tested with [PlanetSide 2](https://www.planetside2.com/) in mind.

## Table of contents

* [Introduction](#introduction)
* [Appetizers](#appetizers)
* [Getting started](#getting-started)

## Introduction

Auraxium was born out of frustrating attempts to write a [Discord](https://discordapp.com/) bot for my PlanetSide 2 outfit that would automate certain tasks like logging member activity or retrieving outfit-leaderboard information from outside the game.

It quickly became apparent that hard-coding the URLs required was unfeasible, and attempts to generate them quickly turned into unwieldy syntax abominations that were even more inconvenient than finding the typos in the URLs through trial-and-error.

The result of this quest is Auraxium, which attempts to solve this by abstracting the URL generation through objects and hiding as much of the dirty work from the user as possible.

## Appetizers

Before you read on, you might want to take a look at a bit of example code to see if you like the syntax. Here is a carefully curated selection of code snippets:

### Basic queries

*These examples will work analogously for all Census API supported games.*

**Example 1:** Looking up the Terran Republic in PlanetSide 2:

```py
import auraxium

print(Query('faction', namespace='ps2', faction_id='3').get())

```

**Example 2:** Finding a list of all "Pulsar" weapons in PlanetSide 2:

```py
import auraxium

# Note: Weapons don't have names, only items do. Thus, we are looking for items
query = auraxium.Query('item', namespace='ps2', name__en='*Pulsar').limit(100)

for item in query.get():
    print(item['name']['en'])
```

**Example 3:** Looking up a weapon by name and joining the weapon information:

```py
import auraxium

# Create the main query for the item
query = auraxium.Query('item', namespace='ps2', name__en='^Orion').lang('en')

# Attach the intermediate "item_to_weapon" collection
join = query.join('item_to_weapon', on='item_id', to='weapon_id')

# Resolve the weapon collection using the id retrieved earlier
join.join('weapon', on='weapon_id', to='weapon_id')

# Print the response
print(query.get())
```

### Object models

*This functionality is currently only supported for the `ps2` namespace.*

**Example 4:** Looking up a weapon by name. This example is functionally identical to #3, just far cleaner and more intuitive:

```py
from auraxium.object_models import ps2

# Note that the Weapon object created can be kept around once populated
print(ps2.Weapon.get_by_name('^Orion', locale='en'))
```

**Example 5:** Looking up a character by name and printing the English locale name of the server that character resides on:

```py
from auraxium.object_models import ps2

my_char = ps2.Character.get_by_name('Auroram')
print(my_char.world.name.en)
```

This last example is a good showcase of the power of the object-oriented interface provided by the `object_models` submodule. `Character.world` is a property that hides the request to the `characters_world` collection.

## Getting started

If you are unfamiliar with the Census API or would like a refresher, check out the [Census API Primer](#). 

Seasoned API users - or people who already decided that they want to use the object model system - can jump straight into the fray with your system of choice.

**Note:** You don't have to pick one, they're perfectly compatible. The object model system is more intuitive and better suited for user interaction, the query object system is more flexible and has less overhead.

* [Getting started: Query object system](#)
* [Getting started: Object Model system (PlanetSide 2 only)](#)