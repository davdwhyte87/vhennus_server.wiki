# Group chats

## Technologies
- socket.io (actix_ws)
- http - actix_web server
- Postgresql

## How do we create groups/rooms
- We have service layers, repository and controller layers in our application, we provide simple APIs that allow clients to create rooms,update, etc. 

## How do users voin rooms via clients 
- Users call the api, it does auth checks and registers their data on the database. This is how we permanently store the users who belong to a room
- When client applications open up, first, a user connection session is established for all groupchats 
- Then the user is stored as part of the active/online members of the group in a Dhashmap. 
- When messages in a room is sent, all the users who are online or in this hashmap will get the message from the groups socket
- The client application can then decode and do things with the message
