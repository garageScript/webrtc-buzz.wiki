# Setting up a turn server:
**Sources**:
* [stack overflow source](https://stackoverflow.com/questions/25546098/installing-a-turn-server-on-ubuntu-for-webrtc) - a little outdated.
* [webrtc-experiment source](https://www.webrtc-experiment.com/docs/TURN-server-installation-guide.html#coturn) - also a little outdated.

**Instructions**:
* Installing: `sudo apt-get install --assume-yes coturn`
* `3478` is the default port for TURN server.
* Config file: `sudo vim /etc/turnuserdb.conf`
* Starting turn server: `sudo turnserver --user c0d3_student:c0d3s_really_hard`

Next step: [`systemctl start turnserver`](https://webrtc.songz.dev/test) 