## Ghosts

Enable this feature by checking "Enable ghosts" in zoffline's launcher.

If you are running Zwift on Android, create a file ``enable_ghosts.txt`` inside the ``storage`` folder or access ``https://<zoffline_ip>/login/`` from a browser if you are using multiplayer (you must click the "Start Zwift" button to save the option).

When you save an activity, the ghost will be saved in ``storage/<player_id>/ghosts/<course>/<road>``.

Next time you start a ride on the same road, the ghost will be loaded.

Type ``/regroup`` in chat to regroup the ghosts.

The ghosts start lines are defined in the file [start_lines.csv](https://github.com/zoffline/zwift-offline/blob/master/start_lines.csv), edit it to enable optional start lines (e.g. if you want the ghosts to spawn at Alpe du Zwift segment start).

To find the values for a new start line, type ``/startline`` in chat and they will be printed in the console.

If a start line doesn't exist for the current road, ghosts will spawn at your position when you start moving.

## Bots

Create a file ``enable_bots.txt`` inside the ``storage`` folder to load ghosts as bots.

Bots will keep riding around regardless of where you start riding.

Optionally, enable_bots.txt can contain a multiplier value (be careful, if the resulting number of bots is too high, it may cause performance issues or not work at all).

If you want some random bots, download [bots.zip](https://github.com/zoffline/zwift-offline/releases/download/zoffline_helper/bots.zip) and extract the ``bots`` folder to the ``storage`` folder.

The name, gender and nationality of the bots are defined in the file [bot.txt](https://github.com/zoffline/zwift-offline/blob/master/bot.txt). Country is the [ISO 3166-1 numeric](https://en.wikipedia.org/wiki/ISO_3166-1_numeric) code.

The scripts [get_pro_names.py](https://github.com/zoffline/zwift-offline/blob/master/scripts/get_pro_names.py) and [get_strava_names.py](https://github.com/zoffline/zwift-offline/blob/master/scripts/get_strava_names.py) can be used to populate this file.

## Demo

https://user-images.githubusercontent.com/38410858/231909053-167c01d6-dda6-43d4-bdee-f5f37e96064d.mp4
