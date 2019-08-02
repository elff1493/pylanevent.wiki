# client

## Client(args)
create the object, the arguments are [Structure](Structure) objects defining the protocols 

## Client.start()
attempt to connect to a sever, returns `true` if connection was successful
  
## Client.stop()
disconnect from the current sever 

## Client.send(type, **krags)
send data to the server, where type is a [Structure](Structure) defining the protocol and krags is the data.
eg send(move, x=10, y=10)

