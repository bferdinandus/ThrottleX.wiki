# pages:

For the web-server we want to have an overview page and some detail pages / table-views 

below some ideas on what pages /views can contain


##  overview page
- own addresses (wifi, ethernet)
- per LocoNet connection:
  * LbServer address/port
  * LbServer version information
  * Command station type
  * ln message counts
  * connection state
- wifred / locos in table (connected / disconnected)
- wifred message/update count
- cpu load / mem usages / temperature /
- web server utilization?

## wifred list view page
- name
- uid or mac address
- loco(s)
- time since last message
- total messages?

## wifred detail page?
- name
- uid
- ip address
- mac address
- battery life?
- message count
- message healt?
- locos

## loco detail page
- wifred name / id
- loco address
- speed 
- dir
- F0 - F28
- last updated

## locotable
- address
- speed setting 14 28 128
- speed
- dir 
- f0-f28
- which loconet connections (and slot ids)
- which wiFRED

## slot table (per LocoNet)
- all information of the command station slot
- maybe also slots that are not controlled by us but by other LocoNet devices, which is observable by us