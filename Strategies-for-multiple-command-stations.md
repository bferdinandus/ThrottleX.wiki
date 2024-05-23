# About

This page is a collection of strategies that I heart people talk about. More ideas are welcome!

# Current strategy

Currently what we do when we have two command stations is that we have three PIs each running their own JMRI and each living in their own WiFi. The wiFRED must know by configuration which of the three WiFi to connect to. Inside that WiFi network they find only one wiThrottle server that is connected to one LocoNet. That one LocoNet is connected to one of the two command stations directly or to the LocoNetGateway that takes over the job of copying loco control to both command stations. So you choose which (or both) command stations your loco runs on by configuring the right WiFi in your wiFRED.
This is a workable solution, but it sucks a bit and abuses the LoconetGateway.

I subset of this idea is to only have a single PI and WLAN that is connected to the LoconetGateway. That way all wiFRED controlled locos use bandwidth on both command stations all the time.

# Static(?) mapping of locos to command station

For the user this is similar as what is written above, but the work flow is different. We still have to choose which command station (or both) a loco shall run on, but instead of configuring the respective WiFi network in the wiFRED the configuration could be in our software. Our software decides from the address to which command station(s) speed updates are sent. This mapping could be static in a configuration file or manipulable over a web interface of our software. This still means we are restricting many locos to a single command station and send speed updates for other locos to both command stations all the time, but we only have to set up a single WiFi network and we don't abuse LoconetGateway to do the broadcasting of speed updates to both command stations.

# wiFRED switch selects command station

The wiFRED has four slide switches that are intended to individually switch on and off the control of a subset of four locos that are configured in that wiFRED. This is intended for multi traction. 

These switches could be redefined to select to which command stations the speed updates shall be sent. This way we lose the multi traction feature. The user must be well aware of the track that is switched between command stations and needs to switch on the second command station on entering that track and switch off the first command station when clearing that track. Failing to operate the switches means uncontrollable loco on the switched track and maybe occupying too much bandwidth, if both switches are left on.

This feels like a step back from the current workflow that even works with mostly ignorant users, because the LoconetGateway does all the job, if a wired FRED(I) is plugged in. But it is a concept that works without newly designed hardware.

# Automatic detection

For wired FRED(I)s we use the LoconetGateway to detect that a FRED(I) is plugged in vicinity of the switched track between command stations. Now the LoconetGateway can start to send speed updates to both command stations. If we could detect automatically which loco address enters the switched track, we could automatically start to send speed updates to both command stations. Ideas how to recognize the loco automatically:

* One way would be to read out the address of the decoder via RailCom. Unfortunately only a subset of newer decoders support this feature. Rendering all locos with older decoders unavailable for this system.
* The loco could be equipped with an RFID tag. Good news is that we can do this ad-hoc. Bad news is we need to put the mapping from RFID to loco into a database so that the system knows which loco address is travelling there.

In both cases we can only allow a carefully selected or prepared set of locos to travel between command stations. Otherwise we might see a lot of trains uncontrollable in the switched track, because the loco owner did not care, the yard operator did not know and the train driver should not have to know that this one loco did not support RailCom or was not RF-tagged.

# Using the train number

If a train describer system (ZN800) is in use on the track between command stations, the transition of a train could be detected automatically.
But this only works if we have a data base that knows which time table train number is operated by which loco address in the current session.
This is fragile, because locos might change on short notice (loco dirty, ...), also trains that are not in the schedule might be a problem.

# User operation on changing command station

The user could help the system to know that a loco approaches the switched track between command stations. Ideas are:

* QR code on the wiFRED, reader on the entrance of the switched track, user has to hold the wiFRED in front of the reader
* RFID tag on the wiFRED, reader on the entrance of the switched track, user has to hold the wiFRED near the reader
* USB wire hanging off the module near the entrance of the switched track, user has to plug it in for a moment

That would let the system know which wiFRED controls locos that enter the switched track. We would need a time out to decide when the loco leaves the switched track to stop sending to the command station that the locos came from.