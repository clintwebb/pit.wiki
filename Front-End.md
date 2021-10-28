# Front-End

Although most of the tricky development is in the handling of the data between the server and the browser, probably the most important thing for the User, is the Front-end interface.  The webpage they are looking at.  If it doesn't behave the same as what they are already used to, then they will not like it.

## Event driven architecture.

In order for a consistent user experience with an in-browser application that also interacts through a server with other users manipulating [Organisations](Organisations), we need a holistic system that both retrieves information from the server, as well as interacts with the user.   Since we already know we will need background tasks obtaining information and presenting it to the user, it might be best to build the entire front-end on an event driven system.

For example, think of 2 scenarios.
1. User is signed out, and logs in with username and password.  In this case, nothing is stored, so it needs to authenticate the user, request the users latest main organisation pack, request all the organisation packs that are referenced within the main orgpack, and display it all to the user, displaying the last org that they had open.
2. User is already signed in, but refreshes the page.  What information is already in the session?  Does it need to login and do the whole process again?

So basically, each step will either already have the information, or it needs to obtain the information.  If it has the information it can process it.  If it doesn't it needs to obtain it, and then process it.  What is the simplest and best solution to handle both those situations?

So when the page loads, it will load each module.  The last module is the Events module.  It will kick of an Init function which will trigger the first layer of activity.  It will:
1. Check the sessionStorage for key items.  If they exist trigger the function that processes those items.  Specifically about authentication
2. When it completes its initial Init stage, it will then trigger applicable timer events that fire periodically.



## Logins and Authentication

Even though we are implementing a security system quite different to most everything else out there, we want to to behave the same.   People are used to entering in a username and password.  In normal cases, the username and password are sent to the server and they keep control of it there.... but in this case, neither the username or the password is sent to the server.   it behaves a lot different internally... but externally, it still needs to be the same as the users are already familiar with.


## URL's

The URL will contain some codes, but will also have human-readable parts too.  The readable parts are actually not important and not even used.  But they do help the User know what they are looking at... especially if they set bookmarks.

eg...  
* https://pit.example.com/8sx62fgh/SpecialOperationsTeam
* https://pit.example.com/8sx62fgh-8hfig8dh/www.exampleintranet.internal

In both of those example, the words at the end actually are only there for the human, and could be anything at all and it will take you to the same page.  The first example just takes you to the main page of the Organisation.  The second example takes you to a particular entry within the organisation

## The back-button

Even though this will likely be implemented as a web-app, rather then loading in lots of pages.  Almost everything is rendered at the browser, and nothing is custom fabricated at the server end.  So when the user opens up an Entry, and then presses the Back button in the browser, we want it to simply close that open Entry and take them back where they were before.  This will be tricky to implement.


## Performance.

The browser itself is doing a lot of the work... and although it isn't too intensive, we dont want it to overburden the computer they are using... or even the mobile phone.   So we need a good compromise of the amount of data it needs to work with, and how much it needs to talk back and forth with the server.




