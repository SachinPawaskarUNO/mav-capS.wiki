## Contents
1. [[Introduction|https://github.com/SachinPawaskarUNO/mav-capS/wiki/Getting-Started#introduction]]
2. [[System Requirements|https://github.com/SachinPawaskarUNO/mav-capS/wiki/Getting-Started#system-requirements]]
3. [[Setting Up the Development Environment|https://github.com/SachinPawaskarUNO/mav-capS/wiki/Getting-Started#setting-up-the-development-environment]]
4. Setting Up the Testing Environment

## Introduction
This manual prepared by Sepuluh Solutions for CapSphere Services gives a detailed perspective of the technical specifications that were involved in building the web application for CapSphere’s micro financing platform. This manual provides information on specifications for setting up the development environment, specifications for setting up the testing environment, preferred tools and required configurations.<br><br>

## System Requirements
This section explains both the hardware and software requirements that are essential for the seamless function of the web application<br><br>
<u>Operating System:</u><br><br>
**_1. Windows/MAC_**<br>
**_2. 64-bit OS, x86/x64 based processor_**<br>
**_3. 6 GB of installed memory_**<br>
_**4. 50 GB of local disk**_<br>

<u>Open Source Tools and Technologies:</u>
<dl><dt>1. <a href="http://www.wampserver.com/en/">WAMP for Windows</a></dt>
<dd><i>- PHP 5.6</i></dd>
<dd><i>- MySQL 5.7</i></dd>
<dd><i>- PHPMyAdmin 4.6</i></dd>
<dd><i>- Apache 2.4</i></dd>
</dl>

_**2.[ MAMP for MAC](https://www.mamp.info/en/)**_<br>
_**3. [Heroku cloud application hosting platform](https://www.heroku.com/)**_<br>
_**4. [PostgreSQL: Add-on for Heroku](https://www.heroku.com/postgres)**_<br>
_**5. [Git Bash](https://git-scm.com/downloads)**_<br><br>
<u>Dependency Manager:</u><br>
_**[Composer](https://getcomposer.org/)**_<br><br>
<u>MVC Framework:</u><br>
_**[LARAVEL 5.4](https://laravel.com/)**_<br><br>
<u>Source code Management tool:</u><br>
_**[GitHub](https://github.com/)**_<br><br>
<u>Editors:</u><br>
_**1. [Atom](https://atom.io/)**_<br>
_**2. [Sublime text](https://www.sublimetext.com/)**_<br>
_**3. [PHP Storm](https://www.jetbrains.com/phpstorm/)**_<br><br>
<u>Web browser:</u><br>
_**1. [Google Chrome](https://www.google.com/chrome/browser/desktop/index.html?brand=CHBD&gclid=CjwKCAjwzpfHBRA1EiwAdZPVKjjyt34XBuAI7IeiQK_H4Q50EtyYRymy5gVJZX11IUu6YEnznTqXShoC98IQAvD_BwE)**_<br>
_**2. [Firefox](https://www.mozilla.org/en-US/firefox/new/?utm_source=google&utm_medium=paidsearch&utm_campaign=Brand-US-GGL-Exact&utm_term=firefox%20download&utm_content=A144_A203_A006296&gclid=Cj0KEQjwzpfHBRC1iIaL78Ol-eIBEiQAdZPVKkRvH5cExSrByf4zjzN5moK0rAmjCBbyjTgUHD0HVS0aAtfA8P8HAQ&gclsrc=aw.ds)**_<br>
_**3. [Internet Explorer 11](https://www.microsoft.com/en-us/download/Internet-Explorer-11-for-Windows-7-details.aspx)**_<br>
**_4. [Microsoft Edge](https://microsoft-edge.en.softonic.com/)_**<br><br>
<u>Compatibility:</u><br>
_**1. Mobile**_<br>
_**2. Desktop**_<br><br>

## Setting Up the Development Environment
1. **Forking repository on GitHub:**<br>
Github is the primary repository for our source code. It is relatively efficient to update, pull and push from different environments through Git. We have subdivided the development process into two branches: ‘MyWorkInProgress’ and ‘Master’<br><br>
The user can access the repository from the link https://github.com/SachinPawaskarUNO/mav-capS  <br><br>
The development process is subdivided into two branches:
* _MyWorkInProgress-_ This is the working branch and will have the operative, ongoing development code
* _Master-_  This is the branch that will have the finalized version of the code that will be pushed onto the Heroku staging platform automatically

<p align="center">
<img src="https://github.com/SachinPawaskarUNO/mav-capS/blob/MyWorkInProgress/public/images/documentation/github.PNG" alt="github" height="" width="">
</p>

<p>
<img src="https://github.com/SachinPawaskarUNO/mav-capS/blob/MyWorkInProgress/public/images/documentation/github%20page.png" alt="github" height="" width="">
</p>

2. **Managing the editor:**<br>
Our team has established PHP Storm as our standard Integrated Development Environment (IDE). This IDE provides a better repository integration with Git hub. PHP Storm is beneficial in terms of code refactoring, break point debugging and integration with Github for dynamic collaboration of the development code. <br><br>
The user can download this editor by accessing the following link https://www.jetbrains.com/phpstorm/ 

<br><br>



















