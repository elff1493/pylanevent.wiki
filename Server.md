# Server

inheres from cliant

## Server(args)
create the server object where args are [Structure](Structure) objects defining the servers protocols

## Server.start()
creates the server and hosts it, [Client](Client) objects will now be able to connect 
  
## Server.stop()
closes the sever and kicks all current connected [Client](Client)s 

## Server.send(type, **krags)
send data to the all connected [Client](Client)s , where 'type' is a [Structure](Structure) defining the protocol and 'krags' is the data to be sent.

## Server.send_to(type, to, **krags)
send data only to 'to', where 'type' is a [Structure](Structure) defining the protocol, 'krags' is the data to be sent and to is a conn object that is attached to a client 

e.g. send(move, player1, x=10, y=10)

## Server.events()
a generator that returns the received data as a [Event](Event)

## Server.add_event(event)
artificially adds an [Event](Event) to the Servers current event queue, where event is an [Event](Event)

