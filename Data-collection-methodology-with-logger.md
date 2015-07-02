**Send your questions here: sim@gis-lab.info**

##Preparation

1. Download and install latest APK from [market](https://play.google.com/store/apps/details?id=com.nextgis.logger) or [direct](http://nextgis.ru/programs/nextgislogger.apk)

2. Download and copy to device's sdcard categories.csv ([msk](https://gist.github.com/simgislab/c176975ef43444c103f8), [spb](https://gist.github.com/simgislab/a4be32313d62ec7e4dc9), ekb, kzn, vog). You can use this [script](https://gist.github.com/simgislab/eef8efbf8a76e2d9212e) to create it. Use id_station, not id_node!

3. Go to NextGIS Logger settings and point to this file under Settings/Categories

4. If it is enabled, turn off "Use linear accelerometer" in Settings.

5. If you have leftover logs from previous sessions (4 files), remove them.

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

* Don't turn off the logger until you are at your destination station
* Session should be opened and logger should be started before the first mark
* Logger should be stopped after the last mark and session should be closed