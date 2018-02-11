To use these examples, create `JwikiExample.java`

```java
import fastily.jwiki.core.*;
import fastily.jwiki.dwrap.*;

public class JwikiExample
{
	public static void main(String[] args)
	{
		Wiki wiki = new Wiki("en.wikipedia.org");
		
		// EXAMPLE CODE GOES HERE
	}
}
```

and replace  `// EXAMPLE CODE GOES HERE` with an example from below.  Don't forget to [download the jwiki jar](https://bintray.com/fastily/maven/jwiki) and include it in your classpath.

## CONTENTS
- [ACTIONS (changes Wiki content)](#actions)
- [QUERIES (query Wiki for data)](#queries)

## ACTIONS
### Login
```java
// Logs in to the English Wikipedia (you must have an account for this to work).
if(wiki.login("<YOUR_USERNAME>", "<YOUR_PASSWORD>"))
	System.out.printf("Login as %s was successful!\n", wiki.conf.uname);
else
	System.out.println("Login failed");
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
System.out.println(wiki.getPageText("Main Page"));
```

### Get Page Author
```java
// Gets the author of the Main Page and prints it
System.out.println(wiki.getPageCreator("Main page"));
```

### Get categories of a page
```java
// Gets the categories on the Main Page and prints them
ArrayList<String> l = wiki.getCategoriesOnPage("Main Page");
System.out.println(l);
```

### Get the links on a page
```java
// Gets all wiki-links on a page (GitHub) and prints them
ArrayList<String> l = wiki.getLinksOnPage("GitHub");
System.out.println(l);
```

### Get links pointing to a page
```java
// Gets all wiki-links pointing to the the Stack Overflow page and prints them
ArrayList<String> l = wiki.whatLinksHere("Stack Overflow");
System.out.println(l);
```

### Check if one page exists
```java
// Check if a page (GitHub) exists and print true/false.
System.out.println(wiki.exists("GitHub"));
```

### Check if multiple pages exist
```java
// Uses an efficient multi-query to check if the following pages exist, and then prints the ones that do.
ArrayList<String> l = MQuery.exists(wiki, true, FL.toSAL("Stack Overflow", "BlahBlahBlahDoesNotExist", "Main Page"));
System.out.println(l);
```

### Gets the first paragraph of a page
```java
// Gets the first paragraph of the Stack Overflow page and prints it.
System.out.println(wiki.getTextExtract("Stack Overflow"));
```

### Get 5 random articles
```java
// Gets 5 random articles (main namespace) on Wikipedia and print the result.
System.out.println(wiki.getRandomPages(5, NS.MAIN));
```