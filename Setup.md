👋 Welcome! These instructions include setup + hosting for qbot.

❤️ **Please support qbot by subscribing to the creator's Youtube channel. It's free and helps them grow their channel tremendously.**   
➡️ https://youtube.com/c/Lengo

## 🌵 Create a glitch.com account.
First step is to create an account at [https://glitch.com](https://glitch.com). To do this, head to [https://glitch.com/signin](https://glitch.com/signin) and select a sign in option.

## ➕ Create the qbot project.
Once you've signed in to Glitch, head to the home page at [https://glitch.com](https://glitch.com) and select "New Project" at the top right. Then select hello-express.

![What to click](https://i.gyazo.com/85975b34307553d7bd68c7ae5776cffc.png)

Click on the randomly generated project name at the top left. 

![What to click](https://i.gyazo.com/1181bc96fce78f8528e21be520676472.png)

Click the "Make This Project Private" option in the dropdown menu, so there is a check mark in the box.

![What to click](https://i.gyazo.com/acc81772916f7179797f4b9a9aab0215.png)

This is an important step, so make sure it looks like this:

![Example](https://i.gyazo.com/7fbbd8b55d5213848a8d390d4def56f1.png)

And not this:

![Example](https://i.gyazo.com/0bcd71c01f3d37920109b5fa250e6d29.png)

Now, delete every file you can on the left, like this:

![What to do](https://i.gyazo.com/56d05bdcc90c6acebda64160944c2335.gif)

Every time you click Delete, you will be asked if you want to delete the file. Select "OK" here for each one:

![What to click](https://i.gyazo.com/bd98542306487b9ce57fe858cf024a78.png)

Now, head to the bottom left of the screen and select "Tools".

![What to click](https://i.gyazo.com/843d3f1a7016c963b8be95ed493f0f0f.png)

Select "Terminal".

![What to click](https://i.gyazo.com/ea175a2796c013ff171145237a1be5cb.png)

Then select "Full Page Terminal".

![What to click](https://i.gyazo.com/74ff38c68d5b6d5d831ca599a9d4b6c8.png)

Now, you are ready to install qbot onto your Glitch project. There is only 1 version of qbot you can install right now, which is the latest version.

To install the latest version, run this in the Glitch console: `git clone https://github.com/yogurtsyum/qbot.git`

![What to type](https://i.gyazo.com/ad388ac957270808f0a7ce86fea50d33.png)

Next, run this command in the Glitch console: `mv ./qbot/* ./`

![What to type](https://i.gyazo.com/fd46948a1ed947e3b4d7a81745b64162.png)

Congratulations! You have officially installed qbot onto your Glitch project. Type `refresh` into the Glitch console to sync your changes with the editor. Then continue with the following instructions to set it up.

## 🚀 Launch the installer.
To do this, type this in the Glitch console: `node installer.js`

![Example](https://i.gyazo.com/5900928e95e61aa13df7f1cd0983d6cd.png)

You will then be asked a few questions to configure qbot. Follow the instructions below for each question and use the arrow and enter keys to navigate the installer.

### 🧭 1. What are you using this tool to do?
Select "Setup qbot for the first time."
### 🔑 2. What is the Discord bot token?
To find this, head to https://discordapp.com/developers and login with Discord (if prompted to). Then click New Application at the top right. 

![What to click](https://i.gyazo.com/7d2119ba9f7dd9396c976b3a14d0e293.png)

Pick an application name. This can be anything, like "(group name) Ranking Bot". 

![Example](https://i.gyazo.com/02a7c670e1edf6de136512a380581043.png)

Click "Create" after you picked the name.

![What to click](https://i.gyazo.com/b749bc0e59dc15e2f91f36ef3225f436.png)

Now you are on your application's setting page. Click Bot on the side. 

![What to click](https://i.gyazo.com/db62b68cf165fe00cee73372245e35f4.png)

At the top right, click Add Bot.

![What to click](https://i.gyazo.com/6a9f92e47cedebc803ab886a68807bd4.png)

Then click Yes, do it. 

![What to click](https://i.gyazo.com/2bb4da3f0e990fa3e0471792076e0e40.png)

You now have a bot account! Now make sure you **disable** Public Bot so only you can add the bot to a server.

![Example](https://i.gyazo.com/f18e30f510204a91f8f36b72553b749a.png)

The next step you have to do is copy the token. To do this, click Copy under Click to Reveal Token.

Please note that by sharing this with qbot, you are giving the qbot code full access to the bot account you just created. Never share your token with anyone! It gives them full access to your bot account. 

![What to click](https://i.gyazo.com/a6f0d065d94470b965b7e36fc4eb144f.png)

### 🏷️ 3. What is the Discord bot prefix?
What do you want to be the prefix for your commands? It can be anything.
### 🍪 4. What is the Roblox bot cookie?
To find this, you need to create a bot account at https://roblox.com and give it a rank that can manage roles in your group. Then, right click anywhere and click Inspect Element or Inspect. At the top of the code that popped u you will see some tabs like Elements and Console. For this, you will need to go to Application. If you don't see it, click the >> and then Application. Then, on the left side of the Inspect Element popup, click the arrow by Cookies. Then, select https://web.roblox.com - you will then see some information. Next, copy the value of .ROBLOSECURITY.

Please note that by sharing this with qbot, you are giving the qbot code full access to the bot account you just created. Next, do not log out of Roblox. Simply close the tab. Once you start qbot, you will be automatically logged out of the bot account. Never share your cookie with anyone! It gives them full access to your bot account.

### 🍭 5. What is the Roblox group ID?
To find this, go to your group page and copy the small string of numbers in the link.
### 🔢 6. What is the Roblox maximum rank number?
What do you want the maximum rank number that qbot can rank to, to be? It can't be above the Roblox bot's rank number.
### 📜 7. What is the Discord log channel ID?
If you don't want a log channel, type "false". Otherwise, follow the following instructions to set a log channel.  
To do this you will need to first enable Developer Mode if it isn't already by first going into User Settings.

![How to do that](https://i.gyazo.com/29406bfb9a428854639d53f002994901.png)

Then go to Appearance on the left sidebar.

![What to click](https://i.gyazo.com/6562a46e4197ea4964af2f994345dd15.png)

Next, enable "Developer Mode" at the bottom.

![What to click](https://i.gyazo.com/b8d0de9060355795217428558bd3a6c3.png)

Next, exit out of settings right click on the channel you'd like qbot to log ranking actions in and click Copy ID.

![What to click](https://i.gyazo.com/185225fded6e3a7eeba6936c08ebc46f.png)
### 📣 8. What is the Discord shout channel ID?
Follow the same instructions as the previous step "What is the Discord log channel ID?", but instead of right clicking the ranking log channel, right click the channel you'd like qbot to log shout messages in.

## 🚪 Invite your bot.
Inviting the bot is easy. Just head back to the application page on https://discordapp.com/developers and click OAuth2 on the side. 

![What to click](https://i.gyazo.com/e043e1c5049226c972960c5bb299c399.png)

Then, if you scroll down you will see Scopes and a ton of check boxes. Check the "bot" box so there is a check mark in the box.

![What to click](https://i.gyazo.com/3ada0791a75b28ed02336db0c04cc58c.png)

Then scroll down to "Bot Permissions" and select the permissions you would like the bot to have. Note that if you don't give the bot the "Administrator" permission, you will need to make sure the bot has access to the channel that it has to respond to commands in.

![Example](https://i.gyazo.com/d4ad6d95a2e25709df74bfdbc58df8ca.png)

Next, you can look at the bottom of scopes and head to the link it shows to invite the bot.

![Example](https://i.gyazo.com/f6b1136836d4c87005f802e65dda5e3e.png)

Once you head to that link, you will be prompted to choose what Discord server you would like to add your bot to.

![What to click](https://i.gyazo.com/7b7e2551a01c01f950880ba23c37d809.png)

Click "Continue" once you choose the server:

![What to click](https://i.gyazo.com/6c1ac2abd4fb13e02b644a887cab2bd0.png)

Confirm the permissions you are giving the bot and click "Authorize" to add the bot to your server.

![What to click](https://i.gyazo.com/fe8a80f1a07c5b9b2fe1ee0e977fc26b.png)

The bot is now in your server!

## 🌅 Launch the bot
The bot should have automatically started through Glitch, but it will go offline soon if you don't do the next step.

## 🛏️ Setting up UptimeRobot
To set up UptimeRobot, head to [https://uptimerobot.com/](https://uptimerobot.com/) and create an account or sign in. Then head to the dashboard. Select "Add New Monitor" at the top left and set "Monitor Type" to "HTTP(s)". You can set the "Friendly Name" to anything, although to be more organized, we recommend setting it to your bot's name.

Set the "URL (or IP)" to this: `https://PROJECT_NAME.glitch.me` and replace `PROJECT_NAME` with your Glitch project's name.

On the right, under "Select Alert Contacts To Notify", you can choose a way for UptimeRobot to notify you if the bot goes offline. Then, click "Create Monitor".

## 🎉 Congratulations! qbot has been setup!
Congratulations! You just set up an instance of qbot for yourself. Now, go test it out! If you encounter any issues, please do not hesitate to join our support server and ask for support. We will be happy to help you resolve the issue.  
Support Server: https://discord.gg/5T3Ed83

## 🎮 Optional: Change your bot's activity.
You can change your bot's activity by editing the `bot-status.json` file. First replace the `false` to `true` on the second line to enable the activity feature under the `activity` option. Then you can replace the `PLAYING` on the third line under the `activitytype` option to either `PLAYING`, `STREAMING`, `LISTENING`, or `WATCHING`. Then change the `Roblox` on the fourth line under the `activitytext` option to the activity text (playing ...). Finally, (only if you set `activitytype` to `STREAMING`) change the `https://twitch.tv/roblox` on the fifth line under the `activityurl` option to the URL of the Twitch stream.

## 📚 Thanks for reading!
While you are at it, please subscribe to my Youtube channel. If you need any help with qbot, feel free to join my Discord server.   
Discord: https://discord.gg/fwPFs9g   
Youtube: https://www.youtube.com/c/Lengo   
If you need any help, there are a ton of helpful people on my Discord that can help you out.
