## Ghosts

Enable this feature by checking "Enable ghosts" in zoffline's launcher.

If you are running Zwift on Android, create a file ``enable_ghosts.txt`` inside the ``storage`` folder or access ``https://<zoffline_ip>/login/`` from a browser if you are using multiplayer (you must click the "Start Zwift" button to save the option).

When you save an activity, the ghost will be saved in ``storage/<player_id>/ghosts/<world>/<route>``. Next time you ride the same route, the ghost will be loaded.

Type ``/regroup`` in chat to regroup the ghosts.

## Bots

Create a file ``enable_bots.txt`` inside the ``storage`` folder to load ghosts as bots, they will keep riding around regardless of the route you are riding.

Optionally, ``enable_bots.txt`` can contain a multiplier value (be careful, if the resulting number of bots is too high, it may cause performance issues or not work at all).

If you want some random bots, download [zoffline-bots-main.zip](https://github.com/oldnapalm/zoffline-bots/archive/refs/heads/main.zip) and extract the ``bots`` folder to your ``storage`` folder.

## Demo

https://user-images.githubusercontent.com/38410858/231909053-167c01d6-dda6-43d4-bdee-f5f37e96064d.mp4
