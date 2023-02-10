## Core
this directory contains [[core|core]] files of framework. you do not need to modify files in this unless you want to contribute to framework or modify the framework itself to fit your needs.
<br/><br/>
:warning: **warning:** modification of these files can cause framework to stop working.

## Controllers
this directory contains controllers of your bot. In an standard bot each controller is responsible to handle request to a specific route (bot menu). controllers may inherit Controller super class from core to implement some default methods. see [[controllers|controllers]] for further information.

## Models
TelBots uses models to connect to database. you can learn more about them in [[models|models]] page

## Example
Example folder contains an implementation of a very simple bot to test your setup. To have a better understanding see:
* [[engin.php|engin.php]]
* [[config.php|config.php]]