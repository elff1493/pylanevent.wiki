# Structure

## Structure(name, kargs)
creates a protocol for a cliant or server, where name is a uniue  name for the protocol (eg, "move") and 'kargs' is the types and names of the types defining the protical

e.g. move = Structure("move", x=int, y=int)
keep a reference to this as its needed to send data