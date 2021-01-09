Sometimes decisions cannot be made early on, but their questions should not be lost. At this page we collect these open questions that arise at any point of design, programming and production.
Answered questions should be deleted with a note stating, where the answer is found and finally used. 
This page lists open questions and possibly discussions or aspects that have come up so far.

Here are the questions:

* Which ESP32 package should be used?
* Do we need external antenna connection?
    * _highno:_ I would rather not take these but deliver an all integrated card. The card may be to fragile for external antenna connectors.
* Do we integrate an SD card slot as a space to backup/buffer/cache stuff?
* How much RAM would we need, especially if functions like adaptive webproxy need to cache certain elements?
    * _highno:_ I would go for 8 MB or 16 MB PSRAM - I believe there are WROOM32 editions of that size available
* Will X16 architecture allow us to throw interrupts? Polling would be possible but "expansive"...
* When and where do we get the specs for expansion cards regarding: dimensions, electrical connectors, safe zones, minimum phyical interface, backface design?
* Do we get a reset signal on system reset?
* ...