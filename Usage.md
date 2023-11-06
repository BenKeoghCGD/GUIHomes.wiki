## Usage
GUIHomes was developed to be as easy to understand as possible; just as a precaution, though, here is a complete breakdown of using GUIHomes as a user, server moderator and server administrator.

### Creating a Home
Creating a home is as easy as running a simple command;
`/sethome <homeName>`. "homeName" is case insensitive, and will be automatically capitalised in GUI windows regardless. This command takes an ARGUMENT not a STRING. This means putting sentences into the command will result in a permission warning; The command is limited to a single word homeName.

Attempting to create a home while already having the maximum available will result in a message informing you of such - the default value is set in the [Config.yml](Data-Files.md) file, but can be overridden by two permission nodes: [Unlimited Homes](Permissions.md) and [Limited Homes](Permissions.md).

### Viewing Homes
Viewing your saved homes can be accomplished through the `/homes` command. This command takes no arguments, unless you're running the command as [an administrator](#as-an-administrator).

#### As a User
Running the command `/homes` will bring you to a GUI containing all your currently saved homes. This GUI will allow you to edit, delete and teleport to the homes of your choosing. Attempting to run this command with a home name as the first argument will teleport you to the home specified; Attempting to run the command with other arguments will result in a permission message, as you must be an administrator to view other players' homes.

#### As an Administrator
Players with permission to [view other players' homes](Permissions.md) can pass another player's username to view, teleport to and edit that player's homes, as such; `/homes <player>` will show the user the target player's homes, and `/homes <player> <home>` will teleport you to the given home.

### Editing Home Icons
Upon opening the homes GUI, performing a SHIFT-LEFT-CLICK on a home icon will bring you to the Edit Home GUI. Here, clicking on an unlocked icon will automatically update your home to have said icon.

### Deleting Home Icons
Upon opening the homes GUI, performing a RIGHT-CLICK on a home icon will bring you to the Delete Home GUI. Here, you must confirm before deleting the home.