<h3>This page contains information about the server side of the IRC</h3>

<h4>High-Level Overview</h4>

1. Create a socket object
2. Create a server socket object
3. Create an instance of a lobby (limited to 1 lobby)
4. Upon successful server setup continuously loop

5a. Wait for a client to communicate with the server **(3 possible scenarios)**

__Scenario #1:__ The client is new to the server (client's first time connecting)

6. Accept the connection from client
7. Create a client object
8. Add the client object to the connection list
9. Welcome the client to the server

__Scenario #2:__ The client is know to the server, so handle the message

6. Receive the message from the client
7. Decode and normalize the message to lowercase
8. Handle the message

__Scenario #3:__ The client sent a null (junk) message

6. Receive the message from the client
7. Close the clients connection
8. Remove the client from the connection list

5b. Wait for an error to occur

6. Close the clients socket
7. Remove the client from the connection list