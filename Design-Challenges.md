This is a little bit besides the point, but I thought I'd note a few of the design challenges you encounter when creating any game or complex system.

# Data Storage and Retrieval

Whenever you have a lot of data that needs to be stored and readily available, there is always the question of where you are going to store and how you are going to retrieve it when it's needed. And there is also a question of how to represent that information and model any associative properties.

For a complex game like an RPG (Role-Playing Game) whether it's played with pen and paper on a table, locally on a single computer (desktop, laptop, tablet, smartphone, game console), or online with a bunch of other people in some kind of virtual world there is a tremendous amount of data/information involved. Much of that information exists to describe, show, and populate the in-game "world" that the player's character occupies and interacts with in the course of playing the game.

However, in addition to things the player can readily "see" and "interact" with there are also many 'items' that the player can use which serve a multitude of purpose. These items are the objects within that the player can pick up and take with them or drop on the ground and leave behind. Likewise many of those items will have a use or purposes in various contexts, such as armor and weapons in the context of battle or food, or various items that are consumable (whether literally in the sense of food or a potion, or in the sense of using it up like a weapon projectile).

Every item within the game therefore brings with it a little cloud of attributes or properties that delineate what it is, what it does, how you can use it, and in what form the game presents it (e.g. visually as a picture or as descriptive text). A particularly sophisticated game might even assign material properties and define what happens when it encounters a specific environment.

## Options

Obviously, for a computer game this information will be stored in the form of binary data (bits that are 0 or 1) that our computers are able to deal with natively. Likewise, it will occupy one or more 'files' on the computer. However, in order for the software to be able to make sense of that data, we must (a) organize it in a consistent manner and (b) provide information *about* how the data is organized.

A few options that readily come to mind are:  
- file, direct access (program will create/read/update files as necessary), whether they are loaded once when the program is run and then saved when it exits or if they are accessed on demand in real-time.  
  
- file, indirect access
  
- databases where data is read into some kind of data structure and tehn

-

### File (single or multiple)

One method is to store it all in files, whether that means putting it in a single massive file, splitting it into hundreds of files, or keeping it in

### Database

### Database (Relational)

# Input Handling