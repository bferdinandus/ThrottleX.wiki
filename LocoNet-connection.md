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
    Identify-->Loco(Request slots for new switched on locos)
    subgraph Operation
    Loco-->Speed(Propagate new speed and direction 
    from wiFRED to command station)
    Speed-->Repeat(After some time repeat the last 
        speed to prevent purging)
    Repeat-->Loco
    end
    Operation-- Error -->Wait
    Identify-- Error -->Wait
```