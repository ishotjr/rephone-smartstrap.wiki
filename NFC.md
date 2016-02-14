The [RePhone Smartstrap](https://github.com/ishotjr/rephone-smartstrap/wiki) includes the [Xadow NFC v2 module](http://www.seeedstudio.com/wiki/Xadow_NFC_v2), which is based on the [NXP PN532](http://www.nxp.com/products/identification-and-security/nfc-and-reader-ics/nfc-controller-solutions/nfc-integrated-solution:PN5321A3HN).  According to the [datasheet](http://www.seeedstudio.com/wiki/images/2/2a/PN532.pdf), the following functionality is supported:

* ISO/IEC 14443A/MIFARE Reader/Writer
* FeliCa Reader/Writer
* ISO/IEC 14443B Reader/Writer
* ISO/IEC 14443A/MIFARE Card MIFARE Classic 1K or MIFARE Classic 4K card
emulation mode
* FeliCa Card emulation
* ISO/IEC 18092, ECMA 340 Peer-to-Peer

## amiibo

One common example of NFC tags that people might have around the house are [Nintendo amiibo figures](http://www.nintendo.com/amiibo).  They appear to be compatible with the Xadow NFC v2 module, and the below table lists results of attempts to read various figures.

### @ishotjr

| amiibo | NFC tag ID |
| --- | --- |
| [Bowser](http://www.nintendo.com/amiibo/detail/bowser-amiibo-super-smash-bros-series) | `04:5f:4b:6a` |

### amiibo NFC

According to [NFC Tools for Android](https://play.google.com/store/apps/details?id=com.wakdev.wdnfc&hl=en), the amiibo NFC tag is type `ISO 14443-3A` NXP MIFARE Ultralight with `MifareUltralight`, `NfcA`, and `NdefFormatable` available.  The ID for the above Bowser is displayed as `04:5f:4b:6a:04:3f:81` by this app, i.e. with three additional hex values beyond the value displayed by the RePhone sample watchapp.