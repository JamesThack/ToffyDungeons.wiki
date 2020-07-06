Welcome to the ToffyDungeons wiki!

Today I will break down the basic usages of my plugin so you can get started!

**DISCLAIMER!!!, The plugin is currently in pre alpha with no permissions set up, under no circumstances test this on a server you care about, make a test server because anything could go wrong**

Part 1 explanation of layout:
How this plugin works is by designing what I call a layout, this is a 2d grid of adjacent dungeon rooms that can be generated over and over again, to make a layout you need rooms of course.

![ExampleLayout](https://cdn.discordapp.com/attachments/528585203690504192/729489330866880532/unknown.png)


Part 2, rooms:
Rooms are what a dungeon layout is made of, every dungeon is made of rooms that are connected to each other by doors, each room can have a maximum of 4 doors with a minimum of 1 (being the south door).
**PRE ALPHA NOTE:, currently rooms can't detect rotation when designing meaning you have to build all rooms facing the same way, personally I recommend positive X as this is the direction for the default rooms=**

To start designing a room you first of all need the room structure. Design this any way you want however be aware if you make rooms of sizes that vary too much they will likely overlap. For starters I have built a simple structure here. Note that a room can have any number of doors from 1 to 4.

![RoomImage](https://cdn.discordapp.com/attachments/528585203690504192/729491147914870794/unknown.png)

Once you have a structure built you need to enter design mode, to do this do the command /tdungeon (or /td) and click the door that says create blueprint. After you do this you need to hold a white music disc (record 9) and make a region selection of the room. To anyone not familiar with world edit this involves left clicking at one corner and right clicking the opposite corner to make an area selection. 

Once you have an area selected it is time to choose the doors, the only compulsory door is the south door which should have the lowest X value (due to the room facing positive X if you listened to me earlier). To choose a door location drop the music disc you are holding and it will open the room menu, you will notice some wooden doors surrounding a piece of paper and each one of them is to change one of the door locations. Obviously we will start with the bottom one (the south door) and clicking it will close the menu and tell you to choose the south door, once this happens simply click the block you would like to register as the southern door (and subsequently the entrance).

![South Door Selection](https://cdn.discordapp.com/attachments/528585203690504192/729493101114032199/unknown.png)

Drop the wand again to reopen the menu and continue to do any additional doors you want to add in the same manner, remember that door blocks are the connection meaning when rooms spawn next to eachother on a dungeon they use the door block to determine where to connect. After you are happy with the selection run the command /tdungeon (Room Name) with the name you would like the room to be called. After this drop the wand again and click the paper (save).

Doing this you have completed the first step to making a dungeon! 

Step 3 layout:
As I mentioned above, one room does not make a whole dungeon! To put the room into use you need to create a dungeon layout. I created a handy menu for you to design these layouts. To open the layout menu do /tdungeon and press the emerald block, this will create a new dungeon layout that will look like this.

![BlankLayout](https://cdn.discordapp.com/attachments/528585203690504192/729494466506915890/unknown.png)

