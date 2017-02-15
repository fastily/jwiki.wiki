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