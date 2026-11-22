ScripturNum\ScripturNumException
===============






* Class name: ScripturNumException
* Namespace: \ScripturNum
* Parent class: Exception





Properties
----------


### input

    protected  input = null





* Visibility: **protected**


Methods
-------


### __construct

    mixed ScripturNum\ScripturNumException::__construct(string message, int code, ?\Throwable previous, ?string input)





* Visibility: **public**


#### Arguments
* message **string*** code **int*** previous **?\Throwable*** input **?string** - The text that could not be read, if known.

#### Returns
* **mixed**

### getInput

    string|null ScripturNum\ScripturNumException::getInput()

The text that could not be read, if it is known.  For instance, "Hezekiah 1" for an unrecognized book.



* Visibility: **public**



#### Returns
* **string|null** - 

### setInput

    $this ScripturNum\ScripturNumException::setInput(string|null input)

Attach the text that could not be read.



* Visibility: **public**


#### Arguments
* input **string|null**
#### Returns
* **$this** - 
