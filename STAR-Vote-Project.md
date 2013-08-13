The STAR-Vote program is the concurrent operation of four separate executable programs, A Supervisor, Votebox,  Tap, and Ballot Scanner, which communicate with one and other in a local area network through Auditorium and publish votes to an online web site serving as a "bulletin board".

### The Supervisor
The supervisor is designed to be the poll worker's access to the rest of the VoteBox? network. It shows a list of all known machines on the network and their statuses, along with controls to open or close the polls, and authorize voters.

When the supervisor initially starts up, it attempts to connect to an Auditorium network if one exists. This is done using the discovery protocol, and requires all machines to be on the same subnet. If it finds any machines, it then broadcasts its own status so that other machines on the network can figure out what this new machine is. Once connected, a supervisor can then be activated, and then all of the above controls become available. If the supervisor does not find any machines on the network, it simply waits until another machine attempts to connect to it.

The supervisor is designed in the classic MVC pattern, where the controller serves as the entry point into the program and simply instantiates the model and view. See the respective subsections for more details.

### The Tap
The Tap sits on the Auditorium network awaiting a polls closed message. Once the message is sent the Tap performs its duties as a data diode sending the challenged ballots and the ballot IDs of the committed ballots up to the web server allowing voters to confirm their vote. 