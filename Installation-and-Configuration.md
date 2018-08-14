For Angular 
==============
1. Go to path "https://github.com/Priyaranjan1993/WebDev-Project" and clone the repository using the git clone command into your local workspace.

2. After getting it cloned, go to package.json and ensure "start" is pointed to "ng serve --proxy-config proxy.config.json".

3. Use the command "npm start" to start the server.

For Java
========
1. Go to path "https://github.com/Priyaranjan1993/Webdev-Project-Server" and clone the repository using the git clone command into your local workspace.

2. Import the project in eclipse and right click on the project. Go to "Run as -> Run Configuration -> Java Application -> <Project Name> -> Environment"

3.Set up 6 environment variables
   a. DBHOSTNAME
   b. DBPASSWORD
   c. DBSCHEMA
   d. DBUSERNAME
   e. MAIL
   f. PASSWORD

4. After doing that, it's time to update the maven dependencies. Right click on the project -> Maven -> Update Project.

5. After the update is done, run the configuration file that we created earlier by simply pressing the green run button on that config file.

That go to browser and type "http://localhost:4200" to run the entire application.
