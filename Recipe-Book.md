## Login
Log in to the [English Wikipedia](https://en.wikipedia.org/wiki/Main_Page), and determine if the login was successful.

```java
Wiki wiki = new Wiki("en.wikipedia.org");
boolean success = wiki.login("Username", "Password");

if(success)
  System.out.printf("Login as %s was successful!\n", wiki.conf.uname);
```

## Edit
Try editing the [sandbox](https://en.wikipedia.org/wiki/Wikipedia:Sandbox), and then determine if the edit was successful.

```java
boolean success = wiki.edit("Wikipedia:Sandbox", "Some test text", "Edit Summary");
if(success)
  System.out.println("Success!");
```

## Get Page Author
Gets the author of `Main page`
```java
Wiki wiki = new Wiki("en.wikipedia.org");
String author = wiki.getRevisions("Main page", 1, true, null, null).get(0).user;
System.out.println(author);
```

## Upload a file
Gets the author of `Main page`
```java
Wiki wiki = new Wiki("Username", "Password", "en.wikipedia.org");
wiki.upload(Paths.get("Test.jpg"), "Test.jpg", "This is a test", "test summary");
```