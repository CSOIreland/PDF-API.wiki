1. To publish the Chrome driver to an environment, i.e. test, production etc.

   You will need to add the PublishChromeDriver tag i.e.

   ``<PublishChromeDriver>true</PublishChromeDriver> ``

   in .csproj file as shown below:

   `<PropertyGroup>`
      `<PublishChromeDriver>true</PublishChromeDriver>`
   `</PropertyGroup>`

   This will publish the chrome driver when publishing the project.

2. You will also need to install Google Chrome version 95.0.4638.0 in the deployment server.
   If a different version is installed you will need to uninstall it using the Control Panel. 
   
   You will need to install version 95.0.4638.69 
   To install download from here: https://chromium.cypress.io/win64/stable/95.0.4638.69
   This will download the zip file Win_x64_920037_chrome-win.zip.

   On the server to be installed create the directory C:\Program Files\Google\Chrome\Application, if it doesn't exist already.
   If it exists already and there are files and directories in the directory remove them.
   Open the Win_x64_920037_chrome-win.zip file and copy the contents of the chrome-win directory to 
   C:\Program Files\Google\Chrome\Application.

   To test double click on chrome in the C:\Program Files\Google\Chrome\Application directory. This should open Google Chrome.
   On the top right of the page right click on the ellipsis icon and click on the About Chromium menu item.
   This will display the Google Chrome version which should be Version 95.0.4638.0 (Developer Build) (64-bit).
