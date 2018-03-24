# welcome devs!
**ATTENTION!!**  
_Github wiki will not allow new tab or new window links,_  
_so **use Ctrl + Click to open links in a new tab!**_  
now then, let's not waste time with banter. on with the show...
## the (recommended) dev environment
currently we are using windows for development. setup for development on linux soon. mac may be relatively the same as linux?  
_note: we are deploying to linux for staging and (when we are ready to release a public test build) linux for production._  

**Base requirements:**
* Windows 7, 8 or 10
* [JDK8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) aka **Java SE Development Kit 8u161** _required to use the Netbeans IDE_
* [WAMP](http://www.wampserver.com/en/)
* [Netbeans](https://netbeans.org/downloads/)
* [Composer](https://getcomposer.org/download/)
* [Git](https://git-scm.com/downloads) **OR** [Github Desktop](https://desktop.github.com/) _**note: we use git bash almost exclusively_

### environment setup
most setup is pretty straightforward but there can be a few stumbling blocks. devs, both new and veteran, should update the wiki to reflect troubleshooting and issues involved in all aspects of development.  
**installing java**  
if have not installed java yet, make sure you get the correct version of the java se dev kit (x86 for Windows 32bit and x64 for Windows 64bit.) if you are unsure of your Windows version, try [this](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64). use the link provided in base requirements to go to the java download page.  
if you want check to see if you have java already installed and if it is the current version. open a cmd or ps window and type  
`java -version`  
and if java is installed you should get something like this in return  
```
java version "1.8.0_161"  
Java(TM) SE Runtime Environment (build 1.8.0_161-b12)  
Java HotSpot(TM) 64-Bit Server VM (build 25.161-b12, mixed mode)
```  
_if_: you are sure you have installed java _and_: you don't get this information; the version is lower than 1.8; or you get an error; _then_ you need to set your environment variables like [this](https://www.java.com/en/download/help/path.xml).  
**installing WAMP**  

