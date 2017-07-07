In order to install Showdown ChatBot in a GNU/Linux O.S. follow the following steps:
 1. Make sure you have installed [NodeJs](http://nodejs.org/) and [Git](https://git-scm.com/)
 2. Clone Showdown-ChatBot repository using the command:
```
git clone https://github.com/asanrom/Showdown-ChatBot.git Showdown-ChatBot
```
 3. Use `cd Showdown-ChatBot` to enter Showdown-ChatBot folder
 4. Install dependencies using the command:
```
npm install
```
 5. In order to start Showdown-ChatBot, run the command:
```
npm start
```
If you want to stop it, you can do `Ctrl + C`

 6. Open your web browser and go to `http://localhost:8080`, your bot's control panel
 7. Login with `User: admin` and `Password: admin`, then **change your password** or create a new account in `Users` option, give root permission to that account, login with that account and remove the original `admin` account