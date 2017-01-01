# Server Configs

There needs to be a method to store the server configs between two request (or rather two separate connections). I think we could implement a `ServerConfigJar`, analogous to the `CookieJar` used in the `net/http` packet.

Maybe we could even reuse this for the server in order to store a `ServerConfig` that would survive a reboot of the server. 

# Replay-safe requests