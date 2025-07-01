wiFRED is the main expected client. So I am writing down some stuff that I learnt when examining the source code, both improving compatibility with ThrottleX as well as using it as a basis for [wiBauchladen](https://gitlab.com/fsmd/electronics/wibauchladen).

State Maschine

There is a main state maschine that covers wifi and server connection, shutdown and boot up options:


```mermaid
stateDiagram-v2
	classDef Pine stroke-width:1px,stroke-dasharray:none,stroke:#254336,fill:#27654A,color:#FFFFFF;
	[*] --> STARTUP
	class STARTUP Pine
	STARTUP --> InitialKeys
	state InitialKeys <<choice>>
	
	InitialKeys --> WAIT_ON_RED_KEY: [ESTOP]
	WAIT_ON_RED_KEY --> CONNECTING: [!ESTOP]
	WAIT_ON_RED_KEY --> release_red_key: after 5s
	release_red_key --> [*]: [!ESTOP]
	
	InitialKeys --> WAIT_ON_YELLOW_KEY: [SHIFT]
	WAIT_ON_YELLOW_KEY --> CONNECTING: [!SHIFT]

	WAIT_ON_YELLOW_KEY --> CONFIG_AP: after 5s
	CONNECTING --> CONFIG_AP: after 60s
	
	InitialKeys --> CONNECTING: else
	CONNECTING: CONNECTING
	CONNECTING: entry/initWifiSTA

	CONNECTING --> CheckF0: [Wifi connected]
	state CheckF0 <<choice>>

	CheckF0 --> WAIT_ON_F0_KEY: [F0]
	WAIT_ON_F0_KEY --> CONNECTED: [!F0]
	WAIT_ON_F0_KEY --> CONFIG_STATION: after 5s
	
	CheckF0 --> CONNECTED: [!F0]
	CONNECTED: CONNECTED
	CONNECTED: entry/broadcastUDP
	CONNECTED: do/locoConnect
```