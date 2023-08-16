# LFM Design Design Goals

* Use Public keys to identify users.  Your public key is your address.
* No "central server" or other required access point, All communication is peer-to-peer
* Initial design to be IP based network.
* Devices may be dynamic-IP or static-IP
* Initial application encrypted mail between 2 parties.
* Second application encrypted mail by topic between several parties, ala the old FidoNet "echo" protocols.
* System should allow for private store and forward where an static IP collects the mail for the user and forwards it when the user connects.  This will facilitate mobile devices.
* System should allow for private proxy where a static IP forwards all interactions in real-time to the actual endpoint.  This will facilitate mobile devices.

# Identified Major Components

## Connection / Addressing

### Initial thoughts.

When a device is fired up and after the user is authenticated, it scans the users (public keys) it knows of and looks at the communication history.  Specifically we find the last date of contact and the address that was used for communication.  If the date is not too old (user defined) then contact is attempted with the IP address.  The communication will ask something like "are you (public key), if so encrypt this nonce".  If the other system is the public key then it will encrypt the nonce with the private key and  reply with "yes <encrypted nonce>". 
If it is not it can respond "no" or just let the connection timeout.  The application will then verify that the public key decrypts the encrypted nonce as the original nonce.  If so authentication of the connection is established and a nonce key negotiation can begin where in the two devices agree on a key and use it for the communication.

For all public keys that the user wants to send email to but for which the IP address has not been discovered, the system can ask each connection "have you seen <public key> since <date>" if the remote system has a newer connection is responds with "<public key> seen on <ip address> at <date>", other wise it response with "no" or lets the request timeout.  If a new IP address and date for a public key is defined the system will update the local address and time for the key and then attempt connection authentication again.

I think we can view the network as a series of overlapping maps in multiple dimensions.  If we look at how people interact there is a number (Dunbar's number) that identifies that you have 150 meaningful contacts, and 500 acquaintances.  So what we do is assume each person (key) in the system is connected to 500 other people.  We know  from personal experience that those 500 people will form clusters, so you and I share a cluster of people we know.  So if I ask you, have you seen Joan since yesterday, you might have had contact with her and know where she can be reached.  Furthermore there are people that you know that I don't know that also know Joan.  If you lose contact with Joan you will ask them for an updated address.  Eventually, I will ask you and you will have an updated address.

**Alternatives for authentication**: Guy Fawkes protocol could be used to re-establish a connection.

## Shared topic mail

For shared topic mail messages are sent to any person that the systems knows know that is interested in the topic. For example you and I create a topic called "Bloom filter techniques" and then invite people we know who may be interested.  I can think of several people you probably don't know (yet) that would be interested and you also know some candidates that I don't know. 

Each user holds a partial map of the people they know that are interested.  When I write a message (change my copy of the map) that change needs to be propagated to the people I know that are also interested in the map (topic).  They in tern will update others in their maps.  Eventually the entire map is updated.

There are some issues to resolve around determining which messages to continue to forward and which are too old/we have seen (and thus already forwarded) or perhaps in the handshake there can be an exchange of "only send me things not in this list/Bloom filter", any thing that is in the Bloom filter list would then be added with a "do you want any of these too" message that send the message header/digest so the receiving system can request the ones it does not have but that were false positives from the Bloom filter.

Display of the topic messages should be sorted by Seen/not seen, time written, time received, etc. to make it easy to find the messages you want to read.
