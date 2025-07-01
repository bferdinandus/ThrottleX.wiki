wiFRED is the main expected client. So I am writing down some stuff that I learnt when examining the source code, both improving compatibility with ThrottleX as well as using it as a basis for [wiBauchladen](https://gitlab.com/fsmd/electronics/wibauchladen).

State Maschine

There is a main state maschine that covers wifi and server connection, shutdown and boot up options:

stateDiagram-v2
    [*] --> STARTUP
    
    STARTUP --> WAIT_ON_RED_KEY: [ESTOP]
    WAIT_ON_RED_KEY --> CONNECTING: [!ESTOP]
    WAIT_ON_RED_KEY --> release_red_key: after 5s
    release_red_key --> []: [!ESTOP]
    
    STARTUP --> WAIT_ON_YELLOW_KEY: [SHIFT]
    WAIT_ON_YELLOW_KEY --> CONNECTING: [!SHIFT]
    WAIT_ON_YELLOW_KEY --> CONFIG_AP: after 5s
    
    CONNECTING: CONNECTING
    CONNECTING: entry/initWifiSTA

	
	CONNECTING: CONNECTING
	CONNECTING: entry/initWifiSTA


