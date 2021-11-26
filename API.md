The API of the GSC has changed since the time of the Individual Report. In addition to /observation and /calibration, the new calls GET /antenna & POST /antenna have been added. These calls make it possible to send the commands to move the antenna or read its current position. This was done to demonstrate a practical application of Leanspace’s Commands subsystem for customers. The presentation scenario was to send a command to the ISU GS and to see the antenna moving in real-time (as the reader may remember, this is possible due to the web camera on the rooftop of the ISU).

 * GET /observation

Get a state of all satellites scheduled: their AOS, LOS, date and exact time of the pass, the actual elevation over the horizon

 * POST /observation

```
{                              
    "observation": {                   
        "satellite": [          
            {     
                "enabled": true,
                "min_elevation": 10.0,
                "frequency": 145935000,
                "priority": 1,
                "network_port": 7979,
                "name": "FUNCUBE-1",   
                "network_addr": "127.0.0.1",
                "modulation": {             
                    "type": "bpsk",   
                    "bpsk_manchester": false,
                    "bpsk_differential": true,
                    "bandwidth": 20000,
                    "baud_rate": 1200
                },                     
                "deframer": {   
                    "short_frames": false,
                    "crc16": false,
                    "type": "ao-40"
                }
            },
            {
                "enabled": true,     
                "min_elevation": 10.0,      
                "name": "NAYIF-1",    
                "priority": 3,         
                "network_port": 7981,
                "frequency": 145940000,
                "network_addr": "127.0.0.1",
                "modulation": {
                    "bandwidth": 15000,
                    "type": "bpsk",
                    "baud_rate": 1200,
                    "bpsk_differential": true,
                    "bpsk_manchester": false
                },
                "deframer": {
                    "short_frames": false,
                    "crc16": false,
                    "type": "ao-40"
                }
            },            
            {                                
                "frequency": 137620000,          
                "name": "NOAA 15",              
                "network_addr": "127.0.0.1",
                "min_elevation": 30.0,
                                "network_port": 7985,
                "priority": 5,
                "enabled": true,
                "modulation": {
                    "bandwidth": 35000,
                    "type": "fm"
                },
                "deframer": {
                    "type": "fm"
                }
            },
            {
                "frequency": 137912500,
                "name": "NOAA 18",
                "network_addr": "127.0.0.1",
                "min_elevation": 30.0,
                "network_port": 7985,
                "priority": 6,
                "enabled": true,
                "modulation": {
                    "bandwidth": 35000,
                    "type": "fm"
                },
                "deframer": {
                    "type": "fm"
                }
            },
            {
                "network_port": 7985,
                "network_addr": "127.0.0.1",
                "min_elevation": 30.0,
                "frequency": 137100000,
                "priority": 7,
                "enabled": true,
                "name": "NOAA 19",
                "modulation": {
                    "bandwidth": 35000,
                    "type": "fm"
                },
                "deframer": {
                    "type": "fm"
                }
            }
        ]
    }
}
```

Schedule a satellite with specific parameters

 * POST /calibration

```
{
    "calibration": {
        "azimuth": true,
        "elevation": true
    }
}
```

Force trigger of calibration. Used to remove the aggregated error of the antenna rotators

 * GET /status

Current status of the entire ground station. Includes statistics of the operation, state, and the next satellite’s pass. If the pass is in progress, it also sends a percentage of the completed tracking.

 * GET /antenna

Obtain current antenna position for both azimuth and elevation planes

 * POST /antenna

Move the antenna to a specified position. Azimuth and elevation are required.

```
{
    "position": {
        "azimuth": 220.0,
        "elevation": 45.0
    }
}
```
