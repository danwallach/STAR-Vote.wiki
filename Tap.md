Written By: Martin Nikoltchev
#Usage
Compiling and running the tap is easily accomplished by building an artifact. In The InteliJ IDEA IDE go to Build -> Build Artifacts... -> Tap

The jar will then be compiled and automatically pull in the /path/to/starvote/STAR-Vote/out/Tap as Tap.jar

With the jar built, you can simply cd to the jar directory and :

$ java -jar Tap.jar [serial number] [report address] [port]

#Introduction

The Tap sits on the Auditorium network awaiting a polls closed message. Once the message is sent the Tap performs its duties as a data diode sending the challenged ballots and the ballot IDs of the committed ballots up to the web server allowing voters to confirm their vote.