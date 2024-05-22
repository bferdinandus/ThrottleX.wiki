# General

**Hardware**: Yea, I think RasPi 4 should be our reference. I don't see a reason why this won't work an a RasPi 2, though. If 1MB RAM is enough, that's a plus but not a hard requirement.

**Interface**: Well, this kind of application was the trigger to develop PiLocoBuffer. I would very much prefer to use LoconetOverTcp as an abstraction between our software and the interface. LbServer as LoconetOverTcp server already is there and runs well Pi, also it enables to connect a LocoNet monitor as second client to LbServer for debugging.

**Command-Station**: I don't currently see a need to support anything that is not connected via LocoNet. But everything that is common inside FREMO should work (MiniBox, Digitrax, Uhlenbrock, ...). I don't think we need more than the 120 locomotive slots that the openly documented LocoNet supports. So, we may ignore the vendor specific extensions. Higher functions might be a very special topic, though.

**wiFRED**: That should be our primary focus. But anything that talks the same protocol (wiThrottle protocol) should work.

**Configuration**: Host/port of LocoNet clients and port of wiThrottle server, maybe loco-to-command-station mapping. I think we don't need any persisted state. Only if we let the user change the above mapping we might want to persist that. Otherwise a restart should give a clean state. LbServer is started automatically by systemd. I expect doing similar with our software.


# Building blocks of the software

1) wiThrottle server - this is where we talk to the wiFREDs. One instance.

2) LocoNet connections - we need at minimum one instance. For multiple command stations we might want more instances. This is the tricky and not yet thought through part. The number of instances is configuration and does not change at runtime. At a certain point we might want to decide if we have a hard upper limit like "4" to make our lives easier in the implementation, see below.

3) Loco table - one loco means one address with associated speed that is controlled by exactly one wiThrottle connection and can send updates to a set of command stations.

4) Embedded WebServer - mostly read only for observability. Use cases:

   * Life check and performance monitoring. Something goes wrong and we want to know the opinion of our software if it knows of a problem like broken connections or high load on CPU or wiThrottle server or LocoNets

   * Debugging of our software.

   * Confidence - just to have the good feeling that we know what is going on. JMRI does stuff that I don't understand. That feels like "not under control"


```mermaid
graph TD;
    fred{wiFRED} <-. wiThrottle .-> server[wiThrottle<br>server]
    subgraph Software
        server --> table[loco table]
        table <-- LbServer --> ln1[LN connection 1]
        table <-- LbServer --> ln2[LN connection 2]
        server --> web[embedded<br>web server]
        table --> web
        ln1 --> web
        ln2 --> web
    end
    web -. http .-> handy(mobile phone)
    web -. http .-> laptop(Laptop)
    ln1 <-- LocoNet --> dcc1(command station 1)
    ln2 <-- LocoNet --> dcc2(command station 2)
```


# Details about building blocks:

## wiThrottle server

wiThrottle is a protocol defined on the [JMRI protocol](https://www.jmri.org/help/en/package/jmri/jmrit/withrottle/Protocol.shtml) - 
I think it was invented in the JMRI context. Need to support Bonjour so that the wiFRED can find the single server per network automagically.

I am 99% sure that we will only ever want one instance per software. Currently what we do when we have two command stations is that we have three PIs each running their own JMRI and each living in their on WiFi. The wiFRED must know by configuration which of the three WiFi to connect to. Inside that WiFi network they find only one wiThrottle server that is connected to one LocoNet. That one LocoNet is connected to one of the two command stations directly or to the LocoNetGateway that takes over the job of copying loco control to both command stations. So you choose which (or both) command stations your loco runs on by configuring the right WiFi in your wiFRED.
This is a workable solution, but it sucks a bit and abuses the LoconetGateway.

For the far future: having our own software here enables us to consider an additional but different protocol talking to wiFREDs. I am not 100% sure that a TCP based protocol is really the best solution here. But wiThrottle protocol is well established in FREMO, so let's certainly start with this.

Connection retries are done by wiFRED or user operating the wiFRED.

## LocoNet connection

LoconetOverTcp is a text based protocol over TCP that we use to connect from our software either to LbServer running on localhost or in a multi command station setup to a remote PI. I (SBor) am co-inventor of this protocol and LbServer so this might be the part that I should put my fingers on.

We might want to make sure that two LocoNet connections are not strongly coupled. For example one LocoNet might be congested, that should not slow down updates to the other LocoNet. That's why I consider to implement one thread per LocoNet connection that iterates over the locos and polls changes and implement resends to prevent purging.
Polling might sound inefficient and it certainly is in a mostly idle system. But when LocoNet gets congested or we get bursts of updates from a wiThrottle we have to reduce the the volume of updates to avoid lag:

- make sure every loco gets its fair amount of bandwidth no matter how aggressive the wiThrottle client sends updates
- skip older information if we have newer information.

Implementation idea: wiThrottle server sets requested speed in loco table and sets a dirty-flag. LocoNet thread polls all locos, and when it sees a dirty flag it sents the currently requested value and resets the flag. Here we need a flag per Loconet connection.
This needs auto-reconnect and maybe automagical detection of command station type in order to chose a compatible way to transfer higher functions.

## Loco table

A wiThrottle connection can own zero or more locos as requested from the device at runtime; wiFRED supports up to four, I recently played americaN where all wiFREDs had two locos under control (nice for shunting)

If we have multiple LocoNet connections now it get's messy; we need basic support to run any one address on any sub set of LocoNet Connections. The strategy to decide the sub set is the undecided part here. Might be configured per loco or decided ad hoc by web operator or done automatically when transiting between command stations. If we can run on one connection for a starter, we have the mode of operation that we currently have with JMRI.

In the loco table happens concurrent access from several threads:
- wiThrottle connections adds/removes entries
- wiThrottle connection sets updates (speed, dir, functions)
- On adding an address to this table, each LocoNet connection initializes the current information with the last known state from the respective command stations. Potential soft conflict: multiple command stations might legaly(!) not fully agree how fast a loco goes, but the throttle should override this, anyway. Tricky. LocoNet connection thread polls for updates from throttle.
- Here is where we have to know which loco sends update to what set of command stations. In the simplest case this is driven by a configured mapping.
An entry in the loco table has a life cycle that needs to be defined more in depth, visible as a state info over web.

## Embedded Webserver

Primary target device: mobile phone of the DCC coordinator that want's to check out stuff: "hey, my wiFRED does not work" - "wait, let me have a look". But should also enable a bigger screen of the Laptop that we get out of the bag when we see stuff is stinking.
I envisage one page per major component maybe. Displayed information shall be:

- Configuration (like how many connections, host/port, ...)
- Basic health (CPU load, maybe temperature)
- Current connection state (connected to LbServer, did we figure out what command station we have there? Packet counters) including live updates
- Content of the tables including live updates

I am writing "live updates". But we have a tiny little PI and the primary mission is stable loco operation, so we have to make sure that this does not consume too much CPU. Might even restrict that updating to a single thread. If a crowd of of ten interested members get out their phone at the same time, because we showed off too much, we want the web to get slow, not the loco update.
I really really have no background in web technology, so read as wild idea: I kind of like the concept of Server-Sent-Events to implement the transfer of initial content and updates. 