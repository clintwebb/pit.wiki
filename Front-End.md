# Front-End

Although most of the tricky development is in the handling of the data between the server and the browser, probably the most important thing for the User, is the Front-end interface.  The webpage they are looking at.  If it doesn't behave the same as what they are already used to, then they will not like it.

## Logins and Authentication

Even though we are implementing a security system quite different to most everything else out there, we want to to behave the same.   People are used to entering in a username and password.  In normal cases, the username and password are sent to the server and they keep control of it there.... but in this case, neither the username or the password is sent to the server.   it behaves a lot different internally... but externally, it still needs to be the same as the users are already familiar with.


## URL's

The URL will contain some codes, but will also have human-readable parts too.  The readible parts are actually not important and not even used.  But they do help the User know what they are looking at... especially if the set bookmarks.

eg...  
* https://pit.example.com/8sx62fgh/SpecialOperationsTeam
* https://pit.example.com/8sx62fgh-8hfig8dh/www.exampleintranet.internal

In both of those example, the words at the end actually are only there for the human, and could be anything at all and it will take you to the same page.  The first example just takes you to the main page of the Organisation.  The second example takes you to a particular entry within the organisation

## The back-button

Even though this will liekly be implemented as a web-app, rather then loading in lots of pages.  Almost everything is rendered at the browser, and nothing is custom fabricated at the server end.  So when the user opens up an Entry, and then presses the Back button in the browser, we want it to simply close that open Entry and take them back where they were before.  This will be tricky to implement.


## Performance.

The browser itself is doing a lot of the work... and although it isn't too intensive, we dont want it to overburden the computer they are using... or even the mobile phone.   So we need a good compromise of the amount of data it needs to work with, and how much it needs to talk back and forth with the server.




