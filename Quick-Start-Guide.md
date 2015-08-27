# Quick Start Guide 

You will need:
* [JwikiExample.java](https://raw.githubusercontent.com/fastily/jwiki/gh-pages/JwikiExample.java)
* [jwiki.jar](https://github.com/fastily/jwiki/releases/download/jwiki-v0.1-alpha/jwiki.jar)

***

Here is an example program that uses jwiki:
```java
import jwiki.core.Wiki;

//Edit a Wikipedia page by replacing its text with text of your choosing.
public class JwikiExample
{
   public static void main(String[] args) throws Throwable
   {
     Wiki wiki = new Wiki("Username", "Password", "en.wikipedia.org"); // login
     wiki.edit("SomePage", "SomeText", "EditSummary"); // edit
   }
}
```
To compile in command line, run

`javac -cp jwiki.jar:. JwikiExample.java`

Now, to run the program, do

`java -cp jwiki.jar:. JwikiExample`

***
If you're using an IDE, simply add `jwiki.jar` to your classpath/buildpath and let the IDE take care of the rest for you.