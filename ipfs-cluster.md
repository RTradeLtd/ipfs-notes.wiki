> After initializing a `crdt.Consensus` component from `ipfs-cluster/consensus/crdt`, and calling `Ready` why would the connection hang?

* The `SetClient` function on the returned `Consensus` component needs to be called

> what protocol id would i want to use when constructing the rpc client? unless im missing something, it should be fine if the protocol id is anything that is shared by all peers in the cluster?


* correct, if you want to communicate with existing cluster peers you will need to use the same one

> When Is the `SetClient` function called

* Within `NewCluster` when the components/connectors are being used

