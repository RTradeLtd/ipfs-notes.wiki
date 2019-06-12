# Q: What is the significance of the name for the namespace datastore wrapper in `ipfs/go-ipfs-provider/queue/queue.go`

My original question:

> does the name specified here https://github.com/ipfs/go-ipfs-provider/blob/56b8ab494229765bd974e4cbd2572cc6ef009735/queue/queue.go#L39 have any significance

Answer:

> does the name specified here https://github.com/ipfs/go-ipfs-provider/blob/56b8ab494229765bd974e4cbd2572cc6ef009735/queue/queue.go#L39 have any significance

The idea is that you can have different queues for different purposes, one for ipfs one for ipns, or even one for the provider and reprovider. Because the queue stores its data in a datastore, wrapping all keys by a name allow for simultaneous access to the underlying datastore by different queues, without needing to worry about naming collisions 