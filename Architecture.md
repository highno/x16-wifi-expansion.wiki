This page discusses ideas about the overall architecture of the card and its interface.

Data channeling:
The original firmware, in which the ESP acts as an AT-based modem does only use one communications channel (RX/TX). All connections are multiplexed into that one physical connection. Basically we have the same setup in the X16, but the X16 driver will do the demultiplexing. From a users point of view, there should be no knowledge needed about the implementation of that physical interface.
We do have 32 I/O bytes, so it is possible to expose more than one physical communication channel. This way it is possible to separate data from control information.

The original ESP communication design lacks priorities for communication channels. First come, first serve is the base mode of operation. If any communication channel is also seperately addressed and especially selected for incoming data transfer, priorisation is automatically made by the client software on the X16. Therefore an interface with communication channels, seperated into data and control channels should be implemented. The X16 should signal, which channel it likes to read data from. The ESP should always signal, which channel is being served via I/O at this moment.

Either Interrupts or polling would need a method to check, which channel actually has data to be read by the X16. If there are conflicts because two channels have data, a priority decides which channel is advertised to have new data. Obviously this relates to a scheduler function for pseudo-parallel tasks. Taking always the first in line will possibly break the others if to much data is incoming on that channel. We need a mechanism to achive priorized handling of certain channels without losing low prio channels, hence a channel scheduler is needed.

We could use a simple scheduler, that simply uses the channel number as the priority. Implementation is easy but prone to that "greedy channel" dilemma. Also, since channel numbers are being created by the ESP, the user has no way of selecting the desired priority by himself - other than creating the highest prio channel first.

Giving the user a possibility to set (and modify) a channels priority is essential. But this still would not solve the problem of "greedy channels". 

Having priority classes could allow a dynamic scheduling according to the user's needs, but still we would need a way to properly give each channel of the same priority class a chance of data transfers. 

This could be realized by a ring buffer containing n elements, n being the number of channels in this class. Whenever a channel gets the right to transfer, the channel number is put on top of the buffer. If there is data for more than one channel in this priority class, we create an array of all pending channels. While this array has more than one element, we look at the ring buffer going backwards. We remove the channel that we find in the ring buffer from our array (if still in there). We stop eiter if there is only one channel in the array left and select that channel, or we went the ring buffer all the way to the start (which happens if the same channel is in the ring buffer multiple times). It the later is true, we simply select the first entry of our channel array. (This selection is not unfair because if two channels are left, the first one gets the first share and is on the ring buffer afterwards. On the next selection that channel is being removed from the array first, so the next one will get selected.)

The interface should also mark the amount of data that is to be read in one request. That said, one data transfer register set should look like this:

* SCR - (byte) selected channel for reading
* BTR - (byte) bytes to read (could be zero if no data is available on that channel, but max 255)
* BRR - (byte) byte read register (reads the next byte of that channel, decreases BTR)

Writing to a channel could be realized the same way
* SCW - (byte) selected channel for writing
* BTW - (byte) bytes to write (signals how many bytes this input request will send)
* BWR - (byte) byte write register (writes one byte into that channel)

Argueably these might be multiplexed so BTR/BTW and BRR/BWR use the same I/O lines, but that adds complexity to encoding and decoding and would likely require a data direction register. Also BTW is in question since it would not be needed for operation. Each incoming byte is simply put in the communitation stream on the ESP. It might still be a good idea to signal the ESP, that there is more data to come so bytes should be buffered before small packets of data are generated. Sending less bytes than given here will reset a sending buffer timeout. If that timeout is reached, all buffered data will be sent anyway. If the number of bytes sent in this request reaches the number in BTW, the buffered data is sent immediately. This mechanism is especially helpful with UDP packets which do not provide an "endless" stream.

not yet covered:
server sockets - can initiate new channels and must signal these new channel numbers. Client must open that channel and signal to use that newly set channel.
How to initiate a connection of the selected function?
meta information - state of AP and STA interface, connection quality and state
Interrupt reason/Polling information register