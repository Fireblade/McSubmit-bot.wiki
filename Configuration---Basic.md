### Getting your bot running and able to accept submissions

McSubmit runs off [java](https://www.java.com/en/download/), so if you do not have java installed on your computer, you are going to need to install that.  
The first thing you need to do, is decide what twitch account you are going use, Either yours, old one, or a new one. I recommend one created for the purpose of a bot.  
Now run your bot for the first time so you can generate some data files, like your config.cfg.  
Now go to the website https://twitchapps.com/tmi/ while logged into your bot account, Authorize and connect with twitch.  
Copy the entire code and go to your data/config.cfg file, near the top should be a g_bot_auth=. Paste the entire thing after the equals.  
Set the bot_name= to the name of your bot. `McSubmitBot`  
Set the bot_chan= to the name of your channel. `#fireblade212`  
![example1](http://puu.sh/mgWYM/1e26c1b473.png) **...then Save!**  
Now go to your data/channels.txt, and set the first line to the name of your channel, should like like this.  
![example2](http://puu.sh/mgX8M/59f8ecd10f.png) and Save!  
Now add your name in data/moderators.txt file, Like so ![example3](http://puu.sh/mgXbY/0d86d40c0b.png)  

Woo! you should be able to launch the bot, and receive submissions!  
But if you want further configuration, looking at the rest of the config.cfg shows a lot more options!