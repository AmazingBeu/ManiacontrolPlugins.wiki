Go on https://console.cloud.google.com/ and accept the "Terms of Services"

Go to API & Services

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Dashboard.png)

Create a new project

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Create%20Project.png)

Next go to "OAuth consent screen" and create an "External" type screen.

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/OAuth%20consent%20screen%20part%201.png)

In this page, add an app name and your account in "User support email". This information may be accessible to server admins.

And at the end of this page, add an email address. This information will be used by Google in case of changes to the API.

On the next page, you need to add a new scope. Search for Google Sheet and choose the scope `.../auth/spreadsheets`

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Oauth%20consent%20screen%20scope.png)

Then you can define test users.
Your application will be in test mode by default and will therefore require each email address to be added to this list. You can leave it blank and switch the application to production mode later.

Then click on Librairy, add Google Sheet, go to Credentials, click on "Create Credentials" and choose "OAuth Client ID".

In the list of application types, choose "TVs and Limited Input Devices", and define a name.

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Create%20Credential.png)

After that, you should have the Client ID and the Client Secret, note them, you will need to use them to configure the plugin.

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Credentials.png)


Next, you will need the speadsheet ID. This must be done by someone with full rights to the Gsheet. When you are on the Spreadsheet, copy the ID from the URL

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Spreadsheet%20ID.png)

Then in the game, in the plugin settings, you will have to fill in the information.

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Plugin%20Config.png)

Then type the command `//matchgsheet step1`, open the link in the command and enter the code

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Step1%20chat.png)

Follow the steps. If you get an error because the application is not verified, you will have to click on advanced and then continue at the bottom.

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Connect%20a%20device.png)
![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Unverified%20App.png)

When you have finished, you should see a message like this:

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Device%20connected.png)

After that, all you have to do is type the command `//matchgsheet step2` to validate the connection. You can then type the command `//matchgsheet check` to verify that Maniacontrol has access to the Spreadsheet

![](https://github.com/AmazingBeu/ManiacontrolPlugins/raw/master/docs/MatchManagerGSheet/Sheet%20Result.png)
