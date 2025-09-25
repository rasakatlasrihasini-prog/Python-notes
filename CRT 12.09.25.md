***CRT SESSION-12.09.25***



*#Check if an element exists*



*fruits = \['apple', 'banana', 'mango']*

*if 'grapes' in fruits:*

*print("Grapes are in the list")*

*else:*

*print("Grapes are not in the list")*



***Tuple Indexing>>>***



*fruits = ('apple', 'banana', 'mango', 'grapes', 'orange')*

*print(fruits\[0])*

*print(fruits\[2])*

*print(fruits\[-1])*



***Slicing>>>***

*slicing helps extract multiple elements once using start:stop:step*



*EXAMPLE:*

*fruits = ('apple', 'banana', 'mango', 'grapes', 'orange')*

*print(fruits\[-1])*



*#slice from index 1 to*



*print (fruits\[1:3]) # output: ('banana', 'mango')*



*#slice from beginning upto index 3*

*print(fruits\[:3]) #output: ('apple', 'banana', 'mango')*





*#slice from index 2 to end*

*print(fruits\[2:]) #output: ('mango', 'grapes', 'orange')*



*#step slicing: every second element*

*print(fruits\[::2]) #output: ('apple', 'mango', 'orange')*



*#reverse tuple*

*print(Fruits\[::-1]) #output: ('orange', 'grapes', 'mango', 'banana', 'apple')*



*Count Method:*

*.count() -> count occurrences of an element*

*Example:*

*numbers = (1, 2, 3, 2, 1, 2)*

*count\_2 = numbers.count(2)*

*print(count\_2)*





*Index method:*

*.index() -> finds the index of the first occurrence of an element*

*example:*

*fruits = ('apple', 'banana', 'mango', 'apple')*

*index\_apple = fruits,index('apple')*

*print(index\_apple)*



***Set>>>***

*collection of unordered, unique elements.*

* *Unordered: No specific order of elements.*
* *Mutable: You can add or remove elements.*
* *No duplicates allowed: automatically removes duplicate entries.*

*example:*

*unique\_numbers = {1, 2, 3, 4, 2, 1}*

*print(unique\_numbers)*

*#output: {1, 2, 3, 4}*



*#adding elements*

*unique\_numbers.add(5)*

*print(unique\_numbers)*



*#removing elements*

*unique\_numbers.remove(2)*

*print(unique\_numbers)*

*#output: {1, 3, 4, 5}*



***Dictionary>>>***

*collection of key-value pairs, unordered but accessed by key.*

* *Stores data as key-value pairs.*
* *Keys are unique and used to access corresponding values.*

*Example:*

*student = {*

*'name': 'John',*

*'age': 20,*

*'grade': 'A',*

*}*

*print(student)*

