Sometimes decisions cannot be made early on, but their questions should not be lost. At this page we collect these open questions that arise at any point of design, programming and production.
Answered questions should be deleted with a note stating, where the answer is found and finally used. 
This page lists open questions and possibly discussions or aspects that have come up so far.

Here are the questions:

* Which ESP32 package should be used?
* Do we need external antenna connection?
    * _highno:_ I would rather not take these but deliver an all integrated card. The card may be to fragile for external antenna connectors.
    * _JummyDansbo:_ I would definitely prefer the option for an external antenna if it does not drive up cost too much.
* Do we integrate an SD card slot as a space to backup/buffer/cache stuff?
    * If so, then only via an internal slot, so no confusion arises with the X16 native card slot.
    * We will not integrate it without given use cases. Collected here:
        * ...
* How much RAM would we need, especially if functions like adaptive webproxy need to cache certain elements?
    * _highno:_ I would go for 8 MB or 16 MB PSRAM - I believe there are WROOM32 editions of that size available
* Will X16 architecture allow us to throw interrupts? Polling would be possible but "expansive"...
    * _highno:_ Regarding [this post](https://www.commanderx16.com/forum/index.php?/topic/862-hardware-expansion-and-driver-handling/) there is a shared IRQ line. Handling of IRQs in kernal is unclear yet.
* When and where do we get the specs for expansion cards regarding: dimensions, electrical connectors, safe zones, minimum phyical interface, backface design?
* Do we get a reset signal on system reset?
* Should we go with an ESP32 dev board (easy to program outside?) in a socket? 
    * If not, should we socket the ESP itself? 
    * Are there sockets for that?
    * If we go for our own board, should there be a jumper to connect an FTDI adapter for debugging and external firmware flashing? This gives a nice hardware debug interface for the ESP anyway...
* ...