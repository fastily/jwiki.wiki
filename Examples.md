## GETTING STARTED
1. Clone the [starter pack](https://github.com/fastily/jwiki-starter) with `git clone https://github.com/fastily/jwiki-starter.git`
2. Make changes to `JwikiExample.java` under `src/main/java/jwikistarter/`
3. Run your code with `./gradlew run`

## CONTENTS
- [ACTIONS (change Wiki content)](#actions)
- [QUERIES (read Wiki content)](#queries)
- [MULTI QUERIES (read Wiki content from multiple pages at once)](#multi-queries)

## ACTIONS
### Login
```java
// Logs in to the English Wikipedia (you must have an account for this to work).
wiki.login("<YOUR_USERNAME>", "<YOUR_PASSWORD>")
```

### Edit
```java
// Test edits Wikipedia:Sandbox.
wiki.edit("Wikipedia:Sandbox", "Some test text", "Edit Summary");
```

### Upload a file
```java
// Uploads a file.  You need to have an autoconfirmed/confirmed account and be logged in.
wiki.upload(Paths.get("<PATH_TO_YOUR_TEST_FILE>"), "<TITLE_TO_UPLOAD_FILE_TO>", "This is a test", "test summary");
```


## QUERIES
### Get Page Text
```java
// Gets the text of the main page and prints it.
System.out.println( wiki.getPageText("Main Page") );
```

### Get Page Author
```java
// Gets the author of the Main Page and prints it
System.out.println( wiki.getPageCreator("Main Page") );
```

### Get categories of a page
```java
// Gets the categories on the Main Page and prints them
System.out.println( wiki.getCategoriesOnPage("Main Page") );
```

### Get the links on a page
```java
// Gets all wiki-links on a page (GitHub) and prints them
System.out.println( wiki.getLinksOnPage("GitHub") );
```

### Get links pointing to a page
```java
// Gets all wiki-links pointing to the the Stack Overflow page and prints them
System.out.println( wiki.whatLinksHere("Stack Overflow") );
```

### Check if one page exists
```java
// Check if a page (GitHub) exists and print true/false.
System.out.println( wiki.exists("GitHub") );
```

### Gets the first paragraph of a page
```java
// Gets the first paragraph of the Stack Overflow page and prints it.
System.out.println( wiki.getTextExtract("Stack Overflow") );
```

### Get 5 random articles
```java
// Gets 5 random articles (main namespace) on Wikipedia and print the result.
System.out.println( wiki.getRandomPages(5, NS.MAIN) );
```


## MULTI QUERIES
### Check if multiple pages exist
```java
// Check if the following pages exist, and then prints the ones that do.
System.out.println( MQuery.exists(wiki, true, FL.toSAL("Stack Overflow", "BlahBlahBlahDoesNotExist", "Main Page")) );
```

### Get text of multiple pages at once
```java
// Gets page text of GitHub, Foobar, and Apple Inc.
System.out.println( MQuery.getPageText(wiki, FL.toSAL("GitHub", "Foobar", "Apple Inc.")) );
```