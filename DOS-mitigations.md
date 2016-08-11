The protocol provides multiple opportunities to DOS the peer, if not properly mitigated.
This page lists some of the DOS vulnerabilities we considered and that we implemented a mitigation against.

## Cryptography

* TODO: write about Padding in the first (?) packet
* TODO: write about Certificate chain compressing / caching

## Stream Handling

write about *nil* streams (closed streams)

## StreamFrame Handling

* TODO: write about overlapping stream data
* TODO: write about gapped stream data

## ACK Handling

### Optimistic ACK attack

see [here](https://www.kb.cert.org/vuls/id/102014)

up to QUIC 33: Every packet contains an Entropy Bit. Entropy Bits of all received packets are accumulated and included in an ACK frame. The server checks if the accumulated entropy matches the sent Entropy bits, and closes the connection on an entropy mismatch.

from QUIC 34: The server randomly skips packet numbers. On average, it skips one packet in (**TODO**: what's the name of the ServerParameter value) packets. If the client ACKs a packet that was skipped, the server closes the connection.

### ACKing too many packets with an ACK frame

...