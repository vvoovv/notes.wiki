## Installation
* Install [Java Development Kit (JDK)](https://java.com/en/download/faq/develop.xml)
* Download the latest complete ANTLR 4.7.1 Java binaries [jar](http://www.antlr.org/download/antlr-4.7.1-complete.jar).
* Download ANTLR Python 3 runtime from [pypi.python.org](https://pypi.python.org/pypi/antlr4-python3-runtime/)
* Download ANTLR Javascriprt runtime from [here](http://www.antlr.org/download/antlr-javascript-runtime-4.7.1.zip).

### bat files
Place the following bat files in the same directory where _antlr-4.7.1-complete.jar_ is located.

**antlr4.bat**<br>
java -classpath C:\software\antlr\antlr-4.7.1-complete.jar org.antlr.v4.Tool %*

**grun.bat**<br>
java -classpath C:\software\antlr\antlr-4.7.1-complete.jar;%CD% org.antlr.v4.gui.TestRig %*

**javac.bat**<br>
"C:\Program Files\Java\jdk-10\bin\javac.exe" -classpath C:\software\antlr\antlr-4.7.1-complete.jar %*


## Chat tutorial by Federico Tomassetti
The tutorial can be found at [tomassetti.me](https://tomassetti.me/antlr-mega-tutorial/). The source code can be found at the companion github [repository](https://github.com/unosviluppatore/antlr-mega-tutorial).

* `cd` to the directory where _Chat.g4_ is located (_C:\software\antlr\tutorial_)
* `C:\software\antlr\antlr4 Chat.g4`
* `C:\software\antlr\javac Chat*.java`

Test the result. _grun_ is the testing tool, _Chat_ is the name of the grammar, _chat_ is the rule that we want to parse
* `C:\software\antlr\grun Chat chat`
* Start entering input strings, e.g. `john SAYS: hello @michael this will not work`
* Press `Ctrl Z` to parse the input

To get the recognized tokens, execute:
* `C:\software\antlr\grun Chat chat -tokens`

To get graphical representation of the the recognized tokens, execute:
* `C:\software\antlr\grun Chat chat -gui`

### Javascript example
Install Javascript runtime in the directory where _Chat.g4_ is located:<br>
`C:\software\node\npm install antlr4`

* `cd` to the directory where _Chat.g4_ is located (_C:\software\antlr\tutorial_)
* `C:\software\antlr\antlr4 -Dlanguage=JavaScript Chat.g4`

Using nodejs webserver:
* `cd` to the directory where _Chat.g4_ is located (_C:\software\antlr\tutorial_)
* `C:\software\node\node.exe antlr.js`
* Open http://localhost:1337 in a webbrowser

### Javascript example
* `cd` to the directory where _Chat.g4_ is located (_C:\software\antlr\tutorial_)
* `C:\software\antlr\antlr4 -Dlanguage=Python3 Chat.g4`