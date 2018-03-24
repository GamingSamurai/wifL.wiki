# welcome devs!
**ATTENTION!!**  
_Github wiki will not allow new tab or new window links,_  
_so **use Ctrl + Click to open links in a new tab!**_  

now then, let's not waste time with banter. on with the show...  

**common terms and abbreviations**  
**ps** - Powershell for Windows  
**cmd** - Command Prompt for Windows  
**app** - Application  
**dev** - Development or Developer  
**prod** - Production  
**repo** - Repository or Code Repository  
## the (recommended) dev environment
currently we are using windows for development. setup for development on linux soon. mac may be relatively the same as linux?  
_note: we are deploying to linux for staging and (when we are ready to release a public test build) linux for production._  

**Base requirements:**
* Windows 7, 8 or 10
* [JDK8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) aka **Java SE Development Kit 8u161** _required to use the Netbeans IDE_
* [Git](https://git-scm.com/downloads) **OR** [Github Desktop](https://desktop.github.com/) _**note: we use git bash almost exclusively_
* [WAMP](http://www.wampserver.com/en/)
* [Netbeans](https://netbeans.org/downloads/)
* [Composer](https://getcomposer.org/download/)

### environment setup
most setup is pretty straightforward but there can be a few stumbling blocks. devs, both new and veteran, should update the wiki to reflect troubleshooting and issues involved in all aspects of development.  

**install and verify Java**  
if have not installed Java, make sure you get the correct version of the Java SE Dev Kit (x86 for Windows 32bit and x64 for Windows 64bit.) if you are unsure of your Windows version, try [this](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64). use the link provided in the base requirements section at the top of this page to go to the Java downloads.  
if you want check to see if you have Java already installed and if it is the current version, open a cmd or ps window and type  
`java -version`  
and if Java is installed you should get something like this in return  
```
java version "1.8.0_161"  
Java(TM) SE Runtime Environment (build 1.8.0_161-b12)  
Java HotSpot(TM) 64-Bit Server VM (build 25.161-b12, mixed mode)
```  
if you are sure you have installed Java  
and you don't get this information    
or you get an error  
then you need to set your environment variables like [this](https://www.java.com/en/download/help/path.xml).  

**install WAMP**  
installing WAMP is pretty straightforward, but you may run into an issue when you run WAMP. if the WAMP icon in the system tray is orange and reporting 2 of 3 services started, then you likely need to either stop IIS or rebind the default web port for WAMP. you probably don't want to remove IIS entirely as you might be currently using it or have need for it in the future. i personally prefer to temporarily stop IIS by opening ps or cmd prompt as admin and typing  
`iisreset /stop`  
to stop it or  
`iisreset /start`  
to start it back up again. be aware that after any shutdown or reboot, iis will start again automatically with Windows and you will have to run the command again to stop it before you can use WAMP.  
for other issues, you can start troubleshooting [here](http://forum.wampserver.com/read.php?2,134915).  

**clone the code**  
time to clone the code repo. using whichever flavor of git you like, clone the repo from Github into your preferred project directory. open a git prompt and type  
`git clone git@github.com:GamingSamurai/wifL.git`  
now set up a dev and staging branch by typing  
`git branch staging`  
followed by  
`git branch dev`  
now to get the latest from the staging server. first we add a new repo where [repo_url] and [user_name] correspond to the appropriate information provided by the project lead.  
```
git remote add staging ssh://[user_name]@[repo_url]/path/to/repo
git checkout staging
git pull staging staging
```  
your lead and/or server admin may require that you provide a public key for ssh access to the staging server. if so, you can follow the instructions [here]() to create a public/private key pair and then provide the public key to the lead or server admin.  
now lets move to the dev branch for local development.  
`git checkout dev`  
you should now be on your own local dev branch. to check your branch at any time, just type  
`git status`  
and you will be provided with your current branch as well as plenty of other info. if you would like to become more familiar with git you can find documentation and tutorials [here](https://git-scm.com/doc). Also, Google.  

**install and configure Netbeans**  
using the link in the base requirements section above, you can download and run the Netbeans installer. You can follow the prompts and should be able to use mostly default settings. once it is up and running, make sure you have the PHP plugin by going to Tools >> Plugins and selecting the "Installed" tab and looking for "PHP" in the list on the left. If it is not listed, then go to the "Available" tab and search for "PHP". Select the option that is just "PHP" and then click the Install button under the list.  
now go to the File menu and choose "New Project". in the window that comes up, choose PHP from the list on the left and on the right choose "PHP Application with Existing Sources" then click the Next button at the bottom. In the next window, click the Browse button next to the Sources Folder input field and navigate to your wifL repo. enter a project name, choose "PHP 5.6" for PHP Version and then click the Finish button at the bottom.  
