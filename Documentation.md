This documentation will help you make games for the LeisureBot platform.

Each game must be in it's own folder in the `/games/` folder, and must also have a .json file in the `/games/installed/` folder.

## .json File

Every game must have a .json file in the `/games/installed/` folder. Otherwise, LeisureBot cannot find your game!

### Name

The name of your game, obviously.

### Command

The part of the command you use to create a game. For example, `play:<command>`. Your game can have multiple `command`s.

### Capabilities

The capabilities of your game.

#### play

Unused.

#### multiplayer

Denotes a multiplayer game.

#### singleplayer

Denotes a singleplayer game.

### Directory

The name of the folder in `/games/` that houses the game's content.

### Require File

The .js file that starts the game and contains the game class.

### Join Message

The message that gets sent when a game is created.

## Game Class

In a game's set folder, there has to be a .js file with a `module.exports = class {}` inside. This is your game class. The following are methods which the class is required to have.

### constructor

The constructor should take in the game id, the Discord client, and the user that created the game. You can do what you wish with these.

### addMember()

Takes in a Discord `member`. This method is used to add `member` to the game.

### processCommand()

Takes in `command`, `messageParts`, and `message`. `command` is the first word in the message, and the `messageParts` are all of the words after `command`. `message` is the Discord message.