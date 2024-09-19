ScripturNum\ScripturNumArray
===============

A class that contains a number of ScripturNum objects, but which can do useful things like print a human-readable
string.




* Class name: ScripturNumArray
* Namespace: \ScripturNum
* This class implements: ArrayAccess, Iterator, Countable




Properties
----------


### container

    protected  container = []





* Visibility: **protected**


### sortEnqueued

    protected mixed sortEnqueued = false





* Visibility: **protected**


### hasMultipleBooks

    protected mixed hasMultipleBooks = false





* Visibility: **protected**


### hasMultiplePassagesFromABook

    protected mixed hasMultiplePassagesFromABook = false





* Visibility: **protected**


### hasMultiplePassagesFromAChapter

    protected mixed hasMultiplePassagesFromAChapter = false





* Visibility: **protected**


Methods
-------


### __construct

    mixed ScripturNum\ScripturNumArray::__construct(mixed initialValues)





* Visibility: **public**


#### Arguments
* initialValues **mixed**
#### Returns
* **mixed**

### sortCompare

    int ScripturNum\ScripturNumArray::sortCompare(\ScripturNum\ScripturNum a, \ScripturNum\ScripturNum b)





* Visibility: **protected**
* This method is **static**.


#### Arguments
* a **[ScripturNum\ScripturNum](ScripturNum-ScripturNum)*** b **[ScripturNum\ScripturNum](ScripturNum-ScripturNum)**
#### Returns
* **int** - 

### sort

    void ScripturNum\ScripturNumArray::sort()

Sorts the container.



* Visibility: **protected**





### combineAdjacents

    void ScripturNum\ScripturNumArray::combineAdjacents()





* Visibility: **protected**





### sortAndCombineIfNeeded

    mixed ScripturNum\ScripturNumArray::sortAndCombineIfNeeded()





* Visibility: **protected**



#### Returns
* **mixed**

### offsetExists

    bool ScripturNum\ScripturNumArray::offsetExists(mixed offset)

Whether a offset exists



* Visibility: **public**


#### Arguments
* offset **mixed** - 
An offset to check for.

#### Returns
* **bool** - true on success or false on failure.

The return value will be casted to boolean if non-boolean was returned.

### offsetGet

    \ScripturNum\ScripturNum ScripturNum\ScripturNumArray::offsetGet(mixed offset)

Offset to retrieve



* Visibility: **public**


#### Arguments
* offset **mixed** - 
The offset to retrieve.

#### Returns
* **\ScripturNum\ScripturNum** - Value Can return all value types.

### offsetSet

    void ScripturNum\ScripturNumArray::offsetSet(mixed offset, \ScripturNum\ScripturNum value)

Offset to set



* Visibility: **public**


#### Arguments
* offset **mixed** - 
The offset to assign the value to.
* value **[ScripturNum\ScripturNum](ScripturNum-ScripturNum)** - 
The value to set.



### offsetUnset

    void ScripturNum\ScripturNumArray::offsetUnset(mixed offset)

Offset to unset



* Visibility: **public**


#### Arguments
* offset **mixed** - 
The offset to unset.



### current

    \ScripturNum\ScripturNum ScripturNum\ScripturNumArray::current()

Return the current element



* Visibility: **public**



#### Returns
* **\ScripturNum\ScripturNum** - Can return any type.

### next

    void ScripturNum\ScripturNumArray::next()

Move forward to next element



* Visibility: **public**





### key

    int|string|null ScripturNum\ScripturNumArray::key()

Return the key of the current element



* Visibility: **public**



#### Returns
* **int|string|null** - TKey on success, or null on failure.

### valid

    bool ScripturNum\ScripturNumArray::valid()

Checks if current position is valid



* Visibility: **public**



#### Returns
* **bool** - The return value will be casted to boolean and then evaluated.
Returns true on success or false on failure.

### rewind

    void ScripturNum\ScripturNumArray::rewind()

Rewind the Iterator to the first element



* Visibility: **public**





### count

    int<0, max> ScripturNum\ScripturNumArray::count()

Count elements of an object



* Visibility: **public**



#### Returns
* **int&lt;0, max&gt;** - The custom count as an integer.

### __toString

    string ScripturNum\ScripturNumArray::__toString()





* Visibility: **public**



#### Returns
* **string** - 

### getString

    string ScripturNum\ScripturNumArray::getString(array options)





* Visibility: **public**


#### Arguments
* options **array**
#### Returns
* **string** - 
