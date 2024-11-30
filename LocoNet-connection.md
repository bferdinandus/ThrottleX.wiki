# About

For each command station that our software shall talk to, we establish a [LoconetOverTcp](https://loconetovertcp.sourceforge.net/Protocol/LoconetOverTcp.html) connection.
In the easiest case this is just one connection to the [LbServer](https://loconetovertcp.sourceforge.net/Server/index.html#lbserver) running on the same RasPi that our software runs.

# Receive thread

We implement one thread for one connection that connects to the server and receives as well as processes all received data. This thread implements retries to connect.

```mermaid
flowchart TD
    Start>Start]-->Connect
    Connect(Establish TCP connection to server)-- Success -->Identify(Find out command station type)
    Connect-- Failure -->Wait
    Wait-- retry after 1s -->Connect
    Identify-->Operation(Normal operation - receive 
        data from the command station)
    Operation-- Error -->Wait
    Identify-- Error -->Wait
```

# Send thread

During normal operation a second thread works. It iterates over the [loco table](Loco-table) to find out what to do.
* When it finds a table row in state `Requesting` or one for which there is no slot data yet loaded from the command station, the slot is now queried from the command station. If the slot is not IN_USE, it is occupied; if it is IN_USE it is checked that it was occupied by us.
* When it finds a table row not in `Operation` that we think we have an occupied slot, we stop the loco and release the slot
* If there is new data (speed, direction, functions) from the wiFRED, we propagate this info to the command station
* If nothing else has to be done, we repeat the last speed if the last update was some time ago in order to prevent that the loco is purged from refresh by the command station

```mermaid
flowchart TD
    Start>Start]-->Inactive
    Inactive-->Operation
    subgraph Operation
    Loco(Request slots for
        new switched on locos)-->Off(Stop and release locos 
        that are switched off)
    Off-->Speed(Propagate new speed and direction 
        from wiFRED to command station)
    Speed-->Repeat(After some time repeat the last 
        speed to prevent purging)
    Repeat-->Loco
    end
    Operation-- Error -->Inactive
```

## Slot state machine

The send thread maintains a state machine for each slot on its loconet. This memorizes our attempts to occupy a slot in order to control it from a wiThrottle client.


```mermaid
stateDiagram-v2
    [*] --> Inactive
    state Requesting <<choice>>
    Inactive --> Requesting: loco is enabled (+)
    Requesting --> Active: got slot data IN_USE
    Requesting --> Occupied: loco in use
    Requesting --> Failed: timeout or bad reply
    Active --> Inactive: wiFRED switched off (-)
    Failed --> Inactive: wiFRED switched off (-)
    Occupied --> Inactive: wiFRED switched off (-)
    note left of Active: now processing speed updates
```



## Send thread requesting a slot

When the loco table wants to control a loco but our slot state machine is in `Inactive`, we need to do the following. 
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

    id1-- not my ID ---->occupied
    occupied@{ shape: dbl-circ, label: "Occupied" }
```
