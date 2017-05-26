Welcome to the user-interface-for-postgresql wiki!

The objective of this project is to design a database and user interface application for a specific scenario. The scenario is described below:

_We want to build a database to track results at university swimming meets. Each meet is hosted by a university or another organization (e.g., Arena Pro Swim Series or NCAA Championship) and has a collection of university teams participating. A meet is named (e.g., Rice University Invitational), and it happens over a range of dates. A meet consists of a collection of events (e.g., women's 100 meter Butterfly). Each event can have multiple heats to narrow the competition to the event's final heat. There is a standard way to determine which swimmers are in which heat, including which swimmers move on from a heat to another, but that is outside the scope of ERD. _

_Each named individual can compete in any combination of events at each meet, except that each event is single-gender. However, swimmers tend to specialize in certain distances or strokes. What we really care about are the resulting elapsed times and rankings for each race._

_Only certain distances (e.g., 100 meters) and strokes (e.g., Butterfly) are used in competitive swimming. While not all meets have the same set of events, we want to disallow a meet from using a non-standard distance or stroke, or simply improper data being entered. Although a misnomer, we'll consider medley swimming to be a single stroke, although it's really the use of Butterfly, Backstroke, Breaststroke, and Freestyle, in succession. Freestyle itself is a misnomer, as it really means any stroke other than those other three. An overall winning university team is determined from the rankings of its swimmers in the various events._
 
_In addition to the previous requirements, we also want to keep track of relay races (e.g., 4-by-100 meters Butterfly). Relay races consist of four equal-length segments, with four different swimmers of the same team. Some relays use the same stroke in all segments, while some use each of the four standard strokes. While it’s the overall relay time is what is important for the meet, we also want to record the individual swimmers’ times. Otherwise, relay races are like individual races. They have heats, and they count towards the overall winning team._

***

To do this we will follow the following steps:

1. Represent the problem with a ER diagram.
2. Determine appropriate tables the need to be declared for ER diagram implementation.
3. Declare functions for table declaration 
4. Write python code for user interface

***

There are two main files written:

**application file (.py):** 
This file supports a basic user interface for taking input from the user, processing user input and calling appropriate sql functions based on options selected by the user. It also handles input error checking and sql injection attacks. 

The user input can either be taken from the user manually or via a user-provided file in the client's file system. 
The data is added into the database with appropriate string processing and sql function calls.

The user can also enter data manually once a user-provided file is loaded into the database. This data will be concatenated to the one that already exists. In case of duplication, some of the data in the database will be overwritten. Note that the user cannot overwrite all attributes.

**sql file:**

the sql file contains all the sql function definition. The functions are for performing CRUD operations and for processing data in the sql table and providing a processed table for displaying to the user. Any existing function with 
the same name and function arguments will be overwritten.