Shortcuts appear on the starting page at the bottom. Currently they are only maintained with the home assistant application. To create a new shortcut a "script" in HA has to be created and a name convention for the entity_id has to be followed that it appears as as a button: script.shortcut_ _<SCRIPT_NAME>_

## How to: 


### scripts.yaml example
```
shortcut_cleanup:
  alias: Cleanup
  sequence:
  - service: vacuum.start
    target:
      entity_id: vacuum.roborock_vacuum_s5e
  mode: single
shortcut_start_morning:
  alias: Start Morning
  sequence: []
  mode: single
shortcut_night_mode:
  alias: Night Mode
  sequence: []
  mode: single
shortcut_back_home:
  alias: Back Home
  sequence: []
  mode: single
shortcut_leave_home:
  alias: Leave Home
  sequence: []
  mode: single
shortcut_movie_mode:
  alias: Movie Mode
  sequence:
  - service: script.turn_on_projector
  - service: media_player.turn_on
    target:
      entity_id: media_player.apple_tv
  - service: remote.send_command
    data:
      entity_id: remote.broadlink_rm3_pro_remote
      device: screen
      command: down
  - wait_template: ''
    timeout: '44'
  - service: remote.send_command
    data:
      entity_id: remote.broadlink_rm3_pro_remote
      device: screen
      command: stop
  mode: single

```
### Configuration in home assistant

![](https://user-images.githubusercontent.com/23355792/113172336-a183c480-9248-11eb-9722-c0ee6e3de74a.png)

### Appearance on the dashboard

![](https://user-images.githubusercontent.com/23355792/113172246-89ac4080-9248-11eb-8167-b664f98aca57.png)

The buttons get created depending on all entity_id's who follow the name convention "script.shortcut_"

If a button gets clicked it sends a REST POST Message to the home assistant backend to trigger the clicked script to run.
