The SX1276 uses [IQ modulation or Quadrature modulation](https://en.wikipedia.org/wiki/Quadrature_modulation).
The RegInvertIQ (0x33) bit 6 can swap I and Q for demodulation i.e. receive.

| RegInvertIQ (0x33) bit 6 | Description                               |
| ------------------------ | ----------------------------------------- |
| 0                        | Normal mode. (Only for RX)<br/> Used for Node to Node communication.           |
| 1                        | I and Q signals are inverted. (Only for RX)<br/> Used for Node to Gateway communication. Used in LoRaWAN<br/>  |

## LoRaWAN Node to Gateway communication.

* Set `RegInvertIQ (0x33) bit 6 = 1`
* Set `RegSyncWord = 0x34`