i2pd can be used for:

* [anonymous websites](#browsing-and-hosting-websites)
* [anonymous chats](#using-and-hosting-chat-servers)
* [anonymous file sharing](#file-sharing)

and many more.

## Browsing and hosting websites

## Using and hosting chat servers

### Running anonymous IRC server

This is just a server tunnel for IRC, if your IRC server doesn't support WebIRC. Put it in ~/.i2pd/tunnels.conf

    [walker]
    type = irc
    host = 127.0.0.1     <--- IRC server address
    port = 5555          <--- IRC server port
    keys = walker-key.dat

But if your IRC server supports WebIRC, for example, UnreadIRCd, put this into UnrealIRCd config:

    webirc {
        mask 127.0.0.1;
        password <your_password>; // no <> brackets around password!
    };

And this in ~/.i2pd/tunnels.conf

    [walker]
    type = irc
    host = 127.0.0.1
    port = 5555          <--- UnrealIRCd listen port
    keys = walker-key.dat
    webircpassword = your_password     <---- your WebIRC password

### Connect to anonymous IRC chat

To connect to IRC server at *walker.i2p*, use similar tunnel config:

    [IRC2]
    type=client
    address=127.0.0.1
    port=6669
    destination=walker.i2p
    #keys = walker-keys.dat

Then connect to irc://127.0.0.1:6669 with your IRC client.

## File sharing

You can share and download torrents with [Transmission-I2P](https://github.com/l-n-s/transmission-i2p).

Alternative torrent-clients are [Robert](http://en.wikipedia.org/wiki/Robert_%28P2P_Software%29) and [Vuze](https://en.wikipedia.org/wiki/Vuze).

Robert uses BOB protocol, i2pd must be run with parameter --bob.enabled=true.

Vuze uses I2CP protocol, i2pd must be run with parameter --i2cp.enabled=true.

Also, visit [postman tracker](http://tracker2.postman.i2p).