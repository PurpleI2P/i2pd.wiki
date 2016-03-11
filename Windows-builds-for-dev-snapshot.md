Temporary windows builds for the *openssl* HEAD can be found about an
hour after commit at https://ci.appveyor.com/project/PurpleI2P/i2pd
. Pick a config and drill down, then click on *ARTIFACTS* for
available downloads. If the latest build is broken, find the "green"
one in *HISTORY*.

Available configurations may vary from time to time, but you'll likely
want one that says *static* as it doesn't have external dependencies
(aside form miniupnpc.dll).

Note that UPnP support is currently broken on 64 bit MSVC builds.
