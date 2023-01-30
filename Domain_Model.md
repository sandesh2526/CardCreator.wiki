### Column.java

The column have id, name attributes & getters and setters associated with them. The id is set by the class creating the column.

### User.java

User have first name, last name, email, id and getters and setters associated with them. Also it have a getFullName() method which returns full name of user.

### Card.java

Card have title, description, id, a user to whom the card is to be assigned (assignee) and the user who created the card (creator) also as usual we have getters and setters for all attributes. We have a method moveTo(Column col) which moves the card to specified column.

### RuntimeConsole.java

This method is created to create the basic command line application of java using above entities. It have following methods: 
void run()
It have run() method which will start execution of the whole command line and it will ask you to first to create a user using the underlying enterUser() method which is assigned to the currentUser variable and then you can choose the options like creating cards or showing the created cards or Exiting from the program. 

void createCard(User currentUser)
This method creates the card and uses the enterUser() method to create a user, save it in the user repository and returns it, then we assign the card to the assignee. 

void showCards()
Fetches the cards from cardRepository and prints it on the screen. 

### App.java
Creates object of the RuntimeConsole and calls the run() method. 
