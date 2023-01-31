#  Database
We are using the java DAO Model to perform the CRUD operations on the database. DAO commonly known as the Data Access Object is basically a simple object of a class which will allow us to access store and retrieve data from the database. We use the methods provided in the DAO class for this purpose. 
There are three different types of the classes which we will use to access the database we have one class to access the Columns stored in the database, one  for User and one for the Cards. So we have created the interfaces as CardRepository, ColumnRepository and the UserRepository which defines the methods which will implemented by the DAO classes.

### CardRepository.java
This interface defines following three methods: 
```
	public void save(Card newCard);
	public List<Card> findByColumn(Column column);
	public List<Card> findByAssignee(User Assignee);
```
The save(Card newCard) method will save newly created card in the database, findByColumn(Column col) will take a input as a column and will return a list of cards associated by that column. findByAssignee(User assignee) will find the columns for the specified user.

### ColumnRepository.java
This interface states following three methods: 
```
	public void save(Column column);
	public Column findByName(String name);
	public Collection<Column> findAllOrderedByPosition();
```
The save(Column col) method will take input as the column and will save it in the database, findByName(String colName) will find the column by given name and if exists will return the column else will return a null value. findAllOrderedByPosition() will return all the columns which are available in the database (this is being used in the command line application only).    

### UserRepository.java	
```
        public void saveOrUpdate(User newUser);
	public User findByEmail(String email);
```
saveOrUpdate(User newUser) will save a new user in the database or update the user in the existing user in the database and we have a findByEmail(String email) method which takes the input as the email id and returns the user if available.