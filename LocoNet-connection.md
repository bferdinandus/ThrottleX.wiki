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
