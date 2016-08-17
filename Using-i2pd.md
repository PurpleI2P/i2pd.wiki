i2pd can be used for:

* anonymous websites
* anonymous instant messaging
* anonymous file sharing

and many more.

## Browsing and hosting websites

## Using and hosting chat servers

### IRC server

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

### IRC client

To connect to IRC server at *walker.i2p*, use similar tunnel config:

    [IRC2]
    type=client
    address=127.0.0.1
    port=6669
    destination=walker.i2p
    #keys = walker-keys.dat

Then connect to irc://127.0.0.1:6669 with your IRC client.

## File sharing

You can share and download torrents with [Transmission-I2P](https://github.com/l-n-s/transmission-i2p)

Visit [postman tracker](http://tracker2.postman.i2p)