This page stores design information. Specifically, it stores general system design information.

Emil is exploring a possible "refactor". Though not much has been done on the project, it may help to drill down on the classes. We don't want too many classes, but having a lot of classes can help make debugging less painful 😛 

# REFACTOR: High-level
## Responsibilities (e.g., use cases)
This list describes all possible responsibilities of the system. Later, we can assign them to objects.
- TCP related things (establish connections, sending/receiving data, + more)
- Tamagotchi client controller (validate input, send commands, auth byte conversion, response parsing)
- Tamagotchi server controller (CRUD tamagotchis, receive commands, send responses, save to disk)

## Classes
- Tamagotchi
- Tamagotchi Client
- Tamagotchi Server
- TCP Client
- TCP Server
- Client CLI (Command-line interface)
- Server CLI
- Client GUI

# ORIGINAL: High-level
The system has 2 general components: servers and clients. Clients initiate connections to servers, which in turn sends responses back to the client.

## Data information
For now, refer to the requirements spreadsheet for specifics about what data is transferred between clients and servers.

In brief, clients send 2 bytes to servers. Byte 0 is the authentication token. Byte 1 is the command byte. Servers send byte more information: a result byte, 2 status bytes, and an image stream

## Client
The client will perform the following actions
* Retrieve user input via stdin.
* Create byte authentication bytes from user input
* Create command bytes from user input
* Package both 1 auth byte and 1 command byte for data transfer
* Send packaged data to a server
* Expect and receive responses from the server
* Parse result byte, 2 status bytes, and animation stream from server

## Server
The server will perform the following actions
* Receive 2-byte transmissions from clients
* Parse authentication byte and command byte from clients
* Create tamagotchis
* Maintain a queue of activities that the tamagotchi will perform
* Clear queue
* Generate authentication bytes
* Store authentication bytes to disk
* Retrieve authentication bytes from disk
* CRUD tamagotchis

This list is not exhaustive and probably needs to be organized.