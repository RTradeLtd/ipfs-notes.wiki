# Resources

* [gossipsub specs](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/README.md)

# Is Libp2p pubsub supposed to work without any form of service discovery.

## My original question

> is libp2p pubsub supposed to work without any form of active service discovery and peering with nodes thats are broadcasting to the same room?
> I've tried without implementing the discovery process, and it seems like some nodes may/may not receive messages. If i do service discovery and peer it works flawlessly

## Answer

When talking about floodsub, the pubsub router doesn't do any form of *active* service discovery, and instead listens to ambient connection events coming from libp2p. So unless your libp2p host is performing this service discovery, you'll find it hard to find peers on the same topic. 

When talking about gossipsub, after reading the existing gossipsub specs (in particular [this](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub/README.md#topic-membership) portion of topic membership), there is also a reliant on ambient service discovery from libp2p. Therefore, it is reasonable to assume that without a form of service discovery, usage of pubsub (gossip, flood, etc..) requires some layer of service discovery.