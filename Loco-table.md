# About

A wiThrottle connection can own zero or more locos as requested from the device at runtime; wiFRED supports up to four, I recently played americaN where all wiFREDs had two locos under control (nice for shunting)

If we have multiple LocoNet connections now it get's messy; we need basic support to run any one address on any sub set of LocoNet Connections. The strategy to decide the sub set is the undecided part here. Might be configured per loco or decided ad hoc by web operator or done automatically when transiting between command stations. If we can run on one connection for a starter, we have the mode of operation that we currently have with JMRI.

In the loco table happens concurrent access from several threads:
- wiThrottle connections adds/removes entries
- wiThrottle connection sets updates (speed, dir, functions)
- On adding an address to this table, each LocoNet connection initializes the current information with the last known state from the respective command stations. Potential soft conflict: multiple command stations might legaly(!) not fully agree how fast a loco goes, but the throttle should override this, anyway. Tricky. LocoNet connection thread polls for updates from throttle.
- Here is where we have to know which loco sends update to what set of command stations. In the simplest case this is driven by a configured mapping.
An entry in the loco table has a life cycle that needs to be defined more in depth, visible as a state info over web.
