<h3>This page contains information about the client side of the IRC</h3>

<h4>High-Level Overview</h4>

1. Check sure host argument was input by user
2. Create a socket object
3. Create a client socket object
4. Upon successful client setup continuously loop
5. Add the client to the connection list
6. Wait for the server to communicate __(2 possible scenarios)__

__Scenario #1:__ The current client is not the one sending the message to the server

__Scenario #2:__ The current client is the one send the message to the server

7a. The current client is not sending the message

8. Receive the message from the server __(2 possible scenarios)__

__Scenario #1.1:__ The received message in not valid

__Scenario #1.2:__ The received message is valid

9a. Invalid message from the server

10. Gracefully exit the program (Server disconnected)

9b. Valid message from the server __(3 possible scenarios)__

__Scenario #1.2.1:__ Quit message received from the server

__Scenario #1.2.2:__ Clients first communication and is unknown to the server

__Scenario #1.2.3:__ Client is know to the server

10a. Gracefully exit the program (Client leaving)

10b. Write to the client's output terminal

11. Prompt the client for their name

10c. Write to the client's output terminal

11. Prompt the client

7b. The current client is sending the message

8. Send the message to the server