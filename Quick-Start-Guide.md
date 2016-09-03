# Quick Start Guide 

You will need:
* [JwikiExample.java](https://gist.github.com/fastily/7b64f98c3acf30d8f5c178c90e3d4c5d)
* [jwiki-x.jar](https://github.com/fastily/jwiki/releases/) (substitute 'x' for the current version number)

***

Here is an example program that uses jwiki:
```java
import fastily.jwiki.core.Wiki;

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

`javac -cp jwiki-x.jar:. JwikiExample.java`

Now, to run the program, do

`java -cp jwiki-x.jar:. JwikiExample`

***
If you're using an IDE, simply add `jwiki-x.jar` to your classpath/buildpath and let the IDE take care of the rest for you.