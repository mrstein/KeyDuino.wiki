## Which technologies can I use with my KeyDuino ?

There is a lot of different tags and devices that are compatible with KeyDuino.  
Since it is based on a NXP PN532, KeyDuino will be able to communicate with these typical technologies:

Tags & cards:
* ISO/IEC 14443A/MIFARE Reader/Writer
* FeliCa Reader/Writer
* ISO/IEC 14443B Reader/Writer

Card emulation:
* ISO/IEC 14443A/MIFARE Card MIFARE Classic 1K or MIFARE Classic 4K card emulation mode
* FeliCa Card emulation

Peer-to-peer:
* ISO/IEC 18092, ECMA 340

In terms of NFC, that means you can read NFC Forum Tags Type 1 (Topaz), Type 2 (Mifare Ultralight, or NTAG213 that are supplied with KeyDuino), and Type 3 (FeliCa) ; and you can also communicate with NFC Android device.  

If you are completely new to the big world of contactless technologies, you should probably be puzzled by now.  
What you need to know is that all these barbaric names above are different contactless technos which are often used in the domain. Each have their own particularities, memory structure, authentication mode ...  

If you wish to know more about one (or more) of these technologies, we invite you to search a bit on the Internet. There is a lot of informations, and even if it seems complicated in the beginning, with a little practice you'll have a better understanding of the contactless world. There are a few good books that will definitely be true assets to you if you really want to dive into contactless technologies.  

## Current pratical possibilities

The above point enlists all the technologies you would theoretically be able to use with your KeyDuino in the wonderful contactless world.  

That being said, it will not be so easy. It never is!  

### Mifare Classic tags

Mifare Classic (like Mifare 1K) are one of the classical tags you will find in RFID world. To ease the learning with this technology, we developped a small class named "MifareClassicKeyDuino" which is a simpler version of the KeyDuino class. It allows fast hands-on approach and learning.

### ISO/IEC 14443-B tags

The library that we supply to use for KeyDuino is based on diverse developments, starting with Adafruit PN532 lib. At the moment, nobody developed a support for ISO/IEC 14443-B tags, like Calypso technology (mostly used in Europe for public transport cards).  

We finally developed an implementation for this. It is currently a "test" version, but it works. Hence you can communicate with type B cards. To try it, we provide you the "apdu_exchange" example, which can work with type A cards too, if you set the right parameters.  

Please give us feedback if you try this, it would be really helpful for us to improve your experience.  

### Tags ... tags everywhere

As you may have understood by now, there is a lot of different tags and devices in contactless and NFC worlds.  
Thus, we cannot try them all. We worked a lot with Mifare Classic and Mifare Ultralight technologies. That at least, works.  

Other technologies, like FeliCa, Topaz, etc., are not as widespread as the two mentioned above in France, but may be in your country (e.g.: FeliCa is a Sony technology, so it's very often used in Japan). We cannot, for the moment, tell you how to use them with your KeyDuino ; but we would really like to be able to.  

Once again, if you have feedback about these technologies, we would be really glad to hear from you, and share it with the whole community.  

### NFC Android devices

Guess what ? Same thing goes for Android smartphones!

There are a lot of different smartphones, each of them using different contactless chipset. That means that they don't support the same technologies. For example, the old version of Samsung Nexus 7 tablet was great in terms of NFC compatibility. Their newer version however, doesn't support Mifare Classic technology. This is because they changed the NFC chipset in the tablet.  

So you might experience problems when trying peer to peer communication with KeyDuino. It is possible that it won't work with your smartphone. We are really really sorry for that, and trying to see what we can do ; but for the moment, their is nothing we know of to solve that.