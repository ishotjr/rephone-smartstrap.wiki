# RePhone Smartstrap Wiki

## Getting Started

Seeed have a [detailed assembly diagram](http://www.seeedstudio.com/wiki/Xadow_Pebble_Time_Adapter#Assembling_process) clearly detailing how to rivet each PCB to the included strap.  The NFC antenna appears to be slightly longer than its allocated holes, but fits comfortably regardless.  The battery PCB is installed connector-down in order for the rivets to attach, which implies that the 11-pin connector should be twisted before connecting.  
[Source code for an example RePhone watchapp](https://github.com/Seeed-Studio/Xadow_Strap) is available, as is a [pre-built .pbw](https://github.com/Seeed-Studio/Xadow_Strap/raw/master/build/pebbleapp_jack.pbw).  The example app demonstrates the Battery, Location and Navigation, and NFC Services.  The Xadow battery voltage is displayed, and pressing select allows the user to enable charging of the Pebble itself from the smartstrap battery.  Location, speed, altitude, and satellite data are displayed.  NFC tag IDs can be read by placing them under the included antenna.

## Programming

The current firmware implements Battery, Location and Navigation, and NFC Services using [Pebble's standard smartstrap protocol](https://developer.pebble.com/guides/hardware/smartstrap-protocol/#generic-service-profile).  The [firmware source is available on the ARM mbed Developer Site](https://developer.mbed.org/teams/Seeed/code/xadow_smartstrap_for_pebble/) and the adapter can be flashed in the standard mbed fashion of uploading a cloud-compiled binary to the device while in USB mass storage mode.  A simple connector can be fashioned by bending 0.1" header pins inward slightly to match the [pad layout on the adapter](http://www.seeedstudio.com/wiki/Xadow_Pebble_Time_Adapter#Programming_the_Adapter).

## Resources

* [Seeed RePhone Xadow Pebble Time Adapter wiki page](http://www.seeedstudio.com/wiki/Xadow_Pebble_Time_Adapter)
* [Seeed RePhone Strap Kit for Pebble Time watchapp](https://github.com/Seeed-Studio/Xadow_Strap)
* [Seeed RePhone Strap Kit for Pebble Time firmware](https://developer.mbed.org/teams/Seeed/code/xadow_smartstrap_for_pebble/)
* [Xadow GPS v2 wiki](http://www.seeedstudio.com/wiki/Xadow_GPS_v2)
* [Xadow GPS v2 source](https://github.com/WayenWeng/Xadow_GPS_v2/)
* [Xadow NFC v2 wiki](http://www.seeedstudio.com/wiki/Xadow_NFC_v2)
* [Xadow NFC v2 source](https://github.com/WayenWeng/Xadow_NFC_v2/)
* [RePhone wiki](http://www.seeedstudio.com/wiki/Rephone)
* [RePhone forums](http://www.seeedstudio.com/forum/viewforum.php?f=71&sid=bf73427f6895bd5c5da9c43a7a28acf9)
* [Xadow Pebble forums](http://www.seeedstudio.com/forum/viewforum.php?f=68&sid=3e25a32c96fe90dc2fec9fde8b00952c)
* [Seeed RePhone Strap Kit for Pebble Time Kickstarter campaign](https://www.kickstarter.com/projects/seeed/rephone-kit-worlds-first-open-source-and-modular-p/description)
* [Seeed RePhone Strap Kit for Pebble Time Unboxing](http://ishotjr.com/seeed-rephone-smartstrap-for-pebble-time-unboxing/)
* [RePhone Strap Kit for Pebble Time demo video](https://youtu.be/NH5IEEOD-Bs)
* [Original Pebble Xadow concept](http://www.seeed.cc/pebble_xadow/)