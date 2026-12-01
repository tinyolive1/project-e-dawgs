# *My Discord clone*


## Core features

1-you can text chat with all the connected sockets through a single lounge.
<br/>
2-you can dm specific sockets using their display name wether they are connected or not.
<br/>
3-dms get fully encrypted and saved in a database to enable loading them when one socket connects to the dm.
<br/>
4-this project supports persistent login as it stores refresh tokens as cookies in your browser.
<br/>
5-the main page is the chat page, it will automatically direct you to the signin page if you dont have a refresh token cookie in your browser.
<br/>
6-http requests get queued to reduce load on the system, had to change the whole endpoint logic in order to queue only the concrete logic of each endpoint, not the whole endpoint.


## Technology used:

1-fastapi framework is used as the backend server.
<br/>
2-OAuth2 is used for jwt authentication for route protection.
<br/>
3-websockets are used to enable the live chat functionality.
<br/>
4-cryptography library is used for dm encryption.
<br/>
5-postgresql's sqlalchemy orm is used for databases.
<br/>
6-bcrypt is used for password hashing.
<br/>
7-cookies are used for persistent login.
