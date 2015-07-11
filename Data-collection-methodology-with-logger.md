**Send your questions here: sim@gis-lab.info**

After data collection you need to send data to the address above. This can be done on Manage sessions screen.

##Preparation

1. Download and install latest APK from [market](https://play.google.com/store/apps/details?id=com.nextgis.logger) or [direct](http://nextgis.ru/programs/nextgislogger.apk)

2. Download and copy a list of markers for your city to device's sdcard ([msk](https://gist.github.com/simgislab/c176975ef43444c103f8), [spb](https://gist.github.com/simgislab/a4be32313d62ec7e4dc9), [ekb](https://gist.github.com/simgislab/afbf2d8d705e0925b6ce), [kzn](https://gist.github.com/simgislab/4947cd115cbd4172bc8e), [min](https://gist.github.com/simgislab/2e3ad2341f7b580c0f15), [vog](https://gist.github.com/simgislab/14e57a7bdccb372e8fa0), [niz](https://gist.github.com/simgislab/b990a0db81abb9c3789e), [kiev](https://gist.github.com/simgislab/370f385b02b221d29f20), [ams](https://gist.github.com/simgislab/7b9e54d8ead23f3887b6), [lau](https://gist.github.com/simgislab/2c51847a76a4156a36c8), [waw](https://gist.github.com/simgislab/f8f0cb38fba73d48b455), [nsk](https://gist.github.com/simgislab/1d2fa0dd85acacae5a56), [sam](https://gist.github.com/simgislab/e464bb08f7f3744c02f6)). You can use this [script](https://gist.github.com/simgislab/eef8efbf8a76e2d9212e) to create it. Use id_station, not id_node!

3. Go to NextGIS Logger settings and point to this file under Settings/Categories

4. If it is enabled, turn off "Use linear accelerometer" in Settings.

5. Enter your identification string (may be a name, or nickname, or initials).

6. If you have leftover logs from previous sessions (4 files), remove them.

##Logging

The log in being written at the background continuosly.

Logger is started before and finished after any marks are captured.

##Marking

![](http://m-d.me/img/ss/20141121-535-29kb.jpg)

Two marks are captured for the start station (3,4), two marks for the destination (1,2) and four marks for intermediate stations (1,2,3,4).

###At the start station

1. Open session, start logger

2. Wait for the train at the center of the station.

3. Enter the train, start entering station name and select <code>Station name 3</code>. Hit <code>Mark</code> when train starts moving.

4. Start entering station name and select <code>Station name 4</code>. Wait for train to pass the end of the station. Hit <code>Mark</code> right after that.

5. Go to next section

###At the intermediate stations

1. Start entering next station name and select <code>Next station name 1</code>. Wait for train to pass the start of the next station. Hit <code>Mark</code> right after that.

2. Start entering station name and select <code>Station name 2</code>. Hit <code>Mark</code> after train stops completely.

3. Start entering station name and select <code>Station name 3</code>. Hit <code>Mark</code> when train starts moving.

4. Start entering station name and select <code>Station name 4</code>. Wait for train to pass the end of the station. Hit <code>Mark</code> right after that.

5. Repeat from 1.

###At the destination station

1. Start entering next station name and select <code>Next station name 1</code>. Wait for train to pass the start of the next station. Hit <code>Mark</code> right after that.

2. Wait until full stop, capture <code>Station name 2</code>.

3. <code>Stop logger</code>

4. Exit the train

5. Stop logger, close session.

##Notes

* Don't forget to send results to a coordinator
* Don't turn off the logger until you are at your destination station
* Session should be opened and logger should be started before the first mark
* Logger should be stopped after the last mark and session should be closed