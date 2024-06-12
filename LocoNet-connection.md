# About

For each command station that our software shall talk to, we establish a [LoconetOverTcp](https://loconetovertcp.sourceforge.net/Protocol/LoconetOverTcp.html) connection.
In the easiest case this is just one connection to the [LbServer](https://loconetovertcp.sourceforge.net/Server/index.html#lbserver) running on the same RasPi that our software runs.

# Receive thread

We implement one thread for one connection that connects to the server and receives as well as processes all received data. This thread implements retries to connect.

```mermaid
flowchart LR
    [*]-->Connect
    Connect(Establish TCP connection to server)-- Success -->Identify(Find out command station type)
    Connect-- Failure -->Connect
    Identify-->Loco(Request slots for new switched on locos)
    subgraph Operation
    Loco-->Speed(Propagate new speed and direction from wiFRED to command station)
    Speed-->Loco
    end
    Speed-- Error -->Connect
    Loco-- Error -->Connect
    Identify-- Error -->Connect
```