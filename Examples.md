So simple that even your grandma could do it! :)

### Get Page Text
```java
// Gets the text of the main page and prints it.
Wiki wiki = new Wiki("en.wikipedia.org");
System.out.println(wiki.getPageText("Main Page"));
```

### Login
```java
// Logs in to the English Wikipedia (you must have an account for this to work).
Wiki wiki = new Wiki("en.wikipedia.org");
boolean success = wiki.login("<YOUR_USERNAME>", "<YOUR_PASSWORD>");

if(success)
  System.out.printf("Login as %s was successful!\n", wiki.conf.uname);
```

### Edit
```java
// Test edits Wikipedia:Sandbox.
Wiki wiki = new Wiki("en.wikipedia.org");
boolean success = wiki.edit("Wikipedia:Sandbox", "Some test text", "Edit Summary");

if(success)
  System.out.println("Success!");
```

### Get Page Author
```java
// Gets the author of the Main Page and prints it
Wiki wiki = new Wiki("en.wikipedia.org");
System.out.println(wiki.getPageCreator("Main page"));
```

### Upload a file
```java
// Uploads a file.  You must have an account for this to work
Wiki wiki = new Wiki("<YOUR_USERNAME>", "<YOUR_PASSWORD>", "en.wikipedia.org");
boolean success = wiki.upload(Paths.get("<PATH_TO_YOUR_TEST_FILE>"), "<TITLE_TO_UPLOAD_FILE_TO>", "This is a test", "test summary");

if(success)
  System.out.println("Success!");
```

### Get categories of a page
```java
// Gets the categories on the Main Page and prints them
Wiki wiki = new Wiki("en.wikipedia.org");
ArrayList<String> l = wiki.getCategoriesOnPage("Main Page");

System.out.println(l);
```

### Get the links on a page
```java
// Gets all wiki-links on a page (GitHub) and prints them
Wiki wiki = new Wiki("en.wikipedia.org");
ArrayList<String> l = wiki.getLinksOnPage("GitHub");

System.out.println(l);
```

### Get links pointing to a page
```java
// Gets all wiki-links pointing to the the Stack Overflow page and prints them
Wiki wiki = new Wiki("en.wikipedia.org");
ArrayList<String> l = wiki.whatLinksHere("Stack Overflow");

System.out.println(l);
```

### Check if one page exists
```java
// Check if a page (GitHub) exists and print true/false.
Wiki wiki = new Wiki("en.wikipedia.org");
boolean result = wiki.exists("GitHub");

System.out.println(result);
```

### Check if multiple pages exist
```java
// Uses an efficient multi-query to check if the following pages exist, and then prints the ones that do.
Wiki wiki = new Wiki("en.wikipedia.org");
ArrayList<String> l = MQuery.exists(wiki, true, FL.toSAL("Stack Overflow", "BlahBlahBlahDoesNotExist", "Main Page"));

System.out.println(l);
```

### Gets the first paragraph of a page
```java
// Gets the first paragraph of the Stack Overflow page and prints it.
Wiki wiki = new Wiki("en.wikipedia.org");
System.out.println(wiki.getTextExtract("Stack Overflow"));
```

### Get 5 random articles
```java
// Gets 5 random articles (main namespace) on Wikipedia and print the result.
Wiki wiki = new Wiki("en.wikipedia.org");
System.out.println(wiki.getRandomPages(5, NS.MAIN));
```