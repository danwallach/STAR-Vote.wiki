The STAR-Vote program is the concurrent operation of four separate executable programs, A Supervisor, Votebox,  Tap, and Ballot Scanner, opperating with pre-rendered material made by the Prep-Tool and communicating with one and other in a local area network through Auditorium, publish votes to the Web Server serving as an online "bulletin board".

### The Supervisor
The supervisor is designed to be the poll worker's access to the rest of the STAR-Vote network. It shows a list of all known machines on the network and their statuses, along with controls to open or close the polls, and authorize voters.

When the supervisor initially starts up, it attempts to connect to an Auditorium network if one exists. This is done using the discovery protocol, and requires all machines to be on the same subnet. If it finds any machines, it then broadcasts its own status so that other machines on the network can figure out what this new machine is. Once connected, a supervisor can then be activated, and then all of the above controls become available. If the supervisor does not find any machines on the network, it simply waits until another machine attempts to connect to it.

The supervisor is designed in the classic MVC pattern, where the controller serves as the entry point into the program and simply instantiates the model and view.

### The Votebox
The votebox allows the voter to vote by entering a valid authentication pin from the supervisor. The voting process may at any point be over written by the supervisor and invalidated.

The votebox is also designed in the classic MVC pattern, where the controller serves as the entry point into the program and simply instantiates the model and view.

### The Ballot Scanner
The ballot scanner gives the voter the option to either challenge or commit his ballot. If he scans his ballot in the scanner the scanner announces in a BallotScannedAccepted event that the ballot was scanned successfully and is now a commited ballot to be tallied. By not doing the the ballot remains a challenged ballot and is published to the web server

### The Tap
The Tap sits on the Auditorium network awaiting a polls closed message. Once the message is sent the Tap performs its duties as a data diode sending the challenged ballots and the ballot IDs of the committed ballots up to the web server allowing voters to confirm their vote. 

### The Web Server
The Web Server hosts a web site that shows users all challenged ballots, allowing them to insure that their ballots where cast correctly using the ballot ID on their receipt. The site also has a list of committed ballots where the voter may see that his committed ballot was counted through its ballot ID.

### The Prep Tool
The VoteBox Preparation Tool is designed to be used in conjunction with the VoteBox Runtime. Its primary purpose is to allow the user to build a ballot from scratch (or a premade one) and then export it to disk so it can be fed into the VoteBox Runtime. The Preparation Tool is designed to be a full-featured editor, meaning the user can save a ballot, and then reopen and make changes later. With this tool, the user can add, remove, and reorder races, enter candidates and other information in multiple languages, and preview the current race or even the entire ballot.

One goal of developing this tool was to provide a nice, simple interface that would allow a user to enter information in a dynamic and familiar interface, so that the ballots could be created with little headache. However, this could have been (marginally) accomplished by specifying an XML or text file format that the user would have to learn and enter directly: it would not be quite as user friendly, but the need for this tool would have been diminished. In fact, an even larger goal for this tool was to be able to have a ballot format that consists only of images prerendered to disk, with a pair of XML files describing the ballot and the layout (locations of those images). This way, no text is stored anywhere in the ballot definition; since all text is prerendered on the images, only the unique ID's of the components of the ballot and the layout need to be linked. See Yee06 for further description of prerendered ballots.