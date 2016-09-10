If you have an account in [Cloud9](https://c9.io/), you can create a workspace where you can run Showdown-ChatBot.

**Note:** Many of Cloud9 IPs are locked in [Main Pokemon Showdown Server](play.pokemonshowdown.com), so it is not recommended if you want to use the bot in the main server except your bot account is confirmed (global staff or room driver and higher in a plublic room)

In order to create a workspace in Cloud9 for Showdown ChatBot follow the following steps:
 1. Go to [Create a new Workspece](https://c9.io/new) option.
 2. Name your workspece and, in `Clone from Git or Mercurial URL` field, put the url `https://github.com/asanrom/Showdown-ChatBot.git`
 3. Press `Create Workspace`. When created, in a terminal run the command `npm start` to start the bot
 4. In the corner UP - Right, press the `Share` option and copy the `application url` in your web browser
 5. Login with `User: admin` and `Password: admin`, then **change your password** or create a new account in `Users` option, give root permission to that account, login with that account and remove the original `admin` account
 6. Go to `Admin` option, change the field `Current Server Url` to your *application url* and check the option `Check this option if you are using a proxy for your application.` because Cloud9 uses a proxy.
 7. Configure the other options for your bot.

**Note:** Cloud9 free workspaces only have 2 hours of autonomy (if you left the workspece, after 2 hours all processes will be killed), so be awae you cannot host your bot 24 hours except you have a premium account.