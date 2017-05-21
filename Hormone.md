The core engine of the Hormones plugin, of course, is the "Hormone". A hormone carries messages to different servers.

A hormone is released from the server using the `Hormone::release()` method (through the [[Vein]] internally), and is handled in servers receiving the hormone (through the [[Artery]]) under the `Hormone::respond()` method.

When a hormone is created (not when it is downloaded), a $receptors argument could be passed to the constructor. It is a bitmask of 8 bytes (64 bits), representing the [[organs|Organ]] that will receive the hormone. By default, all bytes will be set. The static method `HormonesPlugin::setNthBit($n)` can be used to return a byte array with only the `$n`<sup>th</sup> bit set, and you can merge them with the `|` bitwise-OR operator. Only servers whose organ ID is set in the bitmask will receive the hormone through the [[Artery]].

A hormone may have a lifetime. If it has no lifetime (lifetime = 0), it might be removed by the [[kidney|Kidney]] quickly. If it has a lifetime, it will remain in the database's `hormones_blood` table until the expiry time elapsed. The `Hormone::respond()` method will be called on unexpired hormones every time Hormones is enabled.

TODO: hormone type

TODO: custom hormones through `UnknownHormoneEvent`

TODO: arguments of respond()