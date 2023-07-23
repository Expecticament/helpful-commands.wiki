The documentation is based on the latest version of the mod. Note that if you are using an older version, you may notice some minor or major inconsistencies.

***

## `/hc`, your best friend
This main command allows you to view basic information and configure the mod. It's also interactive, which makes things easier and faster: try hovering over some of the outputs and see for yourself.

- **```/hc``` or ```/hc info```:** see basic information, get useful links and buttons
- **```/hc commands```:** Command List. Shows command status, required OP level, and description. Also used to configure individual command
- **```/hc config```:** Mod Configuration. View and edit config

_See [Configuration](https://github.com/ThatsNotM3/HelpfulCommands/wiki#configuration) section below to learn about Mod Configuration, as well as how to configure Helpful Commands with ```/hc``` command._

***

## Commands
### Parameters
Commands have parameters (arguments) that you may need to specify for them to work.
- **```<param>```:** required parameters
- **```[param]```:** optional parameters
### Command List
#### /back
> Get or teleport to your death position
> ```
> /back [get/tp]
> ```
> **Targets:** no

#### /day
> Set the time to Day
> ```
> /day
> ```
> **Targets:** no

#### /dimension
> Get or switch target's dimension
> ```
> /dimension <get/dimension> [target]
> ```
> **Targets:** ```get```: self, player; ```dimension```: self, players, entities

#### /explosion
> Create an explosion at a given distance with a given power
> ```
> /explosion <distance> <power>
> ```
> **Targets:** no

#### /extinguish
> Extinguish target
> ```
> /extinguish [target]
> ```
> **Targets:** self, players, entities

#### /feed
> Feed and saturate target
> ```
> /feed [target]
> ```
> **Targets:** self, players

#### /fly
> Toggle flying for target
> ```
> /fly [target]
> ```
> **Targets:** self, players

#### /gm
> Switch target's game mode
> ```
> /gm <a/c/s/sp> [target]
> ```
> **Targets:** self, players

#### /god
> Toggle invulnerability for target
> ```
> /god <state> [target]
> ```
> **Targets:** self, players

#### /heal
> Fully restores target's health
> ```
> /heal [target]
> ```
> **Targets:** self, players

#### /home
> Set, get, or teleport to your Home Position
> ```
> /home [get/set/tp]
> ```
> **Targets:** no

#### /ignite
> Set target on fire for a specified number of seconds
> ```
> /ignite <time> [target]
> ```
> **Targets:** self, players, entities

#### /jump
> Teleport to cursor position with a given distance
> ```
> /jump <distance>
> ```
> **Targets:** no

#### /killitems
> Kill all items lying on the ground
> ```
> /killitems
> ```
> **Targets:** no

#### /lightning
> Strike a Lightning at your cursor position with a given distance
> ```
> /lightning <distance>
> ```
> **Targets:** no

#### /night
> Set the time to Night
> ```
> /night
> ```
> **Targets:** no

#### /spawn
> Get or teleport to your or the world's spawn point
> ```
> /spawn <player/world> [get/tp]
> ```
> **Targets:** no

***

## Configuration
### Mod Configuration
Note that if you don't specify the new value, the current one will be printed instead.
#### configOPLevel
> OP level required to edit Mod Config, including individual command configuration (by setting it to 0, you allow anyone to configure the mod)
> ```
> /hc config configOPLevel [int]
> ```
#### explosionPowerLimit
> Power value limit for /explosion command
> ```
> /hc config explosionPowerLimit [int]
> ```
### Individual Command
Each command has its own configurable properties that you can change. You can see examples of how to use ```/hc``` to configure the command. Note that if you don't specify the new value, the current one will be printed instead.
#### enabled
> Command State
> ```
> /hc commands <command> toggle [bool]
> ```
#### opLevel
> OP level required to use command (0 means literally everyone can use)
> ```
> /hc commands <command> opLevel [int]
> ```