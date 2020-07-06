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

Also an important thing to know, once you finish designing the room then the area you have selected will be set to air, so make sure you design the room away from important structures (preferably in the air)


![RoomImage](https://cdn.discordapp.com/attachments/528585203690504192/729491147914870794/unknown.png)

Once you have a structure built you need to enter design mode, to do this do the command /tdungeon (or /td) and click the door that says create blueprint. After you do this you need to hold a white music disc (record 9) and make a region selection of the room. To anyone not familiar with world edit this involves left clicking at one corner and right clicking the opposite corner to make an area selection. 

Once you have an area selected it is time to choose the doors, the only compulsory door is the south door which should have the lowest X value (due to the room facing positive X if you listened to me earlier). To choose a door location drop the music disc you are holding and it will open the room menu, you will notice some wooden doors surrounding a piece of paper and each one of them is to change one of the door locations. Obviously we will start with the bottom one (the south door) and clicking it will close the menu and tell you to choose the south door, once this happens simply click the block you would like to register as the southern door (and subsequently the entrance).

![South Door Selection](https://cdn.discordapp.com/attachments/528585203690504192/729493101114032199/unknown.png)

Drop the wand again to reopen the menu and continue to do any additional doors you want to add in the same manner, remember that door blocks are the connection meaning when rooms spawn next to eachother on a dungeon they use the door block to determine where to connect. After you are happy with the selection run the command /tdungeon (Room Name) with the name you would like the room to be called. After this drop the wand again and click the paper (save).

Doing this you have completed the first step to making a dungeon! 

Step 3 layout:
As I mentioned above, one room does not make a whole dungeon! To put the room into use you need to create a dungeon layout. I created a handy menu for you to design these layouts. To open the layout menu do /tdungeon and press the emerald block, this will create a new dungeon layout that will look like this.

![BlankLayout](https://cdn.discordapp.com/attachments/528585203690504192/729494466506915890/unknown.png)

This layout may look meaningless at first but it is important to understand what it represents, the brick in the middle is the starting room of the layout, this means the dungeon generation will begin with this room and any room not directly connected will not be generated. To place a new room left click anywhere on the grid and you will see a stone block appear, repeat this in any empty space and a new room will be placed. Right click a room to remove it once you have placed it. You are also not limited to the size of one chest, middle clicking (or your pick block button) while in creative mode anywhere on the grid will move your current perspective to center on the area you just clicked. This means you have gone from one chest area to infinite space to make a dungeon! Once you have placed a room you can left click the slot again to open the rooms properties.

![ExampleRoomManager](https://cdn.discordapp.com/attachments/528585203690504192/729495537895604324/unknown.png)

This menu is also quite simple, the green glass means that side is open for connection any room that is touching that side on the grid will connect. Clicking it will turn it red meaning rooms will not connect on that side. This is important if you have a specific layout in mind and don't want certain rooms connecting. The brick in the middle will convert the current room into the starter room. It is important to note that the starter room will always have the bottom connection red, this is because any room directly behind the starter room does not function properly (will sort out for release) so don't try to connect a room immediately behind the starter room.

![StarterRoomLayout](https://cdn.discordapp.com/attachments/528585203690504192/729496192957808679/unknown.png)

The other option is the paper, clicking this will open a list of all the valid rooms in the plugin (including the one you just created!), select it to change the current slot to that room type. By default all rooms are ExampleRoom. If a room does not have all 4 doors and you try to connect another room to a direction where a door does not exist it will default to try and connect to the south door, obviously this looks horrific so I advise you to make sure you to try and only connect where you know there are valid doors for connection. The green emerald takes you back to the layout and with this instruction you should be able to make a simple dungeon layout =)  (remember rooms only spawn if they are connected to other rooms that are touching the starter room). An example simple layout looks like this:


![LAyout1](https://cdn.discordapp.com/attachments/528585203690504192/729497198634467429/unknown.png) ![Layout2](https://cdn.discordapp.com/attachments/528585203690504192/729497409784250450/unknown.png)



Enough menus! You want to see a dungeon! First save the current layout (don't want to lose that) with the emerald and then shift click the lapis block to generate the current layout as a dungeon where you are standing! (Clicking the lapis will take you to the generation menu, here ignore the egg as it is a future feature)

After doing this the dungeon will slowly start to generate where you are, you will notice trying to break any blocks in a dungeon is cancelled! If you want another copy of the layout then reopen the main menu (/tdungeon) and press the golden pickaxe, this will show all the currently available layouts!

Part 4: Active dungeons

Thats enough of that dungeon! You want to delete it maybe? Or perhaps you lost the location and need to find it again. Opening the main menu you should see a mob spawner icon, clicking this will take you to all of the currently active dungeons within the server. Opening one of them will take you to the active dungeon menu.

![ActiveDungeon](https://cdn.discordapp.com/attachments/528585203690504192/729498950251315210/unknown.png)

This menu only has 2 options, pressing the redstone torch will delete the dungeon (not the layout, just this single instance) and pressing the ender pearl will teleport you inside. A pretty easy to grasp system!

After you have managed to understand this page please proceed on to the next tutorial traps!