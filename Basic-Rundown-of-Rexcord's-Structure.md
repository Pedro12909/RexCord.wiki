# What is in the `main` package?
 In this package, you will find a `Main.java` and a `RexCord.java` file.

## Main
This is the starting point for the RexCord bot. In this class, the main `RexCord` instance is made, and the configuration file and permissions file are read and loaded into the main RexCord instance. After configuration, the Discord4J client is started.

## RexCord
This class is the backbone of the RexCord bot where all configurations and global data are stored. The RexCord bot uses the singleton design pattern in which the main instance of this class is passed around. This class contains getters/setters for all the configurations and permissions, global enumerations such as error messages or default settings, and helper methods such as sending PM's to users or sending messages on a channel.

# What is the `commands` package?
This is the package that stores all of the commands that RexCord is able to use. When the user sends a message, the message fires an event, and RexCord checks whether it is a command. Once the fact that the message is indeed a command has been established, RexCord will check its list of commands it knows. Once it figures out which command is being called for, it will run the `runCommand(MessageReceivedEvent event, String args)` method in that command's class.

## CommandHandler
As the name implies, this class handles all commands RexCord receives. In order to handle commands, the class must know what commands are available which is done by adding to the `availableCommands` list via the constructor. Now that RexCord knows what commands are available, it need to know when to execute commands. RexCord knows it received a command as all messages sent on a channel that Rexcord listens to fire an event which activates the `onMessageReceived(MessageReceivedEvent event)` method. This is the method that checks whether the message is a command, and if it is a command, the method will extract the command name and the parameters. Then the method will check whether the user doing the command has permission to use it. If the user is permitted, the method will execute the command. 

## BotCommand
This is the interface that all commands RexCord implements. When implementing this interface, the class must have a command name and description that `getCommandName()` and `getCommandDescription()` will refer to, respectively. This can simply be done by making a `public static final String` in the class. With those method out the way, let's focus on the `runCommand(MessageReceivedEvent event, String args)` method. This method is what powers all commands and is what the `CommandHandler` will call once it figures out which command to run. In order to override this method, we must first understand the parameters. First, `event` is the event fired when the user sent a message. With this parameter, you can get info about the message such as who sent it or what channel or guild it was sent on. More about this class can be found in the Discord4J documentations. Second, `args` contains the arguments for the command. Notice that it is a String and not an array; thus to get an array of the parameters, you must split the String by whitespace as the CommandHandler will fuse all the parameters together with only a space separating each parameter. 

# What is the `utils` package?

There is one more main package to look at, and that is `utils. This package is the catch all package for any utility classes that RexCord might need. 

## AudioExtractor
This is the utility class for extracting audio files from URLs not linking directly to an audio file(mp3, ogg, wav, etc). This utility class is access by the `PlayCommand` class which allows RexCord to play music on voice channels. Because the play command only can play audio files, a way to extract audio from sources that hide audio data such as Youtube must be made. The main method is `extract(String url)` which takes a URL and delegates it to a method made specifically to extract audio from that one website. If audio is not able to be extracted, null is returned. 

## ConfigReader
This is the utility class for reading the configuration file and storing it in the main `RexCord` instance.

## DiscordMarkdown
This is the utility class for adding markdown codes to stylize messages. Methods for bolding, italicizing, underlining, etc messages are found in this class. 

## JsonReader
This class reads the JSON returned from an API and returns a `JSONObject`.

## MathHandler
This is the utility class that the math command uses to evaluate math expressions. 

## PermissionHandler
This class will make RexCord throw an error message into the text channel if RexCord tries to do an action not permissible by the Discord guild/server. 

## Reminder
This is a wrapper class that encapsulates the essence of a reminder for the remind command.

## ReminderDispatcher
This is a `Runnable` which is run by a background thread started at the starttime of the RexCord bot. This class just dispatches all reminders to user who requested reminders.

## RemindHandler
This is the class that the remind command uses to handle all reminders. This class contains a method to add reminders and a utility method that `ReminderDispatcher` to use to dispatch all reminders. Note that the main instance of this class is contained in the main instance of `RexCord`.

## XMLParser
Rexcord uses Jackson's FasterXML library which converts an XML file to a Plain Old Java Object(POJO). Thus this utility class is needed if an XML file is ever needed to be parsed. Instances of this class being used is by `ConfigReader` and the `PermissionConfiguration` class in the `models` package.

# What is the `models` package?
This is the package that contains all template POJOs that `XMLParser` uses to convert an XML file to. Examples are `Configuration` and `PermissionConfiguration` which encapsulates the values in the configuration XML file and permissions XML file, respectively. 

### Special thanks to EthanTheMaster for creating this page!