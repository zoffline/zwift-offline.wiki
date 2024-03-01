## Ghosts

Enable this feature by checking "Enable ghosts" in zoffline's launcher.

If you are running Zwift on Android, create a file ``enable_ghosts.txt`` inside the ``storage`` folder or access ``https://<zoffline_ip>/login/`` from a browser if you are using multiplayer (you must click the "Start Zwift" button to save the option).

When you save an activity, the ghost will be saved in ``storage/<player_id>/ghosts/<world>/<route>``. Next time you ride the same route, the ghost will be loaded.

Type ``.regroup`` in chat to regroup the ghosts.

## Bots

Create a file ``enable_bots.txt`` inside the ``storage`` folder to load ghosts as bots, they will keep riding around regardless of the route you are riding.

Optionally, ``enable_bots.txt`` can contain a multiplier value (be careful, if the resulting number of bots is too high, it may cause performance issues or not work at all).

Names, nationalities and equipment can be customized by creating a file ``bot.txt`` inside the ``storage`` folder. The scripts [get_pro_names](https://github.com/zoffline/zwift-offline/blob/master/scripts/get_pro_names.py), [get_strava_names](https://github.com/zoffline/zwift-offline/blob/master/scripts/get_strava_names.py) and [get_random_names](https://github.com/zoffline/zwift-offline/blob/master/scripts/get_random_names.py) can be used to populate this file.

If you want some random bots, download [zoffline-bots-main.zip](https://codeload.github.com/oldnapalm/zoffline-bots/zip/refs/heads/main) and extract the ``bots`` folder to your ``storage`` folder.

[![Demo video](https://img.youtube.com/vi/b5zssaclJl0/0.jpg)](https://www.youtube.com/watch?v=b5zssaclJl0)
