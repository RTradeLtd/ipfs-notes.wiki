# Resources

* [gossipsub specs](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/README.md)

# Q: Is pubsub supposed to work without any form of service discovery.

### My original question

> is libp2p pubsub supposed to work without any form of active service discovery and peering with nodes thats are broadcasting to the same room?
> I've tried without implementing the discovery process, and it seems like some nodes may/may not receive messages. If i do service discovery and peer it works flawlessly

### Answer

When talking about floodsub, the pubsub router doesn't do any form of *active* service discovery, and instead listens to ambient connection events coming from libp2p. So unless your libp2p host is performing this service discovery, you'll find it hard to find peers on the same topic. 

When talking about gossipsub, after reading the existing gossipsub specs (in particular [this](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/README.md#topic-membership) portion of topic membership), there is also a reliant on ambient service discovery from libp2p. Therefore, it is reasonable to assume that without a form of service discovery, usage of pubsub (gossip, flood, etc..) requires some layer of service discovery.

Additional information:

> yes in pubsub a node will drop messages for topics it is not subscribed to. As for discovery in pubsub there is an ongoing PR (https://github.com/libp2p/go-libp2p-pubsub/pull/184) to try and add optional discovery functionality into pubsub (utilizing user-defined implementers of the libp2p-discovery interface). If you have thoughts, comments or suggestions please feel free to chime in.

> If you look at what currently happens in https://github.com/libp2p/go-libp2p-pubsub-router (which is used at least for IPNS over PubSub if not anything else) we use provider records for a dummy block in the DHT to do bootstrapping/service discovery for a topic. We're looking to pull that out and allow for user defined discovery. This also has the added benefit of allowing pubsub to ask the discovery service for more peers at a later time.