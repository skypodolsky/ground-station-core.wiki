### Install libpredict:
```
git clone https://github.com/la1k/libpredict.git
cd libpredict
mkdir build
cd build
cmake ..
sudo make install
```

### Install prerequisites:
```
sudo apt-get install cmake gcc make predict libjson-c-dev hamlib-utils libxmlrpc-core-c3-dev libconfig-dev python3
```

### Install gr-satellites:

https://gr-satellites.readthedocs.io/en/latest/installation.html

### Install GSC:
```
git clone https://github.com/skypodolsky/isu_ground_station.git
cd isu_ground_station
mkdir build
cd build
cmake ..
sudo make install
```

GSC will download a list of active satellites.
It will also register a new cron task to update this list every five days.

### Launch

If you have antenna rotators, start `rotctld` antenna controlling daemon(-s):

```
#azimuth controller
screen sudo rotctld -s [baud rate] -m [azimuth rotator id] -r [RS232 device: azimuth] -T [IP to listen commands] -t [port to listen commands] -vvvvv

#elevation controller
screen sudo rotctld -s [baud rate] -m [elevation rotator id] -r [RS232 device: elevation] -T [IP to listen commands] -t [port to listen commands] -vvvvv
```

### Create a config file

```
request-port = 25565
gnuradio-config = "/home/stanislavb/sdr_prototypes/master/default"
gnuradio-flowgraph = "/home/stanislavb/sdr_prototypes/master/fmDemod.py"
latitude = 48.711
longitude = 7.711
azimuth-port = 8080
elevation-port = 8081
remote-addr = "127.0.0.1"
verbosity = 3
log_file = "dump.log"
command-script = "/home/stanislavb/isu_ground_station/command_handler.py"
```

### Start GSC:

```
screen -L -Logfile gsc_logs.txt ./gsc
```
