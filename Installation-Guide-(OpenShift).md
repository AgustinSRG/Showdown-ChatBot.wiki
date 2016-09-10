

If you have an account in [OpenShift](https://openshift.redhat.com/), you can create an application for your Pokemon Showdown Bot.

**Note:** Many of OpenShift IPs provided for free gears are banned or locked in [Main Pokemon Showdown Server](play.pokemonshowdown.com), so it is not recommended if you want to use the bot in the main server except you have an OpenShift premium account.

To create a Showdown ChatBot application follow the following steps:
 1. Create a [new application](https://openshift.redhat.com/app/console/application_type/), choose the type [NodeJs (Latest)](https://openshift.redhat.com/app/console/application_type/quickstart!243)
 2. In the text fields *Public URL*, choose the name of your application and your domain
 3. In the text fields *Source Code*, put the url `https://github.com/asanrom/Showdown-ChatBot.git` in the first field and `master` in the second field
 4. Press `Create Application` and your Showdown-ChatBot application will be created
 5. Check your application (you can access it in your [applications list](https://openshift.redhat.com/app/console/applications)) and go to your application url (example: `example-mydomain.rhcloud.com`)
 6. Login with `User: admin` and `Password: admin`, then **change your password** or create a new account in `Users` option, give root permission to that account, login with that account and remove the original `admin` account
 7. Go to `Admin` option, change the field `Current Server Url` to your *application url* and check the option `Check this option if you are using a proxy for your application.` because Openshift uses a halfway proxy.
 8. Configure the other options for your bot.

**Note:** OpenShift free gears enter the IDLE status if you do not visit the *application url* at least once every 24 hours. You can use [Uptime Robot](https://uptimerobot.com/) or similars to avoid the IDLE status.