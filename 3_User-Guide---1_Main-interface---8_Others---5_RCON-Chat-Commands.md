🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Others / [RCON Chat Commands](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---5_RCON-Chat-Commands)
***

![image](https://github.com/user-attachments/assets/918c6c25-e5e5-4bd2-9472-e8ea796108f6)

You can run any arbitrary "auto_settings_capable" RCON command on chat messages.  
These commands can use parameters (either user-provided ones, or ones provided by the context, such as the player's ID (Steam/GamePass).

See the API documentation (`/api/get_api_documentation`) for "auto_settings_capable" commands and their available parameters.  

## Enabled
Enables the whole set of RCON Chat Commands.  
Either `true`or false`
```json
  "enabled": true,
```

## Command Words

Each command entry has 5 main parameters :  
- the `words` that will trigger the command  
- the command's `description`  
- the API `commands` and their arguments  
- the `enabled` status
- the `conditions` that have to be met for the command to work

### "words"
The word(s) the player has to enter in the chat to trigger the command.  
They must start either with a `!` or a `@` sign.  
```json
      "words": [
        "!switch",
        "@switch"
      ],
```

### "description"
A short description of what the command does.  
It will be displayed in a message when the `describe_words` commands are entered.
```json
    "description": "Switch yourself in side",
```

### "commands"
Can hold a list of commands that should be executed (in an undefined order).  

The syntax is the same as in "auto_settings_capable" commands.  

Parameter values can have context parameters replace.  
Context parameters are things like `player_name` or `player_id` of the player issuing the command.

#### Example : `switch_player_now` API command and its `player_id` parameter
```json
        "commands": {

          "switch_player_now": {
            "player_id": "{player_id}"

          },
```

#### Example : `punish` API command and its `player_name`, `player_id`, `reason` and `by` parameters
```json
      "commands": {

        "punish": {
          "player_name": "{player_name}",
          "player_id": "{player_id}",
          "reason": "Fast redeploy",
          "by": "CRCON chat command"
        }

      },
```

### "enabled"
Enables this RCON Chat Command.  
Either `true`or `false`
```json
      "enabled": true,
```

### "conditions"
The command(s) won't be executed if these aren't met.  
You can have multiple conditions (each one must be met for the command to be executed).  
Available conditions :
- `player_count` : min/max players number.
- `online_mods` : min//max admins number logged into CRCON.
- `ingame_mods` : min//max admins number on the game server.
- `current_map` : the current map is in this list of maps.
- `time_of_day` : min/max hours.
- `player_flag` : this/these flag(s) are on the player(s) profile(s).
- `player_id` : only these players.
```json
      "conditions": {

        "player_count": {
          "max": 49,
          "min": 0
        },

        "online_mods": {
          "min": 0,
          "max": 5
        },

        "ingame_mods": {
          "min": 0,
          "max": 5
        },

        "current_map": {
          "maps": [
            "stmariedumont_warfare",
            "carentan_warfare"
          ]
        },

        "time_of_day": {
          "min": "00:00",
          "max": "24:00",
          "timezone": "UTC",
        },

        "player_flag": {
          "flags": [
            "👍"
          ]
        },

        "player_id": {
          "player_ids": [
            "765611...",
            "765612..."
          ]
        }

      },
```

## Describe Words
Entering one of these in chat will send a message describing all the available and enabled RCON Chat commands.
```json
  "describe_words": [
    "!commands"
  ]
```

## Full example (3 RCON Chat Commands)

```json
{
  "command_words": [
    {
      "words": [
        "!switch"
      ],
      "description": "Switch yourself in side",
      "commands": {
        "switch_player_now": {
          "player_id": "{player_id}"
        }
      },
      "enabled": true,
      "conditions": {
        "player_flag": {
          "flags": [
            "👍"
          ]
        },
        "player_count": {
          "max": 49,
          "min": 0
        }
      }
    },
    {
      "words": [
        "!cam"
      ],
      "description": "Add yourself to admin cam list",
      "commands": {
        "add_admin": {
          "role": "junior",
          "player_id": "{player_id}",
          "player_name": "{player_name}"
        }
      },
      "enabled": true,
      "conditions": {
        "player_id": {
          "player_ids": [
            "765611...",
            "765612..."
          ]
        }
      }
    },
    {
      "words": [
        "!r"
      ],
      "description": "Receive an admin punish so you can redeploy in 10s.",
      "commands": {
        "punish": {
          "by": "CRCON chat command",
          "reason": "Fast redeploy",
          "player_name": "{player_name}",
          "player_id": "{player_id}"
        }
      },
      "enabled": true,
      "conditions": {
        "player_count": {
          "max": 100,
          "min": 0
        }
      }
    }
  ],
  "enabled": true,
  "describe_words": [
    "!commands"
  ]
}
```