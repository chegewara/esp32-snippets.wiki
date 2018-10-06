From bluetooth core specification we can learn:
> Generic Attribute Profile (GATT) is built on top of the Attribute Protocol (ATT)
and establishes common operations and a framework for the data transported
and stored by the Attribute Protocol. GATT defines two roles: Server and
Client. The GATT roles are not necessarily tied to specific GAP roles and but
may be specified by higher layer profiles. GATT and ATT are not transport
specific and can be used in both BR/EDR and LE. However, GATT and ATT
are mandatory to implement in LE since it is used for discovering services.

What this means to us. This mean that we should be able to build server or client device on top of central or peripheral GATT role (we remember that broadcaster and observer only implement GAP layer). So we can have:
* central with server - rare usage case - will scan for peripherals and after connecting will allow discovering services with characteristics and descriptors, [simple example](https://gist.github.com/chegewara/8a00fe78930e716267f43a1a48dfc013)
* central with client - more often usage case - will scan for peripherals and after connecting will discover services and characteristics, can also subscribe to notifications/indications and/or read/write attributes value, [simple example](https://github.com/nkolban/esp32-snippets/blob/master/cpp_utils/tests/BLETests/Arduino/BLE_client/BLE_client.ino)
* peripheral with server - more often usage case - will start advertising and after connecting will allow discovering services with characteristics and descriptors, [simple example](https://github.com/nkolban/esp32-snippets/blob/master/cpp_utils/tests/BLETests/Arduino/BLE_server/BLE_server.ino)
* peripheral with client - rare usage case - will start advertising and after connecting will discover services and characteristics, can also subscribe to notifications/indications and/or read/write attributes value