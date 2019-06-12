# Q: Can go-libp2p-http take advantage of service discovery

## My original question

> question, can https://github.com/libp2p/go-libp2p-http take advantage of service discovery within libp2p to facilitate things like having an API be accessible for go-libp2p-http thus achieving a sort of "load balancing/high availability" setup for HTTP API's with libp2p?

## Answer

This response is copy+pasted from matrix

> It will take advantage of dht routing if using a "routed host" on the client to find where the server host lives, but not load-balancing (you can build load-balancing on top if you have multiple server-hosts by creating a wrapping Roundtripper)