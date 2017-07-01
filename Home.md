# RexCord

Welcome to RexCord's wiki page. In here you should find useful documentation, as well as instructions on how to install and contribute to RexCord.

***

## About RexCord

RexCord is a Discord Bot, written in Java, that uses the popular interface [Discord4J](https://github.com/austinv11/Discord4J) by [austinv11](https://github.com/austinv11). It is inspired by the well known [Just-Some-Bots's Music Bot](https://github.com/Just-Some-Bots/MusicBot) hence it's name, **RexCord**.


***

## Installing RexCord

1. Make sure you have Java and Maven installed in your local machine. ([How to install Maven on Windows](https://www.mkyong.com/maven/how-to-install-maven-in-windows/))

2. Install [Git](https://git-scm.com) 

3. [Clone](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository#_git_cloning) the repository. It should look something like this:

![Current directory as of 0.2.1](https://i.gyazo.com/5b52dce4f942236b42cab96db0d35c95.png)

4. Next, run the _install.sh_ file in the folder to install all maven's required dependencies. If you're confortable with your machine's terminal and maven, instead of executing the shell script file, you can run `mvn install clean package`. Your console output should print a _Build Success_ message at this point. Close the terminal window that was opened.

5. Go to the config folder, and you should find an example_config.cfg file. Create another copy of this file and name it **exactly** to: config.cfg

![](https://i.gyazo.com/a76eafb2aa652e25cf80cc4d06ceb0fb.png)


6. [Create a bot user](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token) for your server

7. Open config.cfg and find the token parameter in the _Authentication_ section. It should look like this:

```
# Bot Token (insert your bot's token after the '=' sign)
token =
```

8. Copy your bot's token and paste it after the `=` found above

```
# Bot Token (insert your bot's token after the '=' sign)
token = exampletokenhere4324783273928
```

9. At this point, you should find a target folder in your repo. Open it to reveal the jar file that was generated. This is the file you should execute to run the bot. To make things easier, go back to the root directory of the repository and run the _run.sh_ file. Again, you can instead run `java -jar target/rexcord-1.0.0.jar` on your console/terminal to fire up the bot.

10. If you didn't get any errors, your bot should be logged in and fully operational now. Try typing `//greet` and RexCord should greet you back.

***

## Help

If you need help setting up your bot, feel free to join [RexCord's Official Discord Server](https://discord.gg/DkkWQ6W)!

***

## Contributing

Do you feel like helping RexCord development? Did you found any bug that you would like to report the team? Do you have any suggestions for future RexCord features? Don't worry, the team would love to hear your suggestions and improvements!

***To start contributing:***

1. Clone our [repository](https://github.com/Pedro12909/RexCord.git)

2. You can check our [Issues](https://github.com/Pedro12909/RexCord/issues) page and see RexCord open issues.

3. Start your development and when you finish it post your resolution on the issue comments, with a brief description of what you've done!

***For suggestions and bug reports:***

1. Check our [Issues](https://github.com/Pedro12909/RexCord/issues) page.

2. Search if your suggestion/bug report already exists. If it doesnt, create one and explain us!