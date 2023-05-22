> **TL;DR:**
> - Initial Marker: `0x00ff00ff`;
> - End Marker: `0xff00ff00`;
> - All boards begin by sending their ID's;
> - Measurement trigger: `T`;
> - Individual board data request: `DR <ID>`;
> - Measurement message: `<ID> [<(F/I) Sensor Measurement>] (repeats)`;
> - ACK: `AK <ID>`

`Ech.ino` requires constant communication between the Arduino boards and a server application running in a typical PC. Therefore, a specific protocol was developed to ensure reliable data transmission. This protocol is designed thinking in application for any linking technology, however, the first one implemented was a serial port (USB connection). The behaviour of such protocol is described in this page.

## Markers

All communications through the `Ech.ino` protocol start with a marker for the beginning of a message:`0x00ff00ff`, which corresponds to the binary string `00000000111111110000000011111111`. This choice is completely arbitrary, and is only used for being a pattern with low chances of occuring as noise or inside data. Also, the messages may not have fixed length and as such, require an end message marker. The pattern chosen was `0xff00ff00`, or the binary string `11111111000000001111111100000000`, the exact complement of the initial marker, also a completely arbitrary choice. For a serial communication, this might be exagerated, but as this protocol is intended to be used with other technologies, it is considered a good practice to have such markers.

## Message Types

> **IMPORTANT!!!** - All messages in `Ech.ino` are **big endian** to ensure a correct sequential stream of data in any underlying technology.

The protocol defines five message types: identification, trigger, data request, results and acknowledgement.

In **identification**, each board sends to the server its ID (defined in the board code, and as such is responsability of the **programmer** to avoid any kinds of conflicts). This message is sent in the `setup` method of the Arduino sketch, and assumes a server is running and listening. 

In **trigger**, the server sends a signal for all the boards in the network to start measuring. This is done by sending a package with a single byte: the character `T`. As the ASCII value for `T` is 84 (or more, considering this is just the *first* byte), a very unlikely ID for such a small system, it shouldn't be confused with an Arduino trying to communicate its ID.

After this, the server sends a **data request** for each board. This is done to avoid collisions, since only one request for data will be done at any given time. The message is composed by two bytes corresponding to the ASCII characters `DR` followed by the ID of the requested Arduino, resulting in the four byte string format `DR <Board ID>`.

The **result** is the most complicated message. The first two bytes correspond to the ID of the Arduino trying to communicate. Then, a series of many 6-byte blocks is sent, depending on how many sensors the board has connected to it. The first two bytes of this block correspond to the type of sensor, which indicate the table where data should be stored. The first bit, however, is a flag which indicates wheter the data is a float (when active) or an integer (when inactive). The four remaining bytes of the block correspond to the data itself in the specified format.

Currently accepted values of types of sensor are:
* WATER = 0;
* TEMPERATURE = 1;
* LIGHT = 2;
* PH = 3;
* OXYGEN = 4.

Finally, **acknowledgement** is a message the server sends to a board indicating its data has been read correctly. Its format is `AK <Board ID>`, and was chosen for being exactly 4 bytes long, as is the case for the data request message. `AK` (65*256+71 = 16716) is also unlikely to be a board ID.

## The Workflow

The communication begins when all Arduinos and the server are simultaneously running and connected. With serial communication, the server should be initialized after the boards are plugged and running.

Then, all boards start transmitting their IDs, in a random moment up until 3 seconds after their initialization. This is done to avoid collisions, as there is no acknowledgment for this message. In turn, the server listens for up to five seconds for messages identifying boards *(subject to change)*. For extra precaution, the server will print on the screen which boards it has identified (restart the server in case the wrong number has been displayed). No confirmation was implemented as this is a way to test connection and initialize structures both in the Arduinos and the server. The ID defines a [`Comms`](./Arduino-Code#Comms) object in the boards and an [`Arduino`](./The-Server#Arduino) object in the server.

At fixed intervals, the server should send a trigger message to the Arduinos, which start taking measurements. After this, a message is sent for each individual board requesting its data, and the server listens for replies. When all readings have been done and data has been solicited by the server, the board sends its results in a composite message, and awaits for confirmation. If after five seconds no acknowledgement is received, it transmits its data again. The server must send an ack imediately after receiving data.

This behaviour is illustrated in the image below.

[Insert image of behaviour here]()

> **NOTE:** This protocol is not very good and is open to change. I am not an avid student of networks and my knowledge is very basic. Please, any suggestions on how to improve this protocol are welcome.