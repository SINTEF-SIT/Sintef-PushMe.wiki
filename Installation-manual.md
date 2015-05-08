# Installation manual
_Disclaimer: This installation manual has been created on the expectations that the user uses a Windows machine. The installation procedure may differ to some extent by the use of other operative system._

## Downloads
These are the necessary applications needed to compile and run the system:<br>
Java SE Development kit: http://www.oracle.com/technetwork/java/javase/downloads/<br>
GitHub: https://windows.github.com<br>
MySQL Installer: https://dev.mysql.com/downloads/installer/<br>
Play Framework 2.2.6: https://www.playframework.com/download

## Java JDK and Runtime
No customizations in the installer is necessary. To install Java JDK and the Runtime application, please follow the on-screen instructions. The Runtime application installs automatically when installing the JDK package. 

## GitHub
No customizations in the installer is necessary. To install GitHub, please follow the on-screen instructions.
To add the repository, start by logging in to the GitHub Desktop application. When you have logged in, choose a directory for your repository. Head over to www.github.com and log in there as well. Go to the project page on GitHub found here: https://github.com/IT2901PhysicalActivity/Sintef-PushMe/. Choose Clone in Desktop to clone the repository and choose a folder to save the repository.

## MySQL
Download the MySQL Installer from the link provided in the Downloads section above. 
Start the installer and agree to the license agreement. Choose the Custom setup type. In the Product selection, choose the following products:
•	MySQL Server - X86/X64 (depending on your OS)<br>
•	MySQL Workbench - X86/X64 (depending on your OS)<br>
•	Connector/J - X86<br>

Click next, and execute the Requirements check. The installation should now be ready to download the necessary components. Do so, let the components install, and go to the configuration page. The settings should be set to default in the first page.

In Accounts and Roles, set a root password for MySQL. Remember this, as we will have to use this soon. 
In Windows Service, click Next, and click Execute in the Apply Server Configuration page. After this, click Next and finish the installation procedure.

When the installation is finished, the MySQL Workbench should start up. Click the Local instance and insert the password created during the installation.
 
Now it is time to create the database. Find the Add schema button in the toolbar. Name the schema pushme and click Apply.

## Play Framework
To install the Play Framework, download the files from Play's webpages and unzip them somewhere on your computer. In our case we will be using C:\play-2.2.6. The system is built on Play Framework 2.2.6, so we recommend using the same version.

Open the Control Panel in Windows and find the System settings. Choose Advanced system settings and click Environment Variables (1). Find Path in the list under System variables and click Edit (2). We need to set two system variables; One for the Play framework and the other for the Java JDK (3). Remember to use a ; between the paths. In our case we will be inserting this: C:\Program Files\Java\jdk1.8.0_45\bin;C:\play-2.2.6; Remember that the Java Runtime path will be different if you have another version installed. 

If you have any trouble setting up the Play framework, we recommend checking the official installation manual on Play's webpages, found here: https://www.playframework.com/documentation/1.2.3/install.



## Configuration and compiling
There is one last configuration we have to do to be able to compile the project files and run the system, and that is to give the project access to the database engine. Considering that the project has been downloaded from GitHub, you should now have a folder called Sintef-PushMe in your GitHut repository. Open the GitHub folder in Explorer and open Sintef-PushMe\PushMe\conf. Here you should find a file called application.conf. Open it in a text editor like Notepad and find db.default.pass="". Inside the brackets, insert the password you set for the root user in the MySQL installation procedure. Save and close the file.

Now it is time to compile the project. Open the Command line. Browse to the where the project is located and write play run to start the compilation and run the Play framework. 

The first time you run the Play framework, it will automatically download necessary files, meaning it might take a little bit longer than it will the next times. If no errors occurred, we should now have our project up and running.

With the project up and running, we will now have to apply some scripts to the database. Be sure to check that you created a database called ‘pushme’ after installing MySQL (check the MySQL installation step above). In your web browser, go to http://localhost:9000. You should now get a message telling you that the "Database ‘pushme’ needs evolution. Click the button Apply this script now! to run the initial database setup. 

We now have an empty database without any data, so we will have to apply some data. Start by opening the MySQL Workbench. 

To be able to run scripts in MySQL, we have to turn off safe update mode. Go to Edit -> Preferences and choose SQL Editor in the menu to the left. Uncheck the "Safe Updates" checkbox and click OK. Go to Startup / Shutdown under Instance to the left in the menu and restart the server.

To run the script on the correct database, double click the ‘pushme’ database in Schemas to the left to make it the default database. 

To add necessary data to the database, open the MySQL Workbench and click File -> Open SQL Script. Browse to \GitHub\Sintef-PushMe\PushMe\Database stuff and open the file physact_insert.sql. Click Execute to run the script.