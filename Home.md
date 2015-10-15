Welcome to the BasicHttpServerClient wiki!

# Basic Http Server

This project is about developing a basic Http server. It is developed using win32 apis and yes it is language C. Initial thought of the project is to develop a basic http server which is in accordance with HTTP version 1.0. Once I am comfortable with that upgrade it to version HTTP version 1.1

First server will initialize its socket, and then listen for new client connections. Once a client request is obtained, a new thread will be created. This thread will handle this new client request. Server after creating the thread, will go back to listening for new client connections.

As of now following things have been achieved
* Initial Socket creation - Yes socket creation and other apis which are related to socket have been used. But I have not yet tested with inter-computer communication. I have been able to communicate within computer between server and a basic client. 
* Thread creation for new client request - Every time a new client request comes to server, server is creating a new thread using CreateThread APIs. But I am not storing this new threadids or thread handles. Once new thread is created server is going for listening for new client request. So I am afraid a handle leak is happening. I need to somehow store the created thread handles and close it when their work is done.
* Thread synchronization - I cannot possibly just keep on creating new threads. So I have limited the number of thread creation to 512. It is still too much itseems. Let me see what will happen. So to limit the number of thread creation I need thread synchronization. For thread count synchronization I am using critical section and condition variables. Not yet tested though - may not be correct way of synchronization.

Still lot to do. Have to start the work of handling HTTP 1.0 request. Probably initial get request will be handled in coming days.
