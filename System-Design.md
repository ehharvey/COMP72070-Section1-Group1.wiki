This page stores design information. Specifically, it stores general system design information.

# High-level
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