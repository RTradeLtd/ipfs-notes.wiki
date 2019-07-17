> Status Of `github.com/ipfs/go-merkledag` and what to do about using it

* Largely using old concepts and techniques.
* If legacy data is not a concern suggested course of action is to move over to `github.com/ipld/go-ipld-prime`.
* `protobuf`encoding is not yet in `go-ipld-prime`, if needed should be done in an different repository (as of july 14th 2019)
* `go-ipld-prime` is largely centered around cbor, and json