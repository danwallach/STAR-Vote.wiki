The STAR-Vote program is the concurrent operation of four separate executable programs, A Supervisor, Votebox,  Tap, and Ballot Scanner, opperating with pre-rendered material made by the Prep-Tool and communicating with one and other in a local area network through Auditorium, publish votes to the Web Server serving as an online "bulletin board".

### Supervisor
The [supervisor](https://github.com/mdb92nc/STAR-Vote/wiki/Supervisor) is designed to be the poll worker's access to the rest of the STAR-Vote network. It shows a list of all known machines on the network and their statuses, along with controls to open or close the polls, and authorize voters.

### Votebox
The votebox allows the voter to vote by entering a valid authentication pin from the supervisor. The voting process may at any point be over written by the supervisor and invalidated.

### Ballot Scanner
The ballot scanner gives the voter the option to either challenge or commit his ballot. If he scans his ballot in the scanner the scanner announces in a BallotScannedAccepted event that the ballot was scanned successfully and is now a commited ballot to be tallied. By not doing the the ballot remains a challenged ballot and is published to the web server

### Tap
The Tap sits on the Auditorium network awaiting a polls closed message. Once the message is sent the Tap performs its duties as a data diode sending the challenged ballots and the ballot IDs of the committed ballots up to the web server allowing voters to confirm their vote. 

### Web Server
The Web Server hosts a web site that shows users all challenged ballots, allowing them to insure that their ballots where cast correctly using the ballot ID on their receipt. The site also has a list of committed ballots where the voter may see that his committed ballot was counted through its ballot ID.

### Prep Tool
The The VoteBox Preparation Tool is designed to be used in conjunction with the VoteBox Runtime. Its primary purpose is to allow the user to build a ballot from scratch (or a premade one) and then export it to disk so it can be fed into the VoteBox Runtime. The Preparation Tool is designed to be a full-featured editor, meaning the user can save a ballot, and then reopen and make changes later. With this tool, the user can add, remove, and reorder races, enter candidates and other information in multiple languages, and preview the current race or even the entire ballot.

### Auditorium
Auditorium is the application-level network protocol that STAR-Vote machines use to communicate. It runs on every machine, managing a list of machines on the network so that if any machine stops working correctly the remaining STAR-Vote machines may continue to run properly.