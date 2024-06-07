# About

A wiThrottle connection can own zero or more locos as requested from the device at runtime; wiFRED supports up to four, I recently played americaN where all wiFREDs had two locos under control (nice for shunting)

If we have multiple LocoNet connections now it get's messy; we need basic support to run any one address on any sub set of LocoNet Connections. The strategy to decide the sub set is the undecided part here. Might be configured per loco or decided ad hoc by web operator or done automatically when transiting between command stations. If we can run on one connection for a starter, we have the mode of operation that we currently have with JMRI.

In the loco table happens concurrent access from several threads:
- wiThrottle connections adds/removes entries
- wiThrottle connection sets updates (speed, dir, functions)
- On adding an address to this table, each LocoNet connection initializes the current information with the last known state from the respective command stations. Potential soft conflict: multiple command stations might legaly(!) not fully agree how fast a loco goes, but the throttle should override this, anyway. Tricky. LocoNet connection thread polls for updates from throttle.
- Here is where we have to know which loco sends update to what set of command stations. In the simplest case this is driven by a configured mapping.
An entry in the loco table has a life cycle that needs to be defined more in depth, visible as a state info over web.

# Creating a new entry

When a wiThrottle client requests control of a loco address, a new row gets created in this table. Content has to be fetched over loconet from the command station. That is done by the thread that polls the loco table for state changes. When the command station delivered the slot data, an answer has to be sent to the wiThrottle client.

```mermaid
sequenceDiagram
	actor fred as wiFRED
	participant throttle as wiThrottle Thread
	participant lnsend as Loconet Send Thread
	participant lnrx as Loconet Receive Thread
	participant loconet as Loconet Command Station
	fred->>throttle: request loco
	create participant row as Loco Table row
	throttle->>row: create row
	lnsend->>row: poll
	row-->>lnsend: new row is recognized
	lnsend->>loconet: OPC_LOCO_ADDR
	Note over loconet: wiThrottle server requests slot by address
	loconet-->>lnrx: OPC_SL_RD_DATA
	lnrx-->>lntx: slot data
	lntx-->>row: initialize from Loconet
	row-->>throttle: magic
	throttle-->>fred: reply
```
