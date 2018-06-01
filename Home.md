### Welcome to the JDBC made easy wiki!
Experimental library developed and tested on Oracle database.

This library tries to simplify classic JDBC API.
Features
* named parameters
* annotations for field mapping
* mapping to nested properties
* scalar queries
* auto closing for ResultSet / PreparedStatement / CallableStatement
* LOB handling
* java.time API
* fluent syntax.

### Usage
With the `test/DatabaseUtils.java` you can create a pool connection. Every `newConnection()` sets auto commit to false.
````
DatabaseUtils u = new DatabaseUtils();
Connection c = null;
try
{
   u.createSource("username", "password", "url");
   c = u.newConnection();
   ... some code ...
}
finally
{
   u.closeConnection(c);
}
````
