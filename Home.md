# Setting up a turn server:
[source](https://stackoverflow.com/questions/25546098/installing-a-turn-server-on-ubuntu-for-webrtc)

`3478` is the default port for TURN server.

```
sudo apt-get install --assume-yes coturn
sudo turnserver \
    -n \
    -o \
    --verbose \
    --lt-cred-mech \
    --user c0d3_student:c0d3s_really_hard \
    --realm "c0d3Realm" \
    --no-dtls \
    --no-tls \
    --listening-port 3478
```