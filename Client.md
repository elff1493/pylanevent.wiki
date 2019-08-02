# client

## Client(args)
create the object, the arguments are [Structure](Structure) objects defining the protocols 

## Client.start()
attempt to connect to a sever, returns `True` if connection was successful
  
## Client.stop()
disconnect from the current sever 

## Client.send(type, **krags)
send data to the server, where 'type' is a [Structure](Structure) defining the protocol and 'krags' is the data to be sent.

e.g. send(move, x=10, y=10)

## Client.events()
a generator that returns the received data as a [Event](Event)

## Client.add_event(event)
artificially adds an [Event](Event) to the clients current event queue, where event is an [Event](Event)




