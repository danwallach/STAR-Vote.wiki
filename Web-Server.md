Written By: Martin Nikoltchev

Usage

The web server simply be be run by installing the [play framework](http://www.playframework.com/) and after navigating into the project directory running :

$ play start

#Introduction 
The Web Server hosts a web site that shows users all challenged ballots, allowing them to insure that their ballots where cast correctly using the ballot ID on their receipt. The site also has a list of committed ballots where the voter may see that his committed ballot was counted through its ballot ID.

The server was written using the play framework which allowed us to use a combination of Java, Scala, HTML, CSS, and JavaScript. Documentation and tutorials for the framework may be found [here](http://www.playframework.com/documentation/2.1.x/Home).

#Versioning
We have found that new versions of play are often incompatible with older versions due to a few configuration files, this can easily be fixed if one is using our code with a future version of play through [this](http://www.playframework.com/documentation/2.1.x/Migration) tutorial (or a more recent version of the tutorial which may be released on the Play website at a future date for the latest version of the framework.

#Model View Controller

##Model
