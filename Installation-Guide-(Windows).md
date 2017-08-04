In order to install Showdown ChatBot in a Windows O.S. follow the following steps:
 1. Make sure you have installed [NodeJs](http://nodejs.org/), version 4 or newer.
 2. Downoad the lastest release of Showdown-ChatBot: [https://github.com/asanrom/Showdown-ChatBot/releases](https://github.com/asanrom/Showdown-ChatBot/releases) and uncompress it
 3. Open the file `runcmd.bat`, it will open a terminal where you can type commands.
 4. Install dependencies using the command:
```
npm install
```
 5. In order to run Showdown-ChatBot, use the command:
```
npm start
```
If you want to stop it you can do `Ctrl + C`

 6. Open your web browser and go to `http://localhost:8080`, your bot's control panel.
 7. Login with `User: admin` and `Password: admin`, then **change your password** or create a new account in `Users` option, give root permission to that account, login with that account and remove the original `admin` account