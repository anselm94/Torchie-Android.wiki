![Flow Chart](https://torchieapp.files.wordpress.com/2015/11/diagram1.png)

##In Lock screen and Screen On
The 'Torchie Quick' accessibility service captures 'Key Events' and filters that of 'Volume Keys'. By doing `&` operation, toggle torch function is called. See [`VolumeKeyManager.java`](https://github.com/anselm94/Torchie-Android/blob/master/app/src/main/java/in/blogspot/anselmbros/torchie/manager/VolumeKeyManager.java)

##In Screen Off
At screen off, 'Torchie Quick' starts playing a *zero-volume music* to keep the processor awake (see [`TorchieWakelock.java`](https://github.com/anselm94/Torchie-Android/blob/master/app/src/main/java/in/blogspot/anselmbros/torchie/utils/TorchieWakelock.java)). *Zero-volume music* is played because holding just `Wakelock` alone does not broadcast any `KeyEvent` or `VOLUME_CHANGED_ACTION` intent. 
Then, by listening to volume changes (not the key presses), toggle torch function is called. See [`VolumeRockerManager.java`](https://github.com/anselm94/Torchie-Android/blob/master/app/src/main/java/in/blogspot/anselmbros/torchie/manager/VolumeRockerManager.java)

[MainActivity]: https://www.google.com