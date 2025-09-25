***CRT SESSION-11.09.25***



***Collection Data Types>>>***

*They are used to store multiple values in a single variable. Instead if creating separate variables for each value, we can group them together using the collections.*





***Why do we use collections>>>***

* *store multiple data items together.*
* *organise the data for easy access and manipulation.*
* *Perform efficient operations like adding, removing, searching or iterating over elements.*





***Types>>>***

* *List*
* *Tuple*
* *Set*
* *Dictionary*



1. ***List>>***

2. <i>

   A collection of ordered elements. Lists are mutable(can be changed)

* *Ordered (maintains insertion order)*
* *Can contain duplicates.*



*EXAMPLE: fruits=\['apple','banana','mango']*

&nbsp;       \*print(fruits)\*






*#OUTPUT:\['apple','banana','mango']*



*Adding an element:*

*fruits.append('orange')*

*print(fruits)*



*#OUTPUT: \['apple','banana','mango','orange']*



*Remove an element:*

*fruits.remove('banana')*

*print(fruits)*



*#OUTPUT: \['apple','mango','orange']*



*Changing an element:*

*fruits\[1]=grapes*

*print(fruits)*



*#OUTPUT: \['apple','grapes','mango','orange']*



*Access elements from the list:*

*fruits = \['apple','banana','mango','grapes','orange']*

*print(fruits\[0]) #First fruit*

*print(fruits\[-1])# Last fruit*



*Sort the list:*

*numbers=\[5,2,9,1,7]*

*number.sort()*

*print(numbers)*



*#OUTPUT: \[1,2,5,7,9]*





***2. Tuple>>>***

*A collection of ordered elements that cannot be changed after creation.*

* *Orderd*
* *Immutable*
* *Can contain duplicates.*



*EXAMPLE:*



*Dimentions=(10,20,30)*

*print(dimentions)*



*#OUTPUT: (10,20,30)*



*Create a tuple of 5 colours and print it:*



*Access elements in a tuple>*

*colours=('red','blue','green',''yellow','black')*

*print(colour\[0]) #first colour*

*print(colour\[-1]) #last colour*



*colour=('red','blue','green')*

*colour\[0]='pink'*

*#This will raise an error: Type Error*









