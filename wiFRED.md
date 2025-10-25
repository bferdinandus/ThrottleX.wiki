wiFRED is the main expected client. So I am writing down some stuff that I learnt when examining the source code, both improving compatibility with ThrottleX as well as using it as a basis for [wiBauchladen](https://gitlab.com/fsmd/electronics/wibauchladen).

### State Maschine

There is a main state maschine that covers wifi and server connection, shutdown and boot up options.
The UML diagram can be seen on the [wiFRED WIKE](https://github.com/bferdinandus/ThrottleX/wiki/wiFRED)