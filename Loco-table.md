# About

A wiThrottle connection can own zero or more locos as requested from the device at runtime; wiFRED supports up to four, I recently played americaN where all wiFREDs had two locos under control (nice for shunting)

If we have multiple [LocoNet connections](LocoNet-connection) now it get's messy; we need basic support to run any one address on any sub set of LocoNet Connections. The strategy to decide the sub set is the undecided part here. Might be configured per loco or decided ad hoc by web operator or done automatically when transiting between command stations. If we can run on one connection for a starter, we have the mode of operation that we currently have with JMRI.

In the loco table happens concurrent access from several threads:
- wiThrottle connections adds/removes entries
- wiThrottle connection sets updates (speed, dir, functions)
- On adding an address to this table, each LocoNet connection initializes the current information with the last known state from the respective command stations. Potential soft conflict: multiple command stations might legaly(!) not fully agree how fast a loco goes, but the throttle should override this, anyway. Tricky. LocoNet connection thread polls for updates from throttle.
- Here is where we have to know which loco sends update to what set of command stations. In the simplest case this is driven by a configured mapping.

# Live cycle of a table row

An entry in the loco table has one state for each LocoNet connection, visible as a state info over web:

```mermaid
stateDiagram-v2
    state config <<choice>>
    [*] --> config: wiFRED switched on
    note right of config: Does configuration enable the loco for this LocoNet?
    config --> Inactive: [on]
    config --> Disabled: [off]
    Inactive --> Requesting: loco is enabled (+)
    note left of Requesting: transient state while acquiring loco slot from command station (see activity diagram below)
    Requesting --> Operational: got slot data IN_USE
    Requesting --> Error: loco in use
    Requesting --> Error: timeout
    Operational --> Deactivating: wiFRED switched off (-)
    Error --> Deactivating: wiFRED switched off (-)
    note left of Operational: now processing speed updates
    Deactivating --> Inactive: done releasing slot
    Inactive --> Disabled: disable by GUI
    Disabled --> Inactive: enable by GUI
```

# Operations on the table rows

Interaction of a loco table row with its neighbors.

## Creating a new row

When a wiThrottle client requests control of a loco address, a new row gets created in this table. Content has to be fetched over loconet from the command station. That is done by the thread that polls the loco table for state changes. When the command station delivered the slot data, an answer has to be sent to the wiThrottle client.

```mermaid
sequenceDiagram
	actor fred as wiFRED
	participant throttle as wiThrottle Thread
	fred->>throttle: request loco
	create participant row as Loco Table row
	participant lntx as Loconet Send Thread
	participant lnrx as Loconet Receive Thread
	participant loconet as Loconet Command Station
	throttle->>row: create row
	lntx->>row: poll
	row-->>lntx: new row is recognized
	lntx->>loconet: OPC_LOCO_ADDR
	Note over loconet: wiThrottle server requests slot by address
	loconet-->>lnrx: OPC_SL_RD_DATA
	lnrx-->>lntx: slot data
	lntx-->>row: initialize from Loconet
	row-->>throttle: magic
	throttle-->>fred: reply
```

In state `Requesting` we need to do the following per LocoNet connection. 
The thick line is the use case of a loco that is acquired for the first time (not in use and has some other throttle ID stored in the slot):

```mermaid
flowchart TB
    start@{ shape: circle, label: "Start" }
    start --> loco_addr

    loco_addr([send OPC_LOCO_ADDR])
    loco_addr== success ==> stat

    stat{status?}
    stat== else ==>null_move
    stat-- IN_USE -->id1

    id1{ID?}
    id1-- my ID ---->success
    id1-- not my ID ---->stop 

    null_move([send OPC_MOVE_SLOTS as NULL_MOVE])
    null_move== success ==>id2

    id2{ID?}
    id2-- my ID -->success
    id2== not my ID ==>write_slot

    write_slot([send OPC_WR_SL_DATA])
    write_slot== success ==>success

    success@{ shape: dbl-circ, label: "Success" }

    loco_addr-- failed -->stop
    null_move-- failed -->stop
    write_slot-- failed -->stop
    stop@{ shape: dbl-circ, label: "Error" }
```


## Deleting a row

I don't know if we really want to do that. I can't think of heavy reasons to do that, but a few reasons to never delete rows while the server is running:

* Iterating gets easier if we can just step to the next without fear that a row gets deleted under our fingers
* We can display loco addresses that were in use recently but are currently inactive in the web interface

## Speed updates from wiFRED

wiFRED user might turn faster at the poti than we can propagate updates to the command station. In that case only the most recent update is sent:

```mermaid
sequenceDiagram
	actor fred as wiFRED
	participant throttle as wiThrottle Thread
	participant row as Loco Table row
	participant lntx as Loconet Send Thread
	participant loconet as Loconet Command Station
	Note over lntx: previously the speed was 41
	fred->>throttle: speed 42
	throttle->>row: speed 42
	fred->>throttle: speed 43
	throttle->>row: speed 43
	lntx->>row: poll
	row-->>lntx: wiFRED wants 43
	Note over lntx: compare new speed 43 with last sent speed 41 implies we send an update
	lntx->>loconet: OPC_LOCO_SPD 43
	lntx->>row: poll
	row-->>lntx: wiFRED wants 43
	Note over lntx: compare new speed 43 with last sent speed 43 means nothing to do
	fred->>throttle: speed 44
	throttle->>row: speed 44
	fred->>throttle: speed 45
	throttle->>row: speed 45
	lntx->>row: poll
	row-->>lntx: wiFRED wants 45
	Note over lntx: compare new speed 45 with last sent speed 43 implies we send an update
	lntx->>loconet: OPC_LOCO_SPD 45
```