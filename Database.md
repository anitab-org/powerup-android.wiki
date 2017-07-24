
## DATABASE

The app will comprise of three tables:
* Question Table
* Answer Table
* Points Table

### Question Table Attributes
1. QId: An Id unique to questions 
2. ScenarioID: Id of the scenario
3. QDes: Description of the question

### Answer Table Attributes

1.    AId: An Id unique to answers
2.    ADes: Answer Descriptions (Options: Eg "I am down")
3.    QId: Foreign Key to Question Table
4.    NextQId: Id of next question if this answer is selected
5.    Points: Points earned on selecting the answer
6.    Strength: Relative integer value(positive/negative) which would be added to Global Strength value.
7.    Invisibility: Relative integer value(positive/negative) which would be added to Global Invisibility value.
8.    Healing: Relative integer value(positive/negative) which would be added to Global Healing value.
9.    Telepathy: Relative integer value(positive/negative) which would be added to Global Telepathy value.

If there are multiple options (ie multiple tuples for a particular QId in Answer Table) allow the user to select, else display the response (using ADes) and then the next question (using NextQId)

![](http://1.bp.blogspot.com/-K-UPbeWWx9E/VWrprRKWGLI/AAAAAAAAGQw/QXpEWMQ2294/s1600/flashlight.png)

### Points Table Attributes
 This table would contain only two entries ie before entering the scenario and one after the scenario

1.    Id: Id for the points
2.    Strength: Int Strength Global value
3.    Invisibility: Int Invisibility Global Value
4.    Healing: Int Global Int Value
5.    Telepathy: Int Global Telepathy Value

![Class Diagram](http://4.bp.blogspot.com/-9WdhsX-sYnk/VWsWqTZa-4I/AAAAAAAAGRA/Lc9R-CiXaXI/s1600/class_diagram.png)

